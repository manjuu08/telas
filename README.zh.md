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
  <a href="README.md">日本語</a> · <b>中文</b> · <a href="README.en.md">English</a>
</p>

---

给帝京大学学生用的非官方 App：课表、LMS、成绩、公告、图书馆、PC 预约放在一起。另有油猴脚本和网站。

> **非官方工具**，和帝京大学、Anthology（Blackboard）没有关系。用的是学校网站自己的内部接口，学校改版后可能失效。请遵守学校的 IT 使用规定。

## 下载

| | 下载 | 要求 |
|---|---|---|
| **iOS App** | [最新 Release](https://github.com/manjuu08/telas/releases/latest) 的 `.ipa` | iOS / iPadOS 16 以上，需要侧载 |
| **Android App** | [最新 Release](https://github.com/manjuu08/telas/releases/latest) 的 `.apk` | Android 8.0 以上 |
| **油猴脚本** | [teikyo-bb.user.js](https://github.com/manjuu08/telas/raw/main/teikyo-bb.user.js) | Tampermonkey / Violentmonkey（电脑）、Userscripts（Safari） |

SHA-256 校验值在 Release 说明里。

## App 能做什么

| 页面 | 功能 |
|---|---|
| **ホーム** | 快截止的作业、PC 预约、T-Day 的 ToDo（登録、完成）、今天的课；工具：公交拥挤、PC 预约（座位图）、蔦友館菜单、教员一览、图书馆、My Way、学校的 AI 聊天机器人、ダウンロードセンター（下载中心） |
| **時間割** | 来自 T-Day 的周 / 月视图：教室、休讲、补讲、教室变更，集中講義，学校日程（履修登録期間等），新建自己的日程，作业截止日 |
| **LMS** | 课程资料预览和批量下载（可打包 ZIP）、讲义视频、問題演習、作业提交、未提交作业一览 |
| **CampusSquare** | 成绩、GPA、毕业要件、出席记录、科目检索 |
| **お知らせ** | CampusSquare 的揭示和 LMS 公告（筛选、搜索、批量已读） |

两个平台的主要功能相同，支持日本語 / English / 中文、浅色 / 深色。读过的内容会保存，下次打开先显示上次的内容。

图书馆的预约和续借目前要在 OPAC 网页上操作。

## 安装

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
2. 打开 [teikyo-bb.user.js](https://github.com/manjuu08/telas/raw/main/teikyo-bb.user.js) 安装，之后自动更新。
3. 打开 LMS，左侧菜单和课程卡片的 ★ 旁边会多出下载按钮：按学期选课，批量下载资料，可打包 ZIP；讲义视频可以在播放页下载 MP4。

</details>

## 登录

1. 在 App 里输入学籍番号和 LMS 密码。
2. 用学校的 Google 账号登录 **T-Day**（只需一次），课表、日历、ToDo、通知从这里读取。
3. 输入 CampusSquare 的保护者账号（用户名是「p」+ 学籍番号），用来读成绩和出席。
4. 通知正文、下载中心、AI 聊天机器人和科目检索需要统合认证。需要登录时 App 会弹出输入框，输入验证器 App 里的 6 位**验证码**即可：App 用本机保存的账号密码和这个验证码登录学校（统合认证密码和 LMS 不一样时，会多出一个密码框）。

## 网站

| 页面 | 内容 |
|---|---|
| [/bus](https://telas.manjuu.net/bus) | 八王子校区公交站的拥挤情况（三个方向，每 60 秒更新，7:00〜22:00） |
| [/choyukan](https://telas.manjuu.net/choyukan) | 蔦友館食堂的每周菜单 |
| [/teachers](https://telas.manjuu.net/teachers) | 八王子校区教员一览，可搜索 |

## 隐私

- 学籍番号和密码只保存在你的设备上（iOS 钥匙串 / Android Keystore 加密），只用于登录学校的系统和学校采用的服务（LMS、CampusSquare、统合认证、图书馆、PC 预约的 Ist-Reserve）。
- 验证码和二次验证密钥不保存。登录后的会话（Cookie）加密保存在本机。
- T-Day 在 Google 的页面登录，App 只把 T-Day 的 token 同样加密保存在本机，登出时从本机删除。ToDo、日程、已读的改动会同步到 T-Day。
- 成绩、课表、作业等由 App 直接从学校的系统读取，不经过作者的服务器。
- **例外**：公交、菜单、教员一览来自作者的服务器，脚本的更新检查也连作者的服务器。这些请求不带账号信息，但和访问普通网站一样，服务器能看到 IP 地址。

这个仓库只放安装包和说明，源代码不公开。
