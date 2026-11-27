<div align="center">

  <!-- 1. ANIMATED TERMINAL HERO BANNER -->
  <img src="./assets/hero-banner.svg" alt="Anand Tunchavanich — Systems & Automation Banner" width="100%" />

  <br />

  <!-- CONTACT & PROFILE BADGES -->
  <p>
    <a href="https://www.linkedin.com/in/anand-tunchavanich/">
      <img src="https://img.shields.io/badge/LinkedIn-Anand_Tunchavanich-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
    </a>
    <a href="mailto:bccboss2013@gmail.com">
      <img src="https://img.shields.io/badge/Email-bccboss2013%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
    </a>
    <img src="https://img.shields.io/badge/Chulalongkorn_Univ.-Industrial_Engineering-E44D26?style=for-the-badge" alt="Chulalongkorn IE" />
  </p>

</div>

---

### ⚡ System Architecture & Workflow Overview

> I enjoy building practical web applications, database schemas, and automation scripts that replace repetitive Excel work and manual monitoring.

<div align="center">
  <img src="./assets/live-pipeline.svg" alt="Live Dataflow Architecture" width="100%" />
</div>

---

### 🛠️ Selected Projects & Practical Builds
*(Click any project below to expand its architecture and outcome — core source repositories are kept private to protect live building/team configurations, with live walkthroughs available anytime.)*

<details open>
<summary><b>🏢 01. Apartment Management &amp; Billing System (239-Unit Building)</b> — <code>Next.js 16</code> · <code>TypeScript</code> · <code>Prisma</code> · <code>FastAPI</code> · <code>LINE API</code></summary>
<br />

- **Problem:** Daily operations across 239 rooms relied on manual Excel sheets, paper lease templates, and checking payment slips by hand in chat threads.
- **What I Built:**
  - Normalized **10-table web application** covering rooms, tenants, leases, billing, payments, maintenance requests, spare-parts stock, and activity logs.
  - **LINE Flex Message invoicing + Automated Bank Slip Verification**, cutting monthly billing and receipt preparation from several days down to a few hours.
  - **Customizable A4 Document Builder** with mail-merge variables and digital signatures so administrative staff can edit lease contracts and receipts without touching code.
  - Role-based access (`NextAuth`), abnormal water/electricity spike alerts, and a separate **FastAPI chatbot service** monitored with Grafana.

</details>

<details>
<summary><b>📦 02. Multi-Branch Inventory Ordering DSS (IE106 Course Project)</b> — <code>Python</code> · <code>PostgreSQL</code> · <code>SQLAlchemy</code> · <code>Next.js</code> · <code>Docker</code></summary>
<br />

- **Context:** Built with teammates in the technical group for Chulalongkorn University's IE106 business operations simulation across **4 products and 3 suppliers** (balancing holding costs, stockout penalties, MOQs, lead times, and trip fees).
- **What I Worked On:**
  - Helped design the relational database schema and migrate the backend from Supabase to **self-hosted PostgreSQL + SQLAlchemy + Alembic** in Docker to prevent slowdowns when multiple student branches submitted orders at once.
  - Added a parameter-adjustment console so teammates could tune forecast and safety-stock settings between rounds without redeploying code, while monitoring the server during live class sessions with **zero downtime**.

</details>

<details>
<summary><b>📈 03. Automated Crypto Trading &amp; Macro News Bot (Personal Project)</b> — <code>TypeScript</code> · <code>Node.js</code> · <code>Gemini API</code> · <code>Docker</code> · <code>Telegram API</code></summary>
<br />

- **What I Built:**
  - 24/7 containerized Node.js/TypeScript bot scanning **300+ Spot &amp; Futures pairs** using delta-neutral funding-rate arbitrage (70%) and 1H breakout rules (30%).
  - Automated risk-control gates—including choppy-market filters (`ADX < 25`), exchange-side stop-loss orders, and a `-4%` daily loss limit (*1.66% max drawdown across a 3-year historical walk-forward backtest*).
  - Connected **Google Gemini API** + **Telegram Bot API** to summarize daily macroeconomic news into short mobile updates with remote bot commands.

</details>

<details>
<summary><b>⚙️ 04. Simio Simulation MCP Helper &amp; Notification Bot (Personal Projects)</b> — <code>Python</code> · <code>MCP</code> · <code>Node.js</code> · <code>OAuth2</code> · <code>GitHub Actions</code></summary>
<br />

- **What I Built:**
  - **Python Model Context Protocol (MCP) Server** connecting AI assistants directly to **Simio** simulation models to inspect object properties and run **60–120+ batch test scenarios** in minutes instead of manual GUI setup.
  - **Credential-Free OAuth2 + 2FA Telegram Bot** (`~31 MiB` RAM footprint) with automated maintenance retries, paired with **GitHub Actions CI/CD** pipelines for automated signed builds across 12+ releases.

</details>

---

### 🧰 Technical Toolkit

<div align="center">
  <img src="./assets/tech-bento.svg" alt="Technical Toolkit Bento" width="100%" />
</div>

<br />

<div align="center">
  <img src="./assets/snake-grid.svg" alt="Contribution Matrix Snake Animation" width="100%" />
</div>
