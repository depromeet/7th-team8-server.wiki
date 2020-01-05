Spring + Cloud SQL(MySQL) 사용방법
1. Cloud SQL 인스턴스 생성
- Cloud SQL > Intance 생성
- 공개 IP 설정

2. Cloud Shell을 통해 DB 접속하여 계정 생성 및 권한 추가
- 스키마 생성
```sql
CREATE DATABASE example;
```
- 계정 생성
```sql
CREATE USER 'example-admin'@'%' identified by 'qwer123!@#';
```
- 권한 부여
```sql
GRANT ALL PRIVILEGES ON example.* to 'example-admin'@'%';
```

3. Cloud SQL Proxy 접근할 서비스 계정 생성
- IAM 및 관리자 > 서비스 계정
- JSON 파일로 인증정보 저장

4. Cloud SQL Admin API 사용 설정
- API 및 서비스 > 라이브러리
- Cloud SQL Admin API 검색 후 사용 설정

5. Spring 설정
- JSON 파일로 인증정보 저장한 파일을 resource 하위로 복사
- application.yml
```yml
spring:
  cloud:
    gcp:
      sql:
        instance-connection-name: common-262807:asia-east1:example-1
        database-name: employee
        credentials:
          location: classpath:gcp-iam.json
```

6. Docker
build
```sql
docker build -t asia.gcr.io/example-263108/example:0.0.1 .
```

push
```sql
docker push asia.gcr.io/example-263108/example:0.0.1
```

7. 인증 파일
- 로컬 환경에서는 resources 폴더 아래 위치
- 리얼 환경에서 JAR 패키징 후에 해당 파일 찾지 못함.