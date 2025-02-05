# MySQL 설치 가이드

MySQL은 가장 널리 사용되는 오픈소스 관계형 데이터베이스입니다.

## 설치 과정

### 1. MySQL 설치

```bash
helm install my-mysql oci://registry-1.docker.io/bitnamicharts/mysql \
  --namespace mysql \
  --create-namespace
```

### 2. 설치 상태 확인

```bash
# 릴리스 상태 확인
helm status my-mysql -n mysql

# Pod 상태 확인
kubectl get pods -n mysql

# 서비스 확인
kubectl get svc -n mysql
```

## MySQL 접속

### 1. MySQL CLI 접속

```bash
kubectl run mysql-client --rm --tty -i --restart='Never' \
  --namespace mysql \
  --image docker.io/bitnami/mysql:latest \
  --command -- bash
```

### 2. MySQL 서버 접속

```bash
# Pod 내부에서 실행
mysql -h mysql-primary -uroot -pmysql123
```

### 3. 외부 접속을 위한 포트포워딩 (선택사항)

```bash
kubectl port-forward svc/mysql-primary 3306:3306 -n mysql
```

## 데이터베이스 관리

### 1. 새 데이터베이스 생성

```sql
CREATE DATABASE testdb;
```

### 2. 새 사용자 생성

```sql
CREATE USER 'testuser'@'%' IDENTIFIED BY 'testpass';
GRANT ALL PRIVILEGES ON testdb.* TO 'testuser'@'%';
FLUSH PRIVILEGES;
```

## 상태 확인

### 1. MySQL 상태 확인

```sql
-- MySQL CLI 내에서
SHOW STATUS;
SHOW VARIABLES;
```

### 2. 데이터베이스 목록 확인

```sql
SHOW DATABASES;
```

## 문제 해결

### 1. Pod 상태 확인

```bash
kubectl logs -f mysql-primary-0 -n mysql
kubectl describe pod mysql-primary-0 -n mysql
```

### 2. MySQL 프로세스 확인

```bash
kubectl exec -it mysql-primary-0 -n mysql -- ps aux
```

## 주의사항

1. **데이터 지속성**

   - PVC를 통한 데이터 저장
   - 정기적인 백업 필요

2. **리소스 관리**

   - 메모리 사용량 모니터링
   - 디스크 공간 모니터링

3. **보안**
   - root 비밀번호 변경 권장
   - 사용자별 권한 제한 설정
   - 네트워크 접근 제한

## 백업 및 복구

### 1. 데이터베이스 백업

```bash
kubectl exec -it mysql-primary-0 -n mysql -- mysqldump -uroot -pmysql123 testdb > backup.sql
```

### 2. 데이터베이스 복구

```bash
kubectl exec -i mysql-primary-0 -n mysql -- mysql -uroot -pmysql123 testdb < backup.sql
```

## 다음 단계

- 모니터링 설정
- 백업 자동화
- 복제 구성 (필요한 경우)
