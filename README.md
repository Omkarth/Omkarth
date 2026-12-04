<div align="center">

<!-- Animated Header Banner -->
<img src="https://capsule-render.vercel.app/api?type=venom&color=0:00e5ff,50:7c4dff,100:ff4081&height=280&section=header&text=Omkar%20Thombre&fontColor=ffffff&fontSize=60&fontAlignY=40&desc=%E2%9A%A1%20Security%20Engineer%20%7C%20ML%20Engineer%20%7C%20Teaching%20Assistant%20%E2%9A%A1&descSize=16&descAlignY=62&animation=twinkling" width="100%" />

<!-- Animated Typing -->
<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=24&duration=2500&pause=800&color=00E5FF&center=true&vCenter=true&random=false&width=760&height=45&lines=%F0%9F%A7%A0+Pretrained+a+1.13B+security+LLM+from+scratch;%F0%9F%8E%93+Master's+in+Cybersecurity+%26+AI+%40+Adelaide+University;%F0%9F%94%90+TA+across+three+cybersecurity+courses;%F0%9F%95%B5%EF%B8%8F+Malware+analysis+%C2%B7+SOC+%C2%B7+Red-teaming+LLMs" alt="Typing SVG" /></a>

<br/>

<!-- Social Badges -->
<a href="https://www.omkarthombre.com/"><img src="https://img.shields.io/badge/%F0%9F%8C%90_omkarthombre.com-00e5ff?style=for-the-badge&logoColor=0a0a0f" /></a>&nbsp;
<a href="https://www.omkarthombre.com/resume.pdf"><img src="https://img.shields.io/badge/R%C3%A9sum%C3%A9-7c4dff?style=for-the-badge&logo=readthedocs&logoColor=white" /></a>&nbsp;
<a href="https://www.linkedin.com/in/omkar-thombre/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>&nbsp;
<a href="https://huggingface.co/Omk07"><img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" /></a>&nbsp;
<a href="mailto:unientreeomkar@gmail.com"><img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>

<br/><br/>

<!-- Profile Views + Followers -->
<img src="https://komarev.com/ghpvc/?username=Omkarth&color=00e5ff&style=flat-square&label=Profile+Views" />
&nbsp;&nbsp;
<img src="https://img.shields.io/github/followers/Omkarth?label=Followers&style=flat-square&color=7c4dff&labelColor=1a1a2e" />

</div>

<br/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%" />

## <img src="https://media.giphy.com/media/hvRJCLFzcasrR4ia7z/giphy.gif" width="28"> &nbsp;About Me

<img align="right" src="https://raw.githubusercontent.com/abhisheknaiidu/abhisheknaiidu/master/code.gif" width="380" />

```yaml
name: Omkar Thombre
location: Adelaide, Australia
education:
  masters: Computer Science (Cybersecurity & AI) @ Adelaide University
           GPA 6.5/7.0 · graduating July 2027
  bachelors: Computer Engineering @ University of Mumbai (7.75/10)
teaching:
  - Cyber Tools & Attacks (INFO1009)
  - Security Foundations (INFO1016)
  - Security Operations & Incident Response (INFO2042)
focus:
  - Malware analysis & reverse engineering
  - SOC operations & incident response
  - LLM security & red-teaming
  - Training language models from scratch
member: Australian Computer Society (ACS)
open_to: Security engineering, SOC & offensive security roles
```

<br/>

- 🧠 Pretrained **CyberLLM**, a **1.13B-parameter** security LLM, from scratch on **7B tokens**
- 🏴 Wrote an original ransomware CTF challenge now used in **Cyber Tools & Attacks**
- 🕵️ Found SQL injection, timing oracles and TOCTOU races auditing peer implementations of an encrypted chat protocol
- 🎯 Building an **LLM red-teaming framework** that attacks local models
- 🎓 Teaching malware analysis, network labs and SOC simulations at **Adelaide University**
- 💬 Ask me about **malware analysis, SOC triage, LLM training, PyTorch, React**

<br clear="right"/>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%" />

## 🚀 Featured Projects

<div align="center">

<table>
<tr>
<td colspan="2" valign="top">

