# Prometheus & Grafana 모니터링 설정

쿠버네티스 클러스터의 모니터링을 위한 Prometheus와 Grafana 설정 가이드입니다.

## 주요 기능

- 메트릭 수집 및 저장
- 알림 설정
- 대시보드 시각화
- 클러스터 상태 모니터링

## 설치 과정

### 1. Helm 저장소 추가

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
```

### 2. Prometheus Stack 설치

```bash
# 모니터링 네임스페이스 생성
kubectl create namespace monitoring

# Prometheus Stack 설치
helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --set grafana.enabled=true \
  --set prometheus.service.type=ClusterIP
```

### 3. 인그레스 설정

```bash
cat <<EOF | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: prometheus-ingress
  namespace: monitoring
spec:
  ingressClassName: nginx
  rules:
  - host: prometheus.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: prometheus-kube-prometheus-prometheus
            port:
              number: 9090
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: grafana-ingress
  namespace: monitoring
spec:
  ingressClassName: nginx
  rules:
  - host: grafana.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: prometheus-grafana
            port:
              number: 80
EOF
```

## 접속 정보

### 1. Prometheus

- URL: http://prometheus.local:30080
- 인증: 없음

### 2. Grafana

- URL: http://grafana.local:30080
- ID: admin
- PW: prom-operator

## Grafana 대시보드

### 1. 기본 제공 대시보드

- Node Exporter
- Kubernetes Cluster
- Kubernetes Pods
- Prometheus Stats

### 2. 사용자 정의 대시보드 추가

1. - 버튼 클릭
2. Import 선택
3. 대시보드 ID 입력 또는 JSON 파일 업로드

### 3. 추천 대시보드 ID

- 315: Kubernetes Cluster Monitoring
- 7249: Kubernetes Cluster (Prometheus)
- 8588: Kubernetes Deployment Statefulset Daemonset metrics

## 알림 설정

### 1. Alertmanager 설정

```yaml
apiVersion: monitoring.coreos.com/v1alpha1
kind: AlertmanagerConfig
metadata:
  name: main-rules-alert
  namespace: monitoring
spec:
  route:
    receiver: 'slack'
  receivers:
    - name: 'slack'
      slackConfigs:
        - apiURL: 'https://hooks.slack.com/services/YOUR/SLACK/WEBHOOK'
          channel: '#alerts'
```

### 2. 알림 규칙 예제

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: node-rules
  namespace: monitoring
spec:
  groups:
    - name: node.rules
      rules:
        - alert: HighNodeCPU
          expr: instance:node_cpu_utilisation:rate5m > 0.8
          for: 5m
          labels:
            severity: warning
          annotations:
            description: CPU usage on {{ $labels.instance }} is above 80%
```

## 문제 해결

- 메트릭 수집 실패
- 대시보드 로드 실패
- 알림 전송 실패

자세한 내용은 [트러블슈팅](Troubleshooting) 페이지를 참조하세요.

## 다음 단계

- [DNS 설정 및 접속 정보](Access-Guide) 설정을 진행하세요.
