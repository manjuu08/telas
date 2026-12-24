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
  <a href="README.md">日本語</a> · <a href="README.zh.md">中文</a> · <b>English</b>
</p>

---

An unofficial app for Teikyo University students that brings your timetable, LMS, grades, announcements, library and PC reservations together. There is also a userscript and a website.

> **Unofficial.** Not affiliated with Teikyo University or Anthology (Blackboard). TELAS uses the university sites' internal APIs, so it may stop working when those sites change. Please follow the university's IT usage rules.

## Download

| | Download | Requirements |
|---|---|---|
| **iOS app** | `.ipa` from the [latest release](https://github.com/manjuu08/telas/releases/latest) | iOS / iPadOS 16 or later, sideloading |
| **Android app** | `.apk` from the [latest release](https://github.com/manjuu08/telas/releases/latest) | Android 8.0 or later |
| **Userscript** | [teikyo-bb.user.js](https://github.com/manjuu08/telas/raw/main/teikyo-bb.user.js) | Tampermonkey / Violentmonkey (desktop), Userscripts (Safari) |

SHA-256 checksums are in the release notes.

## App features

| Tab | Features |
|---|---|
| **Home** | Upcoming assignments, PC reservations, T-Day to-dos (add, complete) and today's classes. Tools: bus crowding, PC reservation (seat map), 蔦友館 cafeteria menu, faculty directory, library, My Way, the university's AI chatbot, and the download center |
| **Timetable** | Week / month view from T-Day: rooms, cancelled and make-up classes, room changes, intensive courses, the university calendar (course registration periods and so on), your own events, assignment due dates |
| **LMS** | Preview and bulk-download course materials (optionally as a ZIP), lecture videos, quizzes, assignment submission, a list of unsubmitted work |
| **CampusSquare** | Grades, GPA, graduation requirements, attendance, course search |
| **News** | CampusSquare bulletins and LMS announcements (filter, search, mark all as read) |

The main features are the same on both platforms. The interface is available in Japanese, English and Chinese, with light and dark themes. Content you have opened is saved and shown first the next time.

Library holds and renewals must be made on the OPAC website.

## Installation

<details>
<summary><b>iOS</b></summary>

1. Download the `.ipa`. It is unsigned, so sign and install it with your own Apple ID using **Sideloadly** (computer + USB) or **AltStore / SideStore**.
2. Turn on Developer Mode in Settings → Privacy & Security.
3. Apps signed with a free Apple ID expire after 7 days and must be signed again (AltStore can do this automatically).

</details>

<details>
<summary><b>Android</b></summary>

Download and open the `.apk`, and allow installing unknown apps when asked. New versions install over the old one and keep your data.

</details>

<details>
<summary><b>Userscript</b></summary>

1. Install Tampermonkey or Violentmonkey on a computer, or Userscripts for Safari on iPhone / iPad / Mac.
2. Open [teikyo-bb.user.js](https://github.com/manjuu08/telas/raw/main/teikyo-bb.user.js) and install it. It updates automatically afterwards.
3. Open the LMS. Download buttons appear in the left menu and next to the ★ on each course card: pick a term and course to save its materials in bulk (optionally as a ZIP). Lecture videos can be saved as MP4 from the player page.

</details>

## Signing in

1. Enter your student ID and LMS password in the app.
2. Sign in to **T-Day** with your university Google account (once). The timetable, calendar, to-dos and notices come from it.
3. Enter the CampusSquare guardian sign-in (the user name is "p" followed by your student ID). Grades and attendance are read with it.
4. Notice text, the Download Center, the AI chatbot and course search need unified authentication. When a sign-in is needed the app shows a box: enter the 6-digit **verification code** from your authenticator app. The app signs in to the university with the ID and password stored on your device and that code (if your unified authentication password differs from your LMS one, a password field appears too).

## Website

| Page | Content |
|---|---|
| [/bus](https://telas.manjuu.net/bus) | Crowding at the Hachioji campus bus stops (three directions, updated every 60 seconds, 7:00–22:00) |
| [/choyukan](https://telas.manjuu.net/choyukan) | Weekly menu of the 蔦友館 cafeteria |
| [/teachers](https://telas.manjuu.net/teachers) | Searchable faculty directory for the Hachioji campus |

## Privacy

- Your student ID and passwords are stored only on your device (iOS Keychain / encrypted with Android Keystore) and are used only to sign in to university systems and services the university uses (LMS, CampusSquare, unified authentication, library, and Ist-Reserve for PC reservations).
- Verification codes and the two-step key are not stored. The signed-in session (cookies) is kept encrypted on your device.
- You sign in to T-Day on Google's own page. The app keeps only the T-Day tokens, encrypted on your device in the same way, and removes them when you sign out. Changes to to-dos, events and read status apply to T-Day.
- The app reads grades, timetables, assignments and so on directly from the university's systems, not through the author's servers.
- **Exceptions**: bus, menu and faculty data come from the author's servers, and the userscript checks for updates there. These requests carry no account information, but as with any website, the server can see your IP address.

This repository contains only the installers and documentation. The source code is not public.
