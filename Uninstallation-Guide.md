# 구성요소 삭제 가이드

클러스터의 각 구성요소를 안전하게 제거하는 방법을 안내합니다.

## 주의사항

1. 삭제 전 필요한 데이터는 반드시 백업
2. PVC/PV 삭제 시 데이터가 영구적으로 삭제됨
3. 순서대로 삭제하는 것이 안전함 (의존성 있는 리소스 먼저 삭제)

## 애플리케이션 삭제

### 1. Nginx Ingress Controller 삭제

```bash
# Nginx Ingress 삭제
helm uninstall nginx-ingress -n ingress-nginx
# 네임스페이스 삭제
kubectl delete namespace ingress-nginx
```

### 2. 쿠버네티스 대시보드 삭제

```bash
# 대시보드 삭제
kubectl delete -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.7.0/aio/deploy/recommended.yaml
# ServiceAccount 및 ClusterRoleBinding 삭제
kubectl delete serviceaccount admin-user -n kubernetes-dashboard
kubectl delete clusterrolebinding admin-user
# 네임스페이스 삭제
kubectl delete namespace kubernetes-dashboard
```

### 3. Harbor 레지스트리 삭제

```bash
# Harbor 삭제
helm uninstall harbor -n harbor
# PVC 삭제 (데이터 삭제 주의)
kubectl delete pvc --all -n harbor
# 네임스페이스 삭제
kubectl delete namespace harbor
```

### 4. ArgoCD 삭제

```bash
# ArgoCD 삭제
kubectl delete -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml -n argocd
# 네임스페이스 삭제
kubectl delete namespace argocd
```

### 5. Jenkins 삭제

```bash
# Helm 릴리스 삭제
helm uninstall jenkins -n jenkins
# PVC 삭제 (데이터 삭제 주의)
kubectl delete pvc --all -n jenkins
# 네임스페이스 삭제
kubectl delete namespace jenkins
```

### 6. Prometheus & Grafana 삭제

```bash
# Prometheus Stack 삭제
helm uninstall prometheus -n monitoring
# PVC 삭제 (데이터 삭제 주의)
kubectl delete pvc --all -n monitoring
# 네임스페이스 삭제
kubectl delete namespace monitoring
```

### 7. OpenEBS 삭제

```bash
# OpenEBS 삭제 (주의: 모든 PV 데이터가 삭제됨)
kubectl delete -f https://openebs.github.io/charts/openebs-operator.yaml
# 스토리지클래스 삭제
kubectl delete storageclass openebs-hostpath
# 네임스페이스 삭제
kubectl delete namespace openebs
```

## 클러스터 초기화

### 1. 마스터 노드 초기화

```bash
# 마스터 노드에서
sudo kubeadm reset
sudo rm -rf /etc/cni/net.d/*
sudo rm -rf $HOME/.kube/config
```

### 2. 워커 노드 초기화

```bash
# 워커 노드에서
sudo kubeadm reset
sudo rm -rf /etc/cni/net.d/*
sudo rm -rf /etc/kubernetes/*
```

### 3. 추가 정리 작업

```bash
# 모든 노드에서
sudo systemctl stop kubelet
sudo apt-get purge kubeadm kubectl kubelet kubernetes-cni
sudo apt-get autoremove
sudo rm -rf ~/.kube
```

## 데이터 백업

### 1. 중요 데이터 백업

```bash
# 예시: etcd 백업
sudo docker run --rm -v $(pwd):/backup \
  --network host \
  -v /etc/kubernetes/pki/etcd:/etc/kubernetes/pki/etcd \
  --env ETCDCTL_API=3 \
  k8s.gcr.io/etcd-amd64:3.4.13-0 \
  etcdctl --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
  --key=/etc/kubernetes/pki/etcd/healthcheck-client.key \
  snapshot save /backup/etcd-snapshot.db
```

## 문제 해결

- 삭제 실패 시 강제 삭제 옵션 사용
- 리소스 삭제 순서 조정
- 남은 리소스 확인 및 정리

자세한 내용은 [트러블슈팅](Troubleshooting) 페이지를 참조하세요.
