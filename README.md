<p align="center">
  <img src="icon.png" width="96" alt="TELAS">
</p>

<h1 align="center">TELAS</h1>

<p align="center">
  <b>TEikyo Life &amp; Academic Support</b><br>
  大学生活を、ひとつに。
</p>

<p align="center">
  <a href="https://github.com/manjuu08/telas/releases/latest"><img src="https://img.shields.io/github/v/release/manjuu08/telas" alt="Release"></a>
  <img src="https://img.shields.io/badge/iOS-16%2B-black" alt="iOS 16+">
  <img src="https://img.shields.io/badge/Android-8.0%2B-3ddc84" alt="Android 8.0+">
</p>

<p align="center">
  <b>日本語</b> · <a href="README.zh.md">中文</a> · <a href="README.en.md">English</a>
</p>

---

帝京大学の学生のための非公式アプリです。時間割・LMS・成績・お知らせ・図書館・PC 予約をひとつにまとめました。ユーザースクリプトと Web サイトもあります。

> **非公式ツール**です。帝京大学・Anthology（Blackboard）とは関係ありません。大学サイトの内部 API を使っているため、サイトの変更で動かなくなることがあります。大学の IT 利用規程を守ってご利用ください。

## ダウンロード

| | ダウンロード | 必要なもの |
|---|---|---|
| **iOS アプリ** | [最新リリース](https://github.com/manjuu08/telas/releases/latest)の `.ipa` | iOS / iPadOS 16 以上、サイドロード |
| **Android アプリ** | [最新リリース](https://github.com/manjuu08/telas/releases/latest)の `.apk` | Android 8.0 以上 |
| **ユーザースクリプト** | [teikyo-bb.user.js](https://github.com/manjuu08/telas/raw/main/teikyo-bb.user.js) | Tampermonkey / Violentmonkey（PC）、Userscripts（Safari） |

SHA-256 はリリースの説明にあります。

## アプリの機能

| 画面 | 機能 |
|---|---|
| **ホーム** | 締切の近い課題・PC 予約・T-Day の ToDo（登録・完了）・今日の授業。ツール：バス混雑、PC 予約（座席図）、蔦友館メニュー、教員一覧、図書館、My Way、大学の AI チャットボット、ダウンロードセンター |
| **時間割** | T-Day の週 / 月表示。教室・休講・補講・教室変更、集中講義、大学の行事（履修登録期間など）、予定の作成、課題の締切 |
| **LMS** | 教材のプレビューと一括ダウンロード（ZIP 可）、講義ビデオ、問題演習、課題の提出、未提出の課題の一覧 |
| **CampusSquare** | 成績・GPA・卒業要件・出席・科目検索 |
| **お知らせ** | CampusSquare の掲示と LMS のお知らせ（絞り込み・検索・まとめて既読） |

主な機能は iOS・Android 共通で、日本語 / English / 中文、ライト / ダークに対応しています。一度読んだ内容は保存され、次回はまず前回の内容が表示されます。

図書館の予約・延長は、OPAC の Web ページで行ってください。

## インストール

<details>
<summary><b>iOS</b></summary>

1. `.ipa` をダウンロードします。署名がないので、**Sideloadly**（PC + USB）か **AltStore / SideStore** で自分の Apple ID を使って署名し、インストールします。
2. 「設定 → プライバシーとセキュリティ」でデベロッパモードをオンにします。
3. 無料の Apple ID で署名したアプリは 7 日で期限が切れるので、署名し直してください（AltStore は自動更新できます）。

</details>

<details>
<summary><b>Android</b></summary>

`.apk` を開き、「提供元不明のアプリ」を許可してインストールします。新しい版は上書きインストールでき、データは残ります。

</details>

<details>
<summary><b>ユーザースクリプト</b></summary>

1. PC は Tampermonkey か Violentmonkey、iPhone / iPad / Mac の Safari は Userscripts を入れます。
2. [teikyo-bb.user.js](https://github.com/manjuu08/telas/raw/main/teikyo-bb.user.js) を開いてインストールします。以後は自動で更新されます。
3. LMS を開くと、左メニューと各コースカードの ★ の隣にダウンロードボタンが出ます。学期とコースを選んで教材をまとめて保存でき（ZIP 可）、講義ビデオは再生ページから MP4 で保存できます。

</details>

## ログイン

1. アプリに学籍番号と LMS のパスワードを入力します。
2. 大学の Google アカウントで **T-Day** にログインします（最初の 1 回だけ）。時間割・カレンダー・ToDo・お知らせに使います。
3. CampusSquare の保護者用ログイン（ユーザー名は「p」+ 学籍番号）を入力します。成績と出席に使います。
4. お知らせの本文・ダウンロードセンター・AI チャットボット・科目検索には統合認証が必要です。ログインが必要になるとアプリに入力欄が出るので、認証アプリの 6 桁の**認証コード**を入力します。アプリは端末に保存した ID・パスワードとそのコードで大学にログインします（統合認証のパスワードが LMS と違う場合は、パスワードの欄も出ます）。

## Web サイト

| ページ | 内容 |
|---|---|
| [/bus](https://telas.manjuu.net/bus) | 八王子キャンパスのバス停混雑状況（3 方面、60 秒ごとに更新、7:00〜22:00） |
| [/choyukan](https://telas.manjuu.net/choyukan) | 蔦友館食堂の週間メニュー |
| [/teachers](https://telas.manjuu.net/teachers) | 八王子キャンパスの教員一覧（検索できます） |

## プライバシー

- 学籍番号とパスワードは端末内だけに保存され（iOS のキーチェーン / Android Keystore で暗号化）、大学のシステムと大学が採用しているサービス（LMS・CampusSquare・統合認証・図書館・PC 予約の Ist-Reserve）へのログインだけに使います。
- 認証コードと二段階認証のキーは保存しません。ログイン後のセッション（Cookie）は暗号化して端末内に保存します。
- T-Day のログインは Google の画面で行い、アプリは T-Day のトークンだけを同じように暗号化して端末内に保存します。ログアウトすると端末から削除されます。ToDo・予定・既読の変更は T-Day に反映されます。
- 成績・時間割・課題などは、アプリが大学のシステムから直接読み取ります。作者のサーバーは経由しません。
- **例外**：バス・メニュー・教員一覧は作者のサーバーから取得します。スクリプトの更新確認も作者のサーバーに接続します。アカウント情報は送りませんが、通常の Web サイトと同じく、サーバーから IP アドレスは見えます。

このリポジトリにはインストールファイルと説明だけを置いています（ソースコードは非公開）。
