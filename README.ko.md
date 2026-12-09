<div align="center">

<img src="./assets/banner.svg" alt="クォン・イゴン / Kwon Leegun" width="100%">

[日本語](./README.md) · [English](./README.en.md) · **한국어**

[![Email](https://img.shields.io/badge/hkys1223%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:hkys1223@gmail.com)
![JLPT](https://img.shields.io/badge/JLPT-N2-E60012?style=flat-square)
![Location](https://img.shields.io/badge/Seoul_→_Kyoto_2027-4285F4?style=flat-square&logo=googlemaps&logoColor=white)

</div>

## 소개

한국과 일본 사이에서 일하는 사람을 위한 도구를 만들고 있습니다.

- 한성대학교 컴퓨터공학과 재학 중
- 2027년부터 교토부립대학 교환학생. 졸업 후 일본 취업을 목표로 하고 있습니다
- AI와 풀스택 개발이 중심입니다
- 일본어 JLPT N2 · English · 한국어(모국어)

일본어를 공부하면서 불편했던 것들(경어 메일, 서로 다른 공휴일, 단어 정리 등)을 그대로 프로젝트로 만들어 왔습니다.

## 프로젝트

<sub>모두 개인 프로젝트입니다.</sub>

<table>
<tr>
<td width="50%" valign="top">
<a href="https://kotona-web.vercel.app"><img src="./assets/kotona.png" alt="KOTONA"></a>
<h3>KOTONA</h3>
비즈니스 일본어 문장에서 경어의 정중도와 돌려 말하는 거절(혼네와 다테마에)을 읽어내고, 답장을 3가지로 제안합니다.
<ul>
<li>AI 판정을 형태소 분석 규칙으로 검사하고 더 엄격한 쪽을 표시. 거절 놓침 0건</li>
<li>라벨을 단 예문 153개와, 규칙 조정에 쓰지 않은 새 문장으로 정확도 확인</li>
<li>테스트: 백엔드 335개, 프론트 188개 + E2E 16개</li>
</ul>
<code>Java</code> <code>Spring Boot</code> <code>Next.js</code> <code>Gemini</code> <code>MySQL</code> <code>Docker</code><br><br>
<a href="https://kotona-web.vercel.app">Demo</a> · <a href="https://github.com/2daKaizen-gun/kotona-web">kotona-web</a> · <sub>백엔드는 비공개</sub>
</td>
<td width="50%" valign="top">
<a href="https://pale-blue-code.vercel.app"><img src="./assets/pale-blue-code.png" alt="Pale Blue Code"></a>
<h3>Pale Blue Code</h3>
NASA TESS 위성의 공개 데이터에서 아직 카탈로그에 없는 외계행성을 찾는 웹 앱입니다.
<ul>
<li>작은 별 328개를 조사해 신호 55건이 모두 관측 장비 노이즈, 후보 0건</li>
<li>별마다 어느 크기의 행성까지 잡을 수 있었는지도 기록</li>
<li>태양계 3D·중력·블랙홀 학습 화면. 테스트 pytest 244 / vitest 250</li>
</ul>
<code>React</code> <code>Three.js</code> <code>GLSL</code> <code>FastAPI</code> <code>Python</code><br><br>
<a href="https://pale-blue-code.vercel.app">Demo</a> · <a href="https://github.com/2daKaizen-gun/pale-blue-code">Repository</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/2daKaizen-gun/sae"><img src="./assets/sae.png" alt="冴え"></a>
<h3>冴え (Sae)</h3>
90초 반응속도 테스트로 그날의 각성도를 0–100으로 기록하는 iOS 앱입니다.
<ul>
<li>화면 그리기 지연이 섞이지 않도록 <code>CADisplayLink</code>와 <code>UITouch.timestamp</code>로 측정</li>
<li>점수는 원래 측정값에서 계산 과정을 따라갈 수 있게 설계</li>
<li>일본어·영어·한국어 지원. 테스트 96개</li>
</ul>
<code>Swift</code> <code>SwiftUI</code> <code>SwiftData</code> <code>HealthKit</code><br><br>
<a href="https://github.com/2daKaizen-gun/sae">Repository</a>
</td>
<td width="50%" valign="top">
<a href="https://jp-kr-schedule-bridge.vercel.app"><img src="./assets/schedule-bridge.png" alt="JP-KR Schedule Bridge"></a>
<h3>JP-KR Schedule Bridge</h3>
한국과 일본의 공휴일을 나란히 보여 주고, Gemini로 비즈니스 메일 초안을 만드는 캘린더입니다.
<ul>
<li>한쪽 나라만 쉬는 날을 강조 표시</li>
<li>메일은 정중·긴급·사과 3가지 톤으로 작성</li>
<li>Lighthouse(데스크톱) 4개 항목 모두 100</li>
</ul>
<code>Next.js</code> <code>TypeScript</code> <code>Gemini</code> <code>Playwright</code><br><br>
<a href="https://jp-kr-schedule-bridge.vercel.app">Demo</a> · <a href="https://github.com/2daKaizen-gun/jp-kr-schedule-bridge">Repository</a>
</td>
</tr>
</table>

**그 밖의 프로젝트**

| | 내용 | Stack |
|---|---|---|
| [SkyWear](https://github.com/2daKaizen-gun/skywear) | 한일 기온 차이로 여행 옷차림을 8단계로 추천하는 Android 앱 | `Kotlin` `Jetpack Compose` `Room` |
| [JP-Dictionary-Bot](https://github.com/2daKaizen-gun/jp-dict-bot) | 단어를 넣으면 JLPT 레벨과 예문을 붙여 Notion에 저장 | `Python` `Streamlit` `Gemini` |
| [survey-auto-summarizer](https://github.com/2daKaizen-gun/survey-auto-summarizer) | 다국어 설문 응답을 Gemini로 요약해 스프레드시트에 다시 기록 | `Python` `Pandas` `Sheets API` |

## 수상

- **2026.11** 기업연계캡스톤디자인 · **인기상** — <sub>BUTILL · 백엔드</sub>
- **2026.09** 공학경진대회 · **참가상 및 입상** — <sub>SafeFam · 프론트엔드</sub>

<sub>수상한 팀 프로젝트는 [yigun03](https://github.com/yigun03)에 정리해 두었습니다.</sub>

## 해결한 문제

<details>
<summary><b>「〜かねる」를 단어가 아니라 문장 형태로 읽기</b> · KOTONA</summary>
<br>

- **문제** 「判断いたしかねます」(아직 판단하기 어렵습니다) 같은 보류 표현까지 규칙이 "거절"(가장 무거운 판정)로 읽고 있었습니다.
- **원인** 「〜かねる」가 붙으면 앞에 무엇이 오든 거절로 셌습니다.
- **해결** 判断·回答·決定 같은 말 뒤의 「〜かねる」는 보류로, 「お引き受けいたしかねます」 같은 형태는 그대로 거절로 나눴습니다.
- **결과** 그 뒤에 새로 쓴 16문장에서도 오경보는 0건이었습니다.

</details>

<details>
<summary><b>고치기 전에, 규칙이 실제로 무엇을 바꾸는지 먼저 재기</b> · KOTONA</summary>
<br>

- **문제** 규칙이 새 문장의 거절을 30~70%밖에 못 잡아서, 규칙 개선을 계속할지 고민했습니다.
- **측정** 라벨 단 153문장에서 AI가 라벨보다 느슨하게 읽은 문장, 그걸 규칙이 잡아 준 문장, 규칙 때문에 더 엄격해진 문장을 세는 테스트를 만들었습니다.
- **결과** AI가 느슨했던 것 2건, 규칙이 잡은 것 1건, 규칙 때문에 엄격해진 것 0건. 지금 모델에서는 규칙을 고쳐도 화면 판정이 거의 안 바뀌어서, 라벨의 원어민 검수를 먼저 하기로 했습니다.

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
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

## 활동

<div align="center">
<img src="./profile-3d-contrib/profile-season-animate.svg" alt="3D contribution calendar" width="100%">
<img src="./github-metrics.svg" alt="GitHub metrics" width="100%">
</div>
