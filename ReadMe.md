<!-- Header banner -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:2E9EF7&height=200&section=header&text=Ajay%20Krishnan&fontSize=52&fontColor=ffffff&fontAlignY=36&desc=Backend%20Developer%20%C2%B7%20Spring%20Boot%20%C2%B7%20Laravel%20%C2%B7%20Yii2&descAlignY=56&descSize=18&animation=fadeIn" alt="Ajay Krishnan, Backend Developer" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=2E9EF7&center=true&vCenter=true&width=620&lines=I+build+the+part+of+your+app+users+never+see;APIs+that+stay+fast+when+traffic+doesn't+stay+small;Open+to+remote+roles+%26+freelance+projects" alt="I build the part of your app users never see" />
</p>

<p align="center">
  <a href="https://akg-21.vercel.app"><img src="https://img.shields.io/badge/Portfolio-akg--21.vercel.app-2E9EF7?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://linkedin.com/in/ajaykg21"><img src="https://img.shields.io/badge/LinkedIn-ajaykg21-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Open%20to%20remote%20%26%20freelance-2ea44f?style=flat-square" alt="Open to remote and freelance work" />
  <img src="https://img.shields.io/badge/Based%20in-Kerala%2C%20India%20(IST)-555?style=flat-square" alt="Based in Kerala, India" />
</p>

---

## ⚡ Featured: Nampix

**A modern replacement for XAMPP, for Windows and Linux.** One command sets up Apache or nginx, PHP (several versions side by side), MariaDB and phpMyAdmin. Then `nampix new` creates a project with its own local URL like `https://shop.test`, a trusted HTTPS certificate, a database and the hosts file entry.

- 🧱 Apache or nginx, PHP 8.x per project, MariaDB, phpMyAdmin, plus optional Redis, PostgreSQL, Memcached, Mailpit and Adminer
- 🔒 Trusted local HTTPS with no browser warnings, local-only by default, checksum-verified downloads
- 📦 Clone a git repo and set it up in one step, including Node, Python and Go apps
- 📱 Open a project from your phone on the same Wi-Fi with `nampix lan shop on`

<p>
  <a href="https://github.com/akg-21/nampix-releases/releases/latest"><img src="https://img.shields.io/badge/Download-Nampix-2E9EF7?style=for-the-badge&logo=github&logoColor=white" alt="Download Nampix" /></a>
  <img src="https://img.shields.io/badge/Built%20with-Go-00ADD8?style=for-the-badge&logo=go&logoColor=white" alt="Built with Go" />
  <img src="https://img.shields.io/badge/Windows%20%7C%20Linux-555?style=for-the-badge" alt="Windows and Linux" />
</p>

---

## 👋 Hey, I'm Ajay

I'm a backend developer who has been shipping production code since 2022, first as a freelancer and then on product teams. Most of my days are spent in **Spring Boot** and **PHP (Laravel, Yii2)**, designing REST APIs, shaping MySQL schemas, and making slow endpoints fast.

I've built **100+ APIs** for ERP, CRM, finance and clinic software. I enjoy the unglamorous stuff: clean data models, race conditions handled properly, and APIs that a frontend or mobile team can actually rely on.

**What I can help you with**

- 🔌 **REST APIs** for web and mobile apps, with auth, validation and clear docs
- 🗄️ **Database design and tuning**: indexing and schema refactors (cut query time by ~35% on one system)
- 🧩 **Business systems**: ERP, CRM, billing, booking and queue workflows
- 🛠️ **Rescue work**: picking up an existing Laravel or Spring codebase and making it stable

---

## 🧰 What I work with

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=java,spring,php,laravel,mysql,python,flask,django&theme=dark" alt="Backend skills" />
    <br/>
    <img src="https://skillicons.dev/icons?i=nodejs,express,react,js,flutter,dart,git,linux,aws,postman&theme=dark" alt="Frontend and tools" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Yii2-00758C?style=flat-square&logo=yii&logoColor=white" alt="Yii2" />
  <img src="https://img.shields.io/badge/REST%20APIs-2E9EF7?style=flat-square" alt="REST APIs" />
  <img src="https://img.shields.io/badge/JWT%20Auth-000000?style=flat-square&logo=jsonwebtokens&logoColor=white" alt="JWT" />
  <img src="https://img.shields.io/badge/MVC-555?style=flat-square" alt="MVC" />
