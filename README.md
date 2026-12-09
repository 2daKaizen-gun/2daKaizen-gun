<div align="center">

<img src="./assets/banner.svg" alt="クォン・イゴン / Kwon Leegun" width="100%">

**日本語** · [English](./README.en.md) · [한국어](./README.ko.md)

[![Email](https://img.shields.io/badge/hkys1223%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:hkys1223@gmail.com)
![JLPT](https://img.shields.io/badge/JLPT-N2-E60012?style=flat-square)
![Location](https://img.shields.io/badge/Seoul_→_Kyoto_2027-4285F4?style=flat-square&logo=googlemaps&logoColor=white)

</div>

## 自己紹介

韓国と日本のあいだで働く人のためのツールを作っています。

- 漢城大学（ソウル）コンピュータ工学科 在学中
- 2027年から京都府立大学へ交換留学。卒業後は日本で働きたいと考えています
- AI とフルスタック開発が中心です
- 日本語 JLPT N2 ・ English ・ 한국어（母語）

日本語を勉強する中で不便だったこと（敬語のメール、祝日のずれ、単語の整理など）を、そのままプロジェクトにしてきました。

## 制作物

<sub>以下はすべて個人開発です。</sub>

<table>
<tr>
<td width="50%" valign="top">
<a href="https://kotona-web.vercel.app"><img src="./assets/kotona.png" alt="KOTONA"></a>
<h3>KOTONA</h3>
ビジネス日本語の文から敬語の丁寧さと遠回しな断り（本音と建前）を読み取り、返信案を3パターン提案します。
<ul>
<li>AI の判定を形態素解析のルールで検査し、厳しい方を表示。断りの見逃しは 0 件</li>
<li>ラベル付きの例文 153 件と、ルール調整に使っていない新しい文で精度を確認</li>
<li>テスト：バックエンド 335 件、フロント 188 件 + E2E 16 件</li>
</ul>
<code>Java</code> <code>Spring Boot</code> <code>Next.js</code> <code>Gemini</code> <code>MySQL</code> <code>Docker</code><br><br>
<a href="https://kotona-web.vercel.app">Demo</a> · <a href="https://github.com/2daKaizen-gun/kotona-web">kotona-web</a> · <sub>バックエンドは非公開</sub>
</td>
<td width="50%" valign="top">
<a href="https://pale-blue-code.vercel.app"><img src="./assets/pale-blue-code.png" alt="Pale Blue Code"></a>
<h3>Pale Blue Code</h3>
NASA TESS 衛星の公開データから、まだカタログにない系外惑星を探す Web アプリです。
<ul>
<li>小さな恒星 328 個を調べ、シグナル 55 件はすべて観測装置のノイズ、候補は 0 件</li>
<li>恒星ごとにどのサイズの惑星まで検出できたかも記録</li>
<li>太陽系 3D・重力・ブラックホールの学習画面。テスト pytest 244 / vitest 250</li>
</ul>
<code>React</code> <code>Three.js</code> <code>GLSL</code> <code>FastAPI</code> <code>Python</code><br><br>
<a href="https://pale-blue-code.vercel.app">Demo</a> · <a href="https://github.com/2daKaizen-gun/pale-blue-code">Repository</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/2daKaizen-gun/sae"><img src="./assets/sae.png" alt="冴え"></a>
<h3>冴え (Sae)</h3>
90秒の反応時間テストで、その日の頭の冴えを 0–100 で記録する iOS アプリです。
<ul>
<li>描画の遅れが混ざらないよう、<code>CADisplayLink</code> と <code>UITouch.timestamp</code> で計測</li>
<li>スコアは元の測定値から計算をたどれる設計</li>
<li>日本語・英語・韓国語に対応。テスト 96 件</li>
</ul>
<code>Swift</code> <code>SwiftUI</code> <code>SwiftData</code> <code>HealthKit</code><br><br>
<a href="https://github.com/2daKaizen-gun/sae">Repository</a>
</td>
<td width="50%" valign="top">
<a href="https://jp-kr-schedule-bridge.vercel.app"><img src="./assets/schedule-bridge.png" alt="JP-KR Schedule Bridge"></a>
<h3>JP-KR Schedule Bridge</h3>
韓国と日本の祝日を並べて表示し、Gemini でビジネスメールの下書きを作るカレンダーです。
<ul>
<li>片方の国だけが休みの日をハイライト</li>
<li>メールは3つのトーン（丁寧・至急・お詫び）で作成</li>
<li>Lighthouse（デスクトップ）4 項目すべて 100</li>
</ul>
<code>Next.js</code> <code>TypeScript</code> <code>Gemini</code> <code>Playwright</code><br><br>
<a href="https://jp-kr-schedule-bridge.vercel.app">Demo</a> · <a href="https://github.com/2daKaizen-gun/jp-kr-schedule-bridge">Repository</a>
</td>
</tr>
</table>

**その他**

| | 内容 | Stack |
|---|---|---|
| [SkyWear](https://github.com/2daKaizen-gun/skywear) | 韓国と日本の気温差から、旅行の服装を8段階で提案する Android アプリ | `Kotlin` `Jetpack Compose` `Room` |
| [JP-Dictionary-Bot](https://github.com/2daKaizen-gun/jp-dict-bot) | 単語を入れると JLPT レベルや例文を付けて Notion に保存 | `Python` `Streamlit` `Gemini` |
| [survey-auto-summarizer](https://github.com/2daKaizen-gun/survey-auto-summarizer) | 多言語のアンケート回答を Gemini で要約し、スプレッドシートに書き戻す | `Python` `Pandas` `Sheets API` |

## 受賞歴

- **2026.11**　企業連携キャップストーンデザイン（기업연계캡스톤디자인） **人気賞** — <sub>BUTILL ・ バックエンド担当</sub>
- **2026.09**　工学コンテスト（공학경진대회） **参加賞・入賞** — <sub>SafeFam ・ フロントエンド担当</sub>

<sub>受賞したチームプロジェクトは [yigun03](https://github.com/yigun03) にまとめています。</sub>

## 技術的な課題

<details>
<summary><b>「〜かねる」を単語ではなく文の形で読む</b> ・ KOTONA</summary>
<br>

- **問題** 「判断いたしかねます」のような保留の表現まで、ルールが「断り」（いちばん重い判定）と読んでいました。
- **原因** 「〜かねる」が付いていれば、前に何があっても断りとして数えていました。
- **解決** 「判断・回答・決定」などの後の「〜かねる」は保留、「お引き受けいたしかねます」のような形は断りのまま、と前の語で分けました。
- **結果** その後に新しく書いた 16 文でも誤警報は 0 件でした。

</details>

<details>
<summary><b>改善する前に、ルールが実際に何を変えているかを測る</b> ・ KOTONA</summary>
<br>

- **問題** ルールが新しい文の断りを 3〜7 割しか拾えず、ルールの改善を続けるべきか迷っていました。
- **測定** ラベル付きの 153 文で、AI がラベルより甘く読んだ文、それをルールが補った文、ルールのせいで厳しくなった文を数えるテストを作りました。
- **結果** AI が甘く読んだのは 2 件、ルールが補ったのは 1 件、ルールのせいで厳しくなったのは 0 件。今の AI ではルールを直しても画面の判定はほとんど変わらないので、先にラベルのネイティブチェックを進めることにしました。

</details>

## 技術スタック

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

## アクティビティ

<div align="center">
<img src="./profile-3d-contrib/profile-season-animate.svg" alt="3D contribution calendar" width="100%">
<img src="./github-metrics.svg" alt="GitHub metrics" width="100%">
</div>
