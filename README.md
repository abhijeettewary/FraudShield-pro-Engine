<div align="center">

<!-- Continuously Animated Banking Header -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=059669&height=210&section=header&text=FraudShield-Pro%20Engine&fontSize=42&fontColor=ffffff&animation=twinkling&fontAlignY=38&desc=Real-Time%20Banking%20Fraud%20Detection%20and%20SOC%20Platform&descAlignY=60&descSize=16&descColor=d1fae5" width="100%" alt="FraudShield-Pro Engine" />

<!-- Live Looping Banking Typing Animation -->
<a href="https://fraudshield-pro-engine.onrender.com">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&duration=2500&pause=1000&color=10B981&center=true&vCenter=true&repeat=true&width=720&lines=Real-Time+Banking+Fraud+Detection+Engine;Hybrid+Random+Forest+ML+and+Rule+Scoring;Stop+Scams+Account+Takeovers+and+Fraud+Rings;Plug+and+Play+REST+API+for+Bank+Servers" alt="Typing Animation" />
</a>

<br/>

<!-- Main Live Website & Portal Buttons -->
<a href="https://fraudshield-pro-engine.onrender.com">
  <img src="https://img.shields.io/badge/LIVE_WEBSITE-FRAUDSHIELD--PRO-059669?style=for-the-badge" alt="Live Website" />
</a>
<a href="https://fraudshield-pro-engine.onrender.com/customer">
  <img src="https://img.shields.io/badge/PORTAL_1-CUSTOMER_SANDBOX-0f172a?style=for-the-badge" alt="Customer Sandbox" />
</a>
<a href="https://fraudshield-pro-engine.onrender.com/analyst">
  <img src="https://img.shields.io/badge/PORTAL_2-ANALYST_SOC_DESK-047857?style=for-the-badge" alt="Analyst SOC Portal" />
</a>

<br/><br/>

<!-- Stack Badges -->
<img src="https://img.shields.io/badge/Node.js-0f172a?style=flat-square&logo=nodedotjs&logoColor=10b981" alt="Node.js" />
<img src="https://img.shields.io/badge/Express.js-064e3b?style=flat-square&logo=express&logoColor=white" alt="Express.js" />
<img src="https://img.shields.io/badge/MongoDB_Atlas-059669?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB Atlas" />
<img src="https://img.shields.io/badge/ML-Random_Forest-047857?style=flat-square" alt="Random Forest ML" />
<img src="https://img.shields.io/badge/Security-JWT_RBAC-0f172a?style=flat-square" alt="JWT RBAC" />
<img src="https://img.shields.io/badge/Cloud-Render-059669?style=flat-square&logo=render&logoColor=white" alt="Render Cloud" />

</div>

---

## 🌐 Live Banking Website

