<!-- Profile README for github.com/SafaSalam — source of truth for assets lives in ./assets -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-green-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-green-light.svg">
  <img alt="Safa — Interfaces for real people. Systems that hold up underneath." src="./assets/header-green-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://www.instagram.com/philsafa/">Instagram</a>
  &nbsp;·&nbsp;
  <a href="mailto:safa16salam@gmail.com">Email</a>
</p>

<br>

I'm a **frontend and backend engineer**. I build the screen people touch and the system behind it: the data model, the access rules, and what happens when the signal drops halfway through.

I trained in **human–computer interaction** and then taught it, so I start with the person and the moment they'll use the thing: an attendant closing a shift at a petrol station, or someone trying to keep a habit for a second week.

<br>

## About

- **Frontend:** React, Next.js and TypeScript interfaces, design systems, accessibility, animation, and WebGL when the idea needs it.
- **Backend:** Postgres with row-level security, Firestore rules, server functions for anything that touches money, offline sync, and CI that tests all of it.
- **Background:** CS graduate (BSc Hons., with Distinction) and software engineer. Previously a Teaching Fellow for Computational Problem Solving, Human–Computer Interaction and Software Engineering.

The way I work, in three habits:

1. **Design for the worst moment, not the demo.** A cashier mid-shift, no signal, three people waiting.
2. **Put the rules where they can't be skipped.** Permissions live in the database and the server, not in a hidden button.
3. **Write the decision down.** Architecture notes and migration plans come before the migration.

<br>

## Now

```text
building    FuelFlow: petrol station software, from Urdu-first staff screens
            to the server code that handles the money
learning    computer graphics from scratch, one small project at a time
sharing     what I make, on Instagram: @philsafa
```

<br>

## Selected work

### FuelFlow: operations software for petrol stations
**Problem:** a station owner needs to know, every day, how much fuel was sold, how much cash should be in the drawer, who owes money and how much stock is left.
**Built:** an owner dashboard, plus simple Urdu-first screens for pump staff on a shared station phone or their own.

- **Frontend:** staff tap their name, enter a PIN and type meter readings on a big keypad. Credit sales and pump tests queue offline and send later. It installs as a PWA.
- **Backend:** shifts, rates, deliveries, credit and PINs go through typed server functions, never straight from the browser. Money is stored in whole paisa.
- **Access control:** every record belongs to an organisation and a station, with five staff roles enforced in Firestore rules.
- **Tested where it matters:** CI runs the security rules and server functions against Firebase emulators.

`React` `Vite` `TypeScript` `Firebase Auth` `Firestore` `Vercel Functions` `GitHub Actions`
<sub>Private repository: walkthrough available on request.</sub>

### [Curio](https://github.com/SafaSalam/curio): two short lessons a day, on topics you didn't choose
**Problem:** feeds narrow to what you already like.
**Built:** a calm reading app for web, desktop and mobile from one TypeScript monorepo, with 54 sourced lessons, no feed and no streaks.

- **Frontend:** a Next.js reader, a Tauri tray app that pops up when a lesson is due, and an Expo app. All three share design tokens with an automated contrast test.
- **Backend:** Postgres with row-level security, a database function that assigns each day's readings, and an Edge Function for account deletion.
- **Offline-first:** works without an account and syncs through Supabase when you sign in. Scheduling handles time zones and daylight saving.
- **CI** runs the migrations, access rules and database functions against a real Postgres.

`Next.js 16` `TypeScript` `Tauri` `Rust` `Expo / React Native` `Supabase` `Postgres` `SQLite` `Turborepo`