### 🧠 CyberLLM: Security-Domain Language Models Trained From Scratch
<img src="https://img.shields.io/badge/1.13B_Parameters-00e5ff?style=flat-square" /> <img src="https://img.shields.io/badge/7B_Training_Tokens-7c4dff?style=flat-square" /> <img src="https://img.shields.io/badge/254_GPU--hours-ff4081?style=flat-square" /> <img src="https://img.shields.io/badge/Single_A40-ffc107?style=flat-square" />

> A **LLaMA-3-style decoder pretrained from scratch** on 7B tokens (67% security, 23% general, 10% code), with a **custom 32K SentencePiece tokeniser** that keeps CVE and ATT&CK IDs intact. Fine-tuned on **3,750 curated cybersecurity instruction pairs**. The 350M version powers a **SOC dashboard** for alert triage, ATT&CK mapping and playbook generation.

`Python` `PyTorch` `SentencePiece` `Hugging Face` `Flask` `React`

<a href="https://github.com/Omkarth/CyberLLM"><img src="https://img.shields.io/badge/View_Code-181717?style=for-the-badge&logo=github&logoColor=white" /></a>
<a href="https://huggingface.co/Omk07/CyberLLM-1B"><img src="https://img.shields.io/badge/Model-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" /></a>
<a href="https://cyberllm-soc.vercel.app"><img src="https://img.shields.io/badge/SOC_Dashboard-00e5ff?style=for-the-badge&logo=vercel&logoColor=black" /></a>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔐 SOCP: Secure Chat Protocol & Adversarial Peer Review
<img src="https://img.shields.io/badge/RSA--4096-00e5ff?style=flat-square" /> <img src="https://img.shields.io/badge/3_Teams_Interoperable-7c4dff?style=flat-square" />

> End-to-end encrypted WebSocket messaging with **RSA-4096** and canonical JSON signatures. Planted hidden backdoors for auditors, and audited three peer implementations using fuzzing, timing tests and MITM simulation.

`Python` `asyncio` `WebSockets` `Hypothesis`

<a href="https://github.com/Omkarth/socp-chat"><img src="https://img.shields.io/badge/View_Code-181717?style=for-the-badge&logo=github&logoColor=white" /></a>

</td>
<td width="50%" valign="top">

### 🎯 LLM Red-Teaming Framework
<img src="https://img.shields.io/badge/77_Passing_Tests-ff4081?style=flat-square" />

> Async Python harness that attacks local LLMs with **prompt injection, jailbreaks, data extraction and hallucination** probes. **Canary tokens** in the system prompt flag any response that leaks them; an Ollama adapter tests any local model the same way.

`Python` `asyncio` `Ollama` `pytest`

<a href="https://github.com/Omkarth/llm-red-team"><img src="https://img.shields.io/badge/View_Code-181717?style=for-the-badge&logo=github&logoColor=white" /></a>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📦 IoT Smart Logistics
<img src="https://img.shields.io/badge/Impact-50%25_Fewer_Delays-7c4dff?style=flat-square" />

> Real-time tracking and automated route planning that cut delivery delays by **up to 50%**

`IoT` `Python` `MQTT` `AWS`

</td>
<td width="50%" valign="top">

### 👁️ Human Action Detection
<img src="https://img.shields.io/badge/Accuracy-95%25-ff4081?style=flat-square" />

> Real-time human action and object detection in video with **95% accuracy** and **80% faster** processing

`MATLAB` `OpenCV` `Neural Networks`

</td>
</tr>
</table>

<a href="https://www.omkarthombre.com/#projects"><img src="https://img.shields.io/badge/More_projects_on_my_portfolio-1a1a2e?style=for-the-badge&logo=googlechrome&logoColor=00e5ff" /></a>

</div>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%" />

## 🎓 Teaching

<div align="center">

| Course | What I do | When |
|:--|:--|:--:|
| **Cyber Tools & Attacks** (INFO1009) | Run three weekly practicals on malware analysis and reverse engineering · tested all 29 CTF challenges before release · wrote the *Flawed Ransomware* challenge | Aug 2026 – now |
| **Security Foundations** (INFO1016) | Run weekly VirtualBox network labs: pfSense, Kali, Ubuntu, Windows · Wireshark, tcpdump, MITM, firewalls | Aug 2026 – now |
| **Security Operations & Incident Response** (INFO2042) | Ran SOC simulation workshops · marked the *Operation Glasshouse* tabletop exercise · built worksheets and answer keys aligned with RangeForce | Feb – Jun 2026 |

</div>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%" />

