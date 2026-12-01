<p align="center">
  <img src="https://telas.manjuu.net/icon-192.png" width="96" alt="TELAS">
</p>

<h1 align="center">TELAS</h1>

<p align="center">
  <b>TEikyo Life &amp; Academic Support</b><br>
  大学生活を、ひとつに。
</p>

<p align="center">
  <a href="https://github.com/manjuu08/telas/releases/latest"><img src="https://img.shields.io/github/v/release/manjuu08/telas" alt="最新版本"></a>
  <img src="https://img.shields.io/badge/iOS-16%2B-black" alt="iOS 16+">
  <img src="https://img.shields.io/badge/Android-8.0%2B-3ddc84" alt="Android 8.0+">
</p>

<p align="center">
  <a href="#中文">中文</a> · <a href="#日本語">日本語</a> · <a href="https://telas.manjuu.net">telas.manjuu.net</a>
</p>

---

## 中文

给帝京大学学生用的非官方 App：课表、LMS、成绩、公告、图书馆、PC 预约放在一起。另有油猴脚本和网站。

> **非官方工具**，和帝京大学、Anthology（Blackboard）没有关系。用的是学校网站自己的内部接口，学校改版后可能失效。请遵守学校的 IT 使用规定。

### 下载

| | 下载 | 要求 |
|---|---|---|
| **iOS App** | [最新 Release](https://github.com/manjuu08/telas/releases/latest) 的 `.ipa` | iOS / iPadOS 16 以上，需要侧载 |
| **Android App** | [最新 Release](https://github.com/manjuu08/telas/releases/latest) 的 `.apk` | Android 8.0 以上 |
| **油猴脚本** | [teikyo-bb.user.js](https://telas.manjuu.net/teikyo-bb.user.js) | Tampermonkey / Violentmonkey（电脑）、Userscripts（Safari） |
| **网站** | [telas.manjuu.net](https://telas.manjuu.net) | 不用登录 |

SHA-256 校验值在 Release 说明里，更新内容见 [CHANGELOG](CHANGELOG.md)。

### App 能做什么

| 页面 | 功能 |
|---|---|
| **ホーム** | 快截止的作业、PC 预约、今天的课；工具：公交拥挤、PC 预约（座位图）、蔦友館菜单、教员一览、图书馆、My Way、学校的 AI 聊天机器人 |
| **時間割** | 周 / 月视图，教室、休讲、补讲、教室变更，作业截止日 |
| **LMS** | 课程资料预览和批量下载（可打包 ZIP）、讲义视频、問題演習、作业提交 |
| **CampusSquare** | 成绩、GPA、毕业要件、出席记录、科目检索 |
| **お知らせ** | LMS 公告、作业、掲示板 |

两个平台的主要功能相同，支持日本語 / English / 中文、浅色 / 深色。读过的内容会保存，下次打开先显示上次的内容。

图书馆的预约和续借目前要在 OPAC 网页上操作。

### 安装

<details>
<summary><b>iOS</b></summary>

1. 下载 `.ipa`。它没有签名，要用 **Sideloadly**（电脑 + USB）或 **AltStore / SideStore** 以自己的 Apple ID 签名安装。
2. 在「设置 → 隐私与安全性」里打开开发者模式。
3. 免费 Apple ID 签名的 App 7 天后过期，要重新签（AltStore 可以自动续签）。

</details>

<details>
<summary><b>Android</b></summary>

下载 `.apk` 并打开，按提示允许「安装未知应用」。新版本可以直接覆盖安装，数据保留。

</details>

<details>
<summary><b>油猴脚本</b></summary>

1. 电脑装 Tampermonkey 或 Violentmonkey；iPhone / iPad / Mac 的 Safari 装 Userscripts。
2. 打开 <https://telas.manjuu.net/teikyo-bb.user.js> 安装，之后自动更新。
3. 打开 LMS，左侧菜单和课程卡片的 ★ 旁边会多出下载按钮：按学期选课，批量下载资料，可打包 ZIP；讲义视频可以在播放页下载 MP4。

</details>

### 登录

App 需要学籍番号、密码和二次验证的**密钥**。密钥这样取：

1. 打开[统合认证设置](https://teikyo.ex-tic.com/idm/user/mfa_setting)，解除「アプリ認証」后重新设置。
2. 点「シークレットキーをコピー」，粘贴到 App 的登录画面。
3. 旧密钥会失效，所以你的验证器 App 也要登记新的。

### 网站

| 页面 | 内容 |
|---|---|
| [/bus](https://telas.manjuu.net/bus) | 八王子校区公交站的拥挤情况（三个方向，每 60 秒更新，7:00〜22:00） |
| [/choyukan](https://telas.manjuu.net/choyukan) | 蔦友館食堂的每周菜单 |
| [/teachers](https://telas.manjuu.net/teachers) | 八王子校区教员一览，可搜索 |

### 隐私

- 学籍番号、密码、密钥只保存在你的设备上（iOS 钥匙串 / Android Keystore 加密），只用于登录学校的系统和学校采用的服务（LMS、统合认证、图书馆、PC 预约的 Ist-Reserve）。密钥只在本机生成验证码，不发送。
- 成绩、课表、作业等由 App 直接从学校的系统读取，不经过作者的服务器。
- **例外**：公交、菜单、教员一览来自 `telas.manjuu.net` 和 `bus.manjuu.net`，脚本的安装和更新检查也连 `telas.manjuu.net`。这些请求不带账号信息，但和访问普通网站一样，服务器能看到 IP 地址。

这个仓库只放安装包和说明，源代码不公开。

---

## 日本語

帝京大学の学生のための非公式アプリです。時間割・LMS・成績・お知らせ・図書館・PC 予約をひとつにまとめました。ユーザースクリプトと Web サイトもあります。

> **非公式ツール**です。帝京大学・Anthology（Blackboard）とは関係ありません。大学サイトの内部 API を使っているため、サイトの変更で動かなくなることがあります。大学の IT 利用規程を守ってご利用ください。

### ダウンロード

| | ダウンロード | 必要なもの |
|---|---|---|
| **iOS アプリ** | [最新リリース](https://github.com/manjuu08/telas/releases/latest)の `.ipa` | iOS / iPadOS 16 以上、サイドロード |
| **Android アプリ** | [最新リリース](https://github.com/manjuu08/telas/releases/latest)の `.apk` | Android 8.0 以上 |
| **ユーザースクリプト** | [teikyo-bb.user.js](https://telas.manjuu.net/teikyo-bb.user.js) | Tampermonkey / Violentmonkey（PC）、Userscripts（Safari） |
| **Web サイト** | [telas.manjuu.net](https://telas.manjuu.net) | ログイン不要 |

SHA-256 はリリースの説明に、更新内容は [CHANGELOG](CHANGELOG.md)（中国語）にあります。

### アプリの機能

| 画面 | 機能 |
|---|---|
| **ホーム** | 締切の近い課題・PC 予約・今日の授業。ツール：バス混雑、PC 予約（座席図）、蔦友館メニュー、教員一覧、図書館、My Way、大学の AI チャットボット |
| **時間割** | 週 / 月表示、教室・休講・補講・教室変更、課題の締切 |
| **LMS** | 教材のプレビューと一括ダウンロード（ZIP 可）、講義ビデオ、問題演習、課題の提出 |
| **CampusSquare** | 成績・GPA・卒業要件・出席・科目検索 |
| **お知らせ** | LMS のお知らせ、課題、掲示板 |

主な機能は iOS・Android 共通で、日本語 / English / 中文、ライト / ダークに対応しています。一度読んだ内容は保存され、次回はまず前回の内容が表示されます。

図書館の予約・延長は、OPAC の Web ページで行ってください。

### インストール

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
2. <https://telas.manjuu.net/teikyo-bb.user.js> を開いてインストールします。以後は自動で更新されます。
3. LMS を開くと、左メニューと各コースカードの ★ の隣にダウンロードボタンが出ます。学期とコースを選んで教材をまとめて保存でき（ZIP 可）、講義ビデオは再生ページから MP4 で保存できます。

</details>

### ログイン

アプリには学籍番号・パスワードと、二段階認証の**シークレットキー**が必要です。

1. [統合認証の設定](https://teikyo.ex-tic.com/idm/user/mfa_setting)を開き、「アプリ認証」を解除して設定し直します。
2. 「シークレットキーをコピー」を押し、アプリのログイン画面に貼り付けます。
3. 古いキーは使えなくなるので、お使いの認証アプリにも新しいキーを登録してください。

### Web サイト

| ページ | 内容 |
|---|---|
| [/bus](https://telas.manjuu.net/bus) | 八王子キャンパスのバス停混雑状況（3 方面、60 秒ごとに更新、7:00〜22:00） |
| [/choyukan](https://telas.manjuu.net/choyukan) | 蔦友館食堂の週間メニュー |
| [/teachers](https://telas.manjuu.net/teachers) | 八王子キャンパスの教員一覧（検索できます） |

### プライバシー

- 学籍番号・パスワード・シークレットキーは端末内だけに保存され（iOS のキーチェーン / Android Keystore で暗号化）、大学のシステムと大学が採用しているサービス（LMS・統合認証・図書館・PC 予約の Ist-Reserve）へのログインだけに使います。シークレットキーは端末内で認証コードを作るためのもので、送信しません。
- 成績・時間割・課題などは、アプリが大学のシステムから直接読み取ります。作者のサーバーは経由しません。
- **例外**：バス・メニュー・教員一覧は `telas.manjuu.net` と `bus.manjuu.net` から取得します。スクリプトのインストールと更新確認も `telas.manjuu.net` に接続します。アカウント情報は送りませんが、通常の Web サイトと同じく、サーバーから IP アドレスは見えます。

このリポジトリにはインストールファイルと説明だけを置いています（ソースコードは非公開）。
