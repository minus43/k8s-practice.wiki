# MongoDB 설치 가이드

MongoDB는 문서 지향 NoSQL 데이터베이스입니다.

## 사전 준비

### 1. Helm 저장소 추가

```bash
# Bitnami 저장소 추가 (이미 있다면 생략)
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
```

### 2. 네임스페이스 생성

```bash
kubectl create namespace mongodb
```

## 설치 과정

### 1. MongoDB 설치 (Standalone)

```bash
helm install mongodb bitnami/mongodb \
  --namespace mongodb \
  --set auth.rootPassword=mongodb123 \
  --set architecture=standalone \
  --set persistence.size=10Gi \
  --set resources.requests.memory=256Mi \
  --set resources.requests.cpu=100m \
  --set resources.limits.memory=512Mi \
  --set resources.limits.cpu=200m
```

### 2. 설치 상태 확인

```bash
# Pod 상태 확인
kubectl get pods -n mongodb

# Service 확인
kubectl get svc -n mongodb
```

## MongoDB 접속

### 1. MongoDB Shell 접속

```bash
# MongoDB Shell Pod 생성
kubectl run mongodb-client --rm --tty -i --restart='Never' \
  --namespace mongodb \
  --image docker.io/bitnami/mongodb:latest \
  --command -- bash

# MongoDB 접속
mongosh mongodb://root:mongodb123@mongodb.mongodb.svc.cluster.local:27017/admin
```

### 2. 기본 데이터베이스 생성

```javascript
// 새 데이터베이스 생성
use myapp

// 테스트 컬렉션 생성
db.test.insertOne({
  name: "test",
  value: "Hello MongoDB!"
})

// 데이터 확인
db.test.find()
```

## 상태 확인

### 1. MongoDB 상태 확인

```bash
# 로그 확인
kubectl logs -f -l app.kubernetes.io/name=mongodb -n mongodb

# 상세 정보 확인
kubectl describe pod -l app.kubernetes.io/name=mongodb -n mongodb
```

### 2. 데이터베이스 상태 확인

```javascript
// MongoDB Shell에서
db.serverStatus();
```

## 백업 및 복구

### 1. 데이터베이스 백업

```bash
# 백업 실행
kubectl exec -n mongodb $(kubectl get pods -n mongodb -l app.kubernetes.io/name=mongodb -o jsonpath='{.items[0].metadata.name}') \
  -- mongodump --uri="mongodb://root:mongodb123@localhost:27017" --out=/tmp/backup

# 백업 파일 복사
kubectl cp mongodb/[pod-name]:/tmp/backup ./mongodb-backup
```

### 2. 데이터베이스 복구

```bash
# 백업 파일 복사
kubectl cp ./mongodb-backup [pod-name]:/tmp/backup -n mongodb

# 복구 실행
kubectl exec -n mongodb [pod-name] \
  -- mongorestore --uri="mongodb://root:mongodb123@localhost:27017" /tmp/backup
```

## 사용자 관리

### 1. 새 사용자 생성

```javascript
// admin 데이터베이스 사용
use admin

// 새 사용자 생성
db.createUser({
  user: "myapp",
  pwd: "myapp123",
  roles: [
    { role: "readWrite", db: "myapp" }
  ]
})
```

### 2. 사용자 권한 확인

```javascript
// 사용자 정보 확인
db.getUser('myapp');
```

## 문제 해결

### 1. 연결 문제

```bash
# 서비스 엔드포인트 확인
kubectl get endpoints -n mongodb

# MongoDB 포트 확인
kubectl exec -it [pod-name] -n mongodb -- netstat -nltp
```

### 2. 성능 문제

```bash
# 리소스 사용량 확인
kubectl top pod -n mongodb

# MongoDB 상태 확인
kubectl exec -it [pod-name] -n mongodb -- mongosh --eval "db.serverStatus()"
```

## 주의사항

1. **보안**

   - root 비밀번호 변경 권장
   - 애플리케이션별 전용 사용자 생성
   - 네트워크 접근 제한

2. **리소스 관리**

   - 메모리 사용량 모니터링
   - 디스크 공간 모니터링
   - 커넥션 수 제한 설정

3. **백업**
   - 정기적인 백업 설정
   - 백업 검증 절차 수립
   - 복구 테스트 수행

## 다음 단계

1. **모니터링 설정**

   - Prometheus/Grafana 연동
   - 알림 설정

2. **백업 자동화**

   - CronJob으로 정기 백업
   - 백업 보관 정책 설정

3. **보안 강화**
   - TLS/SSL 설정
   - 네트워크 정책 설정
   - RBAC 설정
