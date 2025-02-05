# EFK 스택 설치 가이드

EFK는 로그 수집(Fluentd), 저장(Elasticsearch), 시각화(Kibana)를 위한 통합 로깅 솔루션입니다.

## 사전 준비

### 1. Helm 저장소 추가

```bash
# Elastic 저장소 추가
helm repo add elastic https://helm.elastic.co
helm repo update
```

### 2. 네임스페이스 생성

```bash
kubectl create namespace logging
```

## 설치 과정

### 1. Elasticsearch 설치

```bash
helm install elasticsearch elastic/elasticsearch \
  --namespace logging \
  --set replicas=1 \
  --set minimumMasterNodes=1 \
  --set resources.requests.cpu="100m" \
  --set resources.requests.memory="512Mi" \
  --set resources.limits.cpu="1000m" \
  --set resources.limits.memory="2Gi"

# Elasticsearch pod가 실행 중인지 확인
kubectl get pod -n logging elasticsearch-master-0 -w
```

### 2. Elasticsearch 준비 상태 확인

> ⚠️ **중요**: Pod가 Running 상태여도 서비스가 완전히 준비되지 않았을 수 있습니다.
> 다음 명령어로 클러스터 상태를 확인하세요.

```bash
# Elasticsearch 비밀번호 가져오기
PASSWORD=$(kubectl get secret elasticsearch-master-credentials -n logging -o jsonpath="{.data.password}" | base64 --decode)

# 클러스터 상태 확인 (GREEN이 될 때까지 대기)
kubectl exec -it elasticsearch-master-0 -n logging -- curl -k -u "elastic:$PASSWORD" https://localhost:9200/_cluster/health?pretty
```

### 3. Kibana 설치

> ⚠️ **중요**: Elasticsearch 클러스터 상태가 GREEN인 것을 확인한 후 진행하세요.

```bash
helm install kibana elastic/kibana \
  --namespace logging \
  --set elasticsearchHosts="https://elasticsearch-master:9200" \
  --set elasticsearchCertificateSecret="elasticsearch-master-certs" \
  --set elasticsearchCredentials.secretName="elasticsearch-master-credentials"
```

### 4. 인그레스 설정

```bash
cat <<EOF | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: kibana-ingress
  namespace: logging
spec:
  ingressClassName: nginx
  rules:
  - host: kibana.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: kibana-kibana
            port:
              number: 5601
EOF
```

## Kibana 접속

1. Kibana 접속 정보:
   - URL: https://kibana.local:30443
   - 사용자: elastic
   - 비밀번호: 아래 명령어로 확인
   ```bash
   kubectl get secret elasticsearch-master-credentials -n logging -o jsonpath="{.data.password}" | base64 --decode
   ```

## 문제 해결

### 1. Elasticsearch 상태 확인

```bash
# 로그 확인
kubectl logs -f elasticsearch-master-0 -n logging

# 상세 정보 확인
kubectl describe pod elasticsearch-master-0 -n logging
```

### 2. Kibana 상태 확인

```bash
# 로그 확인
kubectl logs -f deployment/kibana-kibana -n logging

# 상세 정보 확인
kubectl describe deployment kibana-kibana -n logging
```

## 주의사항

1. **리소스 관리**

   - Elasticsearch는 메모리 사용량이 높을 수 있음
   - 노드 리소스를 모니터링하며 조정 필요

2. **데이터 보존**

   - 로그 보존 기간 설정 필요
   - 디스크 사용량 모니터링

3. **보안**
   - 기본적으로 HTTPS와 기본 인증이 활성화됨
   - 프로덕션 환경에서는 추가 보안 설정 권장

## 다음 단계

- [Fluentd 설정](Fluentd-Setup.md) 페이지로 이동하여 로그 수집 설정을 진행하세요.
