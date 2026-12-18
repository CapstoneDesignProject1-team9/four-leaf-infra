# 🍀 four-leaf-infra

> **Four-Leaf** 프로젝트의 인프라 & CD(Continuous Deployment) 레포지토리입니다.  
> 각 서비스 레포에서 CI(빌드/테스트/린트) 통과 후 `main` 브랜치에 push가 발생하면  
> 자동으로 **AWS ECR(Elastic Container Registry)**에 이미지를 push하고 **EC2**에 배포됩니다.

---

## 📋 목차

- [아키텍처](#-아키텍처)
- [레포지토리 구조](#-레포지토리-구조)
- [서비스 포트](#-서비스-포트)
- [사전 준비](#-사전-준비)
- [GitHub Secrets 설정](#-github-secrets-설정-최초-1회)
- [각 서비스 레포 설정](#-각-서비스-레포-설정)
- [CI/CD 흐름](#-cicd-흐름)
- [수동 배포](#-수동-배포)
- [로컬 개발 환경](#-로컬-개발-환경)
- [롤백](#-롤백)
- [트러블슈팅](#-트러블슈팅)

---

## 🏗 아키텍처 (AWS 중심)

```
[GitHub Organization: CapstoneDesignProject1-team9]

 four-leaf-frontend  (React/Vite)
   └── push to main
         ├── CI: npm build + lint                     ← ci.yml
         └── CD trigger: ECR push → dispatch ─────────────────┐
                                                                │ repository_dispatch
 four-leaf-backend  (Spring Boot)                              │
   └── push to main                                            │
         ├── CI: Maven build + test                  ← ci.yml  │
         └── CD trigger: ECR push → dispatch ─────────────────►│
                                                                │
 four-leaf-AI  (FastAPI RAG + Claude 어드바이저)               │
   └── push to main                                            │
         ├── CI: ruff lint + pytest        ← trigger-cd.yml  │
         └── CD trigger: ECR push → dispatch ─────────────────►│
                                                                ▼
                                                    [four-leaf-infra]
                                                    deploy-*.yml
                                                    EC2 SSH → ECR Login → docker compose up
```

```
AWS EC2 (Ubuntu)
┌──────────────────────────────────────┐
│  Nginx (80)                          │
│   ├── /        → Frontend  :3000     │
│   ├── /api/    → Backend   :8080     │
│   └── /ai/     → AI        :8000     │
│                                      │
│  PostgreSQL :5432 (내부 전용)         │
│  ai-data/  ← S3에서 받은 벡터DB        │
└──────────────────────────────────────┘
                 │ HTTPS
                 ▼
   Modal (GPU, vLLM: Llama 3.1 8B + student-lora)
   Anthropic API (교수자 어드바이저)
```

---

## 📁 레포지토리 구조

```
four-leaf-infra/
├── .github/
│   └── workflows/
│       ├── deploy-frontend.yml   # Frontend CD (repository_dispatch 수신)
│       ├── deploy-backend.yml    # Backend CD (repository_dispatch 수신)
│       ├── deploy-ai.yml         # AI CD (repository_dispatch 수신)
│       └── deploy-all.yml        # 전체 스택 수동 배포
├── docker/
│   ├── nginx/
│   │   ├── nginx.conf            # 프로덕션 Nginx 설정 (HTTP 80, EC2 IP로 접속)
│   │   └── nginx.dev.conf        # 개발용 Nginx 설정 (HTTP)
│   └── postgres/
│       └── init.sql              # DB 초기화 SQL
├── scripts/
│   ├── deploy.sh                 # 배포 실행 스크립트
│   ├── rollback.sh               # 롤백 스크립트
│   └── health-check.sh           # 헬스체크 스크립트
├── service-repos/                # 각 서비스 레포 trigger-cd.yml 원본 사본
├── loadtest/                     # Locust 부하테스트와 결과 HTML
├── docker-compose.yml            # 프로덕션 전체 스택
├── docker-compose.dev.yml        # 로컬 개발용 (--profile gpu 시 로컬 vLLM)
├── .env.example                  # 프로덕션 환경변수 템플릿
└── .env.dev.example              # 로컬 개발 환경변수 템플릿
```

---

## 🔌 서비스 포트

| 서비스 | 컨테이너 내부 포트 | 외부 접근 경로 |
|--------|:-----------------:|---------------|
| Nginx | 80 | Public |
| Frontend (React/Vite) | 3000 | `http://<EC2 IP>/` |
| Backend (Spring Boot) | 8080 | `http://<EC2 IP>/api/` |
| AI (FastAPI) | 8000 | `http://<EC2 IP>/ai/` |
| PostgreSQL | 5432 | 내부 전용 |

> 도메인과 HTTPS는 아직 적용하지 않았습니다. 붙일 때는 git 이력의 443 server 블록과 인증서 설정을 되살립니다.

### Nginx 라우팅 (`docker/nginx/nginx.conf`)

| 경로 | 전달 대상 | 대기 시간 | 비고 |
|------|-----------|-----------|------|
| `/` | Frontend :3000 | 기본값 | SPA |
| `/api/` | Backend :8080 | 읽기 130초 | 백엔드의 AI 호출 대기(120초)보다 길게 둠 |
| `/ai/` | AI :8000 | 읽기 120초 | `proxy_buffering off`(스트리밍 응답용), 접두사 `/ai/`는 제거하고 전달 |
| `/health` | Nginx 자체 | - | 헬스체크 |

---

## 🛠 사전 준비

### EC2 초기 설정 (최초 1회)

```bash
# 1. Docker & Docker Compose 설치
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
newgrp docker

# 2. AWS CLI 설치
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip && sudo ./aws/install
aws configure   # Access Key, Secret Key, Region 입력

# 3. infra 레포 clone
git clone https://github.com/CapstoneDesignProject1-team9/four-leaf-infra.git ~/four-leaf-infra
cd ~/four-leaf-infra

# 4. 환경변수 파일 설정
cp .env.example .env
nano .env   # 실제 값 입력
```

### AWS ECR 리포지토리 생성 (최초 1회)

AWS 콘솔 → **ECR** → **Create repository** 에서 각 이미지 리포지토리 생성.
- `four-leaf-frontend`
- `four-leaf-backend`
- `four-leaf-ai`

---

## 🔐 GitHub Secrets 설정 (최초 1회)

### `four-leaf-infra` 레포 Secrets

**Settings → Secrets and variables → Actions → New repository secret**

| Secret 이름 | 값 예시 | 설명 |
|------------|---------|------|
| `DEPLOY_HOST` | `3.xxx.xxx.xxx` | EC2 공인 IP |
| `DEPLOY_USER` | `ubuntu` (또는 ec2-user) | SSH 접속 유저명 |
| `DEPLOY_SSH_KEY` | `-----BEGIN OPENSSH...` | SSH private key 전체 내용 |
| `DEPLOY_PORT` | `22` | SSH 포트 |
| `AWS_ACCESS_KEY_ID` | `AKIA...` | AWS IAM Access Key |
| `AWS_SECRET_ACCESS_KEY` | `...` | AWS IAM Secret Key |
| `AWS_REGION` | `ap-northeast-2` | AWS 리전 (서울) |
| `AI_RAG_S3_URI` | `s3://<bucket>/vectorstores` | Deploy AI가 EC2의 `ai-data/vectorstores`로 sync하는 벡터DB 위치 |

> **SSH 키 생성:**
> ```bash
> ssh-keygen -t ed25519 -C "four-leaf-deploy" -f ~/.ssh/four-leaf-deploy
> # 공개키를 EC2에 등록
> cat ~/.ssh/four-leaf-deploy.pub >> ~/.ssh/authorized_keys   # (서버에서 실행)
> # 비밀키를 DEPLOY_SSH_KEY Secret에 등록
> cat ~/.ssh/four-leaf-deploy   # 이 내용 전체를 복사
> ```

---

### 각 서비스 레포(`frontend`, `backend`, `AI`) Secrets

| Secret 이름 | 설명 |
|------------|------|
| `AWS_ACCESS_KEY_ID` | ECR push 권한 |
| `AWS_SECRET_ACCESS_KEY` | ECR push 권한 |
| `INFRA_DISPATCH_TOKEN` | infra 레포에 `repo` 권한 있는 PAT |

> **INFRA_DISPATCH_TOKEN 발급:**  
> GitHub → Settings → Developer settings → Personal access tokens (classic)  
> → `repo` 스코프 선택 → 생성 후 3개 서비스 레포에 모두 등록

---

## ⚙️ 각 서비스 레포 설정 (최초 1회)

frontend와 backend 레포에는 이미 다음 두 워크플로우 파일이 포함되어 있습니다:

| 파일 | 역할 |
|------|------|
| `.github/workflows/ci.yml` | PR 시 CI (빌드, 테스트, 린트). backend는 main push에도 실행 |
| `.github/workflows/trigger-cd.yml` | main push 시 CI → ECR push → infra dispatch |

AI 레포에는 `ci.yml`이 없습니다. `trigger-cd.yml`이 PR에서는 CI(ruff, pytest)만, main push에서는 CI 통과 후 ECR push와 infra dispatch까지 실행합니다. `deploy-modal.yml`은 Modal 배포를 수동으로(`workflow_dispatch`) 실행할 때만 씁니다.

> Secrets만 등록하면 바로 동작합니다.

---

## 🔄 CI/CD 흐름

```
1. 개발자가 PR 생성 / main push
         │
         ▼
2. CI 실행 (PR: ci.yml, AI는 trigger-cd.yml / main push: trigger-cd.yml이 CI를 다시 실행)
   Frontend: npm ci → lint → build
   Backend:  Maven build → test
   AI:       pip install → ruff → pytest
         │
   ✅ CI 통과 + main branch인 경우만
         │
         ▼
3. trigger-cd.yml 실행 (needs: ci)
   - Docker image build
   - AWS ECR push (SHA tag + latest)
   - repository_dispatch → four-leaf-infra
         │
         ▼
4. four-leaf-infra deploy-*.yml 실행
   - EC2 SSH 접속
   - ECR 이미지 pull
   - (AI만) S3 벡터DB를 ai-data/vectorstores로 sync
   - .env 파일 IMAGE 주소 업데이트 (sed, 원자적)
   - docker compose up -d --no-deps
   - health-check.sh 실행
         │
         ├─ 성공 → 팀에 성공 이메일 ✅
         └─ 실패 → 팀에 실패 이메일 ❌ (로그 링크 포함)
```

---

## 🚀 수동 배포

GitHub Actions UI에서 수동으로 배포할 수 있습니다.

### 특정 서비스만 재배포

1. `Actions` 탭 → `Deploy Frontend` / `Deploy Backend` / `Deploy AI` 선택
2. `Run workflow` 버튼 클릭
3. image tag 입력 (기본값: `latest`, 또는 특정 commit SHA)

### 전체 스택 재배포

1. `Actions` 탭 → `Deploy All Services` 선택
2. `Run workflow` 버튼 클릭
3. 각 서비스의 image tag 입력

---

## 💻 로컬 개발 환경

```bash
# 0. four-leaf-AI, four-leaf-backend, four-leaf-frontend를 이 레포와 같은 폴더에 clone
#    AI 컨테이너는 ../four-leaf-AI를 마운트하므로 그 안에 벡터DB가 있어야 합니다
#    (four-leaf-AI README의 '벡터DB 받기' 참고)

# 1. 환경변수 파일 생성
cp .env.dev.example .env.dev
nano .env.dev   # ANTHROPIC_API_KEY, VLLM_BASE_URL(Modal 주소), VLLM_PROXY_* 입력

# 2. 전체 스택 실행 (GPU 머신에서 로컬 vLLM까지 띄우려면 --profile gpu 추가)
docker compose -f docker-compose.dev.yml up -d --build

# 3. 로그 확인
docker compose -f docker-compose.dev.yml logs -f

# 4. 종료
docker compose -f docker-compose.dev.yml down
```

접속: `http://localhost`

---

## ⏪ 롤백

### GitHub Actions UI에서 롤백 (권장)

1. `Actions` 탭 → `Deploy Frontend` (또는 Backend/AI)
2. `Run workflow` → 이전 commit SHA 입력

---

## 📌 GitHub Secrets 한눈에 보기

| Secret | infra | frontend | backend | AI | 설명 |
|--------|:-----:|:--------:|:-------:|:--:|------|
| `DEPLOY_HOST` | ✅ | | | | EC2 IP |
| `DEPLOY_USER` | ✅ | | | | SSH 유저 |
| `DEPLOY_SSH_KEY` | ✅ | | | | SSH private key |
| `DEPLOY_PORT` | ✅ | | | | SSH 포트 |
| `AI_RAG_S3_URI` | ✅ | | | | S3 벡터DB 경로 |
| `AWS_ACCESS_KEY_ID` | ✅ | ✅ | ✅ | ✅ | AWS Access Key |
| `AWS_SECRET_ACCESS_KEY` | ✅ | ✅ | ✅ | ✅ | AWS Secret Key |
| `INFRA_DISPATCH_TOKEN` | | ✅ | ✅ | ✅ | infra repo PAT |