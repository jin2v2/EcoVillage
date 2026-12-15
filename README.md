<div align="center">

<img src="assets/characters.png" width="270" alt="서로 다른 모자를 쓴 이코빌리지 캐릭터 세 명" />

# 이코빌리지 · EcoVillage

**월급을 받고, 세금을 내고, 내 돈을 어디에 쓸지 결정하는 초등 경제 수업**

**삼성 청년 SW · AI 아카데미(SSAFY) 15기 공통 프로젝트**<br>
2026.07 – 2026.08　·　4인 팀 B201

🏫 **초등학교 5학년 24명과 이틀간 운영**<br>
재참여 의향에 5점 만점을 준 응답은 **24건 중 23건**이었습니다.

[**최상진의 역할**](#개인-기여)　교사 웹 · 학생 앱 · 백엔드

[서비스 소개](#서비스-소개) · [문제 해결](#문제-해결) · [시스템 아키텍처](#시스템-아키텍처) · [기술 스택](#기술-스택) · [팀 구성](#팀-구성) · [회고](#회고와-개선-방향) · [실행과 검증](#실행과-검증)

</div>

## 서비스 소개

**어제 80비빔으로 살 수 있던 간식을 오늘은 왜 살 수 없을까요?** 이코빌리지에서 학생들은 학급 화폐인 ‘비빔’으로 월급을 받습니다. 같은 돈으로 살 수 있는 물건이 어떻게 달라지는지 이틀에 걸쳐 직접 확인합니다.

**월급 수령 → 소비·저축·투자 → 다음 날 가격 비교 → 학급 세금 사용처 투표**

| 학생 태블릿 | 교사 웹 | 교실 공용 화면 |
| --- | --- | --- |
| 월급을 확인하고 소비·저축·투자를 선택합니다. | 급여를 지급하고 상점 가격을 바꿉니다. | [공개 범위](docs/EPHEMERAL_AUTH_STORAGE.md)에 따라 퀴즈 순위와 투표 집계를 공유합니다. |

### 서비스 화면

수업에 사용한 시연 버전의 학생 화면입니다. 첫날 [급여 명세서](student-app/expo/app/paystub.tsx)를 받은 학생이 다음 날 같은 상점에 다시 들렀습니다.

| ① 급여 명세서 | ② 모의 투자 |
| :---: | :---: |
| <a href="assets/readme/paystub.png"><img src="assets/readme/paystub.png" width="425" alt="월급 150비빔과 퀴즈 수당 40비빔에서 세금 19비빔을 뺀 급여 명세서" /></a> | <a href="assets/readme/investment.png"><img src="assets/readme/investment.png" width="425" alt="거북이 상사의 판매량과 반품 건수 등 투자 판단에 사용할 정보를 확인하는 화면" /></a> |
| 월급과 퀴즈 수당을 합친 190비빔에서 세금 19비빔을 뺀 **171비빔**을 받습니다. | 가상 기업의 판매량과 반품 건수를 살펴보고 **투자 여부**를 결정합니다. |
| **③ 첫날의 상점** | **④ 물가가 오른 다음 날** |
| <a href="assets/readme/shop-day1.png"><img src="assets/readme/shop-day1.png" width="425" alt="첫날 45비빔, 80비빔, 40비빔으로 표시된 상점 상품" /></a> | <a href="assets/readme/shop-day2.png"><img src="assets/readme/shop-day2.png" width="425" alt="물가 상승으로 각각 50비빔, 88비빔, 44비빔이 된 상품과 이전 가격" /></a> |
| 가격과 재고를 확인합니다. 가운데 간식의 가격은 **80비빔**입니다. | 같은 간식이 **88비빔**으로 올랐습니다. 기존 가격과 바뀐 가격을 함께 보여 줍니다. |

<details>
<summary><strong>수업 자료와 교사·학생 화면 비교</strong></summary>

<table>
<tr>
<td width="42%" align="center"><a href="assets/readme/inflation.webp"><img width="340" src="assets/readme/inflation.webp" alt="사탕 가격이 100원에서 120원으로 오르는 사례를 설명하는 인플레이션 수업 자료" /></a></td>
<td valign="middle">
<strong>4회차 · 우리 반 상점 운영</strong>
<p>교사가 ‘인플레이션이란?’ 페이지로 넘기면 학생 태블릿에도 같은 장이 뜹니다. 사탕이 100원에서 120원으로 오르면 500원으로 살 수 있는 사탕은 5개에서 4개로 줄어듭니다.</p>
<p>이제 교사가 학급 상점의 가격을 올립니다. 학생은 자신의 잔액과 새 가격을 비교하고, 구매할지 돈을 더 모을지 결정합니다.</p>
</td>
</tr>
</table>

| 수업 흐름 | 교사 웹 | 학생 태블릿 |
| --- | --- | --- |
| **돈을 벌어요** | 학급 화폐와 일자리를 정하고 급여를 지급합니다. | 급여 명세서에서 월급과 세금, 실제로 받은 돈을 비교합니다. |
| **쓰거나 모아요** | 상점의 가격을 조정하고 저축과 모의 투자 활동을 엽니다. | 캐릭터 아이템을 사거나 저축하고, 가상 기업의 소식을 읽고 투자합니다. |
| **함께 결정해요** | 수업 자료를 넘기고 퀴즈와 공동기금 투표를 진행합니다. | 같은 자료를 보며 문제를 풀고, 모인 돈을 어디에 쓸지 투표합니다. |

[학생 지갑](student-app/expo/app/%28tabs%29/wallet.tsx) · [저축](student-app/expo/app/bank.tsx) · [투자 광장](student-app/expo/app/investment.tsx) · [공동기금 투표](student-app/expo/app/meeting.tsx)

</details>

## 개인 기여

교사가 가격을 88비빔으로 올린 순간, 학생이 80비빔으로 보이는 간식을 누르면 어떻게 될까요? 저는 **학생이 새 가격을 확인한 뒤 결제할 수 있도록** 교사 웹과 학생 앱, 백엔드를 연결했습니다.

| 담당 영역 | 직접 구현한 기능 |
| --- | --- |
| [상점과 구매](#1-상점의-모든-가격을-한-번에-바꾸기) | 학급 상품 가격 일괄 변경, 결제 전 가격 확인과 새 가격 안내 |
| [수업 진행](#2-교사와-학생이-같은-수업-자료를-보도록-동기화하기) | 교사가 넘긴 페이지를 학생 태블릿에 동기화 |
| [퀴즈와 캐릭터 상점](#추가-기여) | 난이도별 퀴즈 등록, 아이템 구매와 장착 상태 저장 |

## 문제 해결

### 1. 상점의 모든 가격을 한 번에 바꾸기

기존 교사 웹은 공개 상품마다 **공개 중지 → 가격 수정 → 재공개**를 요청했습니다. 중간에 실패하면 일부 상품만 새 가격으로 바뀌거나 공개가 중지된 채로 남을 수 있었습니다.

[교사 웹](teacher-web/app/page.tsx#L4058-L4093)에서는 인상률을 한 번 보내고, [Spring 서비스](backend/src/main/java/com/b201/ecovillage/store/application/StorePriceInflationService.java)에서는 한 학급의 상품 가격을 한 트랜잭션에서 변경하도록 바꿨습니다. 학생이 이전 가격을 보고 구매를 요청하면 [서버가 상품 버전을 확인해 결제를 중단](backend/src/main/java/com/b201/ecovillage/store/application/StorePurchaseService.java)하고 [앱이 새 가격을 보여 줍니다](student-app/expo/app/%28tabs%29/shop.tsx#L53-L69).

**모의 실험**　공개 상품 14개의 가격을 바꾸는 데 필요한 교사 웹 요청이 **42회에서 1회**로 줄었습니다. 학급 상태 조회와 화면 새로고침은 제외했습니다. 서버는 상품별로 최신 버전을 조회하므로 DB 작업량은 상품 수에 따라 늘어납니다.

<details>
<summary><strong>상품 수별 요청 횟수와 재시도 처리</strong></summary>

변경 전후의 교사 웹 `applyInflation` 함수에 공개 상태의 모의 상품과 인상률 10%를 입력했습니다. 실제 서버 호출을 모의 함수로 대체해 가격 변경 명령을 셌습니다.

| 공개 상품 수 | 변경 전 API 요청 | 변경 후 API 요청 |
| ---: | ---: | ---: |
| 1개 | 3회 | 1회 |
| **14개** | **42회** | **1회** |
| 50개 | 150회 | 1회 |

- **판매 상태 유지** · 새 버전에 구매 가능 여부를 복사하고, 판매가 종료된 상품은 새 버전도 종료 상태로 둡니다. 가격이 상한을 넘으면 정책 상한을 적용합니다.
- **중복 인상 방지** · [교사 웹](teacher-web/app/api.ts#L129-L159)은 네트워크 오류로 자동 재시도할 때 같은 요청 키를 사용합니다. 서버는 학급 상태 버전을 확인한 뒤 같은 키와 내용이면 저장된 결과를 반환하고, 인상률이 달라지면 거절합니다.

</details>

### 2. 교사와 학생이 같은 수업 자료를 보도록 동기화하기

가격이 달라진 이유를 설명할 때 교사와 학생이 서로 다른 장을 보면 수업이 끊깁니다. 기존에는 태블릿이 다음 조회 시점까지 이전 장을 보여 줬습니다.

[교사가 자료를 넘기면](backend/src/main/java/com/b201/ecovillage/quiz/application/ImageLessonService.java#L232-L247) 서버가 WebSocket으로 변경을 알리고, [학생 앱](student-app/expo/src/features/classroom/presentationRealtime.ts)이 현재 장을 다시 조회하도록 바꿨습니다. 같은 이벤트 ID는 한 번만 처리하고, 알림이 누락돼도 [20초마다 현재 장을 확인](student-app/expo/src/features/classroom/ClassroomProvider.tsx#L57-L83)합니다.

**테스트 환경 검증**　교사가 자료를 넘긴 뒤 학생 화면이 바뀌기까지 걸린 시간을 두 번씩 측정했습니다.

| 수업 자료 갱신 방식 | 1회차 | 2회차 |
| --- | ---: | ---: |
| 변경 전 · 주기적으로 조회 | 1,243 ms | 2,510 ms |
| 변경 후 · WebSocket 이벤트 수신 후 조회 | **324 ms** | **303 ms** |

변경 후에는 두 번 모두 약 0.3초가 걸렸습니다. 실제 교실에서는 접속 기기 수와 네트워크 상태에 따라 달라질 수 있습니다.

<details>
<summary><strong>페이지 변경 이벤트와 복구 순서</strong></summary>

1. **교사 웹**이 다음 장을 요청하면 [수업 서비스](backend/src/main/java/com/b201/ecovillage/quiz/application/ImageLessonService.java#L232-L247)가 현재 위치를 변경합니다. 실제로 장이 바뀐 경우에만 활동 ID, 페이지 번호, 전체 장수와 제목을 담은 이벤트를 보냅니다.
2. **학생 앱**은 [현재 수업의 WebSocket 채널](student-app/expo/src/features/classroom/presentationRealtime.ts)을 구독합니다. 변경 신호를 받으면 서버에서 현재 장을 다시 조회하고, 같은 이벤트 ID가 반복되면 건너뜁니다.
3. **이벤트 누락에 대비해** [20초 주기 조회](student-app/expo/src/features/classroom/ClassroomProvider.tsx#L57-L83)도 유지합니다. 복구 신호가 오면 현재 장을 즉시 다시 읽습니다.

</details>

## 시스템 아키텍처

[![교사 웹과 학생 앱이 Caddy를 거쳐 Spring Boot에 연결되고, 서버가 PostgreSQL과 Redis 및 FastAPI를 사용하는 구조](assets/readme/architecture.png)](assets/readme/architecture.png)

교사 웹과 학생 앱은 같은 Spring Boot 서버에 연결됩니다. [급여 지급](backend/src/main/java/com/b201/ecovillage/classroom/application/SalaryPayoutService.java)부터 결제까지 금액을 결정하는 기준은 서버에 두었습니다.

**설계 결정과 이유**

| 상황 | 선택한 방식 | 이유 |
| --- | --- | --- |
| 교사가 학급 물가를 올릴 때 | 가격 변경을 한 트랜잭션으로 처리 | 중간에 실패해도 일부 상품만 새 가격으로 남지 않습니다. |
| 학생이 이전 가격을 보고 구매할 때 | 결제 전에 상품 버전 대조 | 바뀐 가격을 확인한 뒤 구매할 기회를 줍니다. |
| 수업 중 페이지 변경 알림이 누락될 때 | WebSocket 알림과 20초 주기 조회 병행 | 다음 알림을 기다리지 않고 현재 장으로 복귀합니다. |

<details>
<summary><strong>교실 연결과 교사 지원 기능</strong></summary>

- **수업** · 교사와 학생은 [Caddy](deploy/Caddyfile)를 거쳐 Spring Boot에 연결합니다. WebSocket으로 페이지 변경을 알리고, 학생 앱은 HTTP로 현재 수업 자료를 조회합니다.
- **교사 지원** · Spring Boot가 권한과 입력 범위를 확인한 뒤 내부 FastAPI 서비스를 호출합니다. [AI가 만든 퀴즈 초안](ai-service/src/ecovillage_ai/features/quiz_draft.py)은 [교사 검토 화면](teacher-web/app/ai/QuizDraftWorkspace.tsx)을 거칩니다.

[배포 구성](compose.prod.yaml) · [HTTP API](docs/HTTP_API_SPEC.md) · [이벤트 계약](contracts/asyncapi.yaml)

</details>

## 기술 스택

| 영역 | 주요 기술 | 역할 |
| --- | --- | --- |
| 학생 앱 | <img src="assets/readme/reactnative.png" height="22" alt="React Native" /> <img src="assets/readme/expo.png" height="22" alt="Expo" /> | 태블릿 수업 참여, 지갑·상점, 픽셀 캐릭터 표시 |
| 교사 웹 | <img src="assets/readme/nextjs.png" height="22" alt="Next.js 15" /> <img src="assets/readme/typescript.png" height="22" alt="TypeScript" /> | 학급 운영, 수업 진행, 문제은행 관리 |
| 백엔드 | <img src="assets/readme/java.png" height="22" alt="Java 21" /> <img src="assets/readme/spring.png" height="22" alt="Spring Boot 4.1" /> | 권한 검사, 거래 처리, WebSocket 이벤트 발행 |
| 데이터 | <img src="assets/readme/postgresql.png" height="22" alt="PostgreSQL 17" /> <img src="assets/readme/redis.png" height="22" alt="Redis 7.4" /> | 거래 원장과 상품 버전 저장, 실시간 연결 티켓 관리 |
| AI | <img src="assets/readme/fastapi.png" height="22" alt="FastAPI" /> | 학급 경제 지표 해설, 투자 이야기와 퀴즈 초안 생성 |
| 배포 | <img src="assets/readme/docker.png" height="22" alt="Docker" /> <img src="assets/readme/jenkins.png" height="22" alt="Jenkins" /> | 빌드·검증 자동화, EC2에서 서비스 실행 |

## 팀 구성

| 이름 | 역할 | 주요 담당 업무 |
| --- | --- | --- |
| 박수경 | 팀장 · AI | 경제 지표 해석, 교사용 AI 서비스, 학급 운영 시나리오 검증 |
| 허병우 | 백엔드 · 인프라 | 계정·학급 권한, 지갑과 거래 원장, DB와 공통 실행 환경 |
| 신현경 | 프론트엔드 | 교사·학생의 화면 흐름, 태블릿 UI 설계와 클라이언트 구현 |
| **최상진** | **학생 앱 · 교사 웹 · 백엔드** | **수업 동기화, 퀴즈 등록, 가격 일괄 인상, 캐릭터 구매·장착** |

[팀 업무 분담과 협업 방식](docs/TEAM_SCHEDULE_AND_WORKFLOW.md)

### 추가 기여

<details>
<summary><strong>수업 자료 40장 · 퀴즈 30문항 · 캐릭터 상점</strong></summary>

| 맡은 영역 | 구현 내용 |
| --- | --- |
| [교사 수업 진행](teacher-web/app/lesson/LessonSequencePanel.tsx) | [경제 수업 자료 40장](teacher-web/public/lessons/manifest.json)을 회차별로 정리하고, 선택한 회차의 자료를 앞뒤로 넘기거나 수업을 종료하는 기능을 구현했습니다. |
| [난이도별 퀴즈](teacher-web/app/quiz/EconomyQuizDifficultyPanel.tsx) | [고정 문항 30개](teacher-web/app/quiz/economyQuizBank.ts)를 세 난이도로 나눴습니다. 교사가 선택한 난이도의 10문항을 미리 보고 학급 문제은행에 등록하도록 했습니다. |
| [학생 구매](student-app/expo/src/features/store/api.ts) · [장비 저장](backend/src/main/java/com/b201/ecovillage/character/application/StudentCharacterProfileService.java) | 구매 성공 시 지갑·상점·보유 목록을 갱신하고, 잔액 부족과 품절을 구분해 안내했습니다. 서버에는 여러 부위의 장착 상태를 한 번에 교체하는 API를 추가했습니다. |

</details>

<details>
<summary><strong>배낭을 착용했는데 끈이 사라지는 문제</strong></summary>

배낭을 등 뒤에 그렸더니 어깨끈이 거의 보이지 않았습니다. [배낭 이미지](student-app/expo/assets/character/items/back/back_backpack.png)에는 정면에서 보이는 끈만 들어 있었습니다. 원본을 [기본 몸체](student-app/expo/assets/character/base/base_default.png)와 겹쳐 보니 끈의 불투명 픽셀 284개 중 266개가 가려졌습니다.

[![배낭 끈 원본, 몸 뒤에 그려 가려진 경우, 노란 후드 위에 그려 양쪽 끈이 보이는 경우](assets/readme/layers.png)](assets/readme/layers.png)

웹과 Expo에서 같은 [64×64 좌표](student-app/expo/src/features/character/core/canvas.ts)와 [합성 순서](student-app/expo/src/features/character/core/composition.ts)를 사용하도록 통일했습니다. [상품별 표시 규칙](student-app/expo/src/features/character/core/items.ts)에서 배낭 끈은 옷 위에, 날개와 꼬리는 몸 뒤에 배치했습니다.

[상점 착용 미리보기 시안](assets/shop.webp) · [캐릭터 이미지 규격](docs/design/CHARACTER_ASSET_SPEC.md) · [장비 저장 테스트](backend/src/test/java/com/b201/ecovillage/character/application/StudentCharacterProfileEquipmentTest.java)

</details>

## 회고와 개선 방향

수업 후 설문에서 활동의 재미를 묻는 문항에 대한 응답은 24건 모두 5점이었습니다. 한편 계산 결과를 이해하기 어렵다는 답도 2건 있었습니다. 즐거웠다는 응답만으로는 학생들이 실수령액을 직접 계산할 수 있는지 알기 어려웠습니다.

다음 수업에서는 학생이 월급에서 세금을 뺀 금액을 먼저 계산한 뒤 명세서와 비교하도록 하고 싶습니다. 수업 전후에 비슷한 문제를 풀어 보면 학생들이 어느 단계에서 어려움을 겪는지 더 정확히 알 수 있습니다.

## 실행과 검증

[학생 앱](student-app/expo/README.md) · [교사 웹](teacher-web/README.md) · [백엔드](backend/README.md) · [AI 서비스](ai-service/README.md) · [로컬 실행 환경](compose.yaml)

**코드 둘러보기**　[학생 화면](student-app/expo/app/) · [교사 수업 진행](teacher-web/app/) · [상점과 결제](backend/src/main/java/com/b201/ecovillage/store/) · [수업 이벤트](contracts/asyncapi.yaml)

<details>
<summary>학생 앱과 캐릭터 이미지, API 계약 검사하기</summary>

Node.js 24에서 저장소 루트를 기준으로 실행합니다. 아래 검사는 교실 계정이나 실행 중인 서버 없이 진행할 수 있습니다.

```bash
npm ci --prefix student-app/expo --ignore-scripts
npm --prefix student-app/expo run typecheck
node scripts/character/sync-assets.js --check
node scripts/character/check-assets.js
node scripts/validate-contract-coverage.mjs
node scripts/validate-api-schema-consistency.mjs
```

캐릭터 검사는 웹과 Expo의 이미지 파일이 일치하는지, 크기·색상·경계가 규격에 맞는지 확인합니다. 계약 검사는 API 식별자와 문서 간 일관성을 확인합니다.

</details>

공개 저장소에는 학급과 계정 데이터 복원용 SQL을 포함하지 않았습니다. 새 개발 DB는 [Flyway 마이그레이션](backend/src/main/resources/db/migration/)으로 준비합니다.
