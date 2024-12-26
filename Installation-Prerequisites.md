# 사전 준비사항

## 시스템 요구사항

### 하드웨어 요구사항
- 마스터 노드: CPU 4코어, RAM 2GB, 디스크 256GB
- 워커 노드: CPU 2코어, RAM 2GB, 디스크 50GB (노드당)

### 네트워크 설정
- VirtualBox 네트워크 구성
  - 어댑터 1: NAT (인터넷 연결용)
  - 어댑터 2: 호스트 전용 어댑터 (내부 통신용)
- 노드별 IP 할당
  - 마스터 노드: 192.168.56.2
  - 워커 노드 1: 192.168.56.3
  - 워커 노드 2: 192.168.56.4

## 기본 설정

### 1. 스왑 비활성화
```bash
sudo swapoff -a
sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab
```

### 2. 시간 동기화 설정
```bash
sudo systemctl stop systemd-timesyncd
sudo systemctl disable systemd-timesyncd

sudo apt-get update
sudo apt-get install -y chrony
sudo tee /etc/chrony/chrony.conf << EOF
pool ntp.ubuntu.com iburst
makestep 1.0 3
EOF

sudo systemctl restart chronyd
sudo systemctl enable chronyd

sudo timedatectl set-timezone Asia/Seoul
```

### 3. 커널 모듈 및 파라미터 설정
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

### 4. 방화벽 비활성화
```bash
sudo ufw disable
sudo iptables -F
sudo iptables -X
```

### 5. 컨테이너 런타임 설치
```bash
sudo apt-get update
sudo apt-get install -y containerd

sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/g' /etc/containerd/config.toml
sudo systemctl restart containerd
```

### 6. 쿠버네티스 패키지 설치
```bash
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl gpg

curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.32/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.32/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
```

## 다음 단계
모든 사전 준비가 완료되었다면, [쿠버네티스 설치](Kubernetes.md)로 진행하세요.