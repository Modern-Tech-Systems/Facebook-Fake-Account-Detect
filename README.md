<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:060B14,50:0B172A,100:0F172A&height=230&section=header&text=FakeGuard&fontSize=64&fontColor=38BDF8&fontAlignY=38&desc=Facebook%20Fake%20Account%20Detection%20%26%20Security%20Alerts%20System&descAlignY=60&descSize=18&descColor=9FB3CC" width="100%" alt="FakeGuard Banner" />
</div>

<br />

<div align="center">
  <img alt="Final Year Project" src="https://img.shields.io/badge/FYP-BS--IT-38BDF8?style=for-the-badge&labelColor=060B14" />
  &nbsp;
  <img alt="University" src="https://img.shields.io/badge/Shah_Abdul_Latif_University-Khairpur-10B981?style=for-the-badge&labelColor=060B14" />
  &nbsp;
  <img alt="Batch" src="https://img.shields.io/badge/2025--2026-Seed_42-F59E0B?style=for-the-badge&labelColor=060B14" />
  &nbsp;
  <img alt="Status" src="https://img.shields.io/badge/STATUS-PROPOSAL_COMPLETE_100%25-38BDF8?style=for-the-badge&labelColor=060B14" />
</div>

<br />

<div align="center">
  <kbd><b>TEAM</b></kbd> &nbsp; Waqas Haider (IT-0123-039) &nbsp;·&nbsp; Mudasir Ali (IT-0123-057) &nbsp;·&nbsp; Ishfaq Ali (IT-0123-072)  
  <br />
  <sub><b>SUPERVISOR</b> &nbsp;·&nbsp; Prof. Dr. Riaz Ahmed Shaikh &nbsp;|&nbsp; <b>DISCIPLINE</b> &nbsp;·&nbsp; BS-IT (Final Year Project)</sub>
</div>

---

> ### **Project Thesis —**
> Social platforms lose trust when fake accounts go undetected. **FakeGuard** classifies Facebook accounts as **Genuine / Fake**, assigns a calibrated **0–100 risk score**, and fires **tiered security alerts** (Dashboard / Email / SMS) tuned for South & Central Asian multilingual behaviour — including Roman Urdu, Hindi, Pashto and English code-switching.

---

## At a Glance

<table width="100%">
  <tr>
    <td width="25%" align="center" valign="top">
      <sub><b>DEFAULT CORPUS</b></sub><br />
      <h2>12,000</h2>
      <sub>accounts · scalable to 1,000,000+ shards</sub>
    </td>
    <td width="25%" align="center" valign="top">
      <sub><b>MODEL ZOO</b></sub><br />
      <h2>RF · SVM</h2>
      <sub>+ Pure-NumPy LSTM + Hybrid Ensemble</sub>
    </td>
    <td width="25%" align="center" valign="top">
      <sub><b>RISK ENGINE</b></sub><br />
      <h2>0–100</h2>
      <sub>calibrated score · 3 alert tiers</sub>
    </td>
    <td width="25%" align="center" valign="top">
      <sub><b>HONESTY CEILING</b></sub><br />
      <h2>~94%</h2>
      <sub>6% label noise flip · zero leakage</sub>
    </td>
  </tr>
</table>

---

