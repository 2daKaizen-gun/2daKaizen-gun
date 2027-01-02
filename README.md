<div align="center">

<img src="./assets/banner.svg" alt="Leegun Kwon" width="100%">

**한국어** · [日本語](./README.ja.md) · [English](./README.en.md)

[![Email](https://img.shields.io/badge/hkys1223%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:hkys1223@gmail.com)
![JLPT](https://img.shields.io/badge/JLPT-N2-E60012?style=flat-square)
![Location](https://img.shields.io/badge/Seoul_→_Kyoto_2027-4285F4?style=flat-square&logo=googlemaps&logoColor=white)

컴퓨터공학과 · 2027 교토부립대학 교환학생 예정 · 일본 취업 준비

</div>

## 프로젝트

<table>
<tr>
<td width="50%" valign="top">
<a href="https://kotona-web.vercel.app"><img src="./assets/kotona.png" alt="KOTONA"></a>
<h3>KOTONA <sub><code>개인</code></sub></h3>
<b>일본어 비즈니스 메일 분석 서비스</b>
<ul>
<li>「検討します」 같은 돌려 말하는 거절 탐지</li>
<li>경어 정중도 점수화, 3가지 톤 답장 생성</li>
<li>AI 판정을 문법 규칙으로 한 번 더 확인</li>
<li>정답을 단 예문 153개로 정확도 확인</li>
</ul>
<code>Java</code> <code>Spring Boot</code> <code>Next.js</code> <code>Gemini</code> <code>MySQL</code><br><br>
<a href="https://kotona-web.vercel.app">Demo</a> · <a href="https://github.com/2daKaizen-gun/kotona-web">Frontend</a> · Backend 비공개
</td>
<td width="50%" valign="top">
<a href="https://pale-blue-code.vercel.app"><img src="./assets/pale-blue-code.png" alt="Pale Blue Code"></a>
<h3>Pale Blue Code <sub><code>개인</code></sub></h3>
<b>NASA 데이터로 새 행성을 찾고 우주를 배우는 웹 앱</b>
<ul>
<li>별빛이 잠깐 어두워지는 순간으로 행성 탐색</li>
<li>별 328개 조사, 의심 신호 55건은 가짜, 후보 0개</li>
<li>태양계·중력·블랙홀 3D 학습 화면</li>
<li>지구 주변 로켓 잔해 391개의 궤도를 3D로 표시</li>
</ul>
<code>React</code> <code>Three.js</code> <code>GLSL</code> <code>FastAPI</code> <code>Python</code><br><br>
<a href="https://pale-blue-code.vercel.app">Demo</a> · <a href="https://pale-blue-code.vercel.app/hunt/results">조사 결과</a> · <a href="https://github.com/2daKaizen-gun/pale-blue-code">Repo</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/2daKaizen-gun/skywear"><img src="./assets/skywear.png" alt="SkyWear"></a>
<h3>SkyWear <sub><code>개인</code></sub></h3>
<b>한일 여행 날씨 비교·옷차림 추천 앱</b>
<ul>
<li>두 도시의 현재 날씨와 5일 예보 비교</li>
<li>체감온도를 반영한 8단계 옷차림 추천</li>
<li>매일 08:00 브리핑, 3°C 이상 변화 알림</li>
<li>한국어·일본어·영어, 다크 모드 지원</li>
</ul>
<code>Kotlin</code> <code>Jetpack Compose</code> <code>Hilt</code> <code>Room</code> <code>WorkManager</code><br><br>
<a href="https://github.com/2daKaizen-gun/skywear">Repo</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/2daKaizen-gun/sae"><img src="./assets/sae.png" alt="Sae"></a>
<h3>冴え (Sae) <sub><code>개인</code></sub></h3>
<b>반응속도로 재는 각성도 기록 iOS 앱</b>
<ul>
<li>약 80초 반응속도 테스트로 0–100점 기록</li>
<li>측정 한 번이 별 하나, 다 모으면 별자리</li>
<li>습관 하나를 바꾸고 평소 측정과 비교</li>
<li>테스트 241개, 시뮬레이터에서만 검증</li>
</ul>
<code>Swift</code> <code>SwiftUI</code> <code>SwiftData</code> <code>HealthKit</code> <code>CoreMotion</code><br><br>
<a href="https://github.com/2daKaizen-gun/sae">Repo</a>
</td>
</tr>
</table>

### 기타

| 프로젝트 | 설명 | 스택 |
|---|---|---|
| [JP-KR Schedule Bridge](https://github.com/2daKaizen-gun/jp-kr-schedule-bridge) · [Demo](https://jp-kr-schedule-bridge.vercel.app) | 한일 공휴일 비교 캘린더·메일 초안 생성 | `Next.js` `TypeScript` `Gemini` |
| [JP-Dictionary-Bot](https://github.com/2daKaizen-gun/jp-dict-bot) | 일본어 단어 분석 후 Notion 자동 정리 | `Python` `Streamlit` `Gemini` |
| [survey-auto-summarizer](https://github.com/2daKaizen-gun/survey-auto-summarizer) | 국제교류 행사 다국어 설문 요약 | `Python` `Gemini` `Sheets API` |

## 트러블슈팅

<details>
<summary><b>KOTONA</b> · "아직 판단하기 어렵다"를 거절로 잘못 읽음</summary>
<br>

- 문제: 「判断いたしかねます」(아직 판단하기 어렵습니다)를 가장 강한 거절로 판정
- 원인: 「〜かねる」(~하기 어렵다)가 있으면 앞말과 관계없이 모두 거절로 처리
- 해결: 앞말로 구분. "판단·답변·결정하기 어렵다"는 보류, "맡기 어렵다"는 거절
- 결과: 수정 후 새로 쓴 문장 16개에서 잘못된 경고 0건

</details>

<details>
<summary><b>KOTONA</b> · 한 명이 많이 쓰면 모두가 막힘</summary>
<br>

- 문제: 한 명이 분석 버튼을 연달아 누르면 다른 사용자까지 "요청이 너무 많음"(429) 오류 발생
- 원인: 백엔드는 접속 주소(IP)마다 분당 20회로 제한하는데, 모든 요청이 프론트 서버 주소 하나로 도착
- 해결: 프론트가 실제 사용자 주소를 함께 전달(X-Forwarded-For), 백엔드는 API 키가 맞는 요청만 신뢰
- 결과: 사용자마다 따로 제한 적용

</details>

<details>
<summary><b>KOTONA</b> · 일본어 답장에 한국어·영어가 섞임</summary>
<br>

- 문제: AI가 만든 일본어 답장에 한국어와 영어가 섞여, 3개 중 2개를 버려야 하는 상태
- 원인: Gemini를 짧게 생각하고 답하는 설정(thinking level low)으로 사용
- 해결: 더 오래 생각하도록 high로 변경하고 느려진 응답에 맞춰 제한 시간을 90초 → 110초로 늘림
- 결과: 일본어만으로 된 답장 생성, 관측된 가장 긴 응답(79초)도 제한 시간 안에 들어옴

</details>

<details>
<summary><b>KOTONA</b> · 규칙을 더 고칠 가치가 있는지 먼저 측정</summary>
<br>

- 문제: AI를 보조하는 규칙이 처음 보는 문장의 거절을 절반 정도만 찾아내, 계속 고칠지 판단 필요
- 원인: 규칙이 최종 결과를 실제로 얼마나 바꾸는지 모르는 상태
- 해결: 예문 153개로 규칙이 최종 결과를 바꾸는 정도를 측정하는 테스트 작성
- 결과: AI가 거절을 약하게 본 문장 2개 중 규칙이 바로잡은 건 1개 → 규칙 개선보다 예문 정답의 원어민 검수를 우선

</details>

<details>
<summary><b>Pale Blue Code</b> · 우연한 흔들림을 유력한 행성 후보로 판정</summary>
<br>

- 문제: 별빛의 아주 약한 흔들림 하나가 4가지 검사를 모두 통과해 "유력한 행성 후보"로 판정
- 원인: "행성처럼 생긴 신호인가"만 검사하고 "우연이 아닌 진짜 신호인가"는 검사하지 않음
- 해결: 신호가 평소 흔들림보다 얼마나 뚜렷한지 먼저 확인하는 단계 추가. 기준 4.0은 실제 데이터(우연한 흔들림 3.23 이하, 진짜 신호 6.00 이상)로 결정
- 결과: 문제의 신호는 후보에서 제외

</details>

<details>
<summary><b>Pale Blue Code</b> · 행성을 찾기 어려운 별 위주로 조사</summary>
<br>

- 문제: 밝은 순서로 고른 별 50개 중, 행성 크기까지 찾아낼 수 있는 별은 16개뿐
- 원인: 밝은 별은 대부분 아주 큰 별이라, 행성이 앞을 지나도 빛이 거의 줄지 않음
- 해결: 작은 별부터 고르도록 기준 변경
- 결과: 계산상 50개 모두 행성 크기까지 확인 가능. 이후 조사한 328개의 실제 데이터로 재 보니, 찾을 수 있는 가장 작은 행성은 중앙값이 지구의 4.7배. 지구 크기까지 찾을 수 있는 별은 22개

</details>

<details>
<summary><b>SkyWear</b> · 일기예보 시간이 9시간 어긋남</summary>
<br>

- 문제: 낮 12시로 표시된 예보가 실제로는 밤 9시 예보
- 원인: 날씨 API는 세계 표준시(UTC)로 시간을 주는데, 이를 한국·일본 시간으로 그대로 표시
- 해결: 도시별 시차를 더해 현지 날짜와 시간으로 계산. "오늘" 날짜도 그 도시 시간 기준으로 판단
- 결과: 실제 UTC 시각으로 만든 테스트에서 현지 날짜와 시간이 맞게 나오는 것 확인

</details>

<details>
<summary><b>SkyWear</b> · 도시를 빠르게 바꾸면 다른 도시 날씨 표시</summary>
<br>

- 문제: 오사카 → 도쿄 → 교토로 빠르게 바꾸면, 교토 화면에 앞서 고른 도시의 날씨가 표시될 수 있음
- 원인: 이전 도시의 요청을 취소하지 않아, 늦게 도착한 옛 결과가 최신 화면을 덮어씀
- 해결: 새 도시를 요청하기 전에 진행 중인 요청을 취소
- 결과: 마지막에 고른 도시의 날씨만 표시

</details>

<details>
<summary><b>冴え (Sae)</b> · 매번 같은 박자로 나오는 자극</summary>
<br>

- 문제: 테스트를 할 때마다 자극이 똑같은 간격으로 나와, 박자를 외우면 미리 누를 수 있는 상태
- 원인: 간격을 정하는 난수의 시드가 고정값
- 해결: 테스트마다 새 시드를 쓰고, 실제로 쓴 간격을 기록에 함께 저장
- 결과: 수정 후 연속 두 번의 테스트에서 간격이 서로 다른 것을 저장된 기록으로 확인

</details>

<details>
<summary><b>冴え (Sae)</b> · 화면 모드에 따라 달라지는 측정 조건</summary>
<br>

- 문제: 라이트 모드에서 초록 자극과 대기 화면의 밝기 대비가 1.74:1뿐이라 자극이 눈에 잘 띄지 않음
- 원인: 테스트 화면 색이 라이트·다크 설정을 따라가, 설정에 따라 자극의 대비도 달라짐
- 해결: 테스트 화면을 모드와 상관없이 남색으로 고정하고, 자극은 시안색으로 채워지는 원으로 변경
- 결과: 대비 1.74:1 → 9.94:1, 어느 모드에서나 같은 조건으로 측정. 실제 iPhone 화면에서는 아직 미확인

</details>

<details>
<summary><b>JP-KR Schedule Bridge</b> · 평일과 공휴일을 잘못 구분</summary>
<br>

- 문제: 노동절·제헌절은 평일로, 節分(절분)·七夕(칠석) 같은 쉬지 않는 기념일은 공휴일로 표시
- 원인: 날짜 이름만 보고 공휴일인지 추측
- 해결: Google Calendar가 제공하는 공휴일 표시로 판단. 세 곳에 복사돼 있던 판단 코드를 하나로 합침
- 결과: 공휴일과 기념일이 올바르게 구분되고 분류 규칙은 테스트로 확인

</details>

## 수상

| 일자 | 대회 | 결과 | 프로젝트 · 역할 |
|---|---|---|---|
| 2026.11 | 기업연계캡스톤디자인 | **인기상** | BUTILL · 백엔드 |
| 2026.09 | 공학경진대회 | **참가상 및 입상** | SafeFam · 프론트엔드 |

<sub>팀 프로젝트 → [@yigun03](https://github.com/yigun03)</sub>

## 수료

<details>
<summary><b>Claude Academy</b> · Claude Code 101 <sub>(2026.12)</sub></summary>
<br>

<a href="https://academy.claude.com/verify/302e240126dacd79324963231cad3fcd"><img src="./assets/badge-claude-code-101.png" alt="Claude Code 101 수료 배지" width="420"></a>

<sub>[수료 확인](https://academy.claude.com/verify/302e240126dacd79324963231cad3fcd)</sub>

</details>

<details>
<summary><b>Claude Academy</b> · Claude Code in Action <sub>(2026.12)</sub></summary>
<br>

<a href="https://academy.claude.com/verify/897ece0ecf4352287f5f1e300ae4dd53"><img src="./assets/badge-claude-code-in-action.png" alt="Claude Code in Action 수료 배지" width="420"></a>

<sub>[수료 확인](https://academy.claude.com/verify/897ece0ecf4352287f5f1e300ae4dd53)</sub>

</details>

<details>
<summary><b>Claude Academy</b> · AI Fluency for Builders <sub>(2026.12)</sub></summary>
<br>

<a href="https://academy.claude.com/verify/ed0954fe03ae052426374e0e4daea1b4"><img src="./assets/badge-ai-fluency-for-builders.png" alt="AI Fluency for Builders 수료 배지" width="420"></a>

<sub>[수료 확인](https://academy.claude.com/verify/ed0954fe03ae052426374e0e4daea1b4)</sub>

</details>

## 기술 스택

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000?style=flat-square&logo=nextdotjs&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

## 활동

<div align="center">
<img src="./profile-3d-contrib/profile-season-animate.svg" alt="3D contribution calendar" width="100%">
<img src="./github-metrics.svg" alt="GitHub metrics" width="100%">
</div>
