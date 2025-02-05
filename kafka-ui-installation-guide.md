# Kafka UI 설치 가이드

## 개요

Kafka UI는 Apache Kafka 클러스터를 관리하고 모니터링하기 위한 웹 인터페이스를 제공하는 오픈소스 도구입니다.

## 설치 순서

### 1. Helm 저장소 추가

```bash
helm repo add kafka-ui https://provectus.github.io/kafka-ui-charts
helm repo update
```

### 2. Kafka UI 설치

```bash
helm install kafka-ui kafka-ui/kafka-ui \
  --namespace kafka \
  --set ingress.enabled=true \
  --set ingress.host=kafka-ui.local \
  --set ingress.ingressClassName=nginx \
  --set yamlApplicationConfig.kafka.clusters[0].name=local \
  --set yamlApplicationConfig.kafka.clusters[0].bootstrapServers=my-kafka.kafka.svc.cluster.local:9092 \
  --set yamlApplicationConfig.kafka.clusters[0].properties.security.protocol=SASL_PLAINTEXT \
  --set yamlApplicationConfig.kafka.clusters[0].properties.sasl.mechanism=SCRAM-SHA-512 \
  --set "yamlApplicationConfig.kafka.clusters[0].properties.sasl.jaas.config=org.apache.kafka.common.security.scram.ScramLoginModule required username=\"user1\" password=\"Kqp8OOtkpm\";"
```

또는 values.yaml 파일을 사용하는 경우:

```yaml
yamlApplicationConfig:
  kafka:
    clusters:
      - name: local
        bootstrapServers: my-kafka.kafka.svc.cluster.local:9092
        properties:
          security.protocol: SASL_PLAINTEXT
          sasl.mechanism: SCRAM-SHA-512
          sasl.jaas.config: org.apache.kafka.common.security.scram.ScramLoginModule required username="user1" password="Kqp8OOtkpm";
```

> 참고: password 값은 실제 환경의 client-passwords Secret 값으로 변경해야 합니다.

### 3. 설치 확인

```bash
# Pod 상태 확인
kubectl get pods -n kafka -l app.kubernetes.io/name=kafka-ui

# Service 확인
kubectl get svc -n kafka -l app.kubernetes.io/name=kafka-ui

# Ingress 확인
kubectl get ingress -n kafka
```

### 4. 호스트 설정

/etc/hosts 파일에 다음 내용 추가:

```bash
sudo echo "192.168.0.5 kafka-ui.local" >> /etc/hosts
```

> 참고: 192.168.0.5를 실제 워커 노드 IP로 변경하세요

## 접속 방법

웹 브라우저에서 다음 주소로 접속:

- http://kafka-ui.local:30080

## 제거 방법

Kafka UI 제거:

```bash
helm uninstall kafka-ui -n kafka
```

## 문제 해결

### Pod가 시작되지 않는 경우

Pod 로그 확인:

```bash
kubectl logs -n kafka -l app.kubernetes.io/name=kafka-ui
```

### UI 접속이 안 되는 경우

1. Ingress 설정 확인:

```bash
kubectl describe ingress -n kafka
```

2. 호스트 설정 확인:

```bash
ping kafka-ui.local
```

### UI 접속 시 인증 오류가 발생하는 경우

1. SASL 설정이 올바른지 확인:

```bash
# Secret에서 client-passwords 값 확인
kubectl get secret my-kafka-user-passwords -n kafka -o jsonpath="{.data.client-passwords}" | base64 -d
```

2. 설정된 SASL 속성 확인:

```bash
kubectl get deployment kafka-ui -n kafka -o yaml | grep -A 5 KAFKA_CLUSTERS_0_PROPERTIES
```

## 참고 자료

- [공식 문서](https://docs.kafka-ui.provectus.io/)
- [GitHub 저장소](https://github.com/provectus/kafka-ui)
