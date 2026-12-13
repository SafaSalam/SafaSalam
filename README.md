<!-- Profile README for github.com/SafaSalam — source of truth for assets lives in ./assets -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
  <img alt="Safa Salam — Interfaces for real people. Systems that hold up underneath." src="./assets/banner-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://www.safasalam.com"><b>safasalam.com</b></a>
  &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/safa-salam-48a069244/">LinkedIn</a>
  &nbsp;·&nbsp;
  <a href="mailto:safa16salam@gmail.com">Email</a>
</p>

<br>

I build software for people who don't think about software: the attendant closing a shift at a petrol station, the farmer tracking a herd, someone trying to remember their evening medication, someone trying to keep a habit for a second week.

I trained in **Human–Computer Interaction** at **LUMS**, then joined it as a Teaching Fellow. That shapes how I engineer: I start with the person and the moment they'll use the thing, then build the data model, the access rules and the failure cases that keep that moment simple.

<br>

## About

- **CS graduate from LUMS** (BSc Hons., with Distinction), focused on HCI, frontend engineering and software engineering.
- **Junior Software Engineer at SPF**, after teaching at LUMS: Teaching Fellow for Computational Problem Solving, Human–Computer Interaction and Software Engineering, and TA for HCI, Data Structures, Discrete Mathematics and Computer Systems.
- **Builds end to end:** research and Figma prototypes, React/Next.js interfaces, then the backend: Firestore security rules, Cloud Functions, Postgres with row-level security, CI.

The way I work, in three habits:

1. **Design for the worst moment, not the demo.** A cashier mid-shift, no signal, three people waiting.
2. **Put the rules where they can't be skipped.** Permissions live in the database and the server, not in a hidden button.
3. **Write the decision down.** Architecture notes and migration plans come before the migration.

<br>

## Now

```text
building    FuelFlow → multi-tenant SaaS: organisations, stations, five staff roles,
            server-side writes, and an Expo app for frontline staff
shipping    Waddle, a habit companion, as an Android app via Capacitor + GitHub Actions
learning    React Native / Expo · Firestore rules testing · Postgres RLS design
```

<br>

## Selected work

### FuelFlow: operations software for petrol stations
**Problem:** one station means fuel sales, tank levels, shift handovers, credit customers, suppliers and payroll, all of which have to reconcile to the rupee at the end of every day.
**Built:** a mobile-first ERP covering daily sales and cash reconciliation, tank and nozzle tracking, shift handover, credit accounts, payroll, maintenance, reports and an audit log, with CSV export everywhere.

What's technically interesting, on the current architecture branch:

- **Multi-tenant model:** organisation → stations → members, each with a role (`owner · manager · accountant · cashier · attendant`) and per-station access.
- **Trusted writes:** money-moving actions (shift close, nozzle readings, deliveries, cash movements, daily sales) go through typed Cloud Functions rather than client writes. Direct deletion of cash movements is blocked.
- **Atomic onboarding within free-tier limits:** first-workspace creation is a single Firestore batch, checked by security rules that inspect the post-write state with `getAfter`. It works on the Spark plan, and the rules have their own test suite.
- **Two clients, one contract:** React + Vite web app for management, Expo app for daily station operations.

`React` `Vite` `Firebase Auth` `Firestore` `Cloud Functions (TypeScript)` `Expo / React Native` `GitHub Actions`
<sub>Private repository: walkthrough available on request.</sub>

### [Waddle](https://github.com/SafaSalam/bloom): a gentle habit and personal growth app
**Problem:** most habit trackers punish missed days, and that's exactly when people quit.
**Built:** habits with "tiny" minimum versions, three daily priorities, goals with milestones, an evening check-in, and a consistency garden that **only ever grows**: progress is stored as a high-water mark, so a missed day never shrinks it.

- **Local-first, cloud-optional:** one storage interface with two adapters, `localStorage` and Supabase. Local data uploads automatically when someone signs in.
- **Every table protected by row-level security** (`auth.uid() = user_id`), with schema in versioned SQL migrations.
- **Ships as a static site and an Android APK:** each push to `main` builds the APK and attaches it to the latest GitHub release.
- Its own UI primitives and hand-drawn SVG illustrations.

