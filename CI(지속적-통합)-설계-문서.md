## 📌 1. CI 도구 선택 및 도입 배경

### 선택 도구: GitHub Actions

이번 프로젝트에서는 GitHub 저장소를 기반으로 개발을 진행하고 있기 때문에, GitHub과의 연동이 뛰어나고 설정이 간편한 **GitHub Actions**를 CI 도구로 선택하였습니다.

### 도구 선택 이유

- GitHub 저장소와의 **자연스러운 통합** (Push, PR, 브랜치 이벤트 감지)
- **외부 인프라 불필요** – 별도 CI 서버 없이 워크플로우 실행 가능
- **YAML 기반 구성 파일**을 통한 쉬운 설정 및 관리
- 오픈소스 또는 소규모 팀에게는 **비용 부담 없음**
- 다양한 서드파티 **Marketplace Actions**를 통해 테스트, 빌드, 배포 자동화 가능

---

## 🎯 2. CI 도입 필요성 및 효과

| 구분 | 설명 |
|------|------|
| 📈 변경 사항 증가 | 프론트엔드, 백엔드, AI 로직 등 다양한 영역의 코드가 병렬로 개발되며, 수작업 테스트만으로 품질 확보에 한계 도달 |
| ⌛ 통합 후 오류 지연 발견 | PR 병합 후 빌드 실패나 테스트 오류가 **배포 단계에서야 발견**되는 경우 존재 |
| 🤖 테스트 자동화 필요성 | 기능별 테스트 수행 여부를 **자동으로 검증**하여 QA 품질 및 안정성 확보 필요 |
| 🔄 반복 작업 자동화 | 빌드, 테스트, 린트, 배포 등 반복되는 작업을 자동화하여 개발 효율성 향상 |

---

## 🧱 3. CI 파이프라인 설계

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
