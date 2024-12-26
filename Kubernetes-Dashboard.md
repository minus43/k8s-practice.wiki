# 쿠버네티스 대시보드 설정

쿠버네티스 클러스터를 웹 UI로 관리할 수 있는 공식 대시보드입니다.

## 주요 기능

- 클러스터 상태 모니터링
- 리소스 관리 및 문제 해결
- 기본적인 클러스터 운영 기능 제공

## 설치 과정

### 1. 대시보드 설치

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.7.0/aio/deploy/recommended.yaml
```

### 2. 관리자 계정 생성

```bash
# ServiceAccount 및 ClusterRoleBinding 생성
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: ServiceAccount
metadata:
  name: admin-user
  namespace: kubernetes-dashboard
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: admin-user
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
subjects:
- kind: ServiceAccount
  name: admin-user
  namespace: kubernetes-dashboard
EOF
```

### 3. 인그레스 설정

```bash
cat <<EOF | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: dashboard-ingress
  namespace: kubernetes-dashboard
  annotations:
    nginx.ingress.kubernetes.io/backend-protocol: "HTTPS"
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/ssl-passthrough: "true"
spec:
  ingressClassName: nginx
  rules:
  - host: dashboard.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: kubernetes-dashboard
            port:
              number: 443
EOF
```

## 접속 방법

### 1. 토큰 생성

```bash
kubectl -n kubernetes-dashboard create token admin-user
```

### 2. 접속 정보

- URL: https://dashboard.local:30443
- 인증 방식: 토큰
- 토큰 값: 위 명령어로 생성된 토큰 사용

## 주요 기능 사용법

### 1. 네임스페이스 관리

- 네임스페이스 생성/삭제
- 리소스 할당량 설정
- 접근 권한 관리

### 2. 워크로드 관리

- 디플로이먼트 생성/수정/삭제
- 파드 로그 확인
- 컨테이너 쉘 접속

### 3. 설정 관리

- ConfigMap 관리
- Secret 관리
- 스토리지 관리

## 문제 해결

- 대시보드 접속이 안되는 경우
- 토큰 인증 실패
- 권한 문제

자세한 내용은 [트러블슈팅](Troubleshooting) 페이지를 참조하세요.

## 다음 단계

- [Harbor 레지스트리](Harbor-Registry) 설치를 진행하세요.
