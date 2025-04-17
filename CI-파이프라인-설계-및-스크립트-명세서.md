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

<h2 data-start="2555" data-end="2575" class="">📝 4. 스크립트 단계별 설명</h2>
<h3 data-start="2577" data-end="2600" class="">🔹 Checkout &amp; 환경 구성</h3>
<ul data-start="2602" data-end="2745">
<li data-start="2602" data-end="2635" class="">
<p data-start="2604" data-end="2635" class=""><code data-start="2604" data-end="2622">actions/checkout</code>: 저장소 코드 pull</p>
</li>
<li data-start="2636" data-end="2668" class="">
<p data-start="2638" data-end="2668" class=""><code data-start="2638" data-end="2650">setup-node</code>: Node.js 18 환경 구축</p>
</li>
<li data-start="2669" data-end="2704" class="">
<p data-start="2671" data-end="2704" class=""><code data-start="2671" data-end="2683">setup-java</code>: JDK 17 (temurin) 설정</p>
</li>
<li data-start="2705" data-end="2745" class="">
<p data-start="2707" data-end="2745" class=""><code data-start="2707" data-end="2712">apt</code>, <code data-start="2714" data-end="2719">pip</code>: Python 및 requirements 설치</p>
</li>
</ul>
<hr data-start="2747" data-end="2750" class="">
<h3 data-start="2752" data-end="2767" class="">🔹 프론트엔드 처리</h3>
<div class="pointer-events-none relative left-[50%]! flex w-[100cqw] translate-x-[-50%] justify-center *:pointer-events-auto"><div class="tableContainer horzScrollShadows">
작업 | 명령어
-- | --
의존성 설치 | npm ci
코드 린트 | npm run lint
테스트 실행 | npm test
빌드 실행 | npm run build → dist/ 생성

</div></div>
<hr data-start="3655" data-end="3658" class="">
<h2 data-start="3660" data-end="3677" class="">📈 8. 향후 발전 방향</h2>
<ul data-start="3679" data-end="3773">
<li data-start="3679" data-end="3706" class="">
<p data-start="3681" data-end="3706" class="">테스트 커버리지 도구(Codecov 등) 연동</p>
</li>
<li data-start="3707" data-end="3732" class="">
<p data-start="3709" data-end="3732" class="">PR 자동 리뷰봇(danger.js) 도입</p>
</li>
<li data-start="3733" data-end="3749" class="">
<p data-start="3735" data-end="3749" class="">배포 단계(CD)까지 확장</p>
</li>
<li data-start="3750" data-end="3773" class="">
<p data-start="3752" data-end="3773" class="">SonarQube 기반 정적 분석 추가</p></li></ul>