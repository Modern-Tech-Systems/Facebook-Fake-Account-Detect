<div align="center">

<sub><b>FAKEGUARD // SOC V1.0</b> &nbsp;·&nbsp; <b>NODE 01 · KHAIRPUR</b> &nbsp;·&nbsp; <b>AES-256 · TLS 1.3</b></sub>

<br />

# FakeGuard

### *Every fake account, caught in the act.*

**Facebook Fake Account Detection & Security Alerts System**  
*48 accounts analysed through a 35-feature pipeline — Random Forest, SVM, and a pure-NumPy LSTM fused into one AUC-weighted risk score, then tiered into Dashboard, Email, and SMS alerts.*

<br />

<img alt="Detection Engine Online" src="https://img.shields.io/badge/DETECTION%20ENGINE-ONLINE-161B22?style=for-the-badge&labelColor=0D1117&logo=statuspage&logoColor=10B981" />
<img alt="Active Artifact" src="https://img.shields.io/badge/ARTIFACT-v20261118--164838-161B22?style=for-the-badge&labelColor=0D1117&logo=git&logoColor=38BDF8" />
<img alt="Pipeline" src="https://img.shields.io/badge/PIPELINE-35%20FEATURES-161B22?style=for-the-badge&labelColor=0D1117&logo=python&logoColor=E879F9" />
<img alt="Alerts" src="https://img.shields.io/badge/ALERTS-DASHBOARD%20%7C%20SMTP%20%7C%20SMS-161B22?style=for-the-badge&labelColor=0D1117&logo=twilio&logoColor=F43F5E" />

<br /><br />

<sub><b>FINAL YEAR PROJECT (BS-IT)</b> &nbsp;·&nbsp; Shah Abdul Latif University, Khairpur &nbsp;·&nbsp; 2025–2026</sub><br />
<sub><b>TEAM</b> &nbsp;·&nbsp; Waqas Haider (IT-0123-039) &nbsp;·&nbsp; Mudasir Ali (IT-0123-057) &nbsp;·&nbsp; Ishfaq Ali (IT-0123-072)</sub><br />
<sub><b>SUPERVISOR</b> &nbsp;·&nbsp; Prof. Dr. Riaz Ahmed Shaikh</sub>

<br />

