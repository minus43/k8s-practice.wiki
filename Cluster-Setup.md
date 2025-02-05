# 클러스터 초기 설정

## 마스터 노드 설정

### 1. 클러스터 초기화

```bash
# 마스터 노드 초기화 (calico CNI용 CIDR 설정)
sudo kubeadm init --pod-network-cidr=192.168.0.0/16 --apiserver-advertise-address 192.168.56.2
```

### 2. kubeconfig 설정

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

### 3. Calico CNI 설치

```bash
kubectl apply -f https://docs.projectcalico.org/manifests/calico.yaml
sudo systemctl restart kubelet
```

### 4. Docker Hub 인증 설정

```bash
# Docker Hub 인증 시크릿 생성
kubectl create secret docker-registry regcred \
  --docker-server=https://index.docker.io/v1/ \
  --docker-username=<your-username> \
  --docker-password=<your-password> \
  --docker-email=<your-email> \
  -n default

# 시크릿 생성 확인
kubectl get secret regcred --output=yaml
```

### 5. 클러스터 상태 확인

```bash
kubectl get nodes
```

## 워커 노드 설정

### 1. 조인 명령어 실행

마스터 노드의 `kubeadm init` 명령어 실행 후 출력된 `kubeadm join` 명령어를 워커 노드에서 실행합니다.

```bash
# 예시
sudo kubeadm join 192.168.56.2:6443 --token <token> \
    --discovery-token-ca-cert-hash sha256:<hash>
```

### 2. 노드 상태 확인

마스터 노드에서 다음 명령어로 워커 노드의 연결 상태를 확인합니다:

```bash
kubectl get nodes
```

## 클러스터 검증

### 1. 기본 기능 테스트

```bash
# 테스트용 Pod 생성
kubectl run nginx --image=nginx

# Pod 상태 확인
kubectl get pods

# Pod 상세 정보 확인
kubectl describe pod nginx
```

### 2. 네트워크 연결성 테스트

```bash
# 테스트용 서비스 생성
kubectl expose pod nginx --port=80 --type=NodePort

# 서비스 상태 확인
kubectl get svc
```

## 다음 단계

- [스토리지 설정](OpenEBS-Setup)으로 이동하여 영구 저장소를 구성하세요.
- [인그레스 컨트롤러 설정](Ingress-Controller)으로 이동하여 외부 접근을 구성하세요.

## 문제 해결

- 노드가 Ready 상태가 되지 않는 경우 [트러블슈팅](Troubleshooting) 페이지를 참조하세요.
