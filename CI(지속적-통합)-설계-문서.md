# 📌 1. CI 도구 선택 및 도입 배경

## 💡 선택 도구: GitHub Actions

## ⚙️ 도입 배경

우리 팀은 **마니또 기반 SNS 서비스 `마롱(Marong)`** 을 개발하며, 초기에는 **EC2 단일 인스턴스에서 SFTP 기반 수동 배포** 방식으로 서비스를 운영해왔습니다.  
이 방식은 빠른 시작에는 적합했지만, 실제 운영 과정에서는 다음과 같은 문제들이 발생했습니다:

### ❌ 기존 빅뱅 배포 방식의 문제점

- SFTP 수동 업로드로 인해 **작은 실수도 전체 서비스 중단** 위험
- 테스트 없이 실시간 반영되어 **버그 발생률 증가**
- 배포는 특정 인원만 가능, **협업이나 지식 공유 어려움**
- **불규칙한 배포 주기**로 인해 빠른 피드백 루프 형성 어려움

---

## ✅ CI 도입의 필요성

GitHub Actions 기반의 CI를 도입하여 아래와 같은 자동화 목표를 실현하고자 했습니다:

- 🔁 **PR 생성 시 자동 테스트 + 빌드**
- 🚀 **Push만으로도 배포 가능한 자동화 프로세스**
- 👥 **팀원 누구나 동일한 방식으로 작업 가능 (협업성 향상)**
- 🔍 배포 전 **자동 품질 점검을 통한 운영 안정성 확보**

---

## 🚀 GitHub Actions 선택 이유

| 이유 | 설명 |
|------|------|
| GitHub과의 자연스러운 연동 | Push, PR, 브랜치 이벤트 기반 워크플로우 |
| 별도 인프라 불필요 | 외부 CI 서버 없이 Actions만으로 자동화 가능 |
| YAML 기반 구성 | 직관적인 설정 방식, 낮은 진입 장벽 |
| 다양한 커뮤니티 액션 | 테스트/빌드/배포 단계별 서드파티 지원 풍부 |
| EC2 호환성 우수 | SSH, SCP 등을 통해 기존 EC2와 쉽게 연결 가능 |

---

## 🔚 결론

CI를 도입함으로써, 빅뱅 방식의 수동 배포에서 발생하던 **안정성, 협업, 속도** 문제를 해결하고,  
**자동화된 테스트 → 빌드 → 배포의 기반을 마련**하였습니다. 이는 `마롱`의 서비스 품질과 개발 생산성 향상에 핵심적인 역할을 합니다.

---

# 🎯 2. CI 도입 필요성 및 효과

| 구분 | 설명 |
|------|------|
| 📈 변경 사항 증가 | 프론트엔드, 백엔드, AI 로직 등 다양한 영역의 코드가 병렬로 개발되며, 수작업 테스트만으로 품질 확보에 한계 도달 |
| ⌛ 통합 후 오류 지연 발견 | PR 병합 후 빌드 실패나 테스트 오류가 **배포 단계에서야 발견**되는 경우 존재 |
| 🤖 테스트 자동화 필요성 | 기능별 테스트 수행 여부를 **자동으로 검증**하여 QA 품질 및 안정성 확보 필요 |
| 🔄 반복 작업 자동화 | 빌드, 테스트, 린트, 배포 등 반복되는 작업을 자동화하여 개발 효율성 향상 |

---

# 🧱 3. CI 파이프라인 설계

### 트리거 조건

- `dev` 브랜치로 Push 발생 시 자동 실행
- `main` 브랜치로 Pull Request 생성 시 자동 실행 (병합 전 검증)

### 파이프라인 단계

| 단계 | 설명 | 주요 도구 |
|------|------|-----------|
| 1. **CI Trigger** | PR 또는 Push 이벤트 발생 시 워크플로우 시작 | GitHub Events |
| 2. **Dependency Install** | React, Spring Boot, Python 의존성 설치 | `npm ci`, `./gradlew`, `pip install` |
| 3. **Build** | 프론트엔드(Vite), 백엔드(Spring Boot WAR 빌드) | `npm run build`, `./gradlew build` |
| 4. **Test** | 유닛 및 통합 테스트 수행 | Jest (React), JUnit (Spring), pytest (AI) |
| 5. **Lint / Quality Check** | 코드 스타일 검증 및 정적 분석 | ESLint, Checkstyle, flake8 등 |
| 6. **Artifact 저장** (선택) | 빌드 결과물 저장 (WAR, static files 등) | `upload-artifact`, JFrog 등 |
| 7. **Notification** | Discord 또는 GitHub badge로 빌드 상태 알림 | `action-discord`, shields.io |

---

## ⚙️ 4. GitHub Actions 설정 구조 (`.github/workflows/ci.yml`)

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
      - uses: actions/checkout@v3

      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: 18

      - name: Set up JDK
        uses: actions/setup-java@v3
        with:
          java-version: '21'
          distribution: 'temurin'

      - name: Install Python dependencies
        run: |
          pip install -r requirements.txt

      - name: Install & Test (Frontend)
        run: |
          cd frontend
          npm ci
          npm run lint
          npm test
          npm run build

      - name: Build & Test (Backend)
        run: |
          cd backend
          ./gradlew build
          ./gradlew test

      - name: Run Python Tests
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

      - name: Discord Notification
        uses: Ilshidur/action-discord@master
        with:
          args: '{{ EVENT_PAYLOAD.repository.full_name }} - 빌드 상태: ${{ job.status }}'
        env:
          DISCORD_WEBHOOK: ${{ secrets.DISCORD_WEBHOOK_URL }}
