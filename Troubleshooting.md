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
kubectl get ingress --all-namespaces
kubectl describe ingress <ingress-name> -n <namespace>

# 인그레스 컨트롤러 로그 확인
kubectl logs -n ingress-nginx -l app.kubernetes.io/name=ingress-nginx
```

## EFK 스택 문제

### 1. Elasticsearch 문제

```bash
# 클러스터 상태 확인
kubectl exec -it -n logging elasticsearch-master-0 -- curl localhost:9200/_cluster/health

# 로그 확인
kubectl logs -f -n logging elasticsearch-master-0

# 리소스 사용량 확인
kubectl top pod -n logging elasticsearch-master-0
```

### 2. Kibana 문제

```bash
# Kibana 파드 상태 확인
kubectl get pods -n logging | grep kibana
kubectl logs -f -n logging <kibana-pod-name>

# Kibana 인그레스 확인
kubectl describe ingress kibana-ingress -n logging
```

### 3. Fluentd 문제

```bash
# Fluentd 파드 상태 확인
kubectl get pods -n logging | grep fluentd
kubectl logs -f -n logging <fluentd-pod-name>

# 설정 확인
kubectl get configmap -n logging fluentd-config -o yaml
```