</p>

---

## 🚀 Projects I'm proud of

### ♻️ Green Track: Waste Management Platform
**Spring Boot · Flask · Flutter · MySQL**

Admins assign collection duties, track waste metrics and resolve citizen complaints. A Python service classifies complaint severity so the urgent ones get handled first. It's split into an admin API, a citizen API, a Flask ML service and two Flutter apps.

### 🏥 Patient Queue Management System
**Spring Boot · MySQL · React + Vite**

A complete token queue system for clinics: patients book a token on their phone, a TV board shows who's being served, and reception staff run the line from a dashboard.

The interesting part is the backend. Token booking uses **pessimistic row locks** and a unique `(date, token)` constraint, so two patients tapping "book" at the same moment can never get the same number. Tokens reset daily with no cron job, and skipped patients move to the back without losing their token number.

<p>
  <a href="https://github.com/akg-21/queue-management-api"><img src="https://img.shields.io/badge/API-Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="API repo" /></a>
  <a href="https://github.com/akg-21/queue-management-ui"><img src="https://img.shields.io/badge/UI-React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="UI repo" /></a>
</p>

### 🧭 Career Compass V2
**React · Node.js · Express · MySQL**

An AI-powered career guidance and job platform with a separate frontend and backend. It handles sign-up and login, matches people to jobs, and runs on REST APIs built to scale for real use.

### 🛒 Spring Boot E-Commerce
**Spring Boot · Java · MySQL · JWT**

An e-commerce backend built the way enterprise Java teams do it: JWT authentication, full product and order CRUD, and tuned REST APIs on MySQL.

### 🚑 Get Your Services
**Laravel · REST APIs · Location APIs**

A location-based emergency services app that connects people to nearby responders in real time. The focus is low latency and reliable location matching, because every second counts in an emergency.

### 🩺 Fall Detection & Health Monitor
**Node.js · Python · WebSockets · AI**

A real-time health monitor that detects falls through camera and sensor input, sends instant alerts, tracks vitals, and shows everything on a live dashboard.

### 🧪 Smaller builds

| Project | Stack |
|---|---|
| **expenses-tracker** | JavaScript |
| **train-alert** | Python |
| **[multi-level affiliate payouts](https://github.com/akg-21/multi_level_affiliate_payout_system)** | PHP · MySQL |

---

## 🔭 What I'm up to right now

- 🧱 Shipping backend features at my full-time job
- 🚆 Hacking on **train-alert** and **Huddle** in the evenings
- 📚 Going deeper into **Spring Boot**: security, testing and clean service layers
- 🤝 Taking on **remote and freelance** backend projects

---

## 📈 On GitHub

<p align="center">
  <img height="160" src="https://github-readme-stats-fast.vercel.app/api?username=akg-21&show_icons=true&hide_border=true&bg_color=0d1117&title_color=2E9EF7&icon_color=2E9EF7&text_color=c9d1d9&rank_icon=github" alt="GitHub stats" />
  <img height="160" src="https://streak-stats.demolab.com/?user=akg-21&amp;hide_border=true&amp;background=0d1117&amp;ring=2E9EF7&amp;fire=2E9EF7&amp;currStreakNum=FFFFFF&amp;sideNums=FFFFFF&amp;currStreakLabel=2E9EF7&amp;sideLabels=C9D1D9&amp;dates=8B949E&amp;stroke=30363D" alt="GitHub streak" />
</p>

---

## 📬 Let's talk

Got an API to build, a slow system to fix, or a remote role that fits?

**Email:** [ajaykrishnan.g21@gmail.com](mailto:ajaykrishnan.g21@gmail.com) · **LinkedIn:** [ajaykg21](https://linkedin.com/in/ajaykg21) · **Portfolio:** [akg-21.vercel.app](https://akg-21.vercel.app)

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2E9EF7,100:0d1117&height=110&section=footer" alt="" />
</p>
