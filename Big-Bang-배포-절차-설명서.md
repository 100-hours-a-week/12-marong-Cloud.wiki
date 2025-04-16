# 📦 Big Bang 수작업 배포 절차 설명서

## 📌 개요

- **서비스 구성**: React (Vite) 프론트엔드 + Spring Boot 백엔드 + Python 기반 AI 추론 로직 + MySQL DB
- **인프라 환경**: Google Cloud Platform(GCP) - 단일 VPC 내 단일 Compute Engine 인스턴스 구성
- **배포 방식**: CI/CD 미사용, 수동 FTP 업로드 및 SSH 접속을 통한 직접 실행 (Big Bang 수작업 방식)

---

## 🔧 0. 인스턴스 초기 환경 세팅 (최초 1회)

> 신규 인스턴스 생성 후 필수적으로 수행해야 할 기본 환경 설치 및 설정 절차입니다.

```bash
# 시스템 업데이트
sudo apt update && sudo apt upgrade -y

# Java 설치 (Spring Boot 실행용)
sudo apt install openjdk-17-jdk -y

# Python 및 패키지 설치 (AI 추론 로직 실행용)
sudo apt install python3 python3-pip -y
pip3 install numpy pandas scikit-learn

# MySQL 설치
sudo apt install mysql-server -y

# Tomcat 설치
sudo apt install tomcat9 -y

# Nginx 설치 (정적 파일 서빙용)
sudo apt install nginx -y

# FTP 서버 설치 (파일 업로드용)
sudo apt install vsftpd -y

# 방화벽 설정 (필요시)
sudo ufw allow OpenSSH
sudo ufw allow 21/tcp    # FTP
sudo ufw allow 80/tcp    # 프론트엔드 접근
sudo ufw allow 8080/tcp  # 백엔드 API 접근
```

---

## 🚀 1. 수작업 배포 절차

| 단계 | 작업 내용 | 담당자 | 사용 도구 | 명령어/경로 | 예상 시간 | 다운타임 |
|------|----------|--------|-----------|-------------|------------|-----------|
| 1 | 프론트엔드(Vite) 빌드 | 개발자 | 로컬 터미널 | `npm run build` | 1분 | ❌ |
| 2 | 백엔드(Spring WAR) 빌드 | 개발자 | 로컬 터미널 | `./gradlew build` | 1~2분 | ❌ |
| 3 | FTP로 파일 업로드 | 개발자 | FileZilla or CLI | WAR → `/opt/tomcat/webapps/`<br>React → `/var/www/html/` | 3분 | ⭕️(프론트 단기 중단 가능) |
| 4 | 백엔드 서비스 재시작 | 운영 담당자 | SSH | `sudo systemctl restart tomcat` | 10초 | ⭕️(api 단기 중단 가능) |
| 5 | 프론트엔드 배포 확인 | QA/개발자 | 브라우저 | - | 1분 | ❌ |
| 6 | AI 추론 파이프라인 테스트 | 개발자 | SSH + Python | `python3 ai_executor.py` | 1분 | ❌ |
| 7 | API / DB 연동 점검 | 개발자 | Postman or 브라우저 | GET/POST 요청 테스트 | 2분 | ❌ |
| 8 | 로그 점검 및 마무리 | 운영 담당자 | SSH | `tail -f /var/log/nginx/access.log`<br>`tail -f /var/log/tomcat9/catalina.out` | 2분 | ❌ |

---

## ✅ 배포 체크리스트

- [ ] React build 수행 완료 (`vite`)
- [ ] Spring Boot WAR 파일 빌드 완료
- [ ] FTP를 통한 파일 업로드 완료
- [ ] Tomcat 재시작 수행
- [ ] Nginx 정적 파일 배포 확인
- [ ] AI 추론 로직 정상 작동 확인
- [ ] DB 저장 및 API 응답 정상 확인
- [ ] 주요 로그에 에러 없음

---

## ⚠️ 수작업 배포의 한계

| 항목 | 내용 |
|------|------|
| 사람 의존도 | 수작업으로 인한 실수 발생 가능 (예: 잘못된 파일 덮어쓰기) |
| 다운타임 | 백엔드 서비스 재시작 시 수초간 서비스 불가 |
| 확장성 부족 | 다중 인스턴스, 무중단 배포 등 확장 고려 어려움 |
| 테스트 체계 부재 | 자동화된 배포 전 테스트 누락 우려 |
| 운영 부담 | 개발자/운영자가 직접 서버에 접근해야 함 |

> ✅ 현재 서비스는 **사용자 규모가 작고, 일일 배포 빈도도 1회 미만**이므로 수작업 방식이 현실적으로 가능하지만, 추후 자동화가 필요합니다.

---

## 📈 추후 개선 제안 (참고)

- GitHub Actions, GitLab CI 등을 통한 CI/CD 도입
- Nginx reverse proxy 구조 정비 및 Docker 컨테이너화
- Python AI 추론 서버 분리 (Flask/FastAPI로 API화)
- 무중단 배포를 위한 롤링 업데이트 도입

---

```

---

이제 `.md` 파일로 저장해서 바로 활용하시면 되고, 필요하시면 제가 PDF로 변환해드릴 수도 있어요.  
다음은 "도입 배경 및 한계 분석" 문단이나, "아키텍처 설명 텍스트" 도와드릴까요?