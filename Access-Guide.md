# DNS 설정 및 접속 정보

클러스터에 설치된 모든 서비스에 대한 접속 설정 및 정보를 안내합니다.

## DNS 설정

### 1. hosts 파일 설정

```bash
# /etc/hosts 파일에 추가
# 워커노드 IP로 설정 (kubectl get pods -n ingress-nginx -o wide로 확인)
192.168.56.3 dashboard.local
192.168.56.3 harbor.local
192.168.56.3 notary.local
192.168.56.3 argocd.local
192.168.56.3 jenkins.local
192.168.56.3 prometheus.local
192.168.56.3 grafana.local
192.168.56.3 kibana.local

# 또는 다른 워커노드 사용 시
# 192.168.56.4 dashboard.local
# 192.168.56.4 harbor.local
# ...
```

## 서비스 접속 정보

### 1. 쿠버네티스 대시보드

- URL: https://dashboard.local:30443
- 인증 방법: 토큰
- 토큰 생성:

```bash
kubectl -n kubernetes-dashboard create token admin-user
```

### 2. Harbor 레지스트리

- URL: http://harbor.local:30443
- ID: admin
- PW: Harbor12345
- Docker 로그인:

```bash
docker login harbor.local:30443
```

### 3. ArgoCD

- URL: https://argocd.local:30443
- ID: admin
- PW 확인:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

### 4. Jenkins

- URL: https://jenkins.local:30443
- ID: admin
- PW 확인:

```bash
kubectl exec --namespace jenkins -it svc/jenkins -c jenkins -- /bin/cat /run/secrets/additional/chart-admin-password
```

### 5. Prometheus

- URL: http://prometheus.local:30080
- 인증: 없음

### 6. Grafana

- URL: http://grafana.local:30080
- ID: admin
- PW: prom-operator

### 7. Kibana

- URL: https://kibana.local:30443
- ID: elastic
- PW 확인:

```bash
kubectl get secret elasticsearch-master-credentials -n logging -o jsonpath="{.data.password}" | base64 --decode
```

## SSL/TLS 인증서 설정

### 1. 자체 서명 인증서 신뢰 설정

```bash
# Harbor의 경우
sudo mkdir -p /etc/docker/certs.d/harbor.local:30443
sudo cp ca.crt /etc/docker/certs.d/harbor.local:30443/
```

## 문제 해결

### 1. 접속 문제 해결

- DNS 확인: `nslookup <도메인>`
- 포트 확인: `telnet <도메인> <포트>`
- 인증서 확인: `openssl s_client -connect <도메인>:<포트>`

### 2. 일반적인 문제

- 인증서 오류
- 포트 접근 불가
- 인증 실패

자세한 내용은 [트러블슈팅](Troubleshooting.md) 페이지를 참조하세요.
