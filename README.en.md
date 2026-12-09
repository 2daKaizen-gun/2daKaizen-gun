<div align="center">

<img src="./assets/banner-en.svg" alt="Kwon Leegun" width="100%">

[한국어](./README.md) · [日本語](./README.ja.md) · **English**

[![Email](https://img.shields.io/badge/hkys1223%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:hkys1223@gmail.com)
![JLPT](https://img.shields.io/badge/JLPT-N2-E60012?style=flat-square)
![Location](https://img.shields.io/badge/Seoul_→_Kyoto_2027-4285F4?style=flat-square&logo=googlemaps&logoColor=white)

</div>

## About

Hi, I'm Kwon Leegun, a computer engineering student at Hansung University in Seoul.

I'm going to Kyoto Prefectural University as an exchange student in 2027, and I want to work in Japan after I graduate.
While learning Japanese (JLPT N2) I kept running into small problems: writing keigo emails, matching holidays between the two countries, keeping my vocabulary notes in order. Most of what's here started as me fixing one of those.
I mostly build web services and backends with AI in them, and iOS or Android apps when a project needs one.

## What I've built

<sub>All of these are solo projects.</sub>

<table>
<tr>
<td width="50%" valign="top">
<a href="https://kotona-web.vercel.app"><img src="./assets/kotona.png" alt="KOTONA"></a>
<h3>KOTONA</h3>
Finds indirect refusals like 「検討します」 ("we'll consider it") in Japanese business emails, scores how polite the keigo is, and writes replies in three tones.
<br><br>
The AI's judgement is double-checked with morphology-based rules, and the more cautious of the two is shown. I'm still checking it against 153 example sentences.
<br><br>
<code>Java</code> <code>Spring Boot</code> <code>Next.js</code> <code>Gemini</code> <code>MySQL</code><br><br>
<a href="https://kotona-web.vercel.app">Demo</a> · <a href="https://github.com/2daKaizen-gun/kotona-web">Frontend</a> · <sub>backend is private</sub>
</td>
<td width="50%" valign="top">
<a href="https://pale-blue-code.vercel.app"><img src="./assets/pale-blue-code.png" alt="Pale Blue Code"></a>
<h3>Pale Blue Code</h3>
I wanted to be a space scientist as a kid, so I built this. It searches NASA TESS data for exoplanets nobody has catalogued yet.
<br><br>
I went through 328 stars and found zero. What I did get is a record of how small a planet each star could rule out. There are also pages where you can play with the solar system, gravity and a black hole.
<br><br>
<code>React</code> <code>Three.js</code> <code>GLSL</code> <code>FastAPI</code> <code>Python</code><br><br>
<a href="https://pale-blue-code.vercel.app">Demo</a> · <a href="https://github.com/2daKaizen-gun/pale-blue-code">Repository</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/2daKaizen-gun/sae"><img src="./assets/sae.png" alt="冴え"></a>
<h3>冴え (Sae)</h3>
An iOS app with a 90-second reaction test (tap when the signal appears) that records how sharp you are today as a score from 0 to 100.
<br><br>
A few milliseconds matter here, so most of my effort went into keeping screen-drawing delay out of the measurement. Korean, Japanese and English.
<br><br>
<code>Swift</code> <code>SwiftUI</code> <code>SwiftData</code> <code>HealthKit</code><br><br>
<a href="https://github.com/2daKaizen-gun/sae">Repository</a>
</td>
<td width="50%" valign="top">
<a href="https://jp-kr-schedule-bridge.vercel.app"><img src="./assets/schedule-bridge.png" alt="JP-KR Schedule Bridge"></a>
<h3>JP-KR Schedule Bridge</h3>
A calendar that shows Korean and Japanese holidays side by side, so you can see when only the other side is off, and drafts business emails for an event with Gemini.
<br><br>
I made it so fewer messages get sent into a long holiday on one side, like Golden Week or Chuseok, and then go unanswered.
<br><br>
<code>Next.js</code> <code>TypeScript</code> <code>Gemini</code> <code>Playwright</code><br><br>
<a href="https://jp-kr-schedule-bridge.vercel.app">Demo</a> · <a href="https://github.com/2daKaizen-gun/jp-kr-schedule-bridge">Repository</a>
</td>
</tr>
</table>

A few smaller ones:

- [SkyWear](https://github.com/2daKaizen-gun/skywear): an Android app that compares the weather in Korea and Japan and tells you what to wear on a trip (Kotlin, Jetpack Compose)
- [JP-Dictionary-Bot](https://github.com/2daKaizen-gun/jp-dict-bot): type a Japanese word and it saves the meaning, JLPT level and an example to Notion (Python, Streamlit)
- [survey-auto-summarizer](https://github.com/2daKaizen-gun/survey-auto-summarizer): summarizes a university exchange event survey with Gemini (Python)

## Awards

- Nov 2026, Industry-Linked Capstone Design, **Popularity Award** (BUTILL, backend)
- Sep 2026, Engineering Competition, **Participation Award / Prize** (SafeFam, frontend)

Team projects are on my other account, [yigun03](https://github.com/yigun03).

## Things I had to think through

<details>
<summary><b>KOTONA: reading every 「〜かねる」 as a refusal</b></summary>
<br>

「判断いたしかねます」 is closer to "I can't decide yet", but the rules saw 「〜かねる」 and graded it as the strongest kind of refusal.
So now they look at the word before it. After 判断, 回答 or 決定 it's a deferral; a form like 「お引き受けいたしかねます」, which turns down a request, is still a refusal.
On 16 new sentences written after the fix, there were no false warnings.

</details>

<details>
<summary><b>KOTONA: measuring before deciding whether to keep fixing the rules</b></summary>
<br>

The rules caught only about half of the refusals in sentences they hadn't seen, and I wasn't sure whether to keep working on them.
First I counted how much the rules actually change what's on screen. Out of 153 sentences, the AI was too lenient on 2, and the rules caught 1 of those.
With the current AI, better rules would barely change what users see, so I decided to get the example answers checked by a native speaker first.

</details>

## Tech stack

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
