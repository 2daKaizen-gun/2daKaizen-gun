<div align="center">

<img src="./assets/banner.svg" alt="Leegun Kwon" width="100%">

[한국어](./README.md) · [日本語](./README.ja.md) · **English**

[![Email](https://img.shields.io/badge/hkys1223%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:hkys1223@gmail.com)
![JLPT](https://img.shields.io/badge/JLPT-N2-E60012?style=flat-square)
![Location](https://img.shields.io/badge/Seoul_→_Kyoto_2027-4285F4?style=flat-square&logo=googlemaps&logoColor=white)

CS @ Hansung University · Exchange at Kyoto Prefectural University (2027) · Aiming to work in Japan

</div>

## Projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://kotona-web.vercel.app"><img src="./assets/kotona.png" alt="KOTONA"></a>
<h3>KOTONA <sub><code>Solo</code></sub></h3>
<b>Japanese business email analyzer</b>
<ul>
<li>Detects indirect refusals like 「検討します」</li>
<li>Keigo politeness score, replies in three tones</li>
<li>AI judgement re-checked with morphology-based rules</li>
</ul>
<code>Java</code> <code>Spring Boot</code> <code>Next.js</code> <code>Gemini</code> <code>MySQL</code><br><br>
<a href="https://kotona-web.vercel.app">Demo</a> · <a href="https://github.com/2daKaizen-gun/kotona-web">Frontend</a> · <sub>Backend private</sub>
</td>
<td width="50%" valign="top">
<a href="https://pale-blue-code.vercel.app"><img src="./assets/pale-blue-code.png" alt="Pale Blue Code"></a>
<h3>Pale Blue Code <sub><code>Solo</code></sub></h3>
<b>Exoplanet search on NASA TESS data</b>
<ul>
<li>328 uncatalogued stars searched, all 55 signals identified as noise</li>
<li>Smallest detectable planet size recorded per star</li>
<li>3D simulations of the solar system, gravity and a black hole</li>
</ul>
<code>React</code> <code>Three.js</code> <code>GLSL</code> <code>FastAPI</code> <code>Python</code><br><br>
<a href="https://pale-blue-code.vercel.app">Demo</a> · <a href="https://github.com/2daKaizen-gun/pale-blue-code">Repo</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/2daKaizen-gun/sae"><img src="./assets/sae.png" alt="冴え"></a>
<h3>冴え (Sae) <sub><code>Solo</code></sub></h3>
<b>Reaction-time alertness tracker for iOS</b>
<ul>
<li>90-second reaction test (PVT), daily score 0–100</li>
<li>Millisecond timing with rendering delay excluded</li>
<li>Korean, Japanese and English</li>
</ul>
<code>Swift</code> <code>SwiftUI</code> <code>SwiftData</code> <code>HealthKit</code><br><br>
<a href="https://github.com/2daKaizen-gun/sae">Repo</a>
</td>
<td width="50%" valign="top">
<a href="https://jp-kr-schedule-bridge.vercel.app"><img src="./assets/schedule-bridge.png" alt="JP-KR Schedule Bridge"></a>
<h3>JP-KR Schedule Bridge <sub><code>Solo</code></sub></h3>
<b>Korea–Japan holiday calendar</b>
<ul>
<li>Highlights days off in only one country</li>
<li>Business email drafts from events (Gemini)</li>
<li>Lighthouse desktop: 100 in all four categories</li>
</ul>
<code>Next.js</code> <code>TypeScript</code> <code>Gemini</code> <code>Playwright</code><br><br>
<a href="https://jp-kr-schedule-bridge.vercel.app">Demo</a> · <a href="https://github.com/2daKaizen-gun/jp-kr-schedule-bridge">Repo</a>
</td>
</tr>
</table>

### Other

| Project | Description | Stack |
|---|---|---|
| [SkyWear](https://github.com/2daKaizen-gun/skywear) | Android app suggesting travel outfits from the KR–JP temperature gap | `Kotlin` `Jetpack Compose` |
| [JP-Dictionary-Bot](https://github.com/2daKaizen-gun/jp-dict-bot) | Analyzes Japanese words and files them in Notion | `Python` `Streamlit` `Gemini` |
| [survey-auto-summarizer](https://github.com/2daKaizen-gun/survey-auto-summarizer) | Summarizes a multilingual exchange-event survey | `Python` `Gemini` `Sheets API` |

## Awards

| Date | Competition | Result | Project · Role |
|---|---|---|---|
| 2026.11 | Industry-Linked Capstone Design | **Popularity Award** | BUTILL · Backend |
| 2026.09 | Engineering Competition | **Participation Award / Prize** | SafeFam · Frontend |

<sub>Team projects → [@yigun03](https://github.com/yigun03)</sub>

## Troubleshooting

<details>
<summary><b>KOTONA</b> · Deferrals with 「〜かねる」 misread as refusals</summary>
<br>

- 「判断いたしかねます」 (a deferral) graded as the strongest refusal
- Cause: every 「〜かねる」 treated as a refusal regardless of the word before it
- Fix: split by the preceding word (判断・回答・決定 → deferral, お引き受け → refusal)
- Result: 0 false alarms on 16 new sentences after the fix

</details>

<details>
<summary><b>KOTONA</b> · Deciding whether to keep improving the rules</summary>
<br>

- Rules caught only about half of the refusals in new sentences
- Wrote a test measuring the rules' effect on the final grade (153 sentences)
- Result: of 2 cases the AI under-graded, the rules fixed 1 → little to gain
- Prioritized native-speaker review of the labels over rule changes

</details>

## Tech Stack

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

## Activity

<div align="center">
<img src="./profile-3d-contrib/profile-season-animate.svg" alt="3D contribution calendar" width="100%">
<img src="./github-metrics.svg" alt="GitHub metrics" width="100%">
</div>