### Computer graphics from scratch
I'm learning graphics by building it: no 3D libraries, everything runs live in your browser, and each project says what's real and what's faked.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://safasalam.github.io/black-hole/"><img src="https://raw.githubusercontent.com/SafaSalam/black-hole/main/images/preview.jpg" alt="A cat's face bent into a ring around a glowing black hole" width="100%"></a><br>
      <b>A cat behind a black hole</b><br>
      Traces light around a black hole for every pixel. Use your own photo.<br>
      <a href="https://safasalam.github.io/black-hole/">Try it</a> · <a href="https://github.com/SafaSalam/black-hole">Code</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://safasalam.github.io/cat-3d/"><img src="https://raw.githubusercontent.com/SafaSalam/cat-3d/main/images/preview.jpg" alt="A cat as a flat photo, as triangles, as a grey shape, and finished in 3D" width="100%"></a><br>
      <b>This cat is one flat photo</b><br>
      A 3D engine in plain JavaScript turns one photo into a cat that watches you.<br>
      <a href="https://safasalam.github.io/cat-3d/">Try it</a> · <a href="https://github.com/SafaSalam/cat-3d">Code</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://safasalam.github.io/eau-de-chat/"><img src="https://raw.githubusercontent.com/SafaSalam/eau-de-chat/main/images/preview.jpg" alt="A glass perfume bottle with gold perfume and a photo of a cat inside" width="100%"></a><br>
      <b>Eau de chat</b><br>
      A glass perfume bottle that bends, reflects and splits light.<br>
      <a href="https://safasalam.github.io/eau-de-chat/">Try it</a> · <a href="https://github.com/SafaSalam/eau-de-chat">Code</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://safasalam.github.io/tiny-graphics-engine/"><img src="https://raw.githubusercontent.com/SafaSalam/tiny-graphics-engine/main/docs/threads.gif" alt="A cat's face appearing out of red, green and blue straight lines" width="100%"></a><br>
      <b>Tiny graphics engine</b><br>
      Rebuilds your photo from about 10,000 straight lines.<br>
      <a href="https://safasalam.github.io/tiny-graphics-engine/">Try it</a> · <a href="https://github.com/SafaSalam/tiny-graphics-engine">Code</a>
    </td>
  </tr>
</table>

`JavaScript` `WebGL 2` `GLSL` `Canvas`

### Games
Two browser games in plain JavaScript, with no game engine and nothing to install. The rules are kept separate from the drawing, so they can be tested on their own.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/SafaSalam/wiggle"><img src="./assets/wiggle.jpg" alt="Pip, a pink radish with flowers on its back, winding through a garden at sunset past hedges and a gnome" width="100%"></a><br>
      <b>Wiggle</b><br>
      Snake, but you are a radish growing a garden on your back. Dodge the lawnmower, the bees and a gnome that moves when your back is turned. A bot plays whole games to test it.<br>
      <a href="https://github.com/SafaSalam/wiggle">Code</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/SafaSalam/berry-dash"><img src="./assets/berry-dash.jpg" alt="Berry, a pink pixel-art dino, jumping over cacti towards coins and a purple jelly" width="100%"></a><br>
      <b>Berry Dash</b><br>
      A pixel-art endless runner with levels, power-ups, stickers and skins, plus a shared leaderboard and live races against friends.<br>
      <a href="https://github.com/SafaSalam/berry-dash">Code</a>
    </td>
  </tr>
</table>

`JavaScript` `Canvas` `SVG` `Pixel art`

### [Waddle](https://github.com/SafaSalam/bloom): a gentle habit and personal growth app
**Problem:** most habit trackers punish missed days, and that's exactly when people quit.
**Built:** habits with "tiny" minimum versions, three daily priorities, goals with milestones, an evening check-in, and a consistency garden that **only ever grows**: progress is stored as a high-water mark, so a missed day never shrinks it.

- **Local-first, cloud-optional:** one storage interface with two adapters, `localStorage` and Supabase. Local data uploads automatically when someone signs in.
- **Every table protected by row-level security** (`auth.uid() = user_id`), with schema in versioned SQL migrations.
- **Ships as a static site and an Android APK:** each push to `main` builds the APK and attaches it to the latest GitHub release.
- Its own UI primitives and hand-drawn SVG illustrations.

`Next.js 15` `React 19` `TypeScript` `Tailwind CSS 4` `Framer Motion` `Supabase` `Postgres` `Capacitor`

### [POOF!](https://github.com/SafaSalam/poof): vanish from your video call in a puff of smoke
**Built:** a desktop app that turns your webcam into a virtual camera for Zoom, Meet and Teams, with smoke, teleport, dust and portal effects that wrap around you.

- **Live person segmentation** with MediaPipe, smoothed over time and refined around hair and hands.
- **Really disappears you:** it learns the room behind you, so the background stays when you go.
- **Dependable in a meeting:** a state machine stops effects clashing, and the camera keeps streaming while you're invisible.

`Python` `OpenCV` `MediaPipe` `PySide6` `NumPy`

### Tab Hoarder: a Chrome extension with opinions about your tabs
**Built:** a Manifest V3 extension that finds duplicate tabs, sorts tabs into groups and saves them for later. An optional goblin roasts your tab habits on the page you're reading.

