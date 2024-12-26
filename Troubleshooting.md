# 트러블슈팅 가이드

쿠버네티스 클러스터 운영 중 발생할 수 있는 주요 문제들과 해결 방법을 안내합니다.

## 클러스터 문제

### 1. 노드 상태 문제

```bash
# 노드 상태 확인
kubectl get nodes
kubectl describe node <node-name>

# 일반적인 해결 방법
# kubelet 재시작
sudo systemctl restart kubelet

# 로그 확인
sudo journalctl -u kubelet -f
```

### 2. 네트워크 문제

```bash
# CNI 플러그인 상태 확인
kubectl get pods -n kube-system | grep calico

# 네트워크 정책 확인
kubectl get networkpolicies --all-namespaces

# DNS 문제 해결
kubectl get pods -n kube-system | grep coredns
kubectl logs -n kube-system coredns-<pod-id>
```

### 3. etcd 문제

```bash
# etcd 상태 확인
kubectl get pods -n kube-system | grep etcd
kubectl logs -n kube-system etcd-<master-node>

# etcd 백업 복구
# 백업 파일이 있는 경우
sudo kubeadm init phase etcd restore --snapshot-file /backup/etcd-snapshot.db
```

## 애플리케이션 문제

### 1. 파드 문제

```bash
# 파드 상태 확인
kubectl get pods -n <namespace>
kubectl describe pod <pod-name> -n <namespace>
kubectl logs <pod-name> -n <namespace>

# 파드 강제 삭제
kubectl delete pod <pod-name> -n <namespace> --force --grace-period=0
```

### 2. PVC/PV 문제

```bash
# 스토리지 상태 확인
kubectl get pv,pvc -A
kubectl describe pv <pv-name>
kubectl describe pvc <pvc-name> -n <namespace>

# PVC 삭제가 안되는 경우
kubectl patch pvc <pvc-name> -n <namespace> -p '{"metadata":{"finalizers":null}}'
```

### 3. 인그레스 문제

```bash
# 인그레스 상태 확인
kubectl get ingress -A
kubectl describe ingress <ingress-name> -n <namespace>

# Nginx 인그레스 컨트롤러 로그 확인
kubectl logs -n ingress-nginx -l app.kubernetes.io/name=ingress-nginx
```

## 서비스별 문제 해결

### 1. Harbor

```bash
# 인증서 문제
sudo mkdir -p /etc/docker/certs.d/harbor.local:30443
sudo cp ca.crt /etc/docker/certs.d/harbor.local:30443/

# 로그인 문제
docker login harbor.local:30443 -u admin -p Harbor12345
```

### 2. ArgoCD

```bash
# 동기화 문제
argocd app get <app-name>
argocd app sync <app-name> --debug

# 저장소 연결 문제
argocd repo list
argocd repo add <repo-url> --username <username> --password <password>
```

### 3. Jenkins

```bash
# 파이프라인 실패
kubectl logs -n jenkins <jenkins-pod-name>

# 플러그인 문제
kubectl exec -it -n jenkins <jenkins-pod-name> -- jenkins-plugin-cli --list
```

### 4. Prometheus & Grafana

```bash
# 메트릭 수집 문제
kubectl get servicemonitors -A
kubectl get prometheusrules -A

# Grafana 대시보드 문제
kubectl get configmaps -n monitoring | grep grafana
```

## 일반적인 문제 해결 방법

### 1. 리소스 상태 확인

```bash
# 전체 네임스페이스의 리소스 확인
kubectl get all -A

# 이벤트 확인
kubectl get events -A --sort-by='.lastTimestamp'
```

### 2. 로그 수집

```bash
# 시스템 로그 확인
sudo journalctl -xe

# 컨테이너 로그 확인
kubectl logs <pod-name> -n <namespace> --previous
```

### 3. 네트워크 진단

```bash
# DNS 확인
nslookup kubernetes.default.svc.cluster.local

# 서비스 연결성 확인
kubectl run -it --rm debug --image=busybox -- wget -O- http://service-name:port
```

## 클러스터 복구

### 1. 백업에서 복구

```bash
# etcd 복구
sudo kubeadm init phase etcd restore --snapshot-file /backup/etcd-snapshot.db

# 설정 복구
kubectl apply -f backup-manifests/
```

### 2. 클러스터 재설정

```bash
# 클러스터 리셋
sudo kubeadm reset
sudo kubeadm init --pod-network-cidr=192.168.0.0/16

# 노드 재가입
sudo kubeadm join ...
```

## 도움 받기

- [Kubernetes 공식 문서](https://kubernetes.io/docs/tasks/debug/)
- [GitHub 이슈](issues-link)
- [커뮤니티 포럼](forum-link)
