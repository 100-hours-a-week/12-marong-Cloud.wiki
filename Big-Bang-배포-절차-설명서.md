# 📦 Big Bang 수작업 배포 절차 설명서

## 📌 개요

- **서비스 구성**: React (Vite) 프론트엔드 + Spring Boot 백엔드 + Python 기반 AI 추론 로직 + MySQL DB
- **인프라 환경**: Google Cloud Platform(GCP) - 단일 VPC 내 단일 Compute Engine 인스턴스 구성
- **배포 방식**: CI/CD 미사용, 수동 SFTP 업로드 및 SSH 접속을 통한 직접 실행 (Big Bang 수작업 방식)

---

## 🔧 0. 인스턴스 초기 환경 세팅 (최초 1회)

> 신규 인스턴스 생성 후 필수적으로 수행해야 할 기본 환경 설치 및 설정 절차입니다.

```bash
# 시스템 업데이트
sudo apt update && sudo apt upgrade -y

# Java 설치 (Spring Boot 실행용)
sudo apt install openjdk-21-jdk -y

# Python 및 패키지 설치 (AI 추론 로직 실행용)
sudo apt install python3 python3-pip -y
pip3 install -r /home/ubuntu/ai/requirements.txt

# MySQL 설치
sudo apt install mysql-server -y

# Tomcat 설치
sudo apt install tomcat9 -y

# Nginx 설치 (정적 파일 서빙용)
sudo apt install nginx -y

# SFTP (OpenSSH 서버 기반으로 활용)
sudo apt install openssh-server -y

# 방화벽 설정 (필요시)
sudo ufw allow OpenSSH
sudo ufw allow 22/tcp    # SFTP
sudo ufw allow 80/tcp    # 프론트엔드 접근
sudo ufw allow 8080/tcp  # 백엔드 API 접근
```

---

## 🚀 1. 수작업 배포 절차

| 단계 | 작업 내용 | 담당자 | 사용 도구 | 명령어/경로 | 예상 시간 | 다운타임 |
|------|----------|--------|-----------|-------------|------------|-----------|
| 1 | 프론트엔드(Vite) 빌드 | 개발자 | 로컬 터미널 | `npm run build` | 1분 | ❌ |
| 2 | 백엔드(Spring WAR) 빌드 | 개발자 | 로컬 터미널 | `./gradlew build` | 1~2분 | ❌ |
| 3 | SFTP로 파일 업로드 | 개발자 | CLI | WAR → `/opt/tomcat/webapps/`<br>React → `/var/www/html/` | 3분 | ⭕️ (프론트 단기 중단 가능) |
| 4 | 백엔드 서비스 재시작 | 운영 담당자 | SSH | `sudo systemctl restart tomcat` | 10초 | ⭕️ (api 단기 중단 가능) |
| 5 | 프론트엔드 배포 확인 | 운영 담당자 | 브라우저 | - | 1분 | ❌ |
| 6 | AI 추론 파이프라인 테스트 | 개발자 | SSH + Python | `python3 ai_executor.py` | 1분 | ❌ |
| 7 | API / DB 연동 점검 | 개발자 | Postman or 브라우저 | GET/POST 요청 테스트 | 2분 | ❌ |
| 8 | 로그 점검 및 마무리 | 운영 담당자 | SSH | `tail -f /var/log/nginx/access.log`<br>`tail -f /var/log/tomcat9/catalina.out` | 2분 | ❌ |

---

## ✅ 배포 체크리스트

- [ ] React build 수행 완료 (`vite`)
- [ ] Spring Boot WAR 파일 빌드 완료
- [ ] SFTP를 통한 파일 업로드 완료
- [ ] Tomcat 재시작 수행
- [ ] Nginx 정적 파일 배포 확인
- [ ] AI 추론 로직 정상 작동 확인
- [ ] DB 저장 및 API 응답 정상 확인
- [ ] 주요 로그에 에러 없음
