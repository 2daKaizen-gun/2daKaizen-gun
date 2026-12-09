<div align="center">

<img src="./assets/banner.svg" alt="Leegun Kwon" width="100%">

**한국어** · [日本語](./README.ja.md) · [English](./README.en.md)

[![Email](https://img.shields.io/badge/hkys1223%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:hkys1223@gmail.com)
![JLPT](https://img.shields.io/badge/JLPT-N2-E60012?style=flat-square)
![Location](https://img.shields.io/badge/Seoul_→_Kyoto_2027-4285F4?style=flat-square&logo=googlemaps&logoColor=white)

한성대학교 컴퓨터공학과 · 2027 교토부립대학 교환학생 예정 · 일본 취업 준비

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
<li>AI 판정을 형태소 분석 규칙으로 재검증</li>
</ul>
<code>Java</code> <code>Spring Boot</code> <code>Next.js</code> <code>Gemini</code> <code>MySQL</code><br><br>
<a href="https://kotona-web.vercel.app">Demo</a> · <a href="https://github.com/2daKaizen-gun/kotona-web">Frontend</a> · <sub>Backend 비공개</sub>
</td>
<td width="50%" valign="top">
<a href="https://pale-blue-code.vercel.app"><img src="./assets/pale-blue-code.png" alt="Pale Blue Code"></a>
<h3>Pale Blue Code <sub><code>개인</code></sub></h3>
<b>NASA TESS 데이터 기반 외계행성 탐색</b>
<ul>
<li>미등록 별 328개 탐색, 신호 55건 전부 노이즈로 판별</li>
<li>별마다 검출 가능한 최소 행성 크기 기록</li>
<li>태양계·중력·블랙홀 3D 시뮬레이션</li>
</ul>
<code>React</code> <code>Three.js</code> <code>GLSL</code> <code>FastAPI</code> <code>Python</code><br><br>
<a href="https://pale-blue-code.vercel.app">Demo</a> · <a href="https://github.com/2daKaizen-gun/pale-blue-code">Repo</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/2daKaizen-gun/sae"><img src="./assets/sae.png" alt="冴え"></a>
<h3>冴え (Sae) <sub><code>개인</code></sub></h3>
<b>반응속도 기반 각성도 측정 iOS 앱</b>
<ul>
<li>90초 반응속도 테스트(PVT), 0~100점 기록</li>
<li>화면 렌더링 지연을 제외한 ms 단위 측정</li>
<li>한국어·일본어·영어 지원</li>
</ul>
<code>Swift</code> <code>SwiftUI</code> <code>SwiftData</code> <code>HealthKit</code><br><br>
<a href="https://github.com/2daKaizen-gun/sae">Repo</a>
</td>
<td width="50%" valign="top">
<a href="https://jp-kr-schedule-bridge.vercel.app"><img src="./assets/schedule-bridge.png" alt="JP-KR Schedule Bridge"></a>
<h3>JP-KR Schedule Bridge <sub><code>개인</code></sub></h3>
<b>한일 공휴일 비교 캘린더</b>
<ul>
<li>한쪽 나라만 쉬는 날 강조 표시</li>
<li>일정 기반 비즈니스 메일 초안 생성 (Gemini)</li>
<li>Lighthouse 데스크톱 4개 항목 100점</li>
</ul>
<code>Next.js</code> <code>TypeScript</code> <code>Gemini</code> <code>Playwright</code><br><br>
<a href="https://jp-kr-schedule-bridge.vercel.app">Demo</a> · <a href="https://github.com/2daKaizen-gun/jp-kr-schedule-bridge">Repo</a>
</td>
</tr>
</table>

### 기타

| 프로젝트 | 설명 | 스택 |
|---|---|---|
| [SkyWear](https://github.com/2daKaizen-gun/skywear) | 한일 기온 비교 여행 옷차림 추천 Android 앱 | `Kotlin` `Jetpack Compose` |
| [JP-Dictionary-Bot](https://github.com/2daKaizen-gun/jp-dict-bot) | 일본어 단어 분석 후 Notion 자동 정리 | `Python` `Streamlit` `Gemini` |
| [survey-auto-summarizer](https://github.com/2daKaizen-gun/survey-auto-summarizer) | 국제교류 행사 다국어 설문 요약 | `Python` `Gemini` `Sheets API` |

## 수상

| 일자 | 대회 | 결과 | 프로젝트 · 역할 |
|---|---|---|---|
| 2026.11 | 기업연계캡스톤디자인 | **인기상** | BUTILL · 백엔드 |
| 2026.09 | 공학경진대회 | **참가상 및 입상** | SafeFam · 프론트엔드 |

<sub>팀 프로젝트 → [@yigun03](https://github.com/yigun03)</sub>

## 트러블슈팅

<details>
<summary><b>KOTONA</b> · 「〜かねる」 보류 표현 거절 오판정</summary>
<br>

- 「判断いたしかねます」(판단 보류)를 가장 강한 거절로 판정
- 원인: 「〜かねる」 앞 단어와 관계없이 일괄 거절 처리
- 해결: 앞 단어 기준 분리 (判断·回答·決定 → 보류, お引き受け → 거절)
- 결과: 수정 후 신규 문장 16개 오경보 0건

</details>

<details>
<summary><b>KOTONA</b> · 규칙 개선 우선순위 판단</summary>
<br>

- 신규 문장 거절 탐지율이 절반 수준이라 규칙 개선 여부 고민
- 규칙이 최종 판정에 미치는 영향 측정 테스트 작성 (예문 153개)
- 결과: AI 과소 판정 2건 중 규칙 보완 1건 → 규칙 개선 효과 미미
- 규칙 개선 대신 예문 정답 원어민 검수를 우선 진행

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