> **Main Website:** **[https://fraudshield-pro-engine.onrender.com](https://fraudshield-pro-engine.onrender.com)**

| Portal | Live Link | What You Can Do |
| :--- | :--- | :--- |
| **🏠 Main Website** | **[fraudshield-pro-engine.onrender.com](https://fraudshield-pro-engine.onrender.com)** | Platform landing page and portal switcher |
| **💳 Customer Sandbox** | **[fraudshield-pro-engine.onrender.com/customer](https://fraudshield-pro-engine.onrender.com/customer)** | Send money and test live fraud scenarios |
| **🛰️ Bank Analyst SOC** | **[fraudshield-pro-engine.onrender.com/analyst](https://fraudshield-pro-engine.onrender.com/analyst)** | Inspect fraud graphs, ATO alerts, watchlists, and ML retraining |

*Note: Hosted on Render's free tier — initial load may take 30 to 60 seconds to wake after inactivity.*

---

## 🏦 Built for Bank Servers and Payment Gateways

**FraudShield-Pro Engine** is a modular banking fraud detection core built so **bank servers, payment gateways, and fintech backends** can plug it in via REST APIs to catch scams, account takeovers (ATO), and coordinated fraud rings before funds leave an account.

Rather than relying on static transfer caps or black-box AI alone, every transaction runs through a **hybrid intelligence pipeline** combining a **Random Forest ML model** with deterministic anomaly rules, ScamShield heuristics, device reputation tracking, and entity graph analysis—returning an explainable **0 to 100 risk score**, verdict, and bank action in real time.

---

## ⚡ Transaction Clearinghouse Flow

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                FRAUDSHIELD-PRO TRANSACTION CLEARINGHOUSE                │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
                 [    Bank Server / Customer Sandbox     ]
                                     │
                                     ▼
                 [    Express API Gateway + JWT Auth     ]
                                     │
                                     ▼
                 [  Feature Engineering & Normalization  ]
                                     │
        ┌──────────────────┬─────────┴────────┬──────────────────┐
        ▼                  ▼                  ▼                  ▼
[Random Forest ML] [   ScamShield   ] [ATO/Device Intel] [Fraud Ring Graph]
        │                  │                  │                  │
        └──────────────────┴─────────┬────────┴──────────────────┘
                                     │
                                     ▼
                 [     Risk Score (0-100) & Verdict      ]
                       SAFE  |  SUSPICIOUS  |  BLOCK
                                     │
                 ┌───────────────────┴───────────────────┐
                 ▼                                       ▼
        [  MongoDB Atlas  ]                    [Bank Server Action]
        7 Audit Collections                    Clear / Hold / Block
                 │
                 ▼
       [Analyst SOC Portal]
        + AI Investigator
```

---

## 📊 Automated Risk Verdict Matrix

| Risk Score | Verdict | Trigger Profile Example | Bank Server Action |
| :---: | :---: | :--- | :--- |
| **`0 - 39`** | 🟢 **SAFE** | Known device, normal hour, routine category | Auto-clear settlement and update ledger |
| **`40 - 74`** | 🟡 **SUSPICIOUS** | Unusual amount, foreign country, new beneficiary | Step-up verification and SOC alert |
| **`75 - 100`** | 🔴 **HIGH-RISK FRAUD** | Crypto or Wire + Unknown VPN + fraud ring link | Block transfer and restrict device |

---

## 🛡️ Core Fraud Detection Engines

| Engine | Banking Defense Capability |
| :--- | :--- |
| **Feature Engineering** | Normalizes amount (₹), merchant category, hour (0–23), country, account age, and network/VPN signals. |
| **Hybrid Risk Scoring** | Combines Random Forest ML probability (`kaggle_fraud.csv` + live data) with deterministic anomaly rules. |
| **ScamShield** | Flags Authorized Push Payment (APP) scams and high-risk transfer corridors like Crypto and Wire Transfers. |
| **ATO & Device Intel** | Tracks device reputation, spots off-hour or VPN shifts, and applies `TEMP_RESTRICTED` or `COMPROMISED` holds. |
| **Fraud Network Graph** | Maps shared devices, linked accounts, and recurring beneficiaries to uncover hidden fraud rings. |
| **AI Investigator (XAI)** | Generates structured case summaries so bank analysts can triage and resolve alerts quickly. |

---

## 🖥️ Dual-Portal Simulation Suite

<details open>
<summary><b>💳 Customer Sandbox — Interactive Banking &amp; Transaction Simulator</b></summary>
<br/>

- **Digital Banking Views:** Home, Send Money, Beneficiaries, Passbook & Ledger, and Security Center.
- **One-Click Test Presets:** Run **Safe**, **Suspicious**, **High-Risk Fraud**, and **Fraud Ring** simulations instantly.
- **Custom Controls:** Tune Customer ID, Device ID, Amount (₹), Hour (0–23), Category, Country, Account Age, and Network/VPN.
- **Live Risk Receipt:** View real-time risk score out of 100, exact triggered signals, and bank response.

👉 **Launch Sandbox:** [https://fraudshield-pro-engine.onrender.com/customer](https://fraudshield-pro-engine.onrender.com/customer)

</details>

<details>
<summary><b>🛰️ Bank Analyst SOC Portal — Live Monitoring &amp; Self-Learning ML</b></summary>
<br/>

- **SOC Overview & Audit Log:** Live transaction metrics, risk breakdowns, and automated review tables.
- **Fraud Network Graph:** Visual graph inspection of linked accounts and shared-device clusters.
- **ATO & Watchlist Control:** Restrict compromised users/devices and manage watchlisted identifiers.
- **Self-Learning ML Ops:** Check Random Forest model status, tune risk policies, evaluate accuracy, and retrain live.

👉 **Open Analyst SOC:** [https://fraudshield-pro-engine.onrender.com/analyst](https://fraudshield-pro-engine.onrender.com/analyst)

</details>

---

## ⚙️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend & API** | Node.js, Express.js |
| **Database** | MongoDB Atlas & Mongoose |
| **Machine Learning** | Random Forest Classifier (Kaggle fraud dataset + live records) |
| **Authentication** | JWT with Role-Based Access Control (Customer / Analyst) |
| **Frontend** | HTML5, CSS3, Vanilla JavaScript |
| **Cloud Hosting** | Render Web Service |

---

<div align="center">

**Engineered by Abhijeet Tewary**

<br/>

<a href="https://github.com/abhijeettewary">
  <img src="https://img.shields.io/badge/GitHub-@abhijeettewary-0f172a?style=for-the-badge&logo=github&logoColor=10b981" alt="GitHub Profile" />
</a>
<a href="https://fraudshield-pro-engine.onrender.com">
  <img src="https://img.shields.io/badge/Visit-Live_Website-059669?style=for-the-badge" alt="Visit Live Website" />
</a>

<!-- Animated Banking Footer Wave -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=059669&height=110&section=footer" width="100%" alt="Footer Wave" />

</div>
