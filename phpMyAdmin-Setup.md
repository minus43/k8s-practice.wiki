# phpMyAdmin 설치 가이드

phpMyAdmin은 MySQL/MariaDB를 위한 가장 인기있는 웹 기반 관리 도구입니다.

## 설치 과정

### 1. phpMyAdmin 설치

```bash
# Helm으로 phpMyAdmin 설치 (Ingress 활성화)
helm install my-phpmyadmin oci://registry-1.docker.io/bitnamicharts/phpmyadmin \
  --namespace mysql \
  --set db.host=my-mysql.mysql.svc.cluster.local \
  --set ingress.enabled=true \
  --set ingress.hostname=phpmyadmin.local \
  --set ingress.ingressClassName=nginx
```

### 2. 설치 상태 확인

```bash
# 릴리스 상태 확인
helm status my-phpmyadmin -n mysql

# Pod 상태 확인
kubectl get pods -n mysql -l app.kubernetes.io/name=phpmyadmin

# Service 상태 확인
kubectl get svc -n mysql -l app.kubernetes.io/name=phpmyadmin

# Ingress 상태 확인
kubectl get ingress -n mysql
```

### 3. 접속 방법

1. hosts 파일에 도메인 추가:

```bash
echo "192.168.0.3 phpmyadmin.local" >> /etc/hosts
```

2. 웹 브라우저에서 접속:

- URL: http://phpmyadmin.local:30080
- 사용자: root
- 비밀번호: MySQL root 비밀번호

```bash
# MySQL root 비밀번호 확인
kubectl get secret my-mysql -n mysql -o jsonpath="{.data.mysql-root-password}" | base64 --decode
```