`Next.js 15` `React 19` `TypeScript` `Tailwind CSS 4` `Framer Motion` `Supabase` `Postgres` `Capacitor`

### [Tab Hoarder](https://www.safasalam.com/#/projects/tabhoarder): a Chrome extension with opinions about your tabs
**Problem:** tab managers add one more list to manage, and people forget to open them.
**Built:** a Manifest V3 extension that finds duplicate tabs, sorts tabs into real Chrome tab groups, and saves tabs to a "cemetery" for later. An optional goblin pops up on the page you're reading to roast your tab habits, with buttons that clean up right there.

- **Careful duplicate detection:** URLs are normalised (tracking parameters, `www`, ports, trailing slashes, scroll anchors), but app routes like `#/inbox` stay distinct. It suggests which copy to keep and never closes anything on its own.
- **An on-page widget that can't break pages:** injected on demand into a Shadow DOM, with cooldowns, a message queue, snoozing and two-tap confirms, so the personality stays fun instead of annoying.
- **Built for MV3's sleeping service worker:** one worker owns all stats writes, and the goblin's state lives in session storage, so it survives restarts.
- **Private by design:** no server, no analytics, no history access. Site access is optional and off until the user turns the goblin on.
- **Tested in a real browser:** unit tests plus Playwright suites that load the built extension into Chromium, which caught three Chrome event-timing bugs.

`TypeScript` `React 19` `Vite` `Tailwind CSS 4` `Chrome Extensions (MV3)` `Shadow DOM` `Vitest` `Playwright`
<sub>[Case study](https://www.safasalam.com/#/projects/tabhoarder) · [Privacy policy](https://www.safasalam.com/tab-hoarder/privacy.html)</sub>

### Also built

| Project | What it is | Stack |
| --- | --- | --- |
| **DastarKhwaan** | Multi-vendor food delivery platform with order management, deployed on AWS | React · AWS · Terraform |
| **Darzi** | Marketplace connecting customers with local tailors, with live updates and messaging | React · Redux · WebSockets |
| [**RetroMedReminder**](https://github.com/SafaSalam/RetroMedReminder) | Pixel-art desktop app for medication schedules, with sound alerts and native notifications | Electron · JavaScript |
| [**LivestockLog**](https://github.com/SafaSalam/LivestockLog) | Farm management: animal records, costs, growth and profit | Python |
| **Mind Sync** | UX design for a teen mental-health app, built around accessibility, emotional sensitivity and usability testing | Figma |
| [**safasalam.com**](https://www.safasalam.com) | Personal portfolio, deployed on Vercel | React · CSS |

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
    <td><img src="https://skillicons.dev/icons?i=electron,aws,terraform,githubactions,vercel,git&perline=8" height="40" alt="Electron, AWS, Terraform, GitHub Actions, Vercel, Git"></td>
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

## Experience & education

| | |
| --- | --- |
| **Junior Software Engineer**, SPF | Software engineering |
| **Teaching Fellow**, LUMS | Computational Problem Solving · Human–Computer Interaction · Software Engineering |
| **Teaching Assistant**, LUMS | Human–Computer Interaction · Data Structures · Discrete Mathematics · Computer Systems |
| **BSc (Hons.) Computer Science**, LUMS | Graduated with Distinction, 2025 |

<br>

## Beyond code

Away from the keyboard I read, write and teach, and the three feed each other. Reading is where ideas come in, writing is where I find out whether I understand them, and teaching is where I learn whether anyone else does. I apply the same test to interfaces: if it needs explaining, it isn't done.

I also like the craft side of software: the illustrations in Waddle are hand-drawn SVG, and RetroMedReminder wraps a serious job in a playful, pixel-art interface.

<br>

## Contact

Happy to talk about frontend and product engineering, HCI, and software for industries that software usually overlooks.

**[safasalam.com](https://www.safasalam.com)** · **[LinkedIn](https://www.linkedin.com/in/safa-salam-48a069244/)** · **[safa16salam@gmail.com](mailto:safa16salam@gmail.com)**
