# OpenEBS 스토리지 설정

OpenEBS는 쿠버네티스의 스토리지 솔루션으로, 컨테이너화된 애플리케이션을 위한 영구 저장소를 제공합니다.

## 주요 기능

- 로컬 디스크를 사용한 스토리지 관리
- 동적 볼륨 프로비저닝 지원
- 데이터 지속성 보장

## 설치 과정

### 1. OpenEBS 설치

```bash
# OpenEBS 설치
kubectl apply -f https://openebs.github.io/charts/openebs-operator.yaml

# 설치 확인
kubectl get pods -n openebs
```

### 2. 스토리지클래스 확인

```bash
# 사용 가능한 스토리지클래스 확인
kubectl get storageclass
```

### 3. 기본 스토리지클래스 설정

```bash
# openebs-hostpath를 기본 스토리지클래스로 설정
kubectl patch storageclass openebs-hostpath -p '{"metadata": {"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'
```

## 설정 검증

### 1. 테스트 PVC 생성

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: test-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

### 2. PVC 상태 확인

```bash
kubectl get pvc
kubectl get pv
```

## 모니터링

```bash
# OpenEBS 파드 상태 확인
kubectl get pods -n openebs

# 스토리지 풀 확인
kubectl get sp -n openebs

# 블록 디바이스 확인
kubectl get bd -n openebs
```

## 문제 해결

- PVC가 Pending 상태인 경우
- 볼륨 마운트 실패
- 스토리지 풀 생성 실패

자세한 내용은 [트러블슈팅](Troubleshooting) 페이지를 참조하세요.

## 다음 단계

- [인그레스 컨트롤러 설정](Ingress-Controller)으로 이동하여 외부 접근을 구성하세요.
