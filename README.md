# commerce-infra

커머스 서비스 로컬 개발 환경을 위한 Docker 인프라 구성 프로젝트입니다.

## 도메인별 DB 구성

| 도메인   | 기술       | 버전 | 포트  |
|----------|------------|------|-------|
| product  | PostgreSQL | 16.2 | 54320 |
| customer | MariaDB    | 11.3 | 33060 |

## 사전 요구사항

- Docker Desktop for Mac (최신 버전 권장)

## 시작하기

### 1. 환경변수 설정
cp .env.example .env
# .env 파일을 열어 값을 입력하세요

### 2. 컨테이너 실행
docker-compose up -d

### 3. 상태 확인
docker-compose ps

### 4. 로그 확인
docker-compose logs -f

### 5. 종료
docker-compose down

### 데이터 포함 완전 초기화
docker-compose down -v

## 접속 정보

| 도메인   | Host      | Port  | Database          | User              |
|----------|-----------|-------|-------------------|-------------------|
| product  | localhost | 54320 | commerce_product  | commerce_product  |
| customer | localhost | 33060 | commerce_customer | commerce_customer |