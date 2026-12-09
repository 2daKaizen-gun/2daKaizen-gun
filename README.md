<div align="center">

<img src="./assets/banner.svg" alt="권이건 / Kwon Leegun" width="100%">

**한국어** · [日本語](./README.ja.md) · [English](./README.en.md)

[![Email](https://img.shields.io/badge/hkys1223%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:hkys1223@gmail.com)
![JLPT](https://img.shields.io/badge/JLPT-N2-E60012?style=flat-square)
![Location](https://img.shields.io/badge/Seoul_→_Kyoto_2027-4285F4?style=flat-square&logo=googlemaps&logoColor=white)

</div>

## 소개

안녕하세요, 한성대학교 컴퓨터공학과에 다니고 있는 권이건입니다.

2027년에 교토부립대학으로 교환학생을 가고, 졸업하면 일본에서 일하려고 준비하고 있어요.
일본어(JLPT N2)를 공부하면서 경어 메일 쓰기, 두 나라 공휴일 맞추기, 단어 정리 같은 게 계속 불편했는데, 그런 걸 하나씩 직접 만들어 보면서 여기까지 왔습니다.
주로 AI를 붙인 웹 서비스와 백엔드를 만들고, 필요하면 iOS나 Android 앱도 만듭니다.

## 만든 것

<sub>아래 프로젝트는 모두 혼자 만들었습니다.</sub>

<table>
<tr>
<td width="50%" valign="top">
<a href="https://kotona-web.vercel.app"><img src="./assets/kotona.png" alt="KOTONA"></a>
<h3>KOTONA</h3>
일본어 비즈니스 메일에서 "검토하겠습니다"처럼 돌려 말하는 거절을 찾아 주고, 경어가 얼마나 정중한지 점수로 보여 주는 서비스예요. 답장도 세 가지 톤으로 써 줍니다.
<br><br>
AI가 판단한 걸 형태소 분석 규칙으로 한 번 더 확인하고, 둘 중 더 조심스러운 쪽을 보여 줘요. 예문 153개로 계속 맞춰 보는 중입니다.
<br><br>
<code>Java</code> <code>Spring Boot</code> <code>Next.js</code> <code>Gemini</code> <code>MySQL</code><br><br>
<a href="https://kotona-web.vercel.app">데모</a> · <a href="https://github.com/2daKaizen-gun/kotona-web">프론트엔드</a> · <sub>백엔드는 비공개</sub>
</td>
<td width="50%" valign="top">
<a href="https://pale-blue-code.vercel.app"><img src="./assets/pale-blue-code.png" alt="Pale Blue Code"></a>
<h3>Pale Blue Code</h3>
어릴 때 꿈이 우주과학자였어서 만든 프로젝트예요. NASA TESS 위성 데이터에서 아직 아무도 등록하지 않은 외계행성을 찾아봤습니다.
<br><br>
별 328개를 뒤졌고, 결과는 0개였어요. 대신 별마다 어느 크기의 행성까지는 확실히 없다고 말할 수 있는지 기록해 뒀습니다. 태양계, 중력, 블랙홀을 직접 만져 보는 화면도 있어요.
<br><br>
<code>React</code> <code>Three.js</code> <code>GLSL</code> <code>FastAPI</code> <code>Python</code><br><br>
<a href="https://pale-blue-code.vercel.app">데모</a> · <a href="https://github.com/2daKaizen-gun/pale-blue-code">레포</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/2daKaizen-gun/sae"><img src="./assets/sae.png" alt="冴え"></a>
<h3>冴え (사에)</h3>
화면에 신호가 뜨면 누르는 90초짜리 반응속도 테스트로, 오늘 머리가 얼마나 맑은지 0~100점으로 기록하는 iOS 앱이에요.
<br><br>
반응속도는 몇 ms 차이가 중요해서, 화면이 그려지는 지연이 섞이지 않게 측정하는 데 제일 신경 썼습니다. 한국어, 일본어, 영어를 지원해요.
<br><br>
<code>Swift</code> <code>SwiftUI</code> <code>SwiftData</code> <code>HealthKit</code><br><br>
<a href="https://github.com/2daKaizen-gun/sae">레포</a>
</td>
<td width="50%" valign="top">
<a href="https://jp-kr-schedule-bridge.vercel.app"><img src="./assets/schedule-bridge.png" alt="JP-KR Schedule Bridge"></a>
<h3>JP-KR Schedule Bridge</h3>
한국과 일본 공휴일을 나란히 보여 주는 캘린더예요. 상대 나라만 쉬는 날이 바로 보이고, 일정에 맞춘 비즈니스 메일 초안을 Gemini로 만들 수 있어요.
<br><br>
골든위크나 추석처럼 한쪽만 긴 연휴일 때 연락했다가 답장이 안 오는 일을 줄이고 싶어서 만들었습니다.
<br><br>
<code>Next.js</code> <code>TypeScript</code> <code>Gemini</code> <code>Playwright</code><br><br>
<a href="https://jp-kr-schedule-bridge.vercel.app">데모</a> · <a href="https://github.com/2daKaizen-gun/jp-kr-schedule-bridge">레포</a>
</td>
</tr>
</table>

그 밖에 이런 것도 만들었어요.

- [SkyWear](https://github.com/2daKaizen-gun/skywear): 한국과 일본 날씨를 비교해서 여행 갈 때 뭘 입을지 알려 주는 Android 앱 (Kotlin, Jetpack Compose)
- [JP-Dictionary-Bot](https://github.com/2daKaizen-gun/jp-dict-bot): 일본어 단어를 넣으면 뜻, JLPT 레벨, 예문을 붙여서 Notion에 정리해 주는 도구 (Python, Streamlit)
- [survey-auto-summarizer](https://github.com/2daKaizen-gun/survey-auto-summarizer): 학교 국제교류 행사 설문을 Gemini로 요약해 주는 스크립트 (Python)

## 수상

- 2026년 11월, 기업연계캡스톤디자인 **인기상** (BUTILL, 백엔드 담당)
- 2026년 9월, 공학경진대회 **참가상 및 입상** (SafeFam, 프론트엔드 담당)

팀으로 만든 프로젝트는 [yigun03](https://github.com/yigun03) 계정에 있어요.

## 만들면서 고민했던 것

<details>
<summary><b>KOTONA: 「〜かねる」를 무조건 거절로 읽던 문제</b></summary>
<br>

「判断いたしかねます」는 "아직 판단하기 어렵다"는 보류에 가까운데, 규칙이 「〜かねる」만 보고 가장 강한 거절로 판정하고 있었어요.
그래서 앞에 오는 말을 보도록 바꿨습니다. 判断, 回答, 決定 같은 말 뒤에 오면 보류로, 「お引き受けいたしかねます」처럼 부탁을 거절하는 형태는 그대로 거절로 봐요.
고친 뒤에 새로 쓴 문장 16개로 다시 확인했을 때 잘못 경고한 건 없었습니다.

</details>

<details>
<summary><b>KOTONA: 규칙을 더 고칠지, 먼저 재 보고 정하기</b></summary>
<br>

규칙이 처음 보는 문장의 거절을 절반 정도밖에 못 잡아서, 규칙을 계속 손볼지 고민했어요.
그 전에 규칙이 실제로 화면 결과를 얼마나 바꾸는지부터 세어 봤습니다. 예문 153개 중에 AI가 너무 느슨하게 본 게 2개, 그중 규칙이 잡아 준 게 1개였어요.
지금 AI 성능에서는 규칙을 더 다듬어도 사용자가 보는 결과는 거의 안 바뀐다는 뜻이라, 규칙보다 예문 정답을 일본어 원어민에게 검수받는 걸 먼저 하기로 했습니다.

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
