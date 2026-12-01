<a href="https://omgond-dev.vercel.app">
  <img src="./assets/hero.svg" width="100%" alt="Om Gond — Distributed Systems Engineer · Applied ML Engineer · ML Researcher"/>
</a>

<p align="center">
  <a href="https://omgond-dev.vercel.app"><img src="https://img.shields.io/badge/Portfolio-omgond.dev-22d3ee?style=for-the-badge&logo=vercel&logoColor=white&labelColor=0b1020" alt="Portfolio"/></a>
  <a href="https://linkedin.com/in/om-gond-309134345"><img src="https://img.shields.io/badge/LinkedIn-Om_Gond-a78bfa?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0b1020" alt="LinkedIn"/></a>
  <a href="https://leetcode.com/u/2cKTzFWhpf"><img src="https://img.shields.io/badge/LeetCode-Solve-fbbf24?style=for-the-badge&logo=leetcode&logoColor=white&labelColor=0b1020" alt="LeetCode"/></a>
  <a href="mailto:omgond777@gmail.com"><img src="https://img.shields.io/badge/Email-Say_hi-f472b6?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0b1020" alt="Email"/></a>
  <img src="https://komarev.com/ghpvc/?username=omgond7&style=for-the-badge&color=22d3ee&label=PROFILE+VIEWS" alt="Profile views"/>
</p>

<img src="./assets/divider.svg" width="100%" alt=""/>

<img src="./assets/terminal.svg" width="100%" alt="whoami — software engineer focused on distributed systems and applied ML"/>

<img src="./assets/divider.svg" width="100%" alt=""/>

## ⚡ Featured builds

<table>
  <tr>
    <td width="50%"><a href="https://github.com/omgond7/PayFlow"><img src="./assets/card-payflow.svg" width="100%" alt="PayFlow — distributed payment engine"/></a></td>
    <td width="50%"><a href="https://github.com/omgond7/AEGIS"><img src="./assets/card-aegis.svg" width="100%" alt="AEGIS — workflow and AI-agent orchestration engine"/></a></td>
  </tr>
  <tr>
    <td width="50%"><a href="https://github.com/omgond7/unix-memfs"><img src="./assets/card-minifs.svg" width="100%" alt="MiniFS — persistent concurrent file system"/></a></td>
    <td width="50%"><a href="https://omgond-dev.vercel.app/projects/gloca-cxr"><img src="./assets/card-gloca.svg" width="100%" alt="GLOCA-CXR — explainable chest X-ray AI"/></a></td>
  </tr>
</table>

<details>
<summary><b>💸 How PayFlow moves money safely</b> — saga with compensation</summary>
<br/>

```mermaid
flowchart LR
    C([Client]) --> G[Gateway<br/>JWT · rate limit · idempotency]
    G -->|gRPC| P[Payment<br/>saga orchestrator]
    P -->|hold · debit · credit| A[(Account<br/>row-locked holds)]
    P -->|post Σ = 0| L[(Ledger<br/>append-only)]
    P & A & L -->|outbox, same txn| K{{Kafka}}
    P -. failure .-> X[Compensate<br/>in reverse order]
```

</details>

<details>
<summary><b>🛡️ How AEGIS survives crashed workers</b> — leases + fencing tokens</summary>
<br/>

```mermaid
flowchart LR
    S([Submit DAG]) --> V[Kahn validation]
    V --> Q[(Postgres queue<br/>SKIP LOCKED)]
    Q -->|claim + lease| W[Go worker]
    W -->|heartbeat| Q
    W -->|complete with lease id| Q
    M[Monitor] -->|lease expired → requeue,<br/>bump fencing token| Q
    Z[Zombie worker] -.->|stale lease → 409| Q
```

</details>

<details>
<summary><b>🧪 More builds</b></summary>
<br/>

