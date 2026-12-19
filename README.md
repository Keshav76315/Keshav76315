<div align="center">

<!-- ANIMATED HEADER BANNER -->

<img
  src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:111b2b,100:0d1117&height=175&section=header&text=Keshav%20Ghai&fontSize=52&fontColor=e6edf3&fontAlignY=40&desc=Systems%20%E2%80%A2%20AI%2FML%20%E2%80%A2%20Developer%20Tools&descSize=17&descColor=58a6ff&descAlignY=66&animation=fadeIn"
  alt="Keshav Ghai banner"
  width="100%"
/>

<!-- TYPING TAGLINE -->
<p align="center">
  <img
    src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&duration=3200&pause=1200&color=58A6FF&center=true&vCenter=true&width=640&lines=Building+software+from+first+principles.;Browser+engines%2C+ML+proxies+%26+local-first+tools.;Choosing+the+right+language+for+the+problem."
    alt="Typing tagline"
  />
</p>

<!-- QUICK LINKS -->
<p align="center">
  <a href="https://keshav-ghai.vercel.app">
    <img src="https://img.shields.io/badge/Portfolio-keshav--ghai.vercel.app-161b22?style=for-the-badge&logo=vercel&logoColor=58a6ff" alt="Portfolio" />
  </a>
  <a href="https://linkedin.com/in/keshav-ghai">
    <img src="https://img.shields.io/badge/LinkedIn-keshav--ghai-161b22?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iIzU4YTZmZiI+PHBhdGggZD0iTTE5IDNhMiAyIDAgMCAxIDIgMnYxNGEyIDIgMCAwIDEtMiAySDVhMiAyIDAgMCAxLTItMlY1YTIgMiAwIDAgMSAyLTJoMTRtLS41IDE1LjV2LTUuM2EzLjI2IDMuMjYgMCAwIDAtMy4yNi0zLjI2Yy0uODUgMC0xLjg0LjUyLTIuMjggMS4zdi0xLjExaC0yLjc5djguMzdoMi43OXYtNC45M2MwLS43Ny42Mi0xLjQgMS4zOS0xLjRhMS40IDEuNCAwIDAgMSAxLjQgMS40djQuOTNoMi43NU02Ljg4IDguNTZhMS42OCAxLjY4IDAgMCAwIDEuNjgtMS42OGMxLjY4IDEuNjggMCAwLS45My0xLjY4LTEuNjgtMS42OC0xLjY4IDAtMS42OC43NS0xLjY4IDEuNjhhMS42OSAxLjY5IDAgMCAwIDEuNjggMS42OG0xLjM5IDkuOTR2LTguMzdINS41djguMzdoMi43N3oiLz48L3N2Zz4=" alt="LinkedIn" />
  </a>
  <a href="mailto:ghaikeshav55@gmail.com">
    <img src="https://img.shields.io/badge/Email-ghaikeshav55%40gmail.com-161b22?style=for-the-badge&logo=gmail&logoColor=58a6ff" alt="Email" />
  </a>
</p>

</div>

---

## About Me

Aspiring software and ML developer based in **Punjab, India**. Most of my recent work goes past standard CRUD apps—I prefer building things where I have to understand how the underlying layer actually works, whether that's GPU rendering pipelines, reverse proxies running local ML inference, or privacy-first desktop tools.

