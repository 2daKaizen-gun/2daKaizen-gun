<div align="center">

<img src="./assets/banner.svg" alt="Leegun Kwon" width="100%">

[한국어](./README.md) · **日本語** · [English](./README.en.md)

[![Email](https://img.shields.io/badge/hkys1223%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:hkys1223@gmail.com)
![JLPT](https://img.shields.io/badge/JLPT-N2-E60012?style=flat-square)
![Location](https://img.shields.io/badge/Seoul_→_Kyoto_2027-4285F4?style=flat-square&logo=googlemaps&logoColor=white)

漢城大学 コンピュータ工学科 · 2027 京都府立大学 交換留学予定 · 日本での就職を準備中

</div>

## プロジェクト

<table>
<tr>
<td width="50%" valign="top">
<a href="https://kotona-web.vercel.app"><img src="./assets/kotona.png" alt="KOTONA"></a>
<h3>KOTONA <sub><code>個人開発</code></sub></h3>
<b>ビジネス日本語メール分析サービス</b>
<ul>
<li>「検討します」のような遠回しな断りを検出</li>
<li>敬語の丁寧さを点数化、3つのトーンで返信案を生成</li>
<li>AI の判定を形態素解析ルールで再検証</li>
</ul>
<code>Java</code> <code>Spring Boot</code> <code>Next.js</code> <code>Gemini</code> <code>MySQL</code><br><br>
<a href="https://kotona-web.vercel.app">Demo</a> · <a href="https://github.com/2daKaizen-gun/kotona-web">Frontend</a> · <sub>Backend 非公開</sub>
</td>
<td width="50%" valign="top">
<a href="https://pale-blue-code.vercel.app"><img src="./assets/pale-blue-code.png" alt="Pale Blue Code"></a>
<h3>Pale Blue Code <sub><code>個人開発</code></sub></h3>
<b>NASA TESS データによる系外惑星探索</b>
<ul>
<li>未登録の恒星 328 個を探索、シグナル 55 件をすべてノイズと判定</li>
<li>恒星ごとに検出可能な最小の惑星サイズを記録</li>
<li>太陽系・重力・ブラックホールの 3D シミュレーション</li>
</ul>
<code>React</code> <code>Three.js</code> <code>GLSL</code> <code>FastAPI</code> <code>Python</code><br><br>
<a href="https://pale-blue-code.vercel.app">Demo</a> · <a href="https://github.com/2daKaizen-gun/pale-blue-code">Repo</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/2daKaizen-gun/sae"><img src="./assets/sae.png" alt="冴え"></a>
<h3>冴え (Sae) <sub><code>個人開発</code></sub></h3>
<b>反応時間で覚醒度を測る iOS アプリ</b>
<ul>
<li>90 秒の反応時間テスト（PVT）、0〜100 点で記録</li>
<li>描画の遅れを除いたミリ秒単位の計測</li>
<li>日本語・韓国語・英語に対応</li>
</ul>
<code>Swift</code> <code>SwiftUI</code> <code>SwiftData</code> <code>HealthKit</code><br><br>
<a href="https://github.com/2daKaizen-gun/sae">Repo</a>
</td>
<td width="50%" valign="top">
<a href="https://jp-kr-schedule-bridge.vercel.app"><img src="./assets/schedule-bridge.png" alt="JP-KR Schedule Bridge"></a>
<h3>JP-KR Schedule Bridge <sub><code>個人開発</code></sub></h3>
<b>韓日の祝日比較カレンダー</b>
<ul>
<li>片方の国だけが休みの日をハイライト</li>
<li>予定に合わせたビジネスメールの下書きを生成（Gemini）</li>
<li>Lighthouse デスクトップ 4 項目 100 点</li>
</ul>
<code>Next.js</code> <code>TypeScript</code> <code>Gemini</code> <code>Playwright</code><br><br>
<a href="https://jp-kr-schedule-bridge.vercel.app">Demo</a> · <a href="https://github.com/2daKaizen-gun/jp-kr-schedule-bridge">Repo</a>
</td>
</tr>
</table>

### その他

| プロジェクト | 概要 | 技術 |
|---|---|---|
| [SkyWear](https://github.com/2daKaizen-gun/skywear) | 韓日の気温差から旅行の服装を提案する Android アプリ | `Kotlin` `Jetpack Compose` |
| [JP-Dictionary-Bot](https://github.com/2daKaizen-gun/jp-dict-bot) | 日本語の単語を分析し Notion に自動で整理 | `Python` `Streamlit` `Gemini` |
| [survey-auto-summarizer](https://github.com/2daKaizen-gun/survey-auto-summarizer) | 国際交流イベントの多言語アンケートを要約 | `Python` `Gemini` `Sheets API` |

## 受賞

| 時期 | 大会 | 結果 | プロジェクト · 担当 |
|---|---|---|---|
| 2026.11 | 企業連携キャップストーンデザイン | **人気賞** | BUTILL · バックエンド |
| 2026.09 | 工学コンテスト | **参加賞・入賞** | SafeFam · フロントエンド |

<sub>チームプロジェクト → [@yigun03](https://github.com/yigun03)</sub>

## トラブルシューティング

<details>
<summary><b>KOTONA</b> · 「〜かねる」の保留表現を断りと誤判定</summary>
<br>

- 「判断いたしかねます」（判断の保留）を最も強い断りと判定
- 原因：「〜かねる」の前の語に関係なく、すべて断りとして処理
- 対応：前の語で区別（判断・回答・決定 → 保留、お引き受け → 断り）
- 結果：修正後の新しい 16 文で誤警報 0 件

</details>

<details>
<summary><b>KOTONA</b> · ルール改善の優先度を判断</summary>
<br>

- 新しい文での断りの検出率が半分程度で、ルール改善を続けるか検討
- ルールが最終判定に与える影響を測るテストを作成（例文 153 件）
- 結果：AI の見逃し 2 件のうちルールで補えたのは 1 件 → 改善効果は小さい
- ルール改善より、例文の正解のネイティブチェックを優先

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
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

## アクティビティ

<div align="center">
<img src="./profile-3d-contrib/profile-season-animate.svg" alt="3D contribution calendar" width="100%">
<img src="./github-metrics.svg" alt="GitHub metrics" width="100%">
</div>
