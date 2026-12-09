<div align="center">

<img src="./assets/banner.svg" alt="クォン・イゴン / Kwon Leegun" width="100%">

[日本語](./README.md) · **English** · [한국어](./README.ko.md)

[![Email](https://img.shields.io/badge/hkys1223%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:hkys1223@gmail.com)
![JLPT](https://img.shields.io/badge/JLPT-N2-E60012?style=flat-square)
![Location](https://img.shields.io/badge/Seoul_→_Kyoto_2027-4285F4?style=flat-square&logo=googlemaps&logoColor=white)

</div>

## About

I build tools for people working between Korea and Japan.

- CS student at Hansung University, Seoul
- Exchange student at Kyoto Prefectural University from 2027, planning to work in Japan after graduating
- Mainly AI and full-stack development
- Japanese (JLPT N2) · English · Korean (native)

Most of these projects started from small problems I ran into while learning Japanese: keigo emails, holidays that don't line up, keeping vocabulary notes.

## Projects

<sub>All solo projects.</sub>

<table>
<tr>
<td width="50%" valign="top">
<a href="https://kotona-web.vercel.app"><img src="./assets/kotona.png" alt="KOTONA"></a>
<h3>KOTONA</h3>
Reads politeness and indirect refusals (honne and tatemae) in Japanese business messages and suggests three replies.
<ul>
<li>Checks the AI's grade with morphology-based rules and shows the stricter one: 0 missed refusals</li>
<li>Measured on 153 labelled sentences and on new sentences the rules were not tuned on</li>
<li>Tests: 335 backend, 188 frontend + 16 E2E</li>
</ul>
<code>Java</code> <code>Spring Boot</code> <code>Next.js</code> <code>Gemini</code> <code>MySQL</code> <code>Docker</code><br><br>
<a href="https://kotona-web.vercel.app">Demo</a> · <a href="https://github.com/2daKaizen-gun/kotona-web">kotona-web</a> · <sub>backend is private</sub>
</td>
<td width="50%" valign="top">
<a href="https://pale-blue-code.vercel.app"><img src="./assets/pale-blue-code.png" alt="Pale Blue Code"></a>
<h3>Pale Blue Code</h3>
A web app that searches NASA TESS data for exoplanets not in any catalog yet.
<ul>
<li>Searched 328 small stars: 55 signals, all instrument noise, 0 candidates</li>
<li>Records the smallest planet each star could have revealed</li>
<li>Learning pages for the solar system, gravity and black holes. pytest 244 / vitest 250</li>
</ul>
<code>React</code> <code>Three.js</code> <code>GLSL</code> <code>FastAPI</code> <code>Python</code><br><br>
<a href="https://pale-blue-code.vercel.app">Demo</a> · <a href="https://github.com/2daKaizen-gun/pale-blue-code">Repository</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/2daKaizen-gun/sae"><img src="./assets/sae.png" alt="冴え"></a>
<h3>冴え (Sae)</h3>
An iOS app that turns a 90-second reaction-time test into a daily alertness score from 0 to 100.
<ul>
<li>Timed with <code>CADisplayLink</code> and <code>UITouch.timestamp</code> so drawing delay doesn't leak into reaction time</li>
<li>Every point of the score can be traced back to the raw measurements</li>
<li>Japanese, English and Korean. 96 tests</li>
</ul>
<code>Swift</code> <code>SwiftUI</code> <code>SwiftData</code> <code>HealthKit</code><br><br>
<a href="https://github.com/2daKaizen-gun/sae">Repository</a>
</td>
<td width="50%" valign="top">
<a href="https://jp-kr-schedule-bridge.vercel.app"><img src="./assets/schedule-bridge.png" alt="JP-KR Schedule Bridge"></a>
<h3>JP-KR Schedule Bridge</h3>
A calendar that shows Korean and Japanese holidays side by side and drafts business emails with Gemini.
<ul>
<li>Highlights days that are a holiday in only one country</li>
<li>Emails in three tones: formal, urgent, apology</li>
<li>Lighthouse (desktop): 100 in all four categories</li>
</ul>
<code>Next.js</code> <code>TypeScript</code> <code>Gemini</code> <code>Playwright</code><br><br>
<a href="https://jp-kr-schedule-bridge.vercel.app">Demo</a> · <a href="https://github.com/2daKaizen-gun/jp-kr-schedule-bridge">Repository</a>
</td>
</tr>
</table>

**Other**

| | What | Stack |
|---|---|---|
| [SkyWear](https://github.com/2daKaizen-gun/skywear) | Android app that suggests travel outfits in 8 steps from the KR–JP temperature gap | `Kotlin` `Jetpack Compose` `Room` |
| [JP-Dictionary-Bot](https://github.com/2daKaizen-gun/jp-dict-bot) | Saves Japanese words to Notion with JLPT level and examples | `Python` `Streamlit` `Gemini` |
| [survey-auto-summarizer](https://github.com/2daKaizen-gun/survey-auto-summarizer) | Summarizes multilingual survey answers with Gemini and writes them back to Sheets | `Python` `Pandas` `Sheets API` |

## Awards

- **2026.11** Industry-Linked Capstone Design · **Popularity Award** — <sub>BUTILL · Backend</sub>
- **2026.09** Engineering Competition · **Participation Award / Prize** — <sub>SafeFam · Frontend</sub>

<sub>The award-winning team projects are on [yigun03](https://github.com/yigun03).</sub>

## Problems I solved

<details>
<summary><b>Reading 「〜かねる」 by the phrase, not the word</b> · KOTONA</summary>
<br>

- **Problem** The rules graded deferrals like 「判断いたしかねます」 ("I can't decide yet") as refusals, the most severe grade.
- **Cause** Any 「〜かねる」 counted as a refusal, whatever came before it.
- **Fix** After words like 判断, 回答 or 決定 it now counts as a deferral; forms like 「お引き受けいたしかねます」 stay refusals.
- **Result** No false alarms on the 16 new sentences written afterwards.

</details>

<details>
<summary><b>Measuring what the rules actually change before improving them</b> · KOTONA</summary>
<br>

- **Problem** The rules caught only 30–70% of refusals in new sentences, and I wasn't sure whether to keep improving them.
- **Measure** A test over 153 labelled sentences that counts where the AI was too lenient, where the rules caught it, and where the rules made the grade too strict.
- **Result** AI too lenient: 2. Caught by the rules: 1. Made too strict by the rules: 0. With the current model, better rules would barely change what users see, so native-speaker review of the labels comes first.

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
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

## Activity

<div align="center">
<img src="./profile-3d-contrib/profile-season-animate.svg" alt="3D contribution calendar" width="100%">
<img src="./github-metrics.svg" alt="GitHub metrics" width="100%">
</div>
