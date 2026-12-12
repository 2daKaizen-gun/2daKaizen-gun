<div align="center">

<img src="./assets/banner.svg" alt="Leegun Kwon" width="100%">

[한국어](./README.md) · [日本語](./README.ja.md) · **English**

[![Email](https://img.shields.io/badge/hkys1223%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:hkys1223@gmail.com)
![JLPT](https://img.shields.io/badge/JLPT-N2-E60012?style=flat-square)
![Location](https://img.shields.io/badge/Seoul_→_Kyoto_2027-4285F4?style=flat-square&logo=googlemaps&logoColor=white)

Computer Engineering · Exchange at Kyoto Prefectural University (2027) · Aiming to work in Japan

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
<b>Looking for planets outside our solar system in NASA space telescope data</b>
<ul>
<li>Looks for the brief dip in starlight when a planet passes in front of its star</li>
<li>328 small stars checked, none of them on the planet candidate list</li>
<li>All 55 suspicious signals turned out to be false ones caused by the telescope itself; 0 new planet candidates</li>
<li>Interactive 3D pages on the solar system, gravity and black holes</li>
</ul>
<code>React</code> <code>Three.js</code> <code>GLSL</code> <code>FastAPI</code> <code>Python</code><br><br>
<a href="https://pale-blue-code.vercel.app">Demo</a> · <a href="https://github.com/2daKaizen-gun/pale-blue-code">Repo</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/2daKaizen-gun/skywear"><img src="./assets/skywear.png" alt="SkyWear"></a>
<h3>SkyWear <sub><code>Solo</code></sub></h3>
<b>Korea–Japan travel weather and outfit app for Android</b>
<ul>
<li>Current weather and 5-day forecast for both cities side by side</li>
<li>8-step outfit suggestion adjusted for feels-like temperature</li>
<li>Daily 08:00 briefing and alerts on 3°C+ temperature changes</li>
</ul>
<code>Kotlin</code> <code>Jetpack Compose</code> <code>Hilt</code> <code>Room</code> <code>WorkManager</code><br><br>
<a href="https://github.com/2daKaizen-gun/skywear">Repo</a>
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
| [冴え (Sae)](https://github.com/2daKaizen-gun/sae) | Reaction-time alertness tracker for iOS | `Swift` `SwiftUI` |
| [JP-Dictionary-Bot](https://github.com/2daKaizen-gun/jp-dict-bot) | Analyzes Japanese words and files them in Notion | `Python` `Streamlit` `Gemini` |
| [survey-auto-summarizer](https://github.com/2daKaizen-gun/survey-auto-summarizer) | Summarizes a multilingual exchange-event survey | `Python` `Gemini` `Sheets API` |

## Awards

| Date | Competition | Result | Project · Role |
|---|---|---|---|
| 2026.11 | Industry-Linked Capstone Design | **Popularity Award** | BUTILL · Backend |
| 2026.09 | Engineering Competition | **Participation Award / Prize** | SafeFam · Frontend |

<sub>Team projects → [@yigun03](https://github.com/yigun03)</sub>

## Courses

<details>
<summary><b>Claude Academy</b> · Claude Code 101 <sub>(2026.12)</sub></summary>
<br>

<a href="https://academy.claude.com/verify/302e240126dacd79324963231cad3fcd"><img src="./assets/badge-claude-code-101.png" alt="Claude Code 101 course completion badge" width="420"></a>

<sub>[Verify](https://academy.claude.com/verify/302e240126dacd79324963231cad3fcd)</sub>

</details>

<details>
<summary><b>Claude Academy</b> · AI Fluency for Builders <sub>(2026.12)</sub></summary>
<br>

<a href="https://academy.claude.com/verify/ed0954fe03ae052426374e0e4daea1b4"><img src="./assets/badge-ai-fluency-for-builders.png" alt="AI Fluency for Builders course completion badge" width="420"></a>

<sub>[Verify](https://academy.claude.com/verify/ed0954fe03ae052426374e0e4daea1b4)</sub>

</details>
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
<summary><b>KOTONA</b> · All users sharing one rate limit</summary>
<br>

- The backend's 20-per-minute per-IP limit applied to everyone at once; one user spamming the button got others a 429
- Cause: every request the backend saw came from the frontend server's IP
- Fix: frontend forwards the real client IP in X-Forwarded-For; backend trusts it only on requests with a valid API key
- Result: per-user limits, and the header can't be spoofed from outside to dodge them

</details>

<details>
<summary><b>KOTONA</b> · Korean and English leaking into Japanese replies</summary>
<br>

- At Gemini thinking level low, replies mixed Korean and English into the Japanese; 2 of every 3 had to be discarded
- Fix: thinking level high
- Side effect: slower responses (20–30 s typical, 79 s observed) against a 90 s timeout
- Follow-up: timeout raised to 110 s (inside the 120 s server limit), waiting message updated to match

</details>

<details>
<summary><b>KOTONA</b> · Deciding whether to keep improving the rules</summary>
<br>

- Rules caught only about half of the refusals in new sentences
- Wrote a test measuring the rules' effect on the final grade (153 sentences)
- Result: of 2 cases the AI under-graded, the rules fixed 1 → little to gain
- Prioritized native-speaker review of the labels over rule changes

</details>

<details>
<summary><b>Pale Blue Code</b> · A noise peak graded as a top candidate</summary>
<br>

- A faint signal (TIC 7318157, BLS power 0.0004) passed all four vetting gates and was graded strong
- Cause: the gates asked "does it look like a planet?" but never "is it a real detection?"
- Fix: a significance check before the gates; SDE couldn't separate single transits from noise, so S/N from between-transit scatter is used
- Threshold 4.0 set from measured values (noise ≤ 3.23, real ≥ 6.00) → the signal is now "not a detection"

</details>

<details>
<summary><b>Pale Blue Code</b> · Search targets that were mostly giants</summary>
<br>

- Of 50 targets picked by brightness, only 16 could reveal a planet-sized object
- Cause: around giant stars a small planet's transit is too shallow to detect
- Fix: target selection for the hunt now favors small stars
- Result: all 50 are planet-size targets; smallest detectable planet went from 7× to 1–2× Earth

</details>

<details>
<summary><b>SkyWear</b> · Forecast dates and times off by 9 hours</summary>
<br>

- The forecast time string from OpenWeatherMap (dt_txt) was used as local time
- Cause: dt_txt is UTC, so in Korea and Japan (UTC+9) the "12:00" slot was really 21:00 and days split at 9 a.m.
- Fix: read the city's UTC offset (city.timezone) and compute local date and time from timestamp + offset (java.time)
- "Today" is now judged in the city's time zone; forecast tests use real UTC timestamps

</details>

<details>
<summary><b>SkyWear</b> · Switching cities quickly showed the wrong city</summary>
<br>

- Switching Osaka → Tokyo → Kyoto quickly, or refreshing while loading, let an older city's result overwrite the screen
- Cause: each fetch launched new coroutines without cancelling the previous ones, so a late old response won
- Fix: keep the in-flight weather and forecast jobs and cancel them before a new fetch
- Also: reset the selected date to "Now" when it's missing from the reloaded forecast, instead of a blank screen

</details>

<details>
<summary><b>JP-KR Schedule Bridge</b> · Holidays classified wrong</summary>
<br>

- Name-based rules marked 노동절 and 제헌절 as working days and observances like 節分 and 七夕 as public holidays
- Also: the same filter logic was copied in three separate places
- Fix: decide from the Google Calendar event description (공휴일/祝日), one shared filter
- Unit tests (vitest) for the classification rules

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
