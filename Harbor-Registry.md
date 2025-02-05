# Harbor 레지스트리 설정

Harbor는 컨테이너 이미지를 저장하고 관리하는 엔터프라이즈급 레지스트리입니다.

## 주요 기능

- 컨테이너 이미지 저장 및 관리
- 취약점 스캐닝
- RBAC 기반 접근 제어
- 프로젝트 기반 리소스 관리

## 설치 과정

### 1. Helm 저장소 추가

```bash
helm repo add harbor https://helm.goharbor.io
helm repo update
```

### 2. Harbor 설치

```bash
# Harbor 네임스페이스 생성
kubectl create namespace harbor

# Harbor 설치
helm install harbor harbor/harbor \
  --namespace harbor \
  --set expose.type=ingress \
  --set expose.ingress.hosts.core=harbor.local \
  --set expose.ingress.hosts.notary=notary.local \
  --set expose.ingress.ingressClassName=nginx \
  --set persistence.enabled=true \
  --set externalURL=http://harbor.local:30443 \
  --set harborAdminPassword=Harbor12345
```

### 3. 설치 확인

```bash
# 파드 상태 확인
kubectl get pods -n harbor

# 서비스 상태 확인
kubectl get svc -n harbor
```

### 4. 인그레스 설정 확인 및 수정

```bash
# 인그레스 상태 확인
kubectl get ingress -n harbor

# 인그레스 수동 수정 (ingressClassName 추가)
kubectl edit ingress harbor-ingress -n harbor

# 다음 내용 추가
spec:
  ingressClassName: nginx
```

> 💡 **참고**: Harbor 설치 후 인그레스 클래스가 설정되지 않은 경우 위 과정으로 수동 설정이 필요할 수 있습니다.

## 초기 설정

### 1. 접속 정보

- URL: https://harbor.local:30443
- ID: admin
- PW: Harbor12345 (설치 시 지정한 비밀번호)

### 2. 프로젝트 생성

1. 웹 UI에서 "New Project" 클릭
2. 프로젝트 이름 입력
3. 공개/비공개 설정
4. 쿼터 설정 (선택사항)

### 3. Docker 설정

```bash
# Harbor 인증서 신뢰 설정 (자체 서명 인증서 사용 시)
sudo mkdir -p /etc/docker/certs.d/harbor.local:30443
sudo cp ca.crt /etc/docker/certs.d/harbor.local:30443/

# Docker 로그인
docker login harbor.local:30443
```

## 이미지 관리

### 1. 이미지 푸시

```bash
# 이미지 태그 설정
docker tag nginx:latest harbor.local:30443/library/nginx:latest

# 이미지 푸시
docker push harbor.local:30443/library/nginx:latest
```

### 2. 이미지 풀

```bash
docker pull harbor.local:30443/library/nginx:latest
```

## 보안 설정

### 1. 취약점 스캔

1. 프로젝트 설정에서 자동 스캔 활성화
2. 수동 스캔 실행
3. 스캔 결과 확인

### 2. 접근 제어

1. 사용자 생성
2. 역할 할당
3. 프로젝트 멤버 관리

## 문제 해결

- 이미지 푸시/풀 실패
- 인증서 관련 문제
- 저장소 용량 문제

자세한 내용은 [트러블슈팅](Troubleshooting) 페이지를 참조하세요.

## 다음 단계

- [ArgoCD](ArgoCD-Setup) 설치를 진행하세요.
