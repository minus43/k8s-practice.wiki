# RedisInsight 설치 가이드

RedisInsight는 Redis Labs의 공식 GUI 도구로, Redis 데이터베이스를 관리하고 모니터링하는 강력한 웹 기반 플랫폼입니다.

## 사전 준비

### 1. 네임스페이스 확인

```bash
# Redis 네임스페이스가 있는지 확인
kubectl get ns redis

# 없다면 생성
kubectl create namespace redis
```

### 2. StorageClass 확인

```bash
# 사용 가능한 StorageClass 확인
kubectl get sc
```

## 설치 순서 (순서 중요)

### 1. PersistentVolumeClaim 먼저 생성

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: redisinsight-db
  namespace: redis
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
EOF

# PVC 생성 확인
kubectl get pvc -n redis redisinsight-db
```

### 2. ConfigMap 생성

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: ConfigMap
metadata:
  name: redisinsight-config
  namespace: redis
data:
  config.json: |
    {
      "log_level": "info",
      "auto_connect": true
    }
EOF

# ConfigMap 생성 확인
kubectl get configmap -n redis redisinsight-config
```

### 3. RedisInsight Deployment 생성

```bash
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redisinsight
  namespace: redis
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redisinsight
  template:
    metadata:
      labels:
        app: redisinsight
    spec:
      containers:
      - name: redisinsight
        image: redislabs/redisinsight:latest
        ports:
        - containerPort: 8001
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 200m
            memory: 256Mi
        volumeMounts:
        - name: db
          mountPath: /db
        - name: config
          mountPath: /usr/share/redisinsight/config
          readOnly: true
        livenessProbe:
          httpGet:
            path: /healthcheck
            port: 8001
          initialDelaySeconds: 30
          periodSeconds: 20
        readinessProbe:
          httpGet:
            path: /healthcheck
            port: 8001
          initialDelaySeconds: 30
          periodSeconds: 20
      volumes:
      - name: db
        persistentVolumeClaim:
          claimName: redisinsight-db
      - name: config
        configMap:
          name: redisinsight-config
EOF

# Deployment 생성 확인
kubectl get deployment -n redis redisinsight
```

### 4. Service 생성

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Service
metadata:
  name: redisinsight
  namespace: redis
  labels:
    app: redisinsight
spec:
  selector:
    app: redisinsight
  ports:
  - port: 8001
    targetPort: 8001
    name: http
EOF

# Service 생성 확인
kubectl get svc -n redis redisinsight
```

### 5. Ingress 생성

```bash
cat <<EOF | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: redisinsight
  namespace: redis
  annotations:
    nginx.ingress.kubernetes.io/proxy-body-size: "0"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "1800"
    nginx.ingress.kubernetes.io/proxy-send-timeout: "1800"
spec:
  ingressClassName: nginx
  rules:
  - host: redisinsight.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: redisinsight
            port:
              number: 8001
EOF

# Ingress 생성 확인
kubectl get ingress -n redis redisinsight
```

## 설치 검증

### 1. 모든 리소스 상태 확인

```bash
# PVC 상태
kubectl get pvc -n redis redisinsight-db

# ConfigMap 상태
kubectl get configmap -n redis redisinsight-config

# Pod 상태
kubectl get pods -n redis -l app=redisinsight

# 모든 이벤트 확인
kubectl get events -n redis --sort-by='.lastTimestamp'
```

### 2. 문제 발생 시 확인사항

```bash
# Pod 상세 정보 확인
kubectl describe pod -n redis -l app=redisinsight

# Pod 로그 확인
kubectl logs -f -n redis -l app=redisinsight

# PVC 상태 확인
kubectl describe pvc -n redis redisinsight-db
```

## 접속 방법

### 1. hosts 파일 설정

```bash
# /etc/hosts 파일에 추가
192.168.56.3 redisinsight.local
```

### 2. 웹 브라우저 접속

- URL: http://redisinsight.local:30080

### 3. Redis 연결 추가

1. RedisInsight 웹 UI 접속 (http://redisinsight.local)
2. "Add Database" 클릭
3. "Connection Settings" 선택 후 다음 정보 입력:

   - **Database Alias**: redis-local (또는 원하는 이름)
   - **Host**: redis-master.redis.svc.cluster.local
   - **Port**: 6379
   - **Username**: default
   - **Password**: [Redis 비밀번호]
     ```bash
     # 비밀번호 확인 명령어
     kubectl get secret redis -n redis -o jsonpath="{.data.redis-password}" | base64 --decode
     ```
   - **Timeout (s)**: 30

4. "Test Connection" 클릭하여 연결 테스트
5. "Add Redis Database" 클릭하여 연결 완료

### 4. 연결 실패 시 확인사항

```bash
# Redis 연결 테스트
kubectl exec -it \
  $(kubectl get pod -n redis -l app=redisinsight -o jsonpath='{.items[0].metadata.name}') \
  -n redis -- curl -v telnet://redis-master:6379
```

## 문제 해결

### 1. 연결 문제

```bash
# Redis 연결 테스트
kubectl exec -it \
  $(kubectl get pod -n redis -l app=redisinsight -o jsonpath='{.items[0].metadata.name}') \
  -n redis -- curl -v telnet://redis-master:6379
```

### 2. 권한 문제

```bash
# 볼륨 권한 확인
kubectl exec -it \
  $(kubectl get pod -n redis -l app=redisinsight -o jsonpath='{.items[0].metadata.name}') \
  -n redis -- ls -la /db
```

## 주요 기능

1. **데이터 브라우저**

   - 키-값 탐색 및 수정
   - 데이터 필터링
   - 대량 작업

2. **분석 도구**

   - 메모리 분석
   - 슬로우 로그
   - 클라이언트 연결

3. **CLI**

   - 내장 Redis CLI
   - 명령어 자동완성
   - 히스토리

4. **모니터링**
   - 실시간 메트릭
   - 성능 그래프
   - 알림 설정

## 보안 고려사항

1. **접근 제어**

   - Ingress TLS 설정
   - 기본 인증 추가
   - IP 제한 설정

2. **데이터 보안**
   - 볼륨 암호화
   - 네트워크 정책
   - 보안 컨텍스트

## 업그레이드 및 유지보수

### 1. 버전 업그레이드

```bash
# 이미지 업데이트
kubectl set image deployment/redisinsight \
  redisinsight=redislabs/redisinsight:latest -n redis
```

### 2. 백업

```bash
# DB 디렉토리 백업
kubectl cp redis/$(kubectl get pod -n redis -l app=redisinsight -o jsonpath='{.items[0].metadata.name}'):/db ./redisinsight-backup
```
