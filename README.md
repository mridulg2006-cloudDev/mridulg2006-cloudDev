<!-- Header -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0EA5E9,100:6366F1&height=190&section=header&text=Mridul%20Gupta&fontSize=52&fontColor=FFFFFF&fontAlignY=36&desc=Full-stack%20developer%20%C2%B7%20ships%20end-to-end%2C%20tested%20projects&descSize=17&descAlignY=58&animation=fadeIn" width="100%" alt="Mridul Gupta — full-stack developer who ships end-to-end, tested projects" />
</p>

<p align="center">
  <a href="https://github.com/mridulg2006-cloudDev">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=3000&pause=900&color=0EA5E9&center=true&vCenter=true&width=520&lines=Full-stack+web+developer;Building+F1+data+dashboards;Shipping+end-to-end%2C+tested+projects;Using+AI+as+a+multiplier%2C+not+a+replacement" alt="Typing animation: Full-stack web developer · Building F1 data dashboards · Shipping end-to-end, tested projects · Using AI as a multiplier, not a replacement" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Open%20to-Internships%20%26%20Full--time-0EA5E9?style=flat-square" alt="Open to internships and full-time roles" />
  <img src="https://img.shields.io/badge/B.Tech%20CSE-Class%20of%202027-6366F1?style=flat-square" alt="B.Tech CSE, class of 2027" />
  <img src="https://img.shields.io/badge/Based%20in-India-0EA5E9?style=flat-square" alt="Based in India" />
</p>

## ⚡ Recruiter snapshot