- **Can't break pages:** the goblin lives in a Shadow DOM, and only appears if you turn it on.
- **Private by design:** no server, no analytics, no history access.
- **Tested in a real browser:** unit tests plus Playwright suites that load the built extension into Chromium.

`TypeScript` `React 19` `Vite` `Chrome Extensions (MV3)` `Vitest` `Playwright`
<sub>Private repository.</sub>

### Also built

| Project | What it is | Stack |
| --- | --- | --- |
| **DastarKhwaan** | Multi-vendor food delivery platform with order management, deployed on AWS | React · AWS · Terraform |
| **Darzi** | Marketplace connecting customers with local tailors, with live updates and messaging | React · Redux · WebSockets |
| [**RetroMedReminder**](https://github.com/SafaSalam/RetroMedReminder) | Pixel-art desktop app for medication schedules, with sound alerts and native notifications | Electron · JavaScript |
| [**LivestockLog**](https://github.com/SafaSalam/LivestockLog) | Farm management: animal records, costs, growth and profit | Python |
| **Mind Sync** | UX design for a teen mental-health app, built around accessibility, emotional sensitivity and usability testing | Figma |

<br>

## Toolkit

<table>
  <tr>
    <td width="150"><b>Interfaces</b></td>
    <td><img src="https://skillicons.dev/icons?i=react,nextjs,ts,js,tailwind,redux,html,css&perline=8" height="40" alt="React, Next.js, TypeScript, JavaScript, Tailwind CSS, Redux, HTML, CSS"></td>
  </tr>
  <tr>
    <td><b>Backend & data</b></td>
    <td><img src="https://skillicons.dev/icons?i=firebase,supabase,postgres,nodejs,python&perline=8" height="40" alt="Firebase, Supabase, PostgreSQL, Node.js, Python"></td>
  </tr>
  <tr>
    <td><b>Platforms & infra</b></td>
    <td><img src="https://skillicons.dev/icons?i=electron,tauri,aws,terraform,githubactions,vercel,git&perline=8" height="40" alt="Electron, Tauri, AWS, Terraform, GitHub Actions, Vercel, Git"></td>
  </tr>
  <tr>
    <td><b>Design</b></td>
    <td><img src="https://skillicons.dev/icons?i=figma&perline=8" height="40" alt="Figma"> &nbsp; <sub>user research · prototyping · usability testing · accessibility</sub></td>
  </tr>
  <tr>
    <td><b>Foundations</b></td>
    <td><img src="https://skillicons.dev/icons?i=cpp,c,java&perline=8" height="40" alt="C++, C, Java"> &nbsp; <sub>data structures · systems · discrete maths</sub></td>
  </tr>
</table>

<br>

## Activity

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=SafaSalam&show_icons=true&hide_rank=true&hide_border=true&count_private=true&include_all_commits=true&bg_color=0A0A0A&title_color=EDEDED&text_color=8F8F8F&icon_color=F5A524">
    <img height="150" alt="GitHub stats for SafaSalam: commits, pull requests, issues and contributions" src="https://github-readme-stats.vercel.app/api?username=SafaSalam&show_icons=true&hide_rank=true&hide_border=true&count_private=true&include_all_commits=true&bg_color=FFFFFF&title_color=111111&text_color=6B6B6B&icon_color=B45309">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=SafaSalam&layout=compact&hide_border=true&langs_count=6&bg_color=0A0A0A&title_color=EDEDED&text_color=8F8F8F">
    <img height="150" alt="Most-used languages across SafaSalam's public repositories" src="https://github-readme-stats.vercel.app/api/top-langs/?username=SafaSalam&layout=compact&hide_border=true&langs_count=6&bg_color=FFFFFF&title_color=111111&text_color=6B6B6B">
  </picture>
</p>

<sub>Live cards from github-readme-stats. Much of my recent work is in private repositories, so public numbers understate it.</sub>


<br>

## Beyond code

Away from the keyboard I read, write and teach, and the three feed each other. Reading is where ideas come in, writing is where I find out whether I understand them, and teaching is where I learn whether anyone else does. I apply the same test to interfaces: if it needs explaining, it isn't done.

I also make small, strange, fun things with code and share them on Instagram at [@philsafa](https://www.instagram.com/philsafa/).

<br>

## Contact

I build cool stuff on Instagram at **[@philsafa](https://www.instagram.com/philsafa/)**. Come watch, or tell me what to make next.

For work, I'm happy to talk about frontend, backend and full-stack roles, and software for industries that software usually overlooks: **[safa16salam@gmail.com](mailto:safa16salam@gmail.com)**
