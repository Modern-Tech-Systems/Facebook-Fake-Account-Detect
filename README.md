<div align="center">

<!-- Animated SOC Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:070B12,50:0D1117,100:1E293B&height=210&section=header&text=FakeGuard&fontSize=72&fontColor=E6EDF3&fontAlignY=38&desc=SOC%20v1.0%20%C2%B7%20Facebook%20Fake%20Account%20Detection%20%26%20Automated%20Alerting&descAlignY=62&descSize=18&descColor=38BDF8" width="100%" alt="FakeGuard Banner" />

<!-- Animated Typing Subhead -->
<a href="#-02--live-scanning-pipeline">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=15&duration=3000&pause=1000&color=10B981&center=true&vCenter=true&width=720&lines=DETECTION+ENGINE%3A+ONLINE+%C2%B7+NODE+01+KHAIRPUR;35-FEATURE+PIPELINE+%C2%B7+RF+%2B+SVM+%2B+PURE-NUMPY+LSTM;AUC-WEIGHTED+ENSEMBLE+%C2%B7+0.944+ACCURACY+%C2%B7+147ms+AVG;AUTO-ESCALATION%3A+DASHBOARD+%7C+SMTP+EMAIL+%7C+TWILIO+SMS" alt="Typing SVG" />
</a>

<br /><br />

<img alt="Status" src="https://img.shields.io/badge/ENGINE-ONLINE-0D1117?style=for-the-badge&logo=statuspage&logoColor=10B981&labelColor=161B22" />
<img alt="Artifact" src="https://img.shields.io/badge/ARTIFACT-v20261118--164838-0D1117?style=for-the-badge&logo=git&logoColor=38BDF8&labelColor=161B22" />
<img alt="Encryption" src="https://img.shields.io/badge/SECURITY-AES--256%20%7C%20TLS%201.3-0D1117?style=for-the-badge&logo=shield&logoColor=F59E0B&labelColor=161B22" />
<img alt="Python" src="https://img.shields.io/badge/PYTHON-3.10%2B-0D1117?style=for-the-badge&logo=python&logoColor=E879F9&labelColor=161B22" />
<img alt="License" src="https://img.shields.io/badge/LICENSE-MIT-0D1117?style=for-the-badge&logo=opensourceinitiative&logoColor=94A3B8&labelColor=161B22" />

<br /><br />

<a href="#-01--live-soc-telemetry"><kbd>TELEMETRY</kbd></a> &nbsp;
<a href="#-02--system-architecture--pipeline"><kbd>ARCHITECTURE</kbd></a> &nbsp;
<a href="#-03--35-feature-extraction-matrix"><kbd>35 FEATURES</kbd></a> &nbsp;
<a href="#-04--model-benchmarks--ensemble-math"><kbd>BENCHMARKS</kbd></a> &nbsp;
<a href="#-05--api-response--alert-policy"><kbd>API & ALERTS</kbd></a> &nbsp;
<a href="#-06--deployment--quick-start"><kbd>QUICK START</kbd></a>

<br /><br />

<sub><b>FINAL YEAR PROJECT (BS-IT)</b> &nbsp;·&nbsp; Shah Abdul Latif University, Khairpur &nbsp;·&nbsp; Session 2025–2026</sub><br />
<sub><b>TEAM</b> &nbsp;·&nbsp; Waqas Haider (<code>IT-0123-039</code>) &nbsp;·&nbsp; Mudasir Ali (<code>IT-0123-057</code>) &nbsp;·&nbsp; Ishfaq Ali (<code>IT-0123-072</code>)</sub><br />
<sub><b>SUPERVISOR</b> &nbsp;·&nbsp; Prof. Dr. Riaz Ahmed Shaikh</sub>

</div>

---

### `01` · Live SOC Telemetry

