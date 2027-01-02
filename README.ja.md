<div align="center">

<img src="./assets/banner.svg" alt="Leegun Kwon" width="100%">

[한국어](./README.md) · **日本語** · [English](./README.en.md)

[![Email](https://img.shields.io/badge/hkys1223%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:hkys1223@gmail.com)
![JLPT](https://img.shields.io/badge/JLPT-N2-E60012?style=flat-square)
![Location](https://img.shields.io/badge/Seoul_→_Kyoto_2027-4285F4?style=flat-square&logo=googlemaps&logoColor=white)

コンピュータ工学科 · 2027 京都府立大学 交換留学予定 · 日本での就職に向けて準備中

</div>

## プロジェクト

<table>
<tr>
<td width="50%" valign="top">
<a href="https://kotona-web.vercel.app"><img src="./assets/kotona.png" alt="KOTONA"></a>
<h3>KOTONA <sub><code>個人開発</code></sub></h3>
<b>ビジネス日本語メール分析サービス</b>
<ul>
<li>「検討します」など遠回しな断りを検出</li>
<li>敬語の丁寧さを採点、返信案を3種類作成</li>
<li>AI の判定を文法ルールで再確認</li>
<li>正解付きの例文 153 件で精度を確認</li>
</ul>
<code>Java</code> <code>Spring Boot</code> <code>Next.js</code> <code>Gemini</code> <code>MySQL</code><br><br>
<a href="https://kotona-web.vercel.app">Demo</a> · <a href="https://github.com/2daKaizen-gun/kotona-web">Frontend</a> · Backend 非公開
</td>
<td width="50%" valign="top">
<a href="https://pale-blue-code.vercel.app"><img src="./assets/pale-blue-code.png" alt="Pale Blue Code"></a>
<h3>Pale Blue Code <sub><code>個人開発</code></sub></h3>
<b>NASA のデータで惑星を探し宇宙を学ぶアプリ</b>
<ul>
<li>星の光が一瞬暗くなる現象から惑星を探索</li>
<li>恒星 328 個を調査、偽信号 55 件、候補 0 個</li>
<li>太陽系・重力・ブラックホールの 3D 教材</li>
<li>地球周辺の古いロケット 391 個を 3D 表示</li>
</ul>
<code>React</code> <code>Three.js</code> <code>GLSL</code> <code>FastAPI</code> <code>Python</code><br><br>
<a href="https://pale-blue-code.vercel.app">Demo</a> · <a href="https://pale-blue-code.vercel.app/hunt/results">調査結果</a> · <a href="https://github.com/2daKaizen-gun/pale-blue-code">Repo</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/2daKaizen-gun/skywear"><img src="./assets/skywear.png" alt="SkyWear"></a>
<h3>SkyWear <sub><code>個人開発</code></sub></h3>
<b>日韓旅行の天気比較・服装提案アプリ</b>
<ul>
<li>2 都市の現在の天気と 5 日間予報を比較</li>
<li>体感温度を反映した 8 段階の服装提案</li>
<li>毎日 08:00 と 3°C 以上の気温変化時に通知</li>
<li>日本語・韓国語・英語、ダークモード対応</li>
</ul>
<code>Kotlin</code> <code>Jetpack Compose</code> <code>Hilt</code> <code>Room</code> <code>WorkManager</code><br><br>
<a href="https://github.com/2daKaizen-gun/skywear">Repo</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/2daKaizen-gun/sae"><img src="./assets/sae.png" alt="Sae"></a>
<h3>冴え (Sae) <sub><code>個人開発</code></sub></h3>
<b>反応時間で毎日の冴えを測る iOS アプリ</b>
<ul>
<li>約 80 秒の反応テストで 0–100 点を記録</li>
<li>測定 1 回で星ひとつ、集めると星座が完成</li>
<li>習慣をひとつ変え、ふだんの測定と比較</li>
<li>テスト 241 件、検証はシミュレータのみ</li>
</ul>
<code>Swift</code> <code>SwiftUI</code> <code>SwiftData</code> <code>HealthKit</code> <code>CoreMotion</code><br><br>
<a href="https://github.com/2daKaizen-gun/sae">Repo</a>
</td>
</tr>
</table>

### その他

| プロジェクト | 概要 | 技術 |
|---|---|---|
| [JP-KR Schedule Bridge](https://github.com/2daKaizen-gun/jp-kr-schedule-bridge) · [Demo](https://jp-kr-schedule-bridge.vercel.app) | 日韓の祝日比較カレンダーとメールの下書き | `Next.js` `TypeScript` `Gemini` |
| [JP-Dictionary-Bot](https://github.com/2daKaizen-gun/jp-dict-bot) | 日本語の単語を分析し Notion に自動で整理 | `Python` `Streamlit` `Gemini` |
| [survey-auto-summarizer](https://github.com/2daKaizen-gun/survey-auto-summarizer) | 国際交流イベントの多言語アンケートを要約 | `Python` `Gemini` `Sheets API` |

## トラブルシューティング

<details>
<summary><b>KOTONA</b> · 「まだ判断できない」を断りと誤って判定</summary>
<br>

- 問題：「判断いたしかねます」（まだ判断できない）を最も強い断りと判定
- 原因：「〜かねる」があれば、前の言葉に関係なくすべて断りとして処理
- 対応：前の言葉で区別。「判断・回答・決定」なら保留、「お引き受け」なら断り
- 結果：修正後に新しく書いた 16 文で、誤った警告は 0 件

</details>

<details>
<summary><b>KOTONA</b> · 一人が使いすぎると全員が使えなくなる</summary>
<br>

- 問題：一人が分析ボタンを連続で押すと、他のユーザーにも「リクエストが多すぎる」（429）エラーが発生
- 原因：バックエンドは接続元（IP）ごとに毎分 20 回に制限しているが、全リクエストがフロントのサーバー 1 か所から届いていた
- 対応：フロントが実際のユーザーの IP も渡し（X-Forwarded-For）、バックエンドは API キーが正しい場合だけ信頼
- 結果：ユーザーごとに別々の制限を適用

</details>

<details>
<summary><b>KOTONA</b> · 日本語の返信に韓国語・英語が混ざる</summary>
<br>

- 問題：AI が作った日本語の返信に韓国語や英語が混ざり、3 件中 2 件を捨てる状態
- 原因：Gemini を短く考えて答える設定（thinking level low）で使っていた
- 対応：より長く考えるよう high に変更し、遅くなった応答に合わせて制限時間を 90 秒 → 110 秒に延長
- 結果：日本語だけの返信を生成、観測された最長の応答（79 秒）も制限時間内に収まる

</details>

<details>
<summary><b>KOTONA</b> · ルールを直す価値があるかを先に測定</summary>
<br>

- 問題：AI を補助するルールが、初めて見る文の断りを半分ほどしか見つけられず、直し続けるか判断が必要
- 原因：ルールが最終結果を実際にどれだけ変えているか分からない状態
- 対応：例文 153 件で、ルールが最終結果を変える度合いを測るテストを作成
- 結果：AI が断りを弱く読んだ文 2 件のうち、ルールが正したのは 1 件 → ルール改善より例文の正解のネイティブチェックを優先

</details>

<details>
<summary><b>Pale Blue Code</b> · 偶然の揺らぎを有力な惑星候補と判定</summary>
<br>

- 問題：星の光のごく弱い揺らぎが 4 つの検査をすべて通過し、「有力な惑星候補」と判定
- 原因：「惑星らしい形の信号か」だけを調べ、「偶然ではない本物の信号か」は調べていなかった
- 対応：信号が普段の揺らぎよりどれだけはっきりしているかを最初に確かめる段階を追加。基準 4.0 は実際のデータ（偶然の揺らぎ 3.23 以下、本物の信号 6.00 以上）から決定
- 結果：問題の信号は候補から除外

</details>

<details>
<summary><b>Pale Blue Code</b> · 調査対象の多くが惑星を見つけにくい星</summary>
<br>

- 問題：明るい順に選んだ恒星 50 個のうち、惑星サイズまで見つけられるものは 16 個だけ
- 原因：明るい星の多くはとても大きな星で、惑星が前を横切っても光がほとんど減らない
- 対応：小さな星から選ぶように基準を変更
- 結果：計算上は 50 個すべてで惑星サイズまで確認可能。その後に調べた 328 個の実際のデータで測ると、見つけられる最小の惑星は中央値で地球の 4.7 倍。地球サイズまで見つけられる星は 22 個

</details>

<details>
<summary><b>SkyWear</b> · 天気予報の時刻が 9 時間ずれる</summary>
<br>

- 問題：昼 12 時と表示された予報が、実際は夜 9 時の予報
- 原因：天気 API は世界標準時（UTC）で時刻を返すのに、韓国・日本の時刻としてそのまま表示
- 対応：都市ごとの時差を足して現地の日付と時刻を計算。「今日」の日付もその都市の時刻で判断
- 結果：実際の UTC 時刻で作ったテストで、現地の日付と時刻が正しく出ることを確認

</details>

<details>
<summary><b>SkyWear</b> · 都市をすばやく切り替えると別の都市の天気を表示</summary>
<br>

- 問題：大阪 → 東京 → 京都とすばやく切り替えると、京都の画面に前の都市の天気が表示されることがある
- 原因：前の都市のリクエストを取り消さず、遅れて届いた古い結果が最新の画面を上書き
- 対応：新しい都市をリクエストする前に、進行中のリクエストを取り消し
- 結果：最後に選んだ都市の天気だけを表示

</details>

<details>
<summary><b>冴え (Sae)</b> · 刺激が毎回同じリズムで出る</summary>
<br>

- 問題：テストのたびに刺激が同じ間隔で出るため、リズムを覚えると先に押せてしまう状態
- 原因：間隔を決める乱数のシードが固定値
- 対応：テストごとに新しいシードを使い、実際の間隔も記録に保存
- 結果：修正後に続けて行った 2 回のテストで、間隔が互いに異なることを保存された記録で確認

</details>

<details>
<summary><b>冴え (Sae)</b> · 画面モードによって測定条件が変わる</summary>
<br>

- 問題：ライトモードでは緑の刺激と待機画面の明るさのコントラストが 1.74:1 しかなく、刺激が目立たない
- 原因：テスト画面の色がライト・ダークの設定に従うため、刺激のコントラストも設定によって変化
- 対応：テスト画面をモードに関係なく紺色に固定し、刺激はシアンで塗りつぶされる円に変更
- 結果：コントラストは 1.74:1 → 9.94:1、どのモードでも同じ条件で測定。実機の iPhone の画面では未確認

</details>

<details>
<summary><b>JP-KR Schedule Bridge</b> · 平日と祝日を間違えて分類</summary>
<br>

- 問題：韓国の労働節・制憲節を平日、節分・七夕など休みではない行事を祝日と表示
- 原因：日の名前だけを見て祝日かどうかを推測
- 対応：Google カレンダーが提供する祝日の表示で判断。3 か所にコピーされていた判定コードを一つに統合
- 結果：祝日と行事が正しく区別され、分類ルールはテストで確認

</details>

## 受賞

| 時期 | 大会 | 結果 | プロジェクト · 担当 |
|---|---|---|---|
| 2026.11 | 企業連携キャップストーンデザイン | **人気賞** | BUTILL · バックエンド |
| 2026.09 | 工学コンテスト | **参加賞・入賞** | SafeFam · フロントエンド |

<sub>チームプロジェクト → [@yigun03](https://github.com/yigun03)</sub>

## 修了

<details>
<summary><b>Claude Academy</b> · Claude Code 101 <sub>(2026.12)</sub></summary>
<br>

<a href="https://academy.claude.com/verify/302e240126dacd79324963231cad3fcd"><img src="./assets/badge-claude-code-101.png" alt="Claude Code 101 修了バッジ" width="420"></a>

<sub>[修了を確認](https://academy.claude.com/verify/302e240126dacd79324963231cad3fcd)</sub>

</details>

<details>
<summary><b>Claude Academy</b> · Claude Code in Action <sub>(2026.12)</sub></summary>
<br>

<a href="https://academy.claude.com/verify/897ece0ecf4352287f5f1e300ae4dd53"><img src="./assets/badge-claude-code-in-action.png" alt="Claude Code in Action 修了バッジ" width="420"></a>

<sub>[修了を確認](https://academy.claude.com/verify/897ece0ecf4352287f5f1e300ae4dd53)</sub>

</details>

<details>
<summary><b>Claude Academy</b> · AI Fluency for Builders <sub>(2026.12)</sub></summary>
<br>

<a href="https://academy.claude.com/verify/ed0954fe03ae052426374e0e4daea1b4"><img src="./assets/badge-ai-fluency-for-builders.png" alt="AI Fluency for Builders 修了バッジ" width="420"></a>

<sub>[修了を確認](https://academy.claude.com/verify/ed0954fe03ae052426374e0e4daea1b4)</sub>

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