- [**CareerForge AI**](https://github.com/omgond7/careerforge) — ATS resumes, cover letters and mock interviews with async workers, semantic Redis cache and RBAC.
- [**GamingAgent**](https://github.com/omgond7/GamingAgent) — plan → approve → code → run → repair agent that builds playable games.
- [**omgond.dev**](https://github.com/omgond7/omgond.dev) — my portfolio, with an AI assistant that answers questions about my work.
- [**ASP.NET Lab**](https://github.com/omgond7/ASP.NET-projects) — ASP.NET Core practice projects.

</details>

<img src="./assets/divider.svg" width="100%" alt=""/>

## 🧰 Toolbox

<p align="center">
  <b>Languages</b><br/><br/>
  <img src="https://skillicons.dev/icons?i=java,go,cpp,py,kotlin,ts,bash&perline=7" alt="Java, Go, C++, Python, Kotlin, TypeScript, Bash"/>
</p>
<p align="center">
  <b>Backend · Distributed</b><br/><br/>
  <img src="https://skillicons.dev/icons?i=spring,kafka,fastapi,django,nodejs,nextjs,react&perline=7" alt="Spring Boot, Kafka, FastAPI, Django, Node.js, Next.js, React"/>
</p>
<p align="center">
  <b>Data · AI · Cloud · Ops</b><br/><br/>
  <img src="https://skillicons.dev/icons?i=postgres,redis,mysql,mongodb,pytorch,aws,docker,kubernetes,prometheus,grafana,linux,githubactions&perline=12" alt="Postgres, Redis, MySQL, MongoDB, PyTorch, AWS, Docker, Kubernetes, Prometheus, Grafana, Linux, GitHub Actions"/>
</p>

<img src="./assets/divider.svg" width="100%" alt=""/>

## 📈 Signal

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=omgond7&show_icons=true&include_all_commits=true&count_private=true&bg_color=0b1020&title_color=22d3ee&icon_color=a78bfa&text_color=cbd5e1&border_color=1e293b&ring_color=f472b6" alt="GitHub stats"/>
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=omgond7&layout=compact&langs_count=8&bg_color=0b1020&title_color=22d3ee&text_color=cbd5e1&border_color=1e293b" alt="Top languages"/>
</p>
<p align="center">
  <img src="https://streak-stats.demolab.com?user=omgond7&background=0B1020&border=1E293B&ring=A78BFA&fire=F472B6&currStreakNum=F8FAFC&sideNums=F8FAFC&currStreakLabel=22D3EE&sideLabels=22D3EE&dates=94A3B8" alt="GitHub streak"/>
</p>
<p align="center">
  <img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=omgond7&bg_color=0b1020&color=a78bfa&line=22d3ee&point=f472b6&area=true&area_color=22d3ee&hide_border=true&custom_title=Contribution%20pulse" alt="Contribution activity graph"/>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/omgond7/omgond7/output/snake-dark.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/omgond7/omgond7/output/snake.svg"/>
  <img src="https://raw.githubusercontent.com/omgond7/omgond7/output/snake-dark.svg" width="100%" alt="Snake eating my contribution graph"/>
</picture>

<img src="./assets/divider.svg" width="100%" alt=""/>

## 💼 Now

**AI/ML Engineer Intern @ Bio Spectronics** (Aug 2026 – present) — sole developer of **GLOCA-CXR**, an explainable chest X-ray AI: **0.850 macro AUROC** on 14 diseases, zero-shot **0.820 / 0.807** on CheXpert / MIMIC-CXR, written up as a **sole-author research manuscript**.

## 🏅 Credentials & wins

| | |
|---|---|
| 📄 **GLOCA-CXR** — sole-author research manuscript | ☁️ **AWS Academy Graduate** — [Cloud Foundations](https://www.credly.com/go/FMLRNb39) · [Architecting](https://www.credly.com/go/9u6zciDi) · [Developing](https://www.credly.com/go/W38FeUQ3) |
| 🎩 **Red Hat Academy** — [RH124 System Administration I](https://www.credly.com/badges/70d50e3d-3455-4b93-905a-0aa2b8d9c2dc) · [DO180 OpenShift Administration I](https://www.credly.com/badges/c75f14bb-4580-44a9-a76f-c59ab2786087) | 🏆 **Uplifters Award** · 🥇 **Winner of the Week ×2** — Sumago Infotech training |

## 🗺️ Now leveling up

`Advanced DSA` · `System Design` · `Distributed Consensus` · `Kubernetes` · `RHCSA` · `ML Systems`

<br/>

<img src="./assets/footer.svg" width="100%" alt="Thanks for stopping by — let's build something that scales."/>