| | |
|---|---|
| **Role sought** | Software engineering internship or full-time role · full-stack web first ([role fit ↓](#-roles-my-projects-point-to)) |
| **Education** | B.Tech Computer Science & Engineering, SRM University Delhi-NCR · graduating **2027** |
| **Location** | India |
| **Core stack** | TypeScript · React · Next.js · Node.js / Express · Python / FastAPI · MongoDB |
| **Proof** | 6 featured projects below, each scored against my own audit rubric · 4 have automated tests, 2 run them in CI |
| **Contact** | <a href="https://github.com/mridulg2006-cloudDev"><img src="https://img.shields.io/badge/GitHub-mridulg2006--cloudDev-0EA5E9?style=flat-square&logo=github&logoColor=white" alt="GitHub profile" /></a> |

<!-- Add LinkedIn / email badges here when you want them public, e.g.
<a href="https://www.linkedin.com/in/YOUR-HANDLE"><img src="https://img.shields.io/badge/LinkedIn-Connect-0EA5E9?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
-->

## 👋 About me

- Final-year CSE student who builds and ships projects end-to-end: UI/UX, frontend, backend and data.
- Web development first; mobile, game dev, AI/ML and, long term, systems programming next.
- Systems thinker. I use AI as a multiplier for my own judgement, not as a replacement for it.
- Since my first year I've run a 400+ member student community where we share what we learn.
- Formula 1 fan, which is how PitWall 360° started.

## 🛠️ How I build

| Stage | What I do | Where you can see it |
|---|---|---|
| **Before** | Write the spec first: problem, users, phases, hard rules and a build checklist | AutoRev's landing and dashboard specs and roadmap; PitWall's phase checklist and hard rules |
| **During** | Skeleton first, then one module at a time; split by tiers so two layers are never broken at once | PitWall's Basic → Intermediate → Hero tiers; AutoRev's one-folder-per-engine pipeline |
| **After** | Audit each project against a written rubric (features vs. docs, build, tests, code quality), fix the gaps, re-audit | WeatherLens and PassGen gained test suites and honest READMEs in their re-audits (scores below) |

## 🎯 Roles my projects point to

| Role | Evidence from my projects |
|---|---|
| **Full-stack developer** | Three-tier apps: React frontend → Express or FastAPI API → MongoDB, plus a Python ML service (QueueLess, DwellIQ); Next.js + FastAPI + Celery (AutoRev) |
| **Frontend / UI engineer** | Responsive, animated interfaces tested down to 390 px (WeatherLens, PitWall); Next.js analyst dashboard (AutoRev) |
| **Backend / API developer** | JWT auth with refresh, role-based access, rate limits, validation; async job queue with progress polling (QueueLess, DwellIQ, AutoRev) |
| **Security-minded engineer** | Static malware-analysis pipeline with MITRE ATT&CK mapping and YARA output (AutoRev, team); CSPRNG password generation (PassGen); hardened uploads |
| **ML-integrated product developer** | Models served behind APIs with explainability: SHAP and confidence ranges (DwellIQ), wait-time prediction (QueueLess) |
| **Edge / DevOps-leaning developer** | Cloudflare Pages + Workers with KV caching, deployed from GitHub Actions; tests gate CI (PitWall, PassGen) |

<sub>What drives me: owning a product from the spec to a deployed, tested build, and being honest about where each one stands.</sub>

## 🚀 Featured projects

<!-- Scores come from my self-audit repo (rubric: features vs docs, run/build, tests, code quality, docs accuracy). -->

<table>
<tr>
<td width="50%" valign="top">

### 🏎️ PitWall 360° (NewGen)
Real-time Formula 1 dashboard: race countdown, standings, last-race podium, qualifying and season calendar.

<img src="https://img.shields.io/badge/HTML%2FCSS%2FJS-vanilla-0EA5E9?style=flat-square&logo=javascript&logoColor=white" alt="Vanilla HTML, CSS and JavaScript" />
<img src="https://img.shields.io/badge/Cloudflare-Pages%20%2B%20Workers-0EA5E9?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare Pages and Workers" />
<img src="https://img.shields.io/badge/node%3Atest-228%20tests-6366F1?style=flat-square&logo=nodedotjs&logoColor=white" alt="node:test, 228 tests" />

- 8 panels fed by the Jolpica F1 API with a cache → API → stale → skeleton fallback, so a panel never renders blank
- Cloudflare Worker gateway with KV caching and an auto-updating news feed
- 228 tests run under 3 timezones; GitHub Actions deploys Pages and the Worker

<img src="./assets/scores/pitwall.svg" width="280" alt="Self-audited completion: 81.0/100" /><br/>
🟡 **Polishing**

[Repo](https://github.com/mridulg2006-cloudDev/PitWall-360--NewGen) · [Live demo](https://pitwall360.pages.dev)

</td>
<td width="50%" valign="top">

### 🛡️ AutoRev MCP 2.0
AI-assisted static malware analysis: upload a binary, get behaviours, MITRE ATT&CK mapping, a CVSS-style score and a verdict. It never executes the file.

<img src="https://img.shields.io/badge/Next.js-15-0EA5E9?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js 15" />
<img src="https://img.shields.io/badge/FastAPI-Celery%20%2B%20Redis-0EA5E9?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI with Celery and Redis" />
<img src="https://img.shields.io/badge/Radare2%20%C2%B7%20Ghidra%20%C2%B7%20CAPA-engines-6366F1?style=flat-square" alt="Radare2, Ghidra and CAPA engines" />

- Async upload → analysis pipeline (FastAPI + Celery + Redis) producing JSON and PDF reports
- MITRE ATT&CK heatmap, IOC extraction, YARA rule generation, analysis history and a plugin loader
- MCP server exposes the analyser as tools for AI agents; uploads are MIME-checked, size-capped and rate-limited

👥 Team project with **Himanshu Shekhar** and **Ishan Jyoti** · SRM University Delhi-NCR

<img src="./assets/scores/autorev.svg" width="280" alt="Self-audited completion: 71.3/100" /><br/>
🟡 **Polishing**

[Repo](https://github.com/mridulg2006-cloudDev/4-AutoRev-2.0)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🕐 QueueLess
Virtual queue platform for Indian banks, hospitals and government offices: volunteers log counter data, and an ML model predicts wait times.

<img src="https://img.shields.io/badge/React-Vite-0EA5E9?style=flat-square&logo=react&logoColor=white" alt="React with Vite" />
<img src="https://img.shields.io/badge/Express-MongoDB-0EA5E9?style=flat-square&logo=express&logoColor=white" alt="Express and MongoDB" />
<img src="https://img.shields.io/badge/FastAPI-scikit--learn-6366F1?style=flat-square&logo=scikitlearn&logoColor=white" alt="FastAPI with scikit-learn" />

- Random-forest wait-time prediction with Green / Yellow / Orange / Red crowd bands
- Counter allocation that assigns each visitor to the counter with the shortest estimated wait
- User / volunteer / admin roles, email-OTP signup, JWT refresh, login lockout and rate limits

<img src="./assets/scores/queueless.svg" width="280" alt="Self-audited completion: 75.1/100" /><br/>
🟡 **Polishing**

[Repo](https://github.com/mridulg2006-cloudDev/5-QueueLess)

</td>
<td width="50%" valign="top">

### 🏠 DwellIQ Homes
AI real-estate platform for India: a property price estimator that also explains its prediction.

<img src="https://img.shields.io/badge/React-TypeScript-0EA5E9?style=flat-square&logo=typescript&logoColor=white" alt="React with TypeScript" />
<img src="https://img.shields.io/badge/Express-MongoDB-0EA5E9?style=flat-square&logo=express&logoColor=white" alt="Express and MongoDB" />
<img src="https://img.shields.io/badge/FastAPI-LightGBM%20%2B%20SHAP-6366F1?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI with LightGBM and SHAP" />

- 5-step price-estimator wizard → Express API → LightGBM model
- Top-3 SHAP feature explanations and a confidence score from quantile models
- JWT auth, Zod validation, Helmet and rate limiting on the API

<img src="./assets/scores/dwelliq.svg" width="280" alt="Self-audited completion: 67.5/100" /><br/>
🔵 **In progress**

[Repo](https://github.com/mridulg2006-cloudDev/2-DweLLIQ)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ⛅ WeatherLens
Single-page weather app with current, 24-hour and 7-day forecasts and a theme that follows the weather.

<img src="https://img.shields.io/badge/React-Vite-0EA5E9?style=flat-square&logo=react&logoColor=white" alt="React with Vite" />
<img src="https://img.shields.io/badge/Tailwind-Recharts-0EA5E9?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS and Recharts" />
<img src="https://img.shields.io/badge/Vitest-41%20tests-6366F1?style=flat-square&logo=vitest&logoColor=white" alt="Vitest, 41 tests" />

- City autocomplete with keyboard navigation, GPS location and °C / °F toggle
- Weather-driven theme with rain and snow particles, plus trend charts
- Responsive down to 390 px; clear error states with Retry

<img src="./assets/scores/weatherlens.svg" width="280" alt="Self-audited completion: 98.0/100" /><br/>
🟢 **Demo-ready**

[Repo](https://github.com/mridulg2006-cloudDev/1-WeatherLens) · [Screenshot](./assets/projects/weatherlens.jpg)

</td>
<td width="50%" valign="top">

### 🔐 PassGen
Terminal CLI that builds personalised passwords from your chosen length, character sets, word, digits, symbols and initials.

<img src="https://img.shields.io/badge/Python-CLI-0EA5E9?style=flat-square&logo=python&logoColor=white" alt="Python CLI" />
<img src="https://img.shields.io/badge/pytest-296%20cases-6366F1?style=flat-square&logo=pytest&logoColor=white" alt="pytest, 296 test cases" />
<img src="https://img.shields.io/badge/GitHub%20Actions-CI-0EA5E9?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions CI" />

- Uses the `secrets` CSPRNG and a Fisher-Yates shuffle; no `random` module
- Interactive mode plus a scriptable flag mode with clear argparse errors
- 1–10 strength meter with targeted tips; CI runs on Python 3.9, 3.12 and 3.13

<img src="./assets/scores/passgen.svg" width="280" alt="Self-audited completion: 96.1/100" /><br/>
🟢 **Demo-ready**

[Repo](https://github.com/mridulg2006-cloudDev/3-PassGen)

</td>
</tr>
</table>

<sub>**Self-audited completion** is scored out of 100 against my own rubric: features vs. docs, run/build, tests, code quality and docs accuracy. 🟢 Demo-ready ≥ 85 · 🟡 Polishing 70–84 · 🔵 In progress &lt; 70. These are my own audits, not external ratings.</sub>

## 🧰 Tech stack

<sub>Only tools used in the projects above.</sub>

| | |
|---|---|
| **Languages** | <img src="https://skillicons.dev/icons?i=ts,js,py,html,css" height="40" alt="TypeScript, JavaScript, Python, HTML, CSS" /> |
| **Frontend** | <img src="https://skillicons.dev/icons?i=react,nextjs,vite,tailwind" height="40" alt="React, Next.js, Vite, Tailwind CSS" /> |
| **Backend** | <img src="https://skillicons.dev/icons?i=nodejs,express,fastapi" height="40" alt="Node.js, Express, FastAPI" /> |
| **Data & DevOps** | <img src="https://skillicons.dev/icons?i=mongodb,redis,sqlite,sklearn,docker,cloudflare,githubactions" height="40" alt="MongoDB, Redis, SQLite, scikit-learn, Docker, Cloudflare, GitHub Actions" /> |
| **Tools** | <img src="https://skillicons.dev/icons?i=git,github,vitest,pnpm" height="40" alt="Git, GitHub, Vitest, pnpm" /> |

## 📊 GitHub stats

<!--
  The cards below use the free public instances of github-readme-stats, streak-stats and
  activity-graph. They are rate-limited and sometimes show an error image for a while.
  For a reliable version, self-host github-readme-stats with your own token and swap the base URL.
  The snake further down is generated by this repo's own workflow, so it doesn't depend on them.
-->

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=mridulg2006-cloudDev&show_icons=true&hide_border=true&bg_color=0D1117&title_color=0EA5E9&icon_color=6366F1&text_color=C9D1D9" />
    <img src="https://github-readme-stats.vercel.app/api?username=mridulg2006-cloudDev&show_icons=true&hide_border=true&bg_color=FFFFFF&title_color=0284C7&icon_color=6366F1&text_color=24292F" height="165" alt="GitHub stats for mridulg2006-cloudDev" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=mridulg2006-cloudDev&layout=compact&hide_border=true&bg_color=0D1117&title_color=0EA5E9&text_color=C9D1D9" />
    <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=mridulg2006-cloudDev&layout=compact&hide_border=true&bg_color=FFFFFF&title_color=0284C7&text_color=24292F" height="165" alt="Most used languages" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=mridulg2006-cloudDev&hide_border=true&background=0D1117&ring=0EA5E9&fire=6366F1&currStreakLabel=0EA5E9&sideLabels=C9D1D9&currStreakNum=C9D1D9&sideNums=C9D1D9&dates=8B949E&stroke=30363D" />
    <img src="https://streak-stats.demolab.com?user=mridulg2006-cloudDev&hide_border=true&background=FFFFFF&ring=0284C7&fire=6366F1&currStreakLabel=0284C7&sideLabels=24292F&currStreakNum=24292F&sideNums=24292F&dates=57606A&stroke=D0D7DE" width="480" alt="GitHub contribution streak" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-activity-graph.vercel.app/graph?username=mridulg2006-cloudDev&bg_color=0D1117&color=C9D1D9&line=0EA5E9&point=6366F1&area=true&area_color=0EA5E9&title_color=0EA5E9&hide_border=true" />
    <img src="https://github-readme-activity-graph.vercel.app/graph?username=mridulg2006-cloudDev&bg_color=FFFFFF&color=24292F&line=0284C7&point=6366F1&area=true&area_color=0284C7&title_color=0284C7&hide_border=true" width="100%" alt="Contribution activity graph" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/mridulg2006-cloudDev/mridulg2006-cloudDev/output/github-contribution-grid-snake-dark.svg" />
    <img src="https://raw.githubusercontent.com/mridulg2006-cloudDev/mridulg2006-cloudDev/output/github-contribution-grid-snake.svg" width="100%" alt="Snake animation eating the contribution grid" />
  </picture>
</p>

## 🔭 Currently

- Bringing every project up to the same bar: honest READMEs, one-command setup and automated tests in CI.
- Next up: refreshing PitWall's README to match the deployed state, adding a test suite and env template to QueueLess, and landing AutoRev's CI and build fixes.
- Learning focus: deeper testing practice on full-stack apps, then mobile development.

## 🤝 Connect

<p align="center">
  <a href="https://github.com/mridulg2006-cloudDev"><img src="https://img.shields.io/badge/GitHub-mridulg2006--cloudDev-0EA5E9?style=flat-square&logo=github&logoColor=white" alt="GitHub profile" /></a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:6366F1,100:0EA5E9&height=110&section=footer&animation=twinkling" width="100%" alt="Footer wave" />
</p>