- Working across **Rust**, **Go**, **Python**, and **TypeScript/JavaScript** depending on what the problem asks for.
- Co-building [**Asteria**](https://github.com/anzalkabeer/Asteria), a browser rendering engine written from scratch in Rust with [Anzal Kabeer](https://github.com/anzalkabeer).
- Currently focused on **systems engineering**, **applied machine learning**, **developer tooling**, and **local-first software**.

---

## Focus Areas

| Area                              | What I'm Building & Exploring                                                                                |
| :-------------------------------- | :----------------------------------------------------------------------------------------------------------- |
| **Systems & Graphics**            | HTML/CSS parsing, DOM/layout engines, GPU rendering (`wgpu` / WGSL), networking, and low-latency Go services |
| **AI & Applied ML**               | In-process ONNX inference, anomaly detection, clustering/recommendation pipelines, and local LLMs via Ollama |
| **Developer & Local-First Tools** | Reverse proxy middleware, privacy-respecting desktop trackers, telemetry dashboards, and practical utilities |
| **Full-Stack Web**                | TypeScript/React frontends paired with FastAPI, Express, MongoDB, Redis, or Supabase backends                |

---

## Featured Projects

### 1. [Asteria Rendering Engine (ARE)](https://github.com/anzalkabeer/Asteria)

> **Browser rendering engine built from scratch** · _Co-built with [Anzal Kabeer](https://github.com/anzalkabeer)_

Reads HTML and CSS, computes styles and layout, and paints frames on the GPU—without borrowing from Chromium, Gecko, or third-party web engine crates. Includes a hand-written HTML parser, CSS cascade with `@media` queries, arena-backed DOM, block/inline/flexbox layout, custom TLS networking (`rustls`), GPU-rendered glyphs (`glyphon`), and a tabbed `winit` browser shell with navigation history and live reflow.

`Rust (2024)` · `wgpu` · `WGSL` · `winit` · `glyphon` · `rustls`

---

### 2. [turboSH](https://github.com/Keshav76315/turboSH)

> **AI-assisted reverse proxy & anomaly-detection middleware**

High-throughput Go reverse proxy sitting in front of origin backends to inspect HTTP traffic without requiring GPUs. Runs a dual-loop defense: an embedded Isolation Forest **ONNX** model in-process via `onnxruntime_go` for low-latency anomaly scoring, paired with Python/PyTorch temporal sequence models (Transformer / LSTM / Markov) for multi-horizon threat forecasting. Also implements bounded LRU caching with `singleflight` collapse, per-IP token-bucket rate limiting, HMAC-SHA-256 IP redaction, and isolated Prometheus metrics + embedded real-time dashboards on `:9090`.

`Go` · `Gin` · `ONNX Runtime` · `Python` · `PyTorch` · `scikit-learn` · `Prometheus` · `Docker`

---

### 3. [Guidon's Eye](https://github.com/Keshav76315/guidons-eye)

> **Privacy-first local productivity coach for Windows**

Desktop focus tracker that keeps activity logs local instead of shipping screen history to the cloud. Captures active-window durations via `active-win` with automatic categorization, enforces soft non-destructive app blocking (minimizes distracting windows instead of killing processes, escalating only after repeated bypass attempts), and wraps an optional AI coaching layer (Gemini / Perplexity) in a circuit breaker for graceful offline degradation.

`Electron` · `JavaScript` · `HTML/CSS` · `Express` · `Socket.IO` · `MongoDB` · `active-win`

---

### 4. [EduPro Recommendation Engine](https://github.com/Keshav76315/recommendation-engine)

> **Learner segmentation & course recommendation pipeline** _(Unified Mentor internship project)_

Replaces generic course lists with segment-aware recommendations. Aggregates user transaction data into engagement, preference, and behavioral features, segments learners using K-Means clustering, blends cluster popularity with course rating quality, and serves an interactive Streamlit dashboard with PCA and radar-chart cluster exploration.

`Python` · `scikit-learn` · `Pandas` · `NumPy` · `Streamlit` · `Plotly`

---

### 5. [LawBuddy AI](https://github.com/Keshav76315/LawBuddy)

> **Local AI legal assistant & case workspace**

Runs entirely offline against custom local models via **Ollama** (`Modelfile` / `LawBuddy:latest`) with no external API calls. Combines legal Q&A chat, document drafting, and client/case/deadline tracking backed by a zero-setup local JSON store with `bcryptjs`-hashed session auth.

`Node.js` · `Express` · `Ollama` · `JavaScript` · `HTML/CSS`

---

<details>
<summary><b>More notable repositories</b></summary>
<br />

| Repository                                                                                           | Description                                                                                                          | Stack                                                     |
| :--------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------- |
| [**Archivio**](https://github.com/Keshav76315/archivio)                                              | Interactive Web 1.0/2.0 digital museum with timeline navigation, 3D elements, and URL submission                     | React · Vite · Three.js / R3F · FastAPI · Redis · MongoDB |
| [**Med-Safe**](https://github.com/Keshav76315/Med-Safe)                                              | Healthcare web app with medicine reminders, QR/OCR utilities, and E2E tests                                          | TypeScript · React · Supabase (PostgreSQL) · Playwright   |
| [**Synapse**](https://github.com/Keshav76315/synapse)                                                | Lightweight note-keeping web application                                                                             | TypeScript · React 19 · Vite · DOMPurify                  |
| [**ML-models**](https://github.com/Keshav76315/ML-models)                                            | Collection of ML/CV/NLP experiments (tumor detection, leaf disease, mask detection, sentiment, toxicity, clustering) | Python · TensorFlow · scikit-learn · OpenCV · Jupyter     |
| [**Portfolio**](https://keshav-ghai.vercel.app) ([source](https://github.com/Keshav76315/portfolio)) | Personal developer portfolio website                                                                                 | TypeScript · React · Vite · Tailwind CSS · Framer Motion  |

</details>

---

## Languages & Tools

<div align="center">

### Programming Languages

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/rust/E6EDF3" />
    <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/rust/rust-original.svg" alt="Rust" title="Rust" width="38" height="38" />
  </picture>&nbsp;&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/go/go-original.svg" alt="Go" title="Go" width="38" height="38" />&nbsp;&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/python/python-original.svg" alt="Python" title="Python" width="38" height="38" />&nbsp;&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/typescript/typescript-original.svg" alt="TypeScript" title="TypeScript" width="38" height="38" />&nbsp;&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/javascript/javascript-original.svg" alt="JavaScript" title="JavaScript" width="38" height="38" />&nbsp;&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/html5/html5-original.svg" alt="HTML5" title="HTML5" width="38" height="38" />&nbsp;&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/css3/css3-original.svg" alt="CSS3" title="CSS3" width="38" height="38" />
</p>

### Frontend & Desktop

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/react/react-original.svg" alt="React" title="React" width="38" height="38" />&nbsp;&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/electron/electron-original.svg" alt="Electron" title="Electron" width="38" height="38" />&nbsp;&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/tailwindcss/tailwindcss-original.svg" alt="Tailwind CSS" title="Tailwind CSS" width="38" height="38" />&nbsp;&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/vitejs/vitejs-original.svg" alt="Vite" title="Vite" width="38" height="38" />&nbsp;&nbsp;&nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/threedotjs/E6EDF3" />
    <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/threejs/threejs-original.svg" alt="Three.js" title="Three.js" width="38" height="38" />
  </picture>&nbsp;&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/streamlit/streamlit-original.svg" alt="Streamlit" title="Streamlit" width="38" height="38" />
</p>

### Backend & APIs

<p align="center">
  <img src="https://cdn.simpleicons.org/gin/00ADD8" alt="Gin" title="Gin (Go)" width="38" height="38" />&nbsp;&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/fastapi/fastapi-original.svg" alt="FastAPI" title="FastAPI" width="38" height="38" />&nbsp;&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/nodejs/nodejs-original.svg" alt="Node.js" title="Node.js" width="38" height="38" />&nbsp;&nbsp;&nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/express/E6EDF3" />
    <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/express/express-original.svg" alt="Express" title="Express" width="38" height="38" />
  </picture>&nbsp;&nbsp;&nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/socketdotio/E6EDF3" />
    <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/socketio/socketio-original.svg" alt="Socket.IO" title="Socket.IO" width="38" height="38" />
  </picture>
</p>

### AI & Machine Learning

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/pytorch/pytorch-original.svg" alt="PyTorch" title="PyTorch" width="38" height="38" />&nbsp;&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/tensorflow/tensorflow-original.svg" alt="TensorFlow" title="TensorFlow" width="38" height="38" />&nbsp;&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/scikitlearn/scikitlearn-original.svg" alt="scikit-learn" title="scikit-learn" width="38" height="38" />&nbsp;&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/onnx/E6EDF3" alt="ONNX" title="ONNX / ONNX Runtime" width="38" height="38" />&nbsp;&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/ollama/E6EDF3" alt="Ollama" title="Ollama" width="38" height="38" />&nbsp;&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/numpy/numpy-original.svg" alt="NumPy" title="NumPy" width="38" height="38" />&nbsp;&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/pandas/pandas-original.svg" alt="Pandas" title="Pandas" width="38" height="38" />&nbsp;&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/opencv/opencv-original.svg" alt="OpenCV" title="OpenCV" width="38" height="38" />
</p>

### Databases & Storage

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/mongodb/mongodb-original.svg" alt="MongoDB" title="MongoDB" width="38" height="38" />&nbsp;&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/redis/redis-original.svg" alt="Redis" title="Redis" width="38" height="38" />&nbsp;&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/supabase/supabase-original.svg" alt="Supabase" title="Supabase" width="38" height="38" />&nbsp;&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/postgresql/postgresql-original.svg" alt="PostgreSQL" title="PostgreSQL" width="38" height="38" />
</p>

### Tools & Infrastructure

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/docker/docker-original.svg" alt="Docker" title="Docker" width="38" height="38" />&nbsp;&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/prometheus/prometheus-original.svg" alt="Prometheus" title="Prometheus" width="38" height="38" />&nbsp;&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/git/git-original.svg" alt="Git" title="Git" width="38" height="38" />&nbsp;&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/githubactions/githubactions-original.svg" alt="GitHub Actions" title="GitHub Actions" width="38" height="38" />&nbsp;&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/linux/linux-original.svg" alt="Linux" title="Linux" width="38" height="38" />&nbsp;&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/jupyter/jupyter-original.svg" alt="Jupyter" title="Jupyter" width="38" height="38" />&nbsp;&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/playwright/playwright-original.svg" alt="Playwright" title="Playwright" width="38" height="38" />&nbsp;&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/vercel/E6EDF3" alt="Vercel" title="Vercel" width="38" height="38" />
</p>

</div>

---

## GitHub Activity & Stats

<div align="center">

<p align="center">
  <img
    height="170"
    src="https://github-readme-stats.vercel.app/api?username=Keshav76315&show_icons=true&include_all_commits=true&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=58a6ff&icon_color=58a6ff&text_color=c9d1d9"
    alt="Keshav76315's GitHub Stats"
  />
  <img
    height="170"
    src="https://github-readme-stats.vercel.app/api/top-langs/?username=Keshav76315&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=58a6ff&text_color=c9d1d9&langs_count=6&hide=html,css,jupyter%20notebook"
    alt="Keshav76315's Top Languages"
  />
</p>

<p align="center">
  <sub>Note: Language percentages reflect repositories owned under <code>Keshav76315</code> and exclude Rust code from the co-built <a href="https://github.com/anzalkabeer/Asteria">Asteria</a> repository.</sub>
</p>

<p align="center">
  <img
    height="165"
    src="https://streak-stats.demolab.com/?user=Keshav76315&theme=tokyonight&hide_border=true&background=0d1117&ring=58a6ff&fire=58a6ff&currStreakLabel=58a6ff&sideLabels=c9d1d9&currStreakNum=e6edf3&sideNums=e6edf3&dates=8b949e"
    alt="Keshav76315's GitHub Streak"
  />
</p>

<p align="center">
  <img
    width="82%"
    src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Keshav76315&theme=github_dark"
    alt="Keshav76315's Contribution Activity Graph"
  />
</p>

</div>

---

## Contribution Graph

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Keshav76315/Keshav76315/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Keshav76315/Keshav76315/output/github-contribution-grid-snake.svg" />
  <img alt="GitHub contribution grid snake animation" src="https://raw.githubusercontent.com/Keshav76315/Keshav76315/output/github-contribution-grid-snake-dark.svg" width="100%" />
</picture>

</div>

---

## Connect With Me

<div align="center">

<p align="center">
  <a href="https://github.com/Keshav76315">
    <img src="https://img.shields.io/badge/GitHub-Keshav76315-161b22?style=for-the-badge&logo=github&logoColor=e6edf3" alt="GitHub" />
  </a>
  <a href="https://keshav-ghai.vercel.app">
    <img src="https://img.shields.io/badge/Portfolio-keshav--ghai.vercel.app-161b22?style=for-the-badge&logo=vercel&logoColor=58a6ff" alt="Portfolio" />
  </a>
  <a href="https://linkedin.com/in/keshav-ghai">
    <img src="https://img.shields.io/badge/LinkedIn-keshav--ghai-161b22?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iIzU4YTZmZiI+PHBhdGggZD0iTTE5IDNhMiAyIDAgMCAxIDIgMnYxNGEyIDIgMCAwIDEtMiAySDVhMiAyIDAgMCAxLTItMlY1YTIgMiAwIDAgMSAyLTJoMTRtLS41IDE1LjV2LTUuM2EzLjI2IDMuMjYgMCAwIDAtMy4yNi0zLjI2Yy0uODUgMC0xLjg0LjUyLTIuMjggMS4zdi0xLjExaC0yLjc5djguMzdoMi43OXYtNC45M2MwLS43Ny42Mi0xLjQgMS4zOS0xLjRhMS40IDEuNCAwIDAgMSAxLjQgMS40djQuOTNoMi43NU02Ljg4IDguNTZhMS42OCAxLjY4IDAgMCAwIDEuNjgtMS42OGMxLjY4IDEuNjggMCAwLS45My0xLjY4LTEuNjgtMS42OC0xLjY4IDAtMS42OC43NS0xLjY4IDEuNjhhMS42OSAxLjY5IDAgMCAwIDEuNjggMS42OG0xLjM5IDkuOTR2LTguMzdINS41djguMzdoMi43N3oiLz48L3N2Zz4=" alt="LinkedIn" />
  </a>
  <a href="mailto:ghaikeshav55@gmail.com">
    <img src="https://img.shields.io/badge/Email-ghaikeshav55%40gmail.com-161b22?style=for-the-badge&logo=gmail&logoColor=58a6ff" alt="Email" />
  </a>
</p>

<!-- CLOSING WAVE -->

<img
  src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:111b2b,100:0d1117&height=95&section=footer"
  alt="Footer wave"
  width="100%"
/>

</div>
