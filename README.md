# Hi, I'm Monish Dhanvantar Sambangi

**B.Tech Cyber Security student (2025–2029)** · Visakhapatnam, India · Open to **remote / work-from-home** SOC & security analyst internships

I learn by building things that actually run — then I look at how they break.

- 🔭 Current focus: SOC fundamentals — Linux, TCP/IP, log triage, Wireshark, MITRE ATT&CK, Wazuh
- 🛠️ I build with: Python, Java, JavaScript, HTML/CSS, React (familiar)
- 🎮 I also ship creative software: browser games, desktop games, and interactive web projects
- 📫 monishdhanvantar20@gmail.com · [+91 8341165084](tel:+918341165084) · [LinkedIn](https://linkedin.com/in/monish-dhanvantar-sambangi-954397377/)

---

## What I'm building now

### [security-log-analyzer](https://github.com/mdhanvantar-web/security-log-analyzer)
Python CLI that parses SSH-style auth logs, summarizes failed logins by IP/user/hour, and flags brute-force patterns in a rolling time window. No external dependencies, includes tests and sample data.

```bash
python log_analyzer.py sample_auth.log --threshold 5 --window-minutes 10
```

Why it matters: the same signals map to real SOC triage — password spray, repeated failures, and the escalation case where failures are followed by a successful login.

---

## Selected projects

| Project | What it is | Stack |
|---|---|---|
| [Neon Breach](https://github.com/mdhanvantar-web/neon-breach-game) | Solo-built browser 3D arena shooter — 5 enemy archetypes, wave modifiers, critical-hit detection, adaptive WebAudio score. [Play it](https://neon-breach-game-three.vercel.app) | JavaScript, Three.js, WebGL, WebAudio |
| [E-VARA](https://github.com/mdhanvantar-web/E-vara) | Privacy-first identity intelligence platform (fork/contributor). Traced client-side SHA-256 hashing, edge-worker processing, and risk scoring. | React, TypeScript, Supabase, Vite |
| [Netflix EDA](https://github.com/mdhanvantar-web/Netflix-EDA-Project) | Cleaned and explored a Netflix catalog dataset; visualized trends across genres, ratings and release years. | Python, Pandas, Matplotlib, Seaborn |
| [F1GAME](https://github.com/mdhanvantar-web/F1GAME) | Desktop driving game built from scratch — fixed-timestep loop, AABB collision, scoring. | Java, Swing |
| [Titanic Survival Prediction](https://github.com/mdhanvantar-web/Titanic-Survival-Prediction) | Supervised classification notebook: feature engineering, training, held-out evaluation. | Python, scikit-learn, Pandas |
| [Assignment Tracker](https://github.com/mdhanvantar-web/assignment-trams) | Semantic, responsive task tracker deployed publicly. [Live](https://assignment-trams.vercel.app) | HTML, CSS |

---

## Skills

- **Languages:** Python, Java, JavaScript (used) · C, TypeScript (familiar)
- **Security (learning / lab):** Linux CLI, TCP/IP, DNS, HTTP, Wireshark, Nmap, MITRE ATT&CK, Wazuh/SIEM basics
- **Web:** HTML5, CSS3, responsive design, React (familiar), Vite
- **Data:** Pandas, Matplotlib, Seaborn, scikit-learn fundamentals
- **Tools:** Git, GitHub, VS Code, Jupyter

---

## Currently learning

- Writing and testing Wazuh decoders/rules for auth-log alerts
- Mapping detections to MITRE ATT&CK techniques
- Building small Python security utilities with tests and clear READMEs

*Honest note: I don't claim production SOC experience or certifications I haven't earned. I show the work instead.*
