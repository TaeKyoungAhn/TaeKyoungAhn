# 안태경 | 산업용 XR 개발자

Unity와 C#으로 산업용 XR 클라이언트와 디지털 트윈을 개발합니다. 비욘드알에서 선임연구원·팀장으로 View R의 Unity 클라이언트를 개발하고, 고객 프로젝트의 요구사항과 구현 일정, 기기 검증을 조율합니다. Notion의 업무 기준을 읽고 MCP로 사내 도구를 호출한 뒤 결과를 검증하는 AI 업무 시스템도 구축했습니다.

![Unity](https://img.shields.io/badge/Unity-222C37?style=flat&logo=unity&logoColor=white) ![C#](https://img.shields.io/badge/C%23-512BD4?style=flat) ![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)  
![Unreal Engine](https://img.shields.io/badge/Unreal_Engine-313131?style=flat&logo=unrealengine&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)

**[포트폴리오 ↗](https://taekyongportfolio.web.app/)** · [LinkedIn](https://www.linkedin.com/in/taek2/) · [노션](https://puzzling-yumberry-9c7.notion.site/18d7192786f245a0935767a6d5005e80) · [기술 블로그](https://tkablog.tistory.com/) · [문의](https://taekyongportfolio.web.app/#contact)

🔷 [대표 프로젝트](#user-content-대표-프로젝트) · 💼 [회사별 경력](#user-content-회사별-경력)  
📂 [프로젝트 상세](#user-content-프로젝트-상세) · 💻 [공개 코드](#user-content-공개-코드)

---

## 핵심 역량

- **산업용 3D 뷰어** — CAD·BIM 모델을 불러오고, 객체 선택과 속성 확인 기능을 구현합니다.
- **실시간 XR 시뮬레이션** — 실물 크기의 공간에서 설계와 조작 흐름을 검토하고, 다중 사용자의 동작과 상태를 동기화합니다.
- **프로젝트 리딩** — 현장 요구사항을 기능별로 정리하고, 구현 일정과 검증 기준을 조율해 기기 테스트와 시연까지 진행합니다.

## 대표 프로젝트

### View R · 산업용 XR 설계 검토

[![View R 공식 제품 데모에서 차량 3D 모델을 검토하는 XR 화면](https://taekyongportfolio.web.app/portfolio-share.jpg)](https://taekyongportfolio.web.app/#viewr)

View R은 설계자가 CAD 파일과 문서를 등록하고, 변환된 3D 모델을 웹과 Apple Vision Pro에서 열어 검토하는 서비스입니다.

- **Unity 클라이언트** — 산업용 3D 모델 로딩, 객체 선택, 속성 패널, 공간 배치, 사용자 세션을 개발했습니다.
- **대형 CAD·BIM 모델 검증** — 객체 누락이나 재질 표시 문제가 발생하면 원본 데이터, 파일 변환 결과, Unity 렌더링을 비교해 원인을 좁혔습니다. 모델을 열 때 형상과 메타데이터 손실, 로딩 지연도 점검했습니다.
- **Apple Vision Pro** — 입력과 화면 배치를 기기에서 테스트하고, TestFlight 배포와 고객 현장 시연에 참여했습니다.

[View R 개발과 검증 과정](https://taekyongportfolio.web.app/#viewr-development)

### 사내 운영 도구와 AI 업무 시스템

- **팀 일정 대시보드** — 팀원별로 확인하던 일정을 한 화면에서 공유하고 관리할 수 있게 개발했습니다.
- **Brand Operations** — 운영 담당자가 랜딩페이지를 관리 화면에서 직접 수정할 수 있게 개발했습니다.
- **Notion · MCP 업무 연동** — Notion에 정리한 업무 기준을 AI가 읽고, MCP로 필요한 도구를 호출한 뒤 완료 기준에 따라 결과를 검증하는 구조를 구축했습니다. 팀 일정 대시보드와 Brand Operations를 이 흐름에 연결했습니다.

[사내 운영 도구](https://taekyongportfolio.web.app/#operations-tools) · [AI 업무 시스템](https://taekyongportfolio.web.app/#ai-system)

## 회사별 경력

- **비욘드알 · 선임연구원 / 팀장**  
  2024.09–현재  
  View R Unity 클라이언트와 XR 설계 검증, 고객 프로젝트 조율, 사내 운영 도구 및 AI 업무 시스템 개발
- **가온그룹 · 매니저**  
  2022.02–2024.05  
  올림픽 AR 내비게이션, 선박 충돌 위험 시각화, 셋톱박스용 멀티플레이
- **유토비즈 · 대리 / 개발팀 리더**  
  2020.05–2022.01  
  다자간 VR 훈련, 스마트팩토리 디지털 트윈, Unity 공통 개발 도구
- **부품디비 · 사원**  
  2018.01–2020.04  
  전력·설비 교육용 VR 시뮬레이션, 장비 연동, WPF 응용 프로그램

## 프로젝트 상세

### 비욘드알

**직접 개발**

- **[운전자 기후 쾌적 시스템 시뮬레이션](https://taekyongportfolio.web.app/#case02)** — 가상 운전석에서 차량 공조 HMI를 조작하고 UI와 시스템 상태 변화를 확인할 수 있도록 Unity와 Apple Vision Pro로 구성했습니다.
- **[XR 기반 인프라·산업 시설 기획 및 검증](https://taekyongportfolio.web.app/#case05)** — BIM·CAD 모델을 실물 크기로 열어 공장 설비 배치, 작업 동선, 터미널 이동 경로와 안내 표지 배치를 검토하는 환경을 개발했습니다.

**프로젝트 PM**

고객 요구사항과 일정, 기기 검증을 조율했습니다. 공개 사례에는 [건설 안전 교육](https://taekyongportfolio.web.app/#case01), [자동차 인포테인먼트 UX 평가](https://taekyongportfolio.web.app/#case03), [차량 HVAC 공기 흐름 AR 시각화](https://taekyongportfolio.web.app/#case04), [승무 공간 휴먼 팩터 평가](https://taekyongportfolio.web.app/#case06), [차량 디스플레이 크기·유형 평가](https://taekyongportfolio.web.app/#case07)가 있습니다.

**조선 설계 프로젝트**

- **[XR 기반 조선 설계 디지털 트윈](https://taekyongportfolio.web.app/#ship) · 2026.06–2026.11** — 선박 설계 데이터를 XR에서 열어 대형 모델의 구조와 부품 배치를 검토하는 작업 흐름을 다뤘습니다.

### 가온그룹

- **[강원 동계 청소년 올림픽 AR 내비게이션](https://taekyongportfolio.web.app/#olympic-ar)** — GPS 위치 보정과 지도 위 경로 표시, AR Foundation 마커·QR 인식, Unity Localization 기반 다국어 안내와 내레이션을 구현했습니다.
- **[Metaview 선박 충돌 위험 시각화](https://taekyongportfolio.web.app/#metaview)** — Android TCP 클라이언트와 실시간 패킷 수신을 구현하고, LiDAR·GPS 데이터를 받아 주변 선박의 상대 위치와 방위, 충돌 위험도를 XR에 표시했습니다.
- **[TV 셋톱박스용 2D 멀티플레이](https://taekyongportfolio.web.app/#set-top-multiplayer)** — Unity와 Mirror로 캐릭터 이동, 애니메이션, 대화, 미니맵, 인벤토리를 구현하고 셋톱박스 최적화와 서버 연동을 문서화했습니다.

### 유토비즈

- **[다자간 VR 팀워크 훈련](https://taekyongportfolio.web.app/#teamwork)** — 참가자 동작과 훈련 이벤트를 동기화하고 최대 8명이 동시에 참여하는 환경을 테스트했습니다. 운영자가 자유 시점, 객체 중심 시점, 참가자 시점을 전환하는 모니터링 화면을 구현했습니다.
- **[스마트팩토리 디지털 트윈](https://taekyongportfolio.web.app/#smart-factory)** — PLC 신호를 소켓으로 수신해 실제 설비 상태와 USB 각인·포장 공정을 Unity 애니메이션으로 시각화했습니다.
- **[Unity 통합 개발 환경](https://taekyongportfolio.web.app/#unity-tools)** — 네트워크, 카메라, 입력과 상호작용을 공통 모듈로 만들고, Inspector에서 프로젝트별 기능과 빌드 설정을 구성할 수 있게 했습니다.
- **기타 VR 실습 프로젝트** — [응급환자 대응](https://taekyongportfolio.web.app/#medical-training), [치료소 개소와 의료장비 설치](https://taekyongportfolio.web.app/#field-clinic-training), [경찰청 VR 교육 콘텐츠](https://taekyongportfolio.web.app/#police-vr-training) 개발에 참여했습니다.

### 부품디비

- **[전기 설비 VR 교육](https://taekyongportfolio.web.app/#power-training)** — 한국전력 연구소 변전기기 점검 시뮬레이터에서 기능 수정, 교육 UI 구현, 훈련 장면 구성을 담당했습니다.
- **[설비 유지보수 훈련](https://taekyongportfolio.web.app/#equipment-training)** — Kinect 동작 인식, 터치 모니터 카메라 조작, 펠티어 장비를 활용한 온도 피드백을 구현했습니다.
- **[응용 프로그램 및 산업용 VR·AR](https://taekyongportfolio.web.app/#audio-demo)** — WPF 기반 차량 스피커 개별 제어와 VR 컨트롤러 데모를 제작했습니다. [발전설비 AR 객체 인식과 변전 교육 콘텐츠 PC 버전](https://taekyongportfolio.web.app/#industrial-training-record) 개발에도 참여했습니다.

## 기술과 개발 도구

| 분야 | 적용 경험 |
| --- | --- |
| Unity · C# | 클라이언트 설계, Unity Editor 도구, Addressables, 공통 기능 모듈화 |
| XR · 3D | Apple Vision Pro, AR Foundation, 공간 UI, CAD·BIM 메시·재질·메타데이터 검증 |
| 실시간 네트워크 | TCP·UDP 소켓, 이벤트 송수신, 동작과 다중 사용자 상태 동기화 |
| 도구 제작과 배포 | Python, PyQt5·PySide6, WPF, JavaScript, Firebase Hosting |
| AI 업무 자동화 | Notion 업무 기준 조회, MCP 도구 연동, 완료 기준 검증 |
| 형상 관리와 협업 | Git·SVN·Bitbucket, GitLab·Redmine 연동 환경 구성, Jira·Confluence 도입 TF 참여 |

## 연구 및 기술 활동

- **[IFC/CAD 변환 검증 시뮬레이터](https://taekyongportfolio.web.app/#verification)** — 원본과 변환 모델을 나란히 열어 부품 누락, 위치·크기 변화, 뒤집힌 면을 확인하는 도구를 개발 중입니다.
- **[실시간 멀티플레이의 3D 인체 관절 데이터 동기화](https://taekyongportfolio.web.app/#joint-sync-paper)** — VR 참가자의 동작을 다른 클라이언트의 아바타에 반영한 구현 경험을 2020년 한국멀티미디어학회 하계 학술발표대회에서 발표했습니다.
- **[GPS 기반 지역 관광 AR 플랫폼](https://taekyongportfolio.web.app/#gps-ar-record)** — GPS 위치 정보와 AR을 연결한 지역 관광 안내 기술입니다. 공개 문헌 번호는 KR20240047598A입니다.
- **[Unity 기본서 작성](https://taekyongportfolio.web.app/#unity-writing)** — Unity 기본 사용법을 정리한 집필 경험입니다.

## 학력 및 졸업 프로젝트

- **한양대학교 ERICA** 제조인공지능학과 석사과정 · 재학 중
- **국립한밭대학교** 정보통신공학과 졸업 · [Kinect 전신 동작으로 조종하는 윙슈트 플라잉 게임](https://taekyongportfolio.web.app/#wingsuit) 제작 · 2017년 10월 국립한밭대학교 졸업작품 전시회 🥈 **은상**
- **충북도립대학교** 컴퓨터정보과 전문학사 · 2010.03–2014.02
- **명신고등학교** 인문계열 졸업 · 2007.03–2010.02

## 공개 코드

| 저장소 | 내용 |
| --- | --- |
| [CerberusSDK](https://github.com/TaeKyoungAhn/CerberusSDK) | Unity 2D·3D 콘텐츠에 재사용할 수 있는 스크립트, 프리팹, 에디터 도구 |
| [Haptic_Control](https://github.com/TaeKyoungAhn/Haptic_Control) | 시리얼 통신으로 햅틱 컨트롤러를 제어하는 C# API |
| [Thumbnail_Project](https://github.com/TaeKyoungAhn/Thumbnail_Project) | Python, PySide6, Pillow로 만든 Windows용 썸네일 제작 도구 |
