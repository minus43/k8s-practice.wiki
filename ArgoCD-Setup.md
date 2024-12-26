# ArgoCD 설정

ArgoCD는 쿠버네티스를 위한 선언적 GitOps 지속적 배포 도구입니다.

## 주요 기능

- Git 저장소 기반 애플리케이션 배포
- 자동 동기화
- 웹 UI 기반 배포 관리
- 다중 클러스터 지원

## 설치 과정

### 1. ArgoCD 네임스페이스 생성

```bash
kubectl create namespace argocd
```

### 2. ArgoCD 설치

```bash
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

### 3. 인그레스 설정

```bash
cat <<EOF | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: argocd-server-ingress
  namespace: argocd
  annotations:
    nginx.ingress.kubernetes.io/force-ssl-redirect: "true"
    nginx.ingress.kubernetes.io/ssl-passthrough: "true"
    nginx.ingress.kubernetes.io/backend-protocol: "HTTPS"
spec:
  ingressClassName: nginx
  rules:
  - host: argocd.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: argocd-server
            port:
              number: 443
EOF
```

## 초기 설정

### 1. 접속 정보

```bash
# 초기 관리자 비밀번호 확인
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

- URL: https://argocd.local:30443
- ID: admin
- PW: 위 명령어로 확인한 비밀번호

### 2. CLI 설치

```bash
# ArgoCD CLI 설치
curl -sSL -o argocd-linux-amd64 https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
sudo install -m 555 argocd-linux-amd64 /usr/local/bin/argocd
rm argocd-linux-amd64
```

## 애플리케이션 배포

### 1. Git 저장소 연결

1. Settings > Repositories 메뉴
2. Connect Repo 버튼 클릭
3. Git 저장소 정보 입력

### 2. 애플리케이션 생성

```bash
# CLI로 생성
argocd app create guestbook \
  --repo https://github.com/argoproj/argocd-example-apps.git \
  --path guestbook \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace default
```

또는 웹 UI에서:

1. New App 버튼 클릭
2. 애플리케이션 정보 입력
3. Create 버튼 클릭

### 3. 동기화 설정

```bash
# 수동 동기화
argocd app sync guestbook

# 자동 동기화 설정
argocd app set guestbook --sync-policy automated
```

## 모니터링

### 1. 애플리케이션 상태 확인

```bash
argocd app get guestbook
```

### 2. 배포 이력 확인

- UI의 History 탭에서 확인
- 롤백 가능

## 문제 해결

- 동기화 실패
- 저장소 연결 문제
- 권한 문제

자세한 내용은 [트러블슈팅](Troubleshooting) 페이지를 참조하세요.

## 다음 단계

- [Jenkins](Jenkins-Setup) 설치를 진행하세요.
