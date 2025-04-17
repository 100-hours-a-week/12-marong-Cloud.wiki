## ✅ 1. CI 도구 선택 및 도입 배경

### 📌 선택 도구: GitHub Actions

본 프로젝트는 GitHub 기반으로 개발되며, 외부 CI 서버 없이도 손쉽게 자동화 파이프라인을 구축할 수 있는 **GitHub Actions**를 CI 도구로 선택했습니다.

### ✅ 도구 선택 이유

- GitHub 저장소와의 긴밀한 연동
- 커뮤니티 기반 플러그인 생태계 풍부
- YAML 기반 구성으로 관리 용이
- 무료 요금제 내 사용 가능 (오픈소스/소규모 팀에 적합)

---

## 🎯 2. CI 파이프라인 설계 개요

### 트리거 조건

- `dev` 브랜치로의 **Push** 시 실행
- `main` 브랜치로의 **PR 생성/업데이트** 시 실행

### 전체 단계 구성

| 단계 | 설명 | 사용 도구 |
|------|------|-----------|
| 1 | 코드 체크아웃 | `actions/checkout` |
| 2 | 개발 환경 구성 | `setup-node`, `setup-java`, apt + pip |
| 3 | 프론트 의존성 설치, 빌드, 테스트 | `npm`, `vite`, `jest` |
| 4 | 백엔드 빌드, 테스트 | `gradlew`, `JUnit` |
| 5 | AI 모델 테스트 | `pytest` |
| 6 | 산출물 저장 | `upload-artifact` |
| 7 | Slack 알림 | `action-slack` |

---

## ⚙️ 3. GitHub Actions 설정 파일 (`.github/workflows/ci.yml`)

```yaml
name: CI Pipeline

on:
  push:
    branches: [ "dev" ]
  pull_request:
    branches: [ "main" ]

jobs:
  build-test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: 18

      - name: Set up JDK 17
        uses: actions/setup-java@v3
        with:
          java-version: '17'
          distribution: 'temurin'

      - name: Set up Python
        run: |
          sudo apt update
          sudo apt install -y python3 python3-pip
          pip3 install -r ai/requirements.txt

      - name: Install and Lint (Frontend)
        run: |
          cd frontend
          npm ci
          npm run lint

      - name: Test and Build (Frontend)
        run: |
          cd frontend
          npm test
          npm run build

      - name: Build and Test (Backend)
        run: |
          cd backend
          ./gradlew build
          ./gradlew test

      - name: Run AI Tests
        run: |
          cd ai
          pytest

      - name: Upload Build Artifacts
        uses: actions/upload-artifact@v3
        with:
          name: build-artifacts
          path: |
            backend/build/libs/*.war
            frontend/dist

      - name: Slack Notification
        uses: 8398a7/action-slack@v3
        with:
          status: ${{ job.status }}
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}

```

## 📝 4. 스크립트 단계별 설명

### 🔹 Checkout & 환경 구성

| 단계 | 설명 | 명령 또는 액션 |
|------|------|----------------|
| 코드 체크아웃 | 현재 커밋된 소스코드 가져오기 | `actions/checkout@v3` |
| Node.js 설정 | 프론트엔드 빌드용 Node.js 18 설치 | `actions/setup-node@v3` |
| JDK 설정 | 백엔드 빌드용 Java 17 설치 | `actions/setup-java@v3` |
| Python 설치 | AI 테스트용 Python 및 패키지 설치 | `apt install`, `pip install` |

---

### 🔹 프론트엔드 처리

| 작업 | 명령어 | 설명 |
|------|--------|------|
| 의존성 설치 | `npm ci` | 빠르고 일관된 패키지 설치 |
| 린트 검사 | `npm run lint` | ESLint 기반 코드 스타일 검사 |
| 유닛 테스트 | `npm test` | Jest 기반 테스트 수행 |
| 빌드 | `npm run build` | Vite 기반 정적 파일 빌드 (`dist/` 생성) |

---

### 🔹 백엔드 처리

| 작업 | 명령어 | 설명 |
|------|--------|------|
| 빌드 | `./gradlew build` | Spring Boot WAR 패키징 |
| 테스트 | `./gradlew test` | JUnit 기반 유닛 테스트 수행 |

---

### 🔹 AI 모델 테스트

