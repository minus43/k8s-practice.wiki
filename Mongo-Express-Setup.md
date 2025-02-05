# Mongo Express 설치 가이드

Mongo Express는 MongoDB를 위한 웹 기반 관리 도구입니다.

## 사전 준비

### 1. MongoDB가 설치되어 있는지 확인

```bash
kubectl get pods -n mongodb
```

### 2. 네임스페이스 확인

```bash
# 이미 mongodb 네임스페이스가 있는지 확인
kubectl get ns mongodb

# 없다면 생성
kubectl create namespace mongodb
```

## 설치 과정

### 1. Mongo Express Deployment 생성

```bash
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mongo-express
  namespace: mongodb
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mongo-express
  template:
    metadata:
      labels:
        app: mongo-express
    spec:
      containers:
      - name: mongo-express
        image: mongo-express:latest
        env:
        - name: ME_CONFIG_MONGODB_SERVER
          value: "mongodb.mongodb.svc.cluster.local"
        - name: ME_CONFIG_BASICAUTH_USERNAME
          value: "admin"
        - name: ME_CONFIG_BASICAUTH_PASSWORD
          value: "mongo123"
        - name: ME_CONFIG_MONGODB_ENABLE_ADMIN
          value: "true"
        ports:
        - containerPort: 8081
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 200m
            memory: 256Mi
EOF
```

### 2. Service 생성

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Service
metadata:
  name: mongo-express
  namespace: mongodb
spec:
  selector:
    app: mongo-express
  ports:
  - port: 8081
    targetPort: 8081
EOF
```

### 3. Ingress 생성

```bash
cat <<EOF | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: mongo-express
  namespace: mongodb
  annotations:
    nginx.ingress.kubernetes.io/proxy-body-size: "0"
spec:
  ingressClassName: nginx
  rules:
  - host: mongo-express.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: mongo-express
            port:
              number: 8081
EOF
```

## 접속 설정

### 1. hosts 파일 설정

```bash
# /etc/hosts 파일에 추가
192.168.56.3 mongo-express.local
```

### 2. 웹 브라우저 접속

- URL: http://mongo-express.local:30080
- 로그인 정보:
  - 사용자: admin
  - 비밀번호: mongo123

## 주요 기능

1. **데이터베이스 관리**

   - 데이터베이스 생성/삭제
   - 컬렉션 관리
   - 인덱스 관리

2. **문서 관리**

   - 문서 조회/추가/수정/삭제
   - 쿼리 실행
   - 집계 파이프라인

3. **모니터링**
   - 서버 상태
   - 데이터베이스 통계
   - 사용자 관리

## 문제 해결

### 1. Pod 상태 확인

```bash
kubectl get pods -n mongodb -l app=mongo-express
kubectl logs -f -l app=mongo-express -n mongodb
```

### 2. MongoDB 연결 테스트

```bash
kubectl exec -it -n mongodb \
  $(kubectl get pod -n mongodb -l app=mongo-express -o jsonpath='{.items[0].metadata.name}') \
  -- curl mongodb.mongodb.svc.cluster.local:27017
```
