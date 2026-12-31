# 풀스택 개발자 김상웅입니다

**서비스를 설계하고, 운영까지 책임집니다.**

Unity 클라이언트 개발로 시작해 8년 넘게 개발해 왔고, 최근 2년은 백엔드와 클라우드 인프라까지 직접 설계하고 구축했습니다.

회사 프로젝트는 코드를 공개할 수 없어 맡은 일과 결과를 글과 그림으로 정리했습니다. 직접 볼 수 있는 코드는 개인 프로젝트 [버스 도착 알림](https://github.com/sangwoong-kim/bus-alarm)에 있습니다.

**[포트폴리오](https://sangwoong-portfolio.pages.dev)** · [English](https://sangwoong-portfolio.pages.dev/en) · [링크드인](https://www.linkedin.com/in/sangwoong-kim-xr) · [이메일](mailto:dkan56@naver.com)

## 핵심 역량

- **구조 설계**: 웹·PC·XR이 함께 쓰는 Unity 기반 3D 엔진과 백엔드(API·DB·3D 변환 서버)의 구조를 설계했습니다. 방법별 장단점을 정리해 설득했고, 두 구조 모두 실제로 전환했습니다.
- **AX(AI 전환) 체계 구축**: SSOT(단일 기준 문서)로 사람과 AI의 기준을 맞추고, 자주 하는 작업을 AI 스킬(작업 지침)로 만들어 팀에 공유했습니다.
- **클라우드 구축 및 운영**: GCP에 처음 구축하고 AWS로 옮겨 운영 환경까지 배포했습니다. 서버를 개발·검증·운영으로 나눠 고객에게 영향 없이 배포하게 했습니다.
- **앱 출시**: Vision Pro 앱은 App Store, Galaxy XR 앱은 Google Play에 출시했습니다.

## 대표 프로젝트: ViewR

웹과 PC에서 만든 3D 모델을 XR에서 여러 사람이 함께 검토하는 협업 서비스입니다. 구조 설계를 주도하고, 엔진부터 서버, 앱 출시까지 맡았습니다.

`2025.02–2026.12` · 비욘드알 · 개발 3명, 디자인 2명 · 코드 비공개 · [App Store](https://apps.apple.com/us/app/view-r/id6754581101) · [Google Play](https://play.google.com/store/apps/details?id=co.byondr.viewrapp)

| 분야 | 한 일 | 결과 |
| --- | --- | --- |
| **크로스 플랫폼 3D 엔진과 앱** | 웹·PC·XR 앱이 엔진 하나를 함께 쓰는 구조 설계, Vision Pro 앱을 첫 프로토타입부터 개발 | 한 번 만든 기능을 모든 앱에서 사용, 다시 빌드하는 시간 21분 40초 → 1분 36초 |
| **백엔드와 클라우드 인프라** | API 서버와 DB 설계·개발, 무거운 3D 변환을 별도 서버로 분리, GCP 구축 후 AWS로 이전 | 변환이 몰려도 API가 따로 동작, 앱 재배포 없이 서버만 이전 |
| **AX 개발 체계** | 흩어진 API 규격과 기능 설명을 SSOT로 모으고, 디자인 정책을 AI도 읽는 문서로 정리 | AI로 만든 화면을 다시 고치는 일이 줄었고, 문서는 팀원들이 이어서 최신화 |

기술: Python, FastAPI, PostgreSQL, AWS, GCP, Terraform, Unity, C#, SwiftUI, React

![ViewR API와 DB 설계 개념도](https://sangwoong-portfolio.pages.dev/assets/viewr-api-db-concept-v2.png)

<details>
<summary><b>3D 엔진과 AX 개발 체계 그림 보기</b></summary>

![ViewR 공통 3D 엔진 개념도](https://sangwoong-portfolio.pages.dev/assets/viewr-engine-concept.png)

![ViewR AX 개발 체계 개념도](https://sangwoong-portfolio.pages.dev/assets/viewr-ai-concept.png)

</details>

## 개인 프로젝트: 버스 도착 알림

매일 타는 버스의 도착을 텔레그램으로 알려 주는 서비스입니다. 구현은 AI에 맡기고, 설계·결정·검증·운영은 직접 했습니다. **[코드 보기](https://github.com/sangwoong-kim/bus-alarm)**

![버스 도착 알림 구조](https://sangwoong-portfolio.pages.dev/assets/bus-alarm-concept.png)

| 문제 | 정한 방법 | 코드 |
| --- | --- | --- |
| 버스 정보 API는 하루 호출 한도가 있음 | 같은 정류소 예약을 묶어 한 번만 조회 | [grouper.go](https://github.com/sangwoong-kim/bus-alarm/blob/main/internal/engine/grouper.go) |
| 알림 엔진이 여러 대면 같은 일을 두 번 할 수 있음 | 1분마다 한 대만 작업을 나눠 주도록 잠금 | [scheduler.go](https://github.com/sangwoong-kim/bus-alarm/blob/main/internal/engine/scheduler.go) |
| 같은 버스 알림이 두 번 갈 수 있음 | 예약·날짜·차량이 같으면 한 번만 발송 | [judge.go](https://github.com/sangwoong-kim/bus-alarm/blob/main/internal/engine/judge.go) |
| 텔레그램 발송이 실패할 수 있음 | 간격을 늘려 다시 보내고, 계속 실패하면 따로 모아 관리 화면에서 처리 | [sender.go](https://github.com/sangwoong-kim/bus-alarm/blob/main/internal/engine/sender.go) |
| 고친 내용이 운영 중인 알림을 멈출 수 있음 | 시험 서버에서 사용 시나리오를 통과한 버전만 운영에 배포 | [production.yml](https://github.com/sangwoong-kim/bus-alarm/blob/main/.github/workflows/production.yml) |

기술: Go, Redis Streams, PostgreSQL, React, TypeScript, Docker, GitHub Actions, AWS Lightsail

## 경력

| 회사 | 기간 | 맡은 일 |
| --- | --- | --- |
| 비욘드알 | 2024.12–2026.12 | ViewR 3D 엔진과 백엔드 설계·개발, 클라우드 인프라 구축과 운영 배포, XR 앱 출시 |
| 시크릿타운 | 2021.10–2024.11 | 메타버스 ifland Unity 클라이언트 개발, React Native 앱 화면 개발 |
| 에프엠커뮤니케이션즈 | 2020.11–2021.07 | Unreal 버추얼 프로덕션 콘텐츠 개발 |
| 알마로꼬 | 2019.08–2020.09 | 센서 기반 인터랙티브 전시 콘텐츠 개발 |
| 버전알 | 2018.03–2019.06 | Unity VR·AR 콘텐츠 개발 |

## 기술

| 분류 | 기술 |
| --- | --- |
| 백엔드·데이터 | Python, FastAPI, PostgreSQL, SSE, WebSocket · 개인 프로젝트: Go, Redis |
| 인프라·배포 | AWS(ECS Fargate, EKS, RDS, S3), GCP(Cloud Run, GKE, Cloud SQL), Terraform, Docker |
| 프론트엔드 | React, TypeScript, React Native |
| 3D·XR | Unity, C#, SwiftUI(visionOS), PolySpatial, Unreal Engine |
| AI 개발 | Claude Code, Codex, SSOT 문서와 AI 스킬 제작 |
