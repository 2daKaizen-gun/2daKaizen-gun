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
<li>Spots indirect refusals like 「検討します」</li>
<li>Scores politeness, drafts 3 reply tones</li>
<li>Double-checks the AI with grammar rules</li>
<li>Checked against 153 labeled sentences</li>
</ul>
<code>Java</code> <code>Spring Boot</code> <code>Next.js</code> <code>Gemini</code> <code>MySQL</code><br><br>
<a href="https://kotona-web.vercel.app">Demo</a> · <a href="https://github.com/2daKaizen-gun/kotona-web">Frontend</a> · Backend private
</td>
<td width="50%" valign="top">
<a href="https://pale-blue-code.vercel.app"><img src="./assets/pale-blue-code.png" alt="Pale Blue Code"></a>
<h3>Pale Blue Code <sub><code>Solo</code></sub></h3>
<b>Planet search and space lessons, NASA data</b>
<ul>
<li>Finds planets by brief dips in starlight</li>
<li>328 stars, 55 false signals, 0 candidates</li>
<li>3D solar system, gravity and black hole</li>
<li>391 old rocket bodies around Earth in 3D</li>
</ul>
<code>React</code> <code>Three.js</code> <code>GLSL</code> <code>FastAPI</code> <code>Python</code><br><br>
<a href="https://pale-blue-code.vercel.app">Demo</a> · <a href="https://pale-blue-code.vercel.app/hunt/results">Results</a> · <a href="https://github.com/2daKaizen-gun/pale-blue-code">Repo</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/2daKaizen-gun/skywear"><img src="./assets/skywear.png" alt="SkyWear"></a>
<h3>SkyWear <sub><code>Solo</code></sub></h3>
<b>Korea–Japan travel weather and outfits</b>
<ul>
<li>Two cities: weather now and 5-day forecast</li>
<li>8 outfit levels based on feels-like temp</li>
<li>08:00 briefing, alerts on 3°C+ changes</li>
<li>Korean, Japanese, English and dark mode</li>
</ul>
<code>Kotlin</code> <code>Jetpack Compose</code> <code>Hilt</code> <code>Room</code> <code>WorkManager</code><br><br>
<a href="https://github.com/2daKaizen-gun/skywear">Repo</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/2daKaizen-gun/sae"><img src="./assets/sae.png" alt="Sae"></a>
<h3>冴え (Sae) <sub><code>Solo</code></sub></h3>
<b>Daily alertness tracker for iOS</b>
<ul>
<li>Scores 0–100 from a ~80-second reaction test</li>
<li>Each test adds a star to a constellation</li>
<li>Change one habit, compare with your usual</li>
<li>241 tests, verified on the simulator only</li>
</ul>
<code>Swift</code> <code>SwiftUI</code> <code>SwiftData</code> <code>HealthKit</code> <code>CoreMotion</code><br><br>
<a href="https://github.com/2daKaizen-gun/sae">Repo</a>
</td>
</tr>
</table>

### Other