[Live Telemetry](#-01--detection-engine-hero--live-telemetry) · [Pipeline](#-02--live-scanning-pipeline) · [Alert Policy](#-03--risk-tiering--alert-policy) · [Tech Stack](#-04--tech-stack--architecture) · [Quick Start](#-05--installation--quick-start)

</div>

---

### `01` · Detection Engine Hero — Live Telemetry

<table width="100%">
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="https://quickchart.io/chart?w=520&h=340&bkg=%23070B12&c=%7Btype%3A'doughnut'%2Cdata%3A%7Blabels%3A%5B'Flagged%20Fake%20(70.8%25)'%2C'Genuine%20(29.2%25)'%5D%2Cdatasets%3A%5B%7Bdata%3A%5B70.8%2C29.2%5D%2CbackgroundColor%3A%5B'%23F43F5E'%2C'%231A2332'%5D%2CborderColor%3A%5B'%23FB7185'%2C'%23223047'%5D%2CborderWidth%3A2%7D%5D%7D%2Coptions%3A%7BcutoutPercentage%3A74%2Clegend%3A%7Bdisplay%3Atrue%2Cposition%3A'bottom'%2Clabels%3A%7BfontColor%3A'%238B949E'%2CfontSize%3A12%7D%7D%2Ctitle%3A%7Bdisplay%3Atrue%2Ctext%3A%5B'70.8%25%20FLAGGED%20FAKE'%2C'34%20OF%2048%20ACCOUNTS%20%C2%B7%20ENGINE%20ONLINE'%5D%2CfontColor%3A'%23E6EDF3'%2CfontSize%3A15%7D%7D%7D" width="100%" alt="70.8% Flagged Fake Gauge" />
      <br />
      <sub><b>LIVE SOC GAUGE</b> — 70.8% flagged fake (34 of 48 accounts analysed)</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="https://quickchart.io/chart?w=520&h=340&bkg=%23070B12&c=%7Btype%3A'horizontalBar'%2Cdata%3A%7Blabels%3A%5B'Random%20Forest'%2C'SVM%20(RBF)'%2C'LSTM%20(8-week)'%2C'ENSEMBLE'%5D%2Cdatasets%3A%5B%7Blabel%3A'P(fake)%20%25'%2Cdata%3A%5B72.4%2C73.5%2C93.7%2C79.8%5D%2CbackgroundColor%3A%5B'%2338BDF8'%2C'%238B5CF6'%2C'%23E879F9'%2C'%23F97316'%5D%7D%5D%7D%2Coptions%3A%7Blegend%3A%7Bdisplay%3Afalse%7D%2Ctitle%3A%7Bdisplay%3Atrue%2Ctext%3A%5B'SCAN%20BY%20LINK%20%C2%B7%2085.8%2F100%20HIGH%20RISK'%2C'31%20FIELDS%20%C2%B7%20464%20ms%20%C2%B7%20demo.scanner.bot'%5D%2CfontColor%3A'%23E6EDF3'%2CfontSize%3A14%7D%2Cscales%3A%7BxAxes%3A%5B%7Bticks%3A%7BfontColor%3A'%238B949E'%2Cmin%3A0%2Cmax%3A100%7D%2CgridLines%3A%7Bcolor%3A'%231E293B'%7D%7D%5D%2CyAxes%3A%5B%7Bticks%3A%7BfontColor%3A'%23E6EDF3'%7D%2CgridLines%3A%7Bdisplay%3Afalse%7D%7D%5D%7D%7D%7D" width="100%" alt="Scan by Link Multi-Model Bars" />
      <br />
      <sub><b>SCAN MODAL TELEMETRY</b> — RF 72.4% · SVM 73.5% · LSTM 93.7% · Ensemble 79.8%</sub>
    </td>
  </tr>
</table>

<table width="100%">
  <tr>
    <td width="20%" align="center" valign="top">
      <sub><b>ENSEMBLE ACCURACY</b></sub>
      <h2><code>0.944</code></h2>
      <sub>active artifact</sub>
    </td>
    <td width="20%" align="center" valign="top">
      <sub><b>F1 SCORE</b></sub>
      <h2><code>0.929</code></h2>
      <sub>balanced class</sub>
    </td>
    <td width="20%" align="center" valign="top">
      <sub><b>AUC-ROC</b></sub>
      <h2><code>0.942</code></h2>
      <sub>calibrated ranking</sub>
    </td>
    <td width="20%" align="center" valign="top">
      <sub><b>AVG INFERENCE</b></sub>
      <h2><code>147 ms</code></h2>
      <sub>end-to-end scan</sub>
    </td>
    <td width="20%" align="center" valign="top">
      <sub><b>FEATURE DIMS</b></sub>
      <h2><code>35</code></h2>
      <sub>profile · NLP · net</sub>
    </td>
  </tr>
</table>

---

### `02` · Live Scanning Pipeline

> Trace of a live `Scan by Link` execution on `demo.scanner.bot` from metadata ingestion to automated SOC alert dispatch.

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
flowchart TD
  P0["<b>demo.scanner.bot</b><br/>[facebook.com/demo.scanner.bot](https://facebook.com/demo.scanner.bot)"] --> S1["<b>01 · Fetching Profile Metadata</b><br/>Graph / CSV / API · 11 fields accepted"]
  S1 --> S2["<b>02 · Extracting 35 Features</b><br/>Profile · Behaviour · Network · NLP"]
  S2 --> S3["<b>03 · Random Forest Inference</b><br/>300 trees · P(fake) = 0.7399"]
  S2 --> S4["<b>04 · SVM (RBF Kernel) Inference</b><br/>C=3, gamma=scale · P(fake) = 0.7546"]
  S2 --> S5["<b>05 · LSTM Sequence Analysis</b><br/>8-week window · P(fake) = 0.9306 · Epoch 31"]
  S3 --> S6["<b>06 · Ensemble Fusion & Risk Scoring</b><br/>AUC-weighted · 85.8 / 100 · FAKE (HIGH RISK)"]
  S4 --> S6
  S5 --> S6
  S6 --> S7["<b>07 · Alert Policy Evaluation</b><br/>Table-3 tiering · Email alert · Temporarily Restricted"]

  classDef cyan fill:#0D1117,stroke:#38BDF8,color:#E6EDF3
  classDef violet fill:#19142B,stroke:#8B5CF6,color:#E6EDF3
  classDef red fill:#2A1218,stroke:#F43F5E,color:#E6EDF3
  classDef amber fill:#261B07,stroke:#F59E0B,color:#E6EDF3

  class P0,S1,S2 cyan
  class S3,S4,S5 violet
  class S6 red
  class S7 amber
