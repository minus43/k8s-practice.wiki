# 쿠버네티스 클러스터 설정 가이드

이 위키는 쿠버네티스 클러스터 구축과 주요 애플리케이션 설치에 대한 가이드를 제공합니다.

## 목차

### 1. 설치 가이드

- [쿠버네티스 설치](Kubernetes-Installation)
- [클러스터 초기 설정](Cluster-Setup)

### 2. 핵심 구성요소

- [스토리지 설정 (OpenEBS)](OpenEBS-Setup)
- [인그레스 컨트롤러 설정](Ingress-Controller)

### 3. 애플리케이션 설치

- [쿠버네티스 대시보드](Kubernetes-Dashboard)
- [Harbor 레지스트리](Harbor-Registry)
- [ArgoCD](ArgoCD-Setup)
- [Jenkins](Jenkins-Setup)
- [Prometheus & Grafana](Monitoring-Setup)

### 4. 운영 가이드

- [DNS 설정 및 접속 정보](Access-Guide)
- [구성요소 삭제 가이드](Uninstallation-Guide)
- [트러블슈팅](Troubleshooting)

## 환경 정보

- OS: Ubuntu 24.04
- Kubernetes: v1.32
- 하드웨어 요구사항:
  - 마스터 노드: CPU 4core, Memory 2GB, 256GB 디스크
  - 워커 노드: CPU 2core, Memory 2GB, 50GB 디스크

## 네트워크 구성

- 마스터 노드 IP: 192.168.56.2
- 워커 노드 IP: 192.168.56.3, 192.168.56.4
- 네트워크 대역: 192.168.56.0/24

## 문서 관리

- 최종 업데이트: YYYY-MM-DD
- [변경 이력](Changelog)
- [기여 가이드](Contributing)

## 도움말

문제가 발생하거나 추가 지원이 필요한 경우:

- [이슈 트래커](issues-link)에 문의
- [트러블슈팅 가이드](Troubleshooting) 참조

## 참고 자료

- [Kubernetes 공식 문서](https://kubernetes.io/docs/)
- [Calico 문서](https://docs.projectcalico.org/)
- [Harbor 문서](https://goharbor.io/docs/)
