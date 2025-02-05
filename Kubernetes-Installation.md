# 쿠버네티스 설치 가이드

## 사전 준비 작업

### 하드웨어 요구사항

- 마스터 노드 1대(cpu 4core, memory 2GB, 256GB 디스크)
- 워커 노드 2대(cpu 2core, memory 2GB, 50GB 디스크)

### 네트워크 설정

- 마스터 노드 IP: 192.168.56.2
- 워커 노드 IP: 192.168.56.3, 192.168.56.4
- 네트워크 대역: 192.168.56.0/24

> 💡 **참고**: VirtualBox 사용 시 네트워크 어댑터 설정
>
> - 어댑터 1: NAT (호스트 PC의 인터넷 공유)
> - 어댑터 2: 호스트 전용 어댑터

## 설치 단계

### 1. 시스템 기본 설정

```bash
# 스왑 비활성화
sudo swapoff -a
sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab
```

### 2. 시간 동기화 설정

```bash
# 기존 타임 서비스 중지 및 비활성화
sudo systemctl stop systemd-timesyncd
sudo systemctl disable systemd-timesyncd

# chrony 설치 및 설정
sudo apt-get update
sudo apt-get install -y chrony
sudo tee /etc/chrony/chrony.conf << EOF
pool ntp.ubuntu.com iburst
makestep 1.0 3
EOF

# chrony 재시작 및 활성화
sudo systemctl restart chronyd
sudo systemctl enable chronyd

# 타임존 설정
sudo timedatectl set-timezone Asia/Seoul
```

### 3. 커널 설정

```bash
# 커널 모듈 활성화
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter

# 커널 파라미터 설정
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

sudo sysctl --system
```

### 4. 방화벽 설정

```bash
sudo ufw disable
sudo iptables -F
sudo iptables -X
```

### 5. 컨테이너 런타임 설치

```bash
# containerd 설치
sudo apt-get update
sudo apt-get install -y containerd

# containerd 설정
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/g' /etc/containerd/config.toml
sudo systemctl restart containerd
```

### 6. 쿠버네티스 컴포넌트 설치

```bash
# 필요한 패키지 설치
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl gpg

# 쿠버네티스 저장소 설정
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.32/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.32/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list

# kubeadm, kubelet, kubectl 설치
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
```

### 7. Helm 설치

```bash
# Helm 설치 스크립트 다운로드 및 실행
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# 설치 확인
helm version

# Helm 저장소 업데이트
helm repo add stable https://charts.helm.sh/stable
helm repo update
```

> 💡 **참고**: Helm은 쿠버네티스 패키지 매니저로, 이후 여러 애플리케이션 설치에 사용됩니다.

## 설치 확인

```bash
# containerd 상태 확인
sudo systemctl status containerd

# kubelet 상태 확인
sudo systemctl status kubelet
```

## 다음 단계

- [클러스터 설정](Cluster-Setup) 페이지로 이동하여 클러스터 초기화를 진행하세요.

## 문제 해결

- 설치 중 문제가 발생하면 [트러블슈팅](Troubleshooting) 페이지를 참조하세요.
