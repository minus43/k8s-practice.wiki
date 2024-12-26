# 쿠버네티스 클러스터 구성 가이드

이 위키는 쿠버네티스 클러스터 구성을 위한 상세 가이드를 제공합니다.

## 목차

### 설치 가이드
- [사전 준비사항](Installation/Prerequisites.md)
  - 시스템 요구사항
  - 네트워크 설정
  - 기본 패키지 설치
- [쿠버네티스 설치](Installation/Kubernetes.md)
  - 마스터 노드 구성
  - 워커 노드 구성
  - CNI 설치
- [핵심 구성요소 설치](Installation/CoreComponents.md)
  - OpenEBS 스토리지
  - Nginx Ingress Controller
- [애플리케이션 설치](Installation/Applications.md)
  - 쿠버네티스 대시보드
  - Harbor 레지스트리
  - ArgoCD
  - Jenkins
  - Prometheus & Grafana

### 설정 가이드
- [DNS 설정](Configuration/DNS.md)
- [서비스 접속 정보](Configuration/Access.md)

### 운영 가이드
- [백업 가이드](Maintenance/Backup.md)
- [문제 해결 가이드](Maintenance/Troubleshooting.md)

### 제거 가이드
- [정리 가이드](Uninstallation/Cleanup.md)

## 시작하기

클러스터 구성을 시작하려면 [사전 준비사항](Installation/Prerequisites.md)부터 확인하세요.

## 참고 사항

- 이 가이드는 Ubuntu 24.04 LTS를 기준으로 작성되었습니다.
- 가상머신 환경(VirtualBox)을 기준으로 합니다.
- 문제가 발생할 경우 [문제 해결 가이드](Maintenance/Troubleshooting.md)를 참고하세요.