| 작업 | 명령어 | 설명 |
|------|--------|------|
| 테스트 실행 | `pytest` | Python 기반 모델 추론 테스트 수행 |

---

## 📦 5. 산출물 및 알림

### 🎁 저장되는 빌드 결과물

| 경로 | 설명 |
|------|------|
| `frontend/dist/` | React 앱의 정적 파일 결과물 |
| `backend/build/libs/*.war` | Spring Boot 빌드된 WAR 파일 |

> 이 결과물은 `actions/upload-artifact`를 통해 GitHub Actions 워크플로우 실행 결과로 저장됩니다.

---

### 🔔 Slack 알림 설정

- 빌드 성공/실패 결과를 Slack으로 전송
- 액션 사용: `8398a7/action-slack`
- Webhook 주소는 GitHub Secrets에 저장

```yaml
env:
  SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
```

## 🔐 6. GitHub Secrets

CI 파이프라인 내에서 민감한 정보를 안전하게 관리하기 위해, 다음 항목을 GitHub의 `Settings > Secrets and variables > Actions` 경로에서 등록해야 합니다.

| Secret Key | 용도 |
|------------|------|
| `SLACK_WEBHOOK_URL` | Slack 알림 전송에 사용할 Webhook 주소 |

## ❌ 7. 빌드 실패 조건

CI 파이프라인은 아래 조건 중 **하나라도 실패**할 경우 전체 워크플로우를 즉시 중단하며, Slack 알림 또는 GitHub Actions UI를 통해 오류 상황이 전달됩니다.

| 항목 | 실패 조건 | 처리 방식 |
|------|-------------|----------------------------|
| ✅ 린트 오류 | `npm run lint` 실행 중 오류 발생 | 즉시 실패 (`exit 1`), 이후 단계 미수행 |
| ✅ 프론트엔드 테스트 실패 | `npm test` 실패 | Job 실패로 간주, 빌드 중단 |
| ✅ 백엔드 테스트 실패 | `./gradlew test` 실패 | Job 실패로 간주, 빌드 중단 |
| ✅ AI 테스트 실패 | `pytest` 테스트 실패 | Job 실패로 간주, 결과물 생성 생략 |
| ✅ 빌드 실패 | 프론트 또는 백엔드 빌드 오류 | 결과물 미생성, 워크플로우 중단 |
| ✅ 아티팩트 누락 | 지정된 산출물 경로에 파일 없음 | Slack 알림 전송, CD 단계로 전달 차단 |

> 실패가 발생하면 전체 워크플로우는 **`job.status != success`** 상태로 종료되며, Slack 알림에는 실패 원인이 포함됩니다.

## 📈 8. 향후 발전 방향

현재 구성된 CI 파이프라인은 빌드, 테스트, 린트, 산출물 생성까지를 자동화하지만, 향후 확장성과 품질 관리를 위해 다음과 같은 개선 사항을 단계적으로 도입할 계획입니다.

| 개선 항목 | 설명 |
|------------|------|
| ✅ 테스트 커버리지 리포트 수집 | `Codecov`, `Coveralls` 등과 연동하여 각 모듈의 테스트 커버리지 시각화 및 품질 지표 추적 |
| ✅ 정적 분석 도구 도입 | `SonarQube`, `reviewdog`, `pylint`, `checkstyle` 등을 사용하여 코드 품질을 정량적으로 평가 |
| ✅ CD(지속적 배포) 연동 | 워크플로우가 성공하면 자동으로 배포가 이루어지도록 GitHub Actions + SSH 배포 또는 ArgoCD 등과 연계 |
| ✅ PR 리뷰 자동화 | `danger.js`, `reviewdog` 등을 도입하여 PR 단계에서 코드 규칙 위반이나 위험 패턴 자동 감지 |
| ✅ 병렬 테스트 실행 | 프론트엔드, 백엔드, AI 테스트를 별도 Job으로 분리하여 전체 실행 시간을 단축 |
| ✅ 알림 고도화 | Slack 알림에 테스트 커버리지 변화, 주요 통계, 최근 실패 이력 등을 포함하여 피드백 품질 향상 |

> 위 항목들은 팀의 운영 규모 및 프로젝트 복잡도 증가에 따라 점진적으로 적용할 수 있으며, CI/CD 자동화 체계의 완성도를 높이는 핵심 전략입니다.