| Project | Description | Stack |
|---|---|---|
| [JP-KR Schedule Bridge](https://github.com/2daKaizen-gun/jp-kr-schedule-bridge) · [Demo](https://jp-kr-schedule-bridge.vercel.app) | Korea–Japan holiday calendar with email drafts | `Next.js` `TypeScript` `Gemini` |
| [JP-Dictionary-Bot](https://github.com/2daKaizen-gun/jp-dict-bot) | Analyzes Japanese words and files them in Notion | `Python` `Streamlit` `Gemini` |
| [survey-auto-summarizer](https://github.com/2daKaizen-gun/survey-auto-summarizer) | Summarizes a multilingual exchange-event survey | `Python` `Gemini` `Sheets API` |

## Troubleshooting

<details>
<summary><b>KOTONA</b> · "We can't decide yet" misread as a refusal</summary>
<br>

- Problem: 「判断いたしかねます」 ("we can't decide yet") was graded as the strongest kind of refusal
- Cause: any sentence with 「〜かねる」 ("unable to ~") counted as a refusal, whatever came before it
- Fix: look at the word before it. "Unable to judge / answer / decide" is a deferral, "unable to accept" is a refusal
- Result: 0 false warnings on 16 sentences written after the fix

</details>

<details>
<summary><b>KOTONA</b> · One heavy user blocked everyone</summary>
<br>

- Problem: when one person kept pressing Analyze, other users also got "too many requests" (429) errors
- Cause: the backend allows 20 requests a minute per IP address, but every request arrived from the frontend server's single address
- Fix: the frontend passes along the real user's address (X-Forwarded-For), and the backend trusts it only with a valid API key
- Result: each user has their own limit

</details>

<details>
<summary><b>KOTONA</b> · Korean and English mixed into Japanese replies</summary>
<br>

- Problem: AI-written Japanese replies had Korean and English mixed in, and 2 of every 3 had to be thrown away
- Cause: Gemini was set to think only briefly before answering (thinking level low)
- Fix: switched to high, and raised the timeout from 90 to 110 seconds for the slower responses
- Result: replies come out in Japanese only, and the longest response seen (79 seconds) fits within the limit

</details>

<details>
<summary><b>KOTONA</b> · Measuring whether the rules were worth improving</summary>
<br>

- Problem: the rules that back up the AI caught only about half of the refusals in new sentences, so it was unclear whether to keep working on them
- Cause: no one knew how much the rules actually changed the final result
- Fix: wrote a test on 153 sentences that measures how much the rules change the final result
- Result: the AI read 2 refusals too mildly and the rules corrected 1 → a native-speaker check of the labeled answers comes before more rule work

</details>

<details>
<summary><b>Pale Blue Code</b> · A random flicker rated as a strong planet candidate</summary>
<br>

- Problem: one very faint flicker in a star's light passed all 4 checks and was rated a strong planet candidate
- Cause: the checks asked "does it look like a planet?" but never "is it a real signal, not chance?"
- Fix: a new first step measures how clearly the signal stands out from the star's usual flicker. The cutoff of 4.0 came from real data (random flicker 3.23 or less, real signals 6.00 or more)
- Result: that signal is no longer a candidate

</details>

<details>
<summary><b>Pale Blue Code</b> · Most target stars were poor places to find planets</summary>
<br>

- Problem: of 50 stars picked by brightness, only 16 could reveal something as small as a planet
- Cause: most bright stars are very large, so a planet passing in front barely dims them
- Fix: pick small stars first
- Result: by calculation, all 50 can now reveal planet-sized objects. Measured later on the real data of all 328 stars searched, the smallest findable planet was 4.7 times Earth's size at the median star, and 22 stars could have shown an Earth-sized one

</details>

<details>
<summary><b>SkyWear</b> · Forecast times were 9 hours off</summary>
<br>

- Problem: a forecast labeled 12:00 noon was really for 9 p.m.
- Cause: the weather API gives times in UTC, and they were shown as if they were Korean or Japanese time
- Fix: add each city's time difference to get the local date and time. "Today" is also decided by that city's local time
- Result: tests built from real UTC timestamps show the correct local date and time

</details>

<details>
<summary><b>SkyWear</b> · Switching cities quickly showed the wrong weather</summary>
<br>

- Problem: switching Osaka → Tokyo → Kyoto quickly could leave an earlier city's weather on the Kyoto screen
- Cause: earlier requests were not cancelled, so a late old result replaced the newest one
- Fix: cancel any request in progress before asking for a new city
- Result: only the last chosen city's weather is shown

</details>

<details>
<summary><b>冴え (Sae)</b> · The stimulus came in the same rhythm every time</summary>
<br>

- Problem: every test used the same waiting times in the same order, so a user could learn the rhythm and tap early
- Cause: the random seed that sets the waiting times was a constant
- Fix: use a new seed for each test, and save the actual waiting times with the results
- Result: the saved records of two tests run after the fix show different waiting times

</details>

<details>
<summary><b>冴え (Sae)</b> · Test conditions changed with light and dark mode</summary>
<br>

- Problem: in light mode the green stimulus had only 1.74:1 contrast with the idle screen, so it was hard to notice
- Cause: the test screen followed the light/dark setting, so the stimulus contrast changed with it
- Fix: keep the test screen navy in both modes, and make the stimulus a circle that fills with cyan
- Result: contrast went from 1.74:1 to 9.94:1 and is the same in both modes. Not yet checked on a real iPhone display

</details>

<details>
<summary><b>JP-KR Schedule Bridge</b> · Workdays and public holidays mixed up</summary>
<br>

- Problem: Korea's Labor Day and Constitution Day showed as workdays, while Setsubun and Tanabata, which are not days off, showed as holidays
- Cause: the app guessed from the name of the day
- Fix: use the public holiday label that Google Calendar provides, and merge three copies of the same check into one
- Result: holidays and observances are told apart correctly, and the rules are covered by tests

</details>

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
<summary><b>Claude Academy</b> · Claude Code in Action <sub>(2026.12)</sub></summary>
<br>

<a href="https://academy.claude.com/verify/897ece0ecf4352287f5f1e300ae4dd53"><img src="./assets/badge-claude-code-in-action.png" alt="Claude Code in Action course completion badge" width="420"></a>

<sub>[Verify](https://academy.claude.com/verify/897ece0ecf4352287f5f1e300ae4dd53)</sub>

</details>

<details>
<summary><b>Claude Academy</b> · AI Fluency for Builders <sub>(2026.12)</sub></summary>
<br>

<a href="https://academy.claude.com/verify/ed0954fe03ae052426374e0e4daea1b4"><img src="./assets/badge-ai-fluency-for-builders.png" alt="AI Fluency for Builders course completion badge" width="420"></a>

<sub>[Verify](https://academy.claude.com/verify/ed0954fe03ae052426374e0e4daea1b4)</sub>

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