<table width="100%">
  <tr>
    <td width="34%" align="center" valign="top">
      <img src="https://quickchart.io/chart?w=420&h=320&bkg=%23070B12&c=%7Btype%3A'doughnut'%2Cdata%3A%7Blabels%3A%5B'Flagged%20Fake%20(70.8%25)'%2C'Genuine%20(29.2%25)'%5D%2Cdatasets%3A%5B%7Bdata%3A%5B70.8%2C29.2%5D%2CbackgroundColor%3A%5B'%23F43F5E'%2C'%231A2332'%5D%2CborderColor%3A%5B'%23FB7185'%2C'%23223047'%5D%2CborderWidth%3A2%7D%5D%7D%2Coptions%3A%7BcutoutPercentage%3A74%2Clegend%3A%7Bdisplay%3Atrue%2Cposition%3A'bottom'%2Clabels%3A%7BfontColor%3A'%238B949E'%2CfontSize%3A11%7D%7D%2Ctitle%3A%7Bdisplay%3Atrue%2Ctext%3A%5B'70.8%25%20FLAGGED%20FAKE'%2C'34%20OF%2048%20ACCOUNTS'%5D%2CfontColor%3A'%23E6EDF3'%2CfontSize%3A14%7D%7D%7D" width="100%" alt="Live SOC Gauge" />
      <br /><sub><b>FLAG RATE</b> · 34/48 caught</sub>
    </td>
    <td width="33%" align="center" valign="top">
      <img src="https://quickchart.io/chart?w=420&h=320&bkg=%23070B12&c=%7Btype%3A'horizontalBar'%2Cdata%3A%7Blabels%3A%5B'RF'%2C'SVM'%2C'LSTM'%2C'FUSED'%5D%2Cdatasets%3A%5B%7Bdata%3A%5B72.4%2C73.5%2C93.7%2C79.8%5D%2CbackgroundColor%3A%5B'%2338BDF8'%2C'%238B5CF6'%2C'%23E879F9'%2C'%23F97316'%5D%7D%5D%7D%2Coptions%3A%7Blegend%3A%7Bdisplay%3Afalse%7D%2Ctitle%3A%7Bdisplay%3Atrue%2Ctext%3A%5B'SCAN%20%C2%B7%2085.8%2F100%20RISK'%2C'demo.scanner.bot%20(464ms)'%5D%2CfontColor%3A'%23E6EDF3'%2CfontSize%3A14%7D%2Cscales%3A%7BxAxes%3A%5B%7Bticks%3A%7BfontColor%3A'%238B949E'%2Cmin%3A0%2Cmax%3A100%7D%2CgridLines%3A%7Bcolor%3A'%231E293B'%7D%7D%5D%2CyAxes%3A%5B%7Bticks%3A%7BfontColor%3A'%23E6EDF3'%7D%2CgridLines%3A%7Bdisplay%3Afalse%7D%7D%5D%7D%7D%7D" width="100%" alt="Multi-Model Scores" />
      <br /><sub><b>MODEL P(FAKE)</b> · Live scan</sub>
    </td>
    <td width="33%" align="center" valign="top">
      <img src="https://quickchart.io/chart?w=420&h=320&bkg=%23070B12&c=%7Btype%3A'radar'%2Cdata%3A%7Blabels%3A%5B'Accuracy'%2C'F1-Score'%2C'AUC-ROC'%2C'Precision'%2C'Recall'%5D%2Cdatasets%3A%5B%7Blabel%3A'Ensemble'%2Cdata%3A%5B94.4%2C92.9%2C94.2%2C93.8%2C92.1%5D%2CbackgroundColor%3A'rgba(56%2C189%2C248%2C0.22)'%2CborderColor%3A'%2338BDF8'%2CborderWidth%3A2%7D%5D%7D%2Coptions%3A%7Blegend%3A%7Bdisplay%3Afalse%7D%2Ctitle%3A%7Bdisplay%3Atrue%2Ctext%3A%5B'ENSEMBLE%20RADAR'%2C'BALANCED%20METRICS%20(%25)'%5D%2CfontColor%3A'%23E6EDF3'%2CfontSize%3A14%7D%2Cscale%3A%7Bticks%3A%7Bdisplay%3Afalse%2Cmin%3A80%2Cmax%3A100%7D%2CgridLines%3A%7Bcolor%3A'%231E293B'%7D%2CangleLines%3A%7Bcolor%3A'%231E293B'%7D%2CpointLabels%3A%7BfontColor%3A'%238B949E'%2CfontSize%3A11%7D%7D%7D%7D" width="100%" alt="Ensemble Radar" />
      <br /><sub><b>ENSEMBLE PROFILE</b> · Active artifact</sub>
    </td>
  </tr>
</table>

<table width="100%">
  <tr>
    <td width="20%" align="center"><sub><b>ACCURACY</b></sub><br /><h2><code>0.944</code></h2><sub>+2.1% vs single</sub></td>
    <td width="20%" align="center"><sub><b>F1 SCORE</b></sub><br /><h2><code>0.929</code></h2><sub>balanced class</sub></td>
    <td width="20%" align="center"><sub><b>AUC-ROC</b></sub><br /><h2><code>0.942</code></h2><sub>calibrated rank</sub></td>
    <td width="20%" align="center"><sub><b>LATENCY</b></sub><br /><h2><code>147 ms</code></h2><sub>end-to-end avg</sub></td>
    <td width="20%" align="center"><sub><b>FEATURES</b></sub><br /><h2><code>35</code></h2><sub>4 signal groups</sub></td>
  </tr>
</table>

---

### `02` · System Architecture & Pipeline

> Parallel ensemble inference flow tracing a real-time **`Scan by Link`** request (`demo.scanner.bot`) from raw ingestion to automated SOC alert dispatch.

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'primaryColor': '#0D1117',
    'primaryTextColor': '#E6EDF3',
    'primaryBorderColor': '#38BDF8',
    'lineColor': '#38BDF8',
    'secondaryColor': '#111827',
    'tertiaryColor': '#070B12',
    'fontFamily': 'ui-monospace, SFMono-Regular, Menlo, monospace'
  }
}}%%
flowchart LR
  subgraph INGEST ["01 · INGESTION"]
    direction TB
    P0["<b>Input Target</b><br/>URL / CSV / Graph API"] --> S1["<b>Schema Validator</b><br/>31 fields · sanitized"]
  end

  subgraph FEAT ["02 · FEATURE ENGINE (35 DIMS)"]
    direction TB
    S2["<b>Profile + NLP + Net</b><br/>Entropy · Burstiness · Graph"]
  end

  subgraph ML ["03 · PARALLEL INFERENCE"]
    direction TB
    S3["<b>Random Forest</b><br/>300 trees · <code>0.7399</code>"]
    S4["<b>SVM (RBF)</b><br/>C=3, γ=scale · <code>0.7546</code>"]
    S5["<b>Pure-NumPy LSTM</b><br/>8-wk seq · <code>0.9306</code>"]
  end

  subgraph SOC ["04 · FUSION & ACTION"]
    direction TB
    S6["<b>AUC-Weighted Fusion</b><br/><code>85.8 / 100 · HIGH RISK</code>"] --> S7["<b>Alert Dispatcher</b><br/>SOC UI · SMTP · SMS"]
  end

  S1 --> S2
  S2 --> S3 & S4 & S5
  S3 & S4 & S5 --> S6

  classDef cyan fill:#0D1117,stroke:#38BDF8,color:#E6EDF3
  classDef violet fill:#19142B,stroke:#8B5CF6,color:#E6EDF3
  classDef red fill:#2A1218,stroke:#F43F5E,color:#E6EDF3
  classDef amber fill:#261B07,stroke:#F59E0B,color:#E6EDF3

  class P0,S1,S2 cyan
  class S3,S4,S5 violet
  class S6 red
  class S7 amber
