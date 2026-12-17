<div align="center">

# 바로바로(Borrow)

**개인 간 차용증 체결부터 송금·상환까지 관리하는 서비스**

LG CNS AM Inspire Camp 6기 최종 프로젝트 · 금융 도메인 · 멘토 정상덕

[팀 프로젝트 허브](https://cnsfinalproject.github.io/team-hub/) · [사용자 앱](https://github.com/cnsFinalProject/FrontEnd) · [관리자 웹](https://github.com/cnsFinalProject/FrontEnd-Admin) · [인프라](https://github.com/cnsFinalProject/infrastructure)

</div>

## 프로젝트 소개

빌려주는 사람과 빌리는 사람이 대여 금액과 상환 조건을 합의하고, 같은 버전의 전자 차용증에 서명하는 서비스입니다. 체결 이후에는 대여 송금, 회차별 상환, 조건 변경, 완납 이력을 한 계약에서 관리합니다. 개발·시연 환경의 송금과 상환 흐름은 모의 오픈뱅킹을 통해 검증합니다.

## 저장소

서비스별 코드와 설정은 독립 저장소에서 관리합니다.

| 영역 | 저장소 | 역할 |
| --- | --- | --- |
| 프론트엔드 | [FrontEnd](https://github.com/cnsFinalProject/FrontEnd) · [FrontEnd-Admin](https://github.com/cnsFinalProject/FrontEnd-Admin) | 사용자 앱과 관리자 웹 |
| API 진입 | [gateway-service](https://github.com/cnsFinalProject/gateway-service) | 외부 요청 인증과 라우팅 |
| 업무 서비스 | [user](https://github.com/cnsFinalProject/user-service) · [contract](https://github.com/cnsFinalProject/contract-service) · [document](https://github.com/cnsFinalProject/document-service) · [trade](https://github.com/cnsFinalProject/trade-service) | 회원, 계약 체결, 차용증 발급·조회, 거래·상환 |
| 지원 서비스 | [notification](https://github.com/cnsFinalProject/notification-service) · [admin](https://github.com/cnsFinalProject/admin-service) · [ai](https://github.com/cnsFinalProject/ai-service) | 알림, 관리자 API, AI 기능 |
| 모의 금융 | [open-banking-service](https://github.com/cnsFinalProject/open-banking-service) · [bank-service](https://github.com/cnsFinalProject/bank-service) | 모의 송금 연동과 계좌·잔액·거래 원장 |
| 공통 라이브러리 | [common](https://github.com/cnsFinalProject/common) | 백엔드 서비스가 사용하는 Java 공통 코드 |
| 인프라 | [infrastructure](https://github.com/cnsFinalProject/infrastructure) | 로컬 Docker Compose, 공통 GitHub Actions, Kubernetes 배포 설정 |
| 문서·협업 | [team-hub](https://github.com/cnsFinalProject/team-hub) · [Docs](https://github.com/cnsFinalProject/Docs) · [platform](https://github.com/cnsFinalProject/platform) · [.github](https://github.com/cnsFinalProject/.github) | 팀 일정과 문서 링크, 설계·목업, 조직 소개와 공통 템플릿 |

## 시작하기

1. [팀 프로젝트 허브](https://cnsfinalproject.github.io/team-hub/)에서 담당 업무와 관련 문서를 확인합니다.
2. 담당 저장소를 clone하고 README의 실행 방법을 따릅니다. 로컬에서 공통 의존성이 필요하면 [인프라 로컬 실행 가이드](https://github.com/cnsFinalProject/infrastructure/blob/develop/local/README.md)를 확인합니다.
3. 저장소별 이슈와 PR로 작업을 추적하고, 코드와 설정에 관한 규칙은 각 저장소의 기여 가이드와 작업 지침을 확인합니다.

## 팀
| 역할 | 팀원 |
| --- | --- |
| 팀장 | 손호성 |
| PM | 진성민 |
| FE | 진성민, 탁유진 |
| BE | 이우진, 손수연, 최다인, 현준혁 |
| AI | 현준혁 | 
| 클라우드 | 곽호윤 |
