# Hi, I'm Aris 👋

**Systems Analyst · Intelligent Automation · Data · Home lab**

[![Website](https://img.shields.io/badge/Website-0C6470?style=flat&logo=githubpages&logoColor=white)](https://ar1syr0.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/aristeidis-syrogiannis)

I connect business systems for a living, then build tools, automations and home-lab projects in whatever spare time survives. Release schedule: a few times a year, unfortunately.

*(Only personal projects here. Well, some of them.)*

---

### 🧭 About me

- 🔗 **Day job:** Senior Systems Analyst in business transformation. I translate between finance and IT, two groups who are both convinced they speak the same language.
- 🧠 **Intelligent operations:** bringing AI and agentic automation into business processes, so the bots can handle the exceptions too, not just the happy path from the demo.
- 🏠 **Off hours:** home lab, small hardware, and tools I wanted but couldn't find (or didn't trust with my data).
- 🌱 **Currently learning:** RAG and agentic AI, plus software testing (ISTQB CTFL), so I can break things professionally.
- 📍 Glasgow, Scotland, where the weather makes indoor hobbies a survival strategy.

---

### 🧰 What I actually do

| On the CV | In practice |
|---|---|
| Business & systems analysis | Finding out what people need, which is rarely what they asked for |
| Process modelling (BPMN, UML) | Drawing boxes until the process admits what it really does |
| Product ownership & backlog | Saying "not this sprint" politely, several times a week |
| Agile delivery (Scrum, Kanban) | Keeping the stand-up under 15 minutes. Mostly. |
| Project & stakeholder management | Getting everyone to agree on one deadline, then defending it |
| UAT & release validation | Clicking everything twice so users only have to click it once |
| SQL & reporting | Proving the numbers reconcile before anyone asks |
| RPA & intelligent automation | Teaching bots the job, then teaching them what to do when it goes wrong |


---

### 🚀 Projects

#### 🧠 AI & automation

**🩹 [Herodicus](https://github.com/ar1syr0/Herodicus)** · Offline-first, safety-gated first aid assistant built to run on an 8GB MacBook Air. Red-flag emergencies bypass the LLM entirely via a 0ms regex gate for instant 999 steps; routine questions pull from local PDF manuals with citations, or refuse cleanly if it's out of scope. Built right after my RAG & Agentic AI course, because cloud APIs and first aid don't mix. (proof of concept)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat) ![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat&logo=ollama&logoColor=white) ![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6F00?style=flat) ![Gradio](https://img.shields.io/badge/Gradio-F97316?style=flat)

**🤖 [Hermes Agent fleet](https://github.com/ar1syr0/Hermes)** · Four agents on Hermes Agent: a manager, plus analyst, engineer and ops, each on a different model and provider. The manager has no terminal and no file access on purpose, so delegating is the only thing it can do. Some would call that realistic. Shared task board, controlled from Telegram.

![Hermes Agent](https://img.shields.io/badge/Hermes_Agent-555555?style=flat) ![Multi-agent](https://img.shields.io/badge/Multi--agent-6E40C9?style=flat) ![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=flat&logo=telegram&logoColor=white)

#### 🏠 Home lab & hardware

**🧳 [Project Companion](https://github.com/ar1syr0/companion/)** · Travel mini PC built around one engineering requirement: it must fit in my cable organiser. Collects backups from every device in the room and relays them home to TrueNAS over Tailscale, doubles as a failsafe desktop, and runs retro games on the hotel TV, because it was just sitting there. Rebuilt from a single Ansible playbook.

![Debian](https://img.shields.io/badge/Debian_13-A81D33?style=flat&logo=debian&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white) ![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat&logo=ansible&logoColor=white) ![Tailscale](https://img.shields.io/badge/Tailscale-242424?style=flat&logo=tailscale&logoColor=white) ![Syncthing](https://img.shields.io/badge/Syncthing-0891D1?style=flat&logo=syncthing&logoColor=white) ![TrueNAS](https://img.shields.io/badge/TrueNAS-0095D5?style=flat&logo=truenas&logoColor=white)

**👁️ [The Watcher](https://github.com/ar1syr0/the_watcher)** · Network watchdog on a single Arduino UNO R4 WiFi, so when the internet drops I know exactly whom to blame: Wi-Fi, router, ISP or endpoint. Logs every incident and serves its own dashboard and JSON API straight from the board.

![Arduino](https://img.shields.io/badge/Arduino_UNO_R4-00878F?style=flat&logo=arduino&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat&logo=cplusplus&logoColor=white)

#### 📊 Data & tools

**💪 [Fit Dashboard](https://github.com/ar1syr0/Fit_Dashboard)** · Fitbit decided users couldn't be trusted with their own data on a big screen, so I rebuilt the dashboard myself. Fitbit API and Cronometer nutrition data piped through Apps Script into Sheets and Looker Studio. Zero running cost, maximum spite.

![Fitbit API](https://img.shields.io/badge/Fitbit_API-00B0B9?style=flat&logo=fitbit&logoColor=white) ![Apps Script](https://img.shields.io/badge/Apps_Script-4285F4?style=flat&logo=googleappsscript&logoColor=white) ![Google Sheets](https://img.shields.io/badge/Google_Sheets-34A853?style=flat&logo=googlesheets&logoColor=white) ![Looker Studio](https://img.shields.io/badge/Looker_Studio-4285F4?style=flat&logo=looker&logoColor=white)

**🔍 [HAR Analyzer](https://github.com/ar1syr0/har-analyzer)** · Because raw JSON at 1am is a horror movie. Flags errors, slow and unresolved requests, with timing stats and charts. Runs entirely in your browser, because uploading sensitive captures to a random online HAR viewer is a bold career move.

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black) ![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=flat&logo=chartdotjs&logoColor=white) ![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat&logo=bootstrap&logoColor=white)

**🔥 [macOS Bloat Cremator](https://github.com/ar1syr0/MacOS_Bloat_Cremator/)** · For everyone who never asked for Stocks, Chess and Tips. zsh script that silences Siri, telemetry and other background daemons, then lets you choose which bundled apps to evict. Tested on macOS Tahoe. Read the warnings first. Seriously.

![macOS](https://img.shields.io/badge/macOS_Tahoe-000000?style=flat&logo=apple&logoColor=white) ![Zsh](https://img.shields.io/badge/Zsh-F15A24?style=flat&logo=zsh&logoColor=white)

---

### 🎓 Certifications

*Officially qualified to say "let's take that offline".*

![IBM](https://img.shields.io/badge/IBM-RAG_%26_Agentic_AI-054ADA?style=flat&logo=ibm&logoColor=white) ![CSPO](https://img.shields.io/badge/CSPO-Scrum_Alliance-009FDA?style=flat) ![CSM](https://img.shields.io/badge/CSM-Scrum_Alliance-009FDA?style=flat) ![Google PM](https://img.shields.io/badge/Google-Project_Management-4285F4?style=flat&logo=google&logoColor=white) ![Google BI](https://img.shields.io/badge/Google-Business_Intelligence-4285F4?style=flat&logo=google&logoColor=white) ![Google DA](https://img.shields.io/badge/Google-Data_Analytics-4285F4?style=flat&logo=google&logoColor=white)

---

*Built out of spite, refined out of necessity.*
