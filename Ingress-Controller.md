# Nginx Ingress Controller 설정

Nginx Ingress Controller는 쿠버네티스 클러스터로 들어오는 외부 트래픽을 관리하는 도구입니다.

## 주요 기능
- HTTP/HTTPS 트래픽 라우팅
- SSL/TLS 종단 처리
- URL 기반 서비스 라우팅

## 설치 과정

### 1. Helm 저장소 추가
```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update
```

### 2. Nginx Ingress Controller 설치
```bash
helm install nginx-ingress ingress-nginx/ingress-nginx \
  --namespace ingress-nginx --create-namespace \
  --set controller.service.type=NodePort \
  --set controller.service.nodePorts.http=30080 \
  --set controller.service.nodePorts.https=30443
```

### 3. 설치 확인
```bash
# 서비스 상태 확인
kubectl get svc -n ingress-nginx
```

## 다음 단계
- [쿠버네티스 대시보드](Kubernetes-Dashboard) 설치를 진행하세요.