## 01 — Screenshots & Live Visuals (8 Panels)

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <img src="./docs/screenshots/01-dashboard.png" width="100%" alt="Security Operations Dashboard" />
      <p><sub><b>FIG 01 · SECURITY OPERATIONS DASHBOARD (`/`)</b><br />KPIs, risk tiers, model comparison, top feature importances, live alert log.</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="./docs/screenshots/02-single-scan.png" width="100%" alt="Single Account Scan & Explainability" />
      <p><sub><b>FIG 02 · SINGLE ACCOUNT SCAN (`/scan/`)</b><br />Structured form or raw JSON input with full evidence report, probability & top-5 explanation.</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="./docs/screenshots/03-bulk-csv.png" width="100%" alt="CSV Bulk Scanning & Exports" />
      <p><sub><b>FIG 03 · CSV BULK SCANNING (`/scan/bulk/`)</b><br />Batch corpus upload, verdict distribution, risk tier export and auditable logs.</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="./docs/screenshots/04-alerts-console.png" width="100%" alt="Alert Console" />
      <p><sub><b>FIG 04 · ALERT CONSOLE (`/alerts/`)</b><br />Filterable alert centre with acknowledge flow, SMTP email + Twilio/simulated SMS dispatch logs.</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="./docs/screenshots/05-model-hub.png" width="100%" alt="Model Hub & Artifact Registry" />
      <p><sub><b>FIG 05 · MODEL HUB (`/models/`)</b><br />Versioned ML artifacts, ROC curve, confusion matrix, metrics.json and one-click version activation.</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="./docs/screenshots/06-api-docs.png" width="100%" alt="REST API Documentation" />
      <p><sub><b>FIG 06 · REST API & DOCS (`/api/docs/`)</b><br />`POST /api/v1/scan` with `X-API-Key`, per-model probabilities, latency_ms and explanation.</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="https://quickchart.io/chart?c=%7Btype%3A%27bar%27%2Cdata%3A%7Blabels%3A%5B%27Random%20Forest%27%2C%27SVM%27%2C%27NumPy%20LSTM%27%2C%27Hybrid%20Ensemble%27%5D%2Cdatasets%3A%5B%7Blabel%3A%27AUC-ROC%27%2Cdata%3A%5B0.91%2C0.87%2C0.89%2C0.93%5D%2CbackgroundColor%3A%27%2338BDF8%27%7D%2C%7Blabel%3A%27F1-Score%27%2Cdata%3A%5B0.88%2C0.84%2C0.86%2C0.91%5D%2CbackgroundColor%3A%27%2310B981%27%7D%2C%7Blabel%3A%27MCC%27%2Cdata%3A%5B0.78%2C0.71%2C0.75%2C0.83%5D%2CbackgroundColor%3A%27%23F59E0B%27%7D%5D%7D%2Coptions%3A%7Btitle%3A%7Bdisplay%3Atrue%2Ctext%3A%27Model%20Zoo%20Benchmark%20%C2%B7%20Seed%2042%20%C2%B7%2012k%20Corpus%27%2CfontColor%3A%27%23EAF2FC%27%7D%2Clegend%3A%7Blabels%3A%7BfontColor%3A%27%239FB3CC%27%7D%7D%2Cscales%3A%7BxAxes%3A%5B%7Bticks%3A%7BfontColor%3A%27%239FB3CC%27%7D%2CgridLines%3A%7Bcolor%3A%27%231E3350%27%7D%7D%5D%2CyAxes%3A%5B%7Bticks%3A%7BfontColor%3A%27%239FB3CC%27%2Cmin%3A0.5%2Cmax%3A1%7D%2CgridLines%3A%7Bcolor%3A%27%231E3350%27%7D%7D%5D%7D%7D%7D&backgroundColor=%23060B14&width=900&height=420" width="100%" alt="Model Zoo Benchmark Chart" />
      <p><sub><b>FIG 07 · MODEL ZOO BENCHMARK (LIVE CHART)</b><br />AUC-ROC, F1-Score, MCC across Random Forest, SVM, Pure-NumPy LSTM & Hybrid Ensemble.</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="https://quickchart.io/chart?c=%7Btype%3A%27doughnut%27%2Cdata%3A%7Blabels%3A%5B%27Pakistan%20Regional%27%2C%27India%20Regional%27%2C%27Afghanistan%20Regional%27%2C%27Global%20%2F%20Synthetic%20Mix%27%5D%2Cdatasets%3A%5B%7Bdata%3A%5B25%2C25%2C25%2C25%5D%2CbackgroundColor%3A%5B%27%2310B981%27%2C%27%2338BDF8%27%2C%27%23F59E0B%27%2C%27%2364748B%27%5D%7D%5D%7D%2Coptions%3A%7Btitle%3A%7Bdisplay%3Atrue%2Ctext%3A%27Regional%20Corpus%20Split%20(regional_share%20%3D%200.75)%27%2CfontColor%3A%27%23EAF2FC%27%7D%2Clegend%3A%7Blabels%3A%7BfontColor%3A%27%239FB3CC%27%7D%7D%7D%7D&backgroundColor=%23060B14&width=900&height=420" width="100%" alt="Regional Corpus Split Chart" />
      <p><sub><b>FIG 08 · REGIONAL CORPUS DISTRIBUTION (LIVE CHART)</b><br />75% regional share split across PK / IN / AF archetypes (JazzCash/Easypaisa, Paytm/PhonePe, Hawala/Kabul Bank).</sub></p>
    </td>
  </tr>
</table>

<sub><b>Note on local screenshots:</b> Drop your 6 Django UI captures into <code>docs/screenshots/</code> with the exact filenames above (<code>01-dashboard.png</code> to <code>06-api-docs.png</code>) and they will automatically fill Fig 01–06. Fig 07–08 render live via QuickChart.</sub>

---

## 02 — End-to-End System Architecture

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'primaryColor': '#0B172A',
    'primaryTextColor': '#EAF2FC',
    'primaryBorderColor': '#38BDF8',
    'lineColor': '#38BDF8',
    'secondaryColor': '#0F223A',
    'tertiaryColor': '#060B14',
    'fontFamily': 'ui-monospace, SFMono-Regular, Menlo, monospace'
  }
}}%%
flowchart LR
  subgraph DATA["01 · CORPUS & SHARDS"]
    A1["SNAP/PAN-shaped Generator<br/>ml/dataset.py · seed 42"]
    A2["1M+ BigData Shards<br/>ml/bigdata.py"]
  end

  subgraph FEAT["02 · FEATURE ENGINEERING (TABLE 2)"]
    B1["Profile · Behavioural<br/>Network · NLP"]
    B2["Regional Lexicons<br/>150 spam tokens · 219 stopwords"]
    B3["SMOTE Balancing<br/>70/15/15 stratified split"]
  end

  subgraph MODELS["03 · MODEL ZOO (SO3)"]
    C1["Random Forest"]
    C2["SVM + 5-fold CV"]
    C3["Pure-NumPy LSTM<br/>BPTT + Adam"]
    C4["Hybrid Ensemble"]
  end

  subgraph SERVE["04 · SCORING & ALERTS (TABLES 3 & 5)"]
    D1["0–100 Risk Score<br/>ml/scoring.py"]
    D2["Tiered Alerts<br/>Dashboard · Email SMTP · SMS Twilio"]
    D3["Django API & UI<br/>/scan · /bulk · /models · /alerts"]
  end

  DATA --> FEAT
  FEAT --> MODELS
  MODELS --> SERVE

  classDef cyan fill:#0B172A,stroke:#38BDF8,color:#EAF2FC
  classDef green fill:#071F19,stroke:#10B981,color:#EAF2FC
  classDef amber fill:#261B07,stroke:#F59E0B,color:#EAF2FC
  classDef red fill:#260B12,stroke:#F43F5E,color:#EAF2FC

  class A1,A2,B1,B2,B3 cyan
  class C1,C2,C3,C4 green
  class D1,D2,D3 amber
