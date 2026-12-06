<div align="center">

<img src="assets/characters.png" width="270" alt="이코빌리지 · EcoVillage" />

<h1>이코빌리지 · EcoVillage</h1>

<h3>학급에서 월급을 받고, 저축하고, 내 캐릭터를 꾸미는 경제 교실</h3>


교사는 학급의 화폐와 일자리를 정하고, 학생은 태블릿으로 번 돈의 쓰임을 선택합니다.


<p><strong>SSAFY 15기 공통 프로젝트 · B201</strong></p>

<p><img alt="Expo" src="https://img.shields.io/badge/Expo-151A24?style=flat-square" /> <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square" /> <img alt="Spring Boot" src="https://img.shields.io/badge/Spring_Boot-498242?style=flat-square" /> <img alt="WebSocket" src="https://img.shields.io/badge/WebSocket-444B56?style=flat-square" /></p>

[프로젝트 소개](#1-프로젝트-소개) · [팀원 구성](#2-팀원-구성) · [서비스 화면](#3-서비스-화면) · [시스템 설계](#4-시스템-설계) · [개인 기여](#5-개인-기여) · [개발 안내](#6-개발-안내)

</div>

---

## 1. 프로젝트 소개

월급을 받는 날, 학생에게는 두 가지 선택이 생깁니다. 모자를 사서 바로 캐릭터에 씌울 수도 있고, 다음 활동을 위해 돈을 남길 수도 있습니다. 이코빌리지는 **소득과 소비의 결과를 같은 교실에서 다시 경험하게 하는** 초등 경제교육 서비스입니다.

| 교사 | 학생 | 교실 전체 |
| --- | --- | --- |
| 학급 화폐와 활동을 설정하고 상품·수업 자료를 준비합니다. | 자기 지갑에서 급여와 잔액을 확인하고 구매·저축·투자에 참여합니다. | 같은 자료를 보며 퀴즈에 답하고 공동기금의 사용처를 투표합니다. |

**SSAFY 15기 공통 프로젝트 · 4인 팀**

## 2. 팀원 구성

| 팀원 | 담당 영역 |
| --- | --- |
| **최상진** | 캐릭터 비주얼·에셋 규격, 장비 합성, 상점 구매·장착, 교사와 학생의 수업 자료 동기화 |
| 신현경 | 교사·학생 화면의 사용자 흐름, 태블릿 화면 설계와 클라이언트 구현 |
| 허병우 | Spring Boot 백엔드, 계정·경제교실·권한, DB와 공통 실행 환경 |
| 박수경 | 팀장, 경제지표 해석과 교사용 AI 서비스, 운영 시나리오 검증 |

[팀 업무 분담과 개발 일정](docs/TEAM_SCHEDULE_AND_WORKFLOW.md)

## 3. 서비스 화면

![이코 상점의 모자 상품과 캐릭터 착용 미리보기](assets/shop.webp)

교사가 학급의 상품과 경제 활동을 설정하면 학생은 역할을 맡아 번 돈으로 소비를 경험합니다. 제가 맡은 캐릭터 상점에서는 고른 모자가 내 캐릭터에 어떻게 보일지 확인하고 장착할 수 있습니다.

## 4. 시스템 설계

| 학생의 행동 | 클라이언트와 서버에서 일어나는 일 |
| --- | --- |
| **장착하기** | 학생 앱은 보유 장비의 슬롯을 저장하고 응답을 다시 읽습니다. 상점 미리보기와 실제 캐릭터가 같은 상품 키와 레이어 순서를 공유합니다. [학생 앱](student-app/expo/) · [픽셀 에셋 규격](docs/design/CHARACTER_ASSET_SPEC.md) |
| **다음 장 보기** | 교사 웹에서 현재 자료를 변경하면 서버가 수업 채널로 알립니다. 학생 앱은 신호를 받아 현재 장을 다시 조회합니다. 이미지 파일과 페이지 변경 신호를 분리해 두었습니다. [수업 서비스](backend/src/main/java/com/b201/ecovillage/quiz/application/ImageLessonService.java) |
| **학급 경제 운영** | Spring Boot가 계정과 경제 거래를 처리하고, FastAPI 기반 AI 서비스가 설명과 수업 자료 초안을 제공합니다. [백엔드](backend/) · [AI 서비스](ai-service/) · [API 계약](contracts/) |

## 5. 개인 기여

**최상진 · 학생 앱의 픽셀 캐릭터와 상점, 교사·학생 수업 화면 연동**

### 구현 과정

| 시기 | GitLab에서 확인한 변경 | 원본 커밋 |
| --- | --- | --- |
| 7월 20–21일 | 초기 브랜치에서 학생 시연 UI, 교사의 1인 1역 관리, 상품 이미지 저장 개선 | `a2f3ac5` · `9cdc8c5` |
| 7월 30일–8월 4일 | [픽셀 캐릭터 시제품](spikes/character-pixi/), 상점 연결, Expo에 장비 합성 이식 | `006b0c1` · `8020843` · `88caad6` |
| 8월 5–6일 | 64×64 규격 통일, 가방끈 표시, 장착 일괄 저장, 구매 오류 피드백 | `ea42692` · `5274a73` · `44c7153` · `96aa474` |
| 8월 7일 | [수업 자료 페이지 동기화](student-app/expo/src/features/classroom/presentationRealtime.ts), 난이도별 퀴즈 등록, 상점 가격 변경 처리 | `a02f88c` · `7114282` · `9c85ade` |

### 구매부터 착용까지

| 사용자가 겪는 상황 | 구현한 내용 | 코드 |
| --- | --- | --- |
| 가방 본체는 등 뒤에, 끈은 옷 위에 보여야 합니다. | 착용 부위를 앞·뒤 레이어로 나누고 몸체와 장비를 같은 64×64 좌표에 그렸습니다. 웹과 Expo가 동일한 정렬 함수를 사용합니다. | [레이어 순서](student-app/expo/src/features/character/core/layerOrder.ts) · [합성 함수](student-app/expo/src/features/character/core/composition.ts) |
| 미리보기와 실제 착용 결과가 일치해야 합니다. | 상점과 인벤토리가 같은 상품 키를 사용하도록 연결하고, 여러 부위의 장비를 한 번에 저장하는 API와 구매 실패 안내를 추가했습니다. | [상품 정의](student-app/expo/src/features/character/core/items.ts) · [카탈로그](student-app/expo/src/features/character/core/catalog.ts) |
| 선생님이 자료를 넘기면 학생도 같은 장을 봐야 합니다. | 수업별 활동 채널에 변경 신호를 보내고 학생 앱이 현재 장을 다시 읽도록 했습니다. 연결이 끊기면 기존 폴링이 다음 조회를 이어갑니다. | [수업 실시간 구독](student-app/expo/src/features/classroom/presentationRealtime.ts) |

### 픽셀 캐릭터의 착용 규칙

<p align="center"><img src="assets/outfits.webp" width="620" alt="체형별로 모자와 의상이 맞는지 비교한 프로젝트 디자인 자료" /></p>

초기 시안에서 화면 크기와 장비 조합을 바꿔 가며 겹침을 확인했습니다. 픽셀 경계가 흐려지는 문제는 정수 배율로, 가방끈이 몸 뒤로 사라지는 문제는 앞 레이어로 해결했습니다. 누락된 스프라이트는 상품 키를 남겨 어떤 아이템을 보완해야 하는지 찾을 수 있게 했습니다.

## 6. 개발 안내

학생 앱은 `student-app/expo`에서 Node 24로 의존성을 설치한 뒤 `npm run android`로 시작합니다. 태블릿에서는 API 주소가 개발 PC를 가리켜야 합니다. 교사용 웹과 서버는 각 모듈의 안내에서 설정을 확인할 수 있습니다.

[학생 앱 실행](student-app/expo/README.md) · [교사용 웹](teacher-web/) · [서버 실행](backend/README.md) · [로컬 서비스 구성](compose.yaml)

공개 소스의 기준은 GitLab `master`의 `43cd8699`입니다. 상단 캐릭터는 학생 앱의 원본 스프라이트를 조합했습니다.

교실·계정 데이터 복원용 SQL은 공개판에서 제외했습니다. 새 개발 DB는 백엔드의 Flyway 마이그레이션을 기준으로 준비합니다.