## 🛠️ Languages & Tools

<div align="center">

### 💻 Languages
<img src="https://skillicons.dev/icons?i=python,ts,js,cpp,c,bash,html,css&theme=dark" />

### 🧠 ML & Frameworks
<img src="https://skillicons.dev/icons?i=pytorch,sklearn,flask,react,vite,nodejs,nextjs,tailwind&theme=dark" />

### 🔐 Security & Infrastructure
<img src="https://skillicons.dev/icons?i=kali,linux,ubuntu,windows,docker,gcp,aws,cloudflare&theme=dark" />

### 🔧 Tools
<img src="https://skillicons.dev/icons?i=git,github,vscode,postman,vercel,figma&theme=dark" />

<sub>Also: Wireshark · tcpdump · pfSense · VirtualBox · MITRE ATT&CK · RangeForce · Cyberbit · Hugging Face · SentencePiece · YOLOv8 · OpenCV</sub>

</div>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%" />

## 📜 Certifications & Membership

<div align="center">

| 🏆 | Certification | Issuer | Date |
|:--:|:-------------|:------:|:----:|
| 🏛️ | **Member** | Australian Computer Society (ACS) | — |
| 🔐 | **Secure Coding** | RangeForce | Sep 2025 |
| 🔒 | **Build & Secure Networks in GCP** | Google | Oct 2023 |
| 🤖 | **Introduction to Generative AI** | Google | Oct 2023 |
| 🔒 | **Cybersecurity Certification** | HCL GUVI | Aug 2023 |
| 📋 | **ISO 9001 Lead Implementer** | HCL GUVI | Aug 2023 |

<details>
<summary><b>📂 View all certifications</b></summary>

<br/>

| 🏆 | Certification | Issuer | Date |
|:--:|:-------------|:------:|:----:|
| ☁️ | **Cloud Computing: Data, ML & AI** | Google | Oct 2023 |
| 🌐 | **Cloud Computing: Networking** | Google | Oct 2023 |
| ☁️ | **Cloud Infrastructure** | Google | Oct 2023 |
| ☁️ | **Cloud Computing Fundamentals** | Google | Oct 2023 |
| ☁️ | **Create & Manage Cloud Resources** | Google | Oct 2023 |
| 🤖 | **Level 3: GenAI** | Google | Sep 2023 |
| 👨‍💻 | **Developer Student Club** | GDSC | Sep 2023 |
| 🐍 | **Google Education — Python** | HCL GUVI | Sep 2023 |
| 📊 | **Data Science — Flutura** | Academor | Sep 2023 |

</details>

</div>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%" />

## 📊 GitHub Analytics

<div align="center">

<!-- GitHub Stats + Top Languages -->
<img src="https://github-readme-stats.vercel.app/api?username=Omkarth&show_icons=true&theme=radical&hide_border=true&bg_color=0a0a0f&title_color=00e5ff&icon_color=7c4dff&text_color=e8e8f0&ring_color=00e5ff&count_private=true" width="49%" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Omkarth&layout=compact&theme=radical&hide_border=true&bg_color=0a0a0f&title_color=00e5ff&text_color=e8e8f0&langs_count=8" width="41%" />

<br/><br/>

<!-- Streak Stats -->
<img src="https://streak-stats.demolab.com/?user=Omkarth&theme=radical&hide_border=true&background=0a0a0f&ring=00e5ff&fire=ff4081&currStreakLabel=00e5ff&sideLabels=e8e8f0&dates=8888a0&currStreakNum=e8e8f0&sideNums=7c4dff" width="60%" />

<br/><br/>

<!-- Contribution Graph -->
<img src="https://github-readme-activity-graph.vercel.app/graph?username=Omkarth&theme=react-dark&hide_border=true&bg_color=0a0a0f&color=00e5ff&line=7c4dff&point=ff4081&area=true&area_color=7c4dff" width="95%" />

</div>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%" />

<div align="center">

### 🤝 Let's Build Something Secure Together

<br/>

<a href="https://www.omkarthombre.com/">
  <img src="https://img.shields.io/badge/%F0%9F%8C%90_Meet_my_3D_avatar_at_omkarthombre.com-00e5ff?style=for-the-badge&logoColor=0a0a0f" />
</a>

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00e5ff,50:7c4dff,100:ff4081&height=120&section=footer&animation=twinkling" width="100%" />

</div>
