# Jenkins 설정

Jenkins는 지속적 통합 및 배포(CI/CD)를 위한 자동화 서버입니다.

## 주요 기능

- 자동화된 빌드 및 테스트
- 파이프라인 기반 CI/CD
- 플러그인을 통한 확장성
- 쿠버네티스 연동

## 설치 과정

### 1. Helm 저장소 추가

```bash
helm repo add jenkins https://charts.jenkins.io
helm repo update
```

### 2. Jenkins 설치

```bash
# Jenkins 네임스페이스 생성
kubectl create namespace jenkins

# Jenkins 설치
helm install jenkins jenkins/jenkins \
  --namespace jenkins \
  --set controller.serviceType=ClusterIP \
  --set controller.ingress.enabled=true \
  --set controller.ingress.ingressClassName=nginx \
  --set controller.ingress.hostName=jenkins.local
```

### 3. 인그레스 설정

```bash
cat <<EOF | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: jenkins-ingress
  namespace: jenkins
spec:
  ingressClassName: nginx
  rules:
  - host: jenkins.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: jenkins
            port:
              number: 8080
EOF
```

## 초기 설정

### 1. 관리자 비밀번호 확인

```bash
kubectl exec --namespace jenkins -it svc/jenkins -c jenkins -- /bin/cat /run/secrets/additional/chart-admin-password
```

### 2. 접속 정보

- URL: https://jenkins.local:30443
- ID: admin
- PW: 위 명령어로 확인한 비밀번호

### 3. 기본 플러그인 설치

- Kubernetes 플러그인
- Docker 플러그인
- Pipeline 플러그인
- Git 플러그인

## 쿠버네티스 연동

### 1. Kubernetes Cloud 설정

1. Jenkins 관리 > Nodes and Clouds
2. Configure Clouds 선택
3. Add a new cloud > Kubernetes 선택
4. Kubernetes 연결 정보 설정

### 2. 서비스 계정 설정

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: ServiceAccount
metadata:
  name: jenkins-robot
  namespace: jenkins
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: jenkins-robot-binding
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
subjects:
- kind: ServiceAccount
  name: jenkins-robot
  namespace: jenkins
EOF
```

## 파이프라인 예제

### 1. 기본 파이프라인

```groovy
pipeline {
    agent {
        kubernetes {
            yaml '''
                apiVersion: v1
                kind: Pod
                spec:
                  containers:
                  - name: maven
                    image: maven:3.8.1-jdk-8
                    command:
                    - cat
                    tty: true
            '''
        }
    }
    stages {
        stage('Build') {
            steps {
                container('maven') {
                    sh 'mvn -B clean package'
                }
            }
        }
    }
}
```

## 문제 해결

- Jenkins 파드 시작 실패
- 파이프라인 실행 오류
- 권한 문제

자세한 내용은 [트러블슈팅](Troubleshooting) 페이지를 참조하세요.

## 다음 단계

- [Prometheus & Grafana](Monitoring-Setup) 설치를 진행하세요.
