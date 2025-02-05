# Redis 설치 가이드

Redis는 인메모리 데이터 구조 저장소로, 캐시, 메시지 브로커 등으로 사용됩니다.

## 사전 준비

### 1. 네임스페이스 생성

```bash
kubectl create namespace redis
```

## 설치 과정

### 1. Redis 설치 (OCI 레지스트리 사용)

```bash
helm install redis oci://registry-1.docker.io/bitnamicharts/redis \
  --namespace redis \
  --set architecture=standalone \
  --set auth.enabled=true \
  --set master.persistence.size=8Gi \
  --set master.resources.requests.cpu=100m \
  --set master.resources.requests.memory=256Mi \
  --set master.resources.limits.cpu=500m \
  --set master.resources.limits.memory=512Mi
```

### 2. 설치 상태 확인

```bash
# Pod 상태 확인
kubectl get pods -n redis -w

# 서비스 확인
kubectl get svc -n redis
```

### 3. Redis 비밀번호 확인

```bash
kubectl get secret redis -n redis -o jsonpath="{.data.redis-password}" | base64 --decode
```

## Redis CLI 접속

### 1. Redis CLI Pod 실행

```bash
kubectl run redis-client --rm --tty -i --restart='Never' \
  --namespace redis \
  --image docker.io/bitnami/redis:latest \
  --command -- bash
```

### 2. Redis 서버 접속

```bash
# Pod 내부에서 실행
REDIS_PASSWORD=$(kubectl get secret redis -n redis -o jsonpath="{.data.redis-password}" | base64 --decode)
redis-cli -h redis-master -a $REDIS_PASSWORD
```

## 상태 확인

### 1. Redis 정보 확인

```bash
# Redis CLI 내에서
INFO
```

### 2. 메모리 사용량 확인

```bash
# Redis CLI 내에서
INFO memory
```

## 문제 해결

### 1. Pod 상태 확인

```bash
kubectl logs -f redis-master-0 -n redis
kubectl describe pod redis-master-0 -n redis
```

### 2. 연결 테스트

```bash
kubectl exec -it redis-master-0 -n redis -- redis-cli ping
```

## 주의사항

1. **메모리 관리**

   - Redis는 인메모리 DB이므로 메모리 사용량 모니터링 필요
   - 적절한 메모리 제한 설정 필요

2. **데이터 지속성**

   - AOF/RDB 설정 확인
   - 백업 정책 수립 필요

3. **보안**
   - 기본 인증 활성화됨
   - 프로덕션 환경에서는 추가 보안 설정 권장

## 다음 단계

- 애플리케이션에서 Redis 연결 테스트
- 모니터링 설정
- 백업 정책 수립
