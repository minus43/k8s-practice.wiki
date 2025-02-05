# Kafka 설치 가이드

Apache Kafka는 고성능 분산 메시징 시스템입니다.

## 설치 과정

### 1. Kafka 설치

```bash

# 기본 설치
helm install my-kafka oci://registry-1.docker.io/bitnamicharts/kafka \
  --namespace kafka \
  --create-namespace

# 또는 값 커스터마이징
helm install my-kafka oci://registry-1.docker.io/bitnamicharts/kafka \
  --namespace kafka \
  --create-namespace \
  --set replicaCount=3 \
  --set persistence.size=10Gi
```

### 2. 설치 상태 확인

```bash
# 릴리스 상태 확인
helm status my-kafka -n kafka

# Pod 상태 확인
kubectl get pods -n kafka -l app.kubernetes.io/name=kafka

# Service 상태 확인
kubectl get svc -n kafka -l app.kubernetes.io/name=kafka
```

### 3. 테스트

```bash
# 테스트용 클라이언트 Pod 생성
kubectl run kafka-client --restart='Never' \
  --namespace kafka \
  --image docker.io/bitnami/kafka:latest \
  --command -- sleep infinity

# Pod에 접속
kubectl exec -it kafka-client -n kafka -- bash

# 토픽 생성
kafka-topics.sh --create \
  --bootstrap-server my-kafka.kafka.svc.cluster.local:9092 \
  --replication-factor 1 \
  --partitions 1 \
  --topic test-topic
```

## 토픽 관리

### 1. 토픽 목록 조회

```bash
kafka-topics.sh --list \
  --bootstrap-server kafka.kafka.svc.cluster.local:9092
```

### 2. 토픽 상세 정보 확인

```bash
kafka-topics.sh --describe \
  --bootstrap-server kafka.kafka.svc.cluster.local:9092 \
  --topic test-topic
```

## 모니터링

### 1. 컨슈머 그룹 확인

```bash
kafka-consumer-groups.sh --list \
  --bootstrap-server kafka.kafka.svc.cluster.local:9092
```

### 2. 파티션 오프셋 확인

```bash
kafka-consumer-groups.sh --describe \
  --bootstrap-server kafka.kafka.svc.cluster.local:9092 \
  --group [consumer-group-name]
```

## 문제 해결

### 1. Pod 상태 확인

```bash
kubectl logs -f kafka-0 -n kafka
kubectl describe pod kafka-0 -n kafka
```

### 2. ZooKeeper 상태 확인

```bash
kubectl logs -f kafka-zookeeper-0 -n kafka
kubectl describe pod kafka-zookeeper-0 -n kafka
```

## 주의사항

1. **리소스 관리**

   - 메모리와 CPU 사용량 모니터링
   - 디스크 공간 모니터링
   - JVM 힙 크기 설정 확인

2. **데이터 지속성**

   - 복제 팩터 설정 확인
   - 토픽별 파티션 수 최적화
   - 백업 정책 수립

3. **네트워크**

   - 브로커 간 통신 대역폭
   - 클라이언트 연결 수 모니터링

4. **보안**
   - SASL/SSL 설정 (필요시)
   - ACL 설정 (필요시)

## 다음 단계

- 모니터링 도구 설정 (Prometheus/Grafana)
- 토픽 자동 생성 정책 설정
- 백업 및 복구 절차 수립
- 보안 설정 강화
