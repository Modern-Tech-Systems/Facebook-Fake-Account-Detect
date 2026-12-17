<div align="center">
  <img src="https://quickchart.io/chart?w=1100&h=230&bkg=%230A0D12&c=%7Btype%3A'bar'%2Cdata%3A%7Blabels%3A%5B'%20'%5D%2Cdatasets%3A%5B%7Bdata%3A%5B100%5D%2CbackgroundColor%3A'rgba(56%2C189%2C248%2C0.07)'%2CborderColor%3A'%2338BDF8'%2CborderWidth%3A1%7D%5D%7D%2Coptions%3A%7Blegend%3A%7Bdisplay%3Afalse%7D%2Cscales%3A%7BxAxes%3A%5B%7Bdisplay%3Afalse%7D%5D%2CyAxes%3A%5B%7Bdisplay%3Afalse%7D%5D%7D%2Ctitle%3A%7Bdisplay%3Atrue%2Ctext%3A'FakeGuard'%2CfontFamily%3A'Georgia%2C%20serif'%2CfontSize%3A52%2CfontColor%3A'%23E6EDF3'%2Cpadding%3A14%7D%2Csubtitle%3A%7Bdisplay%3Atrue%2Ctext%3A'Facebook%20Fake%20Account%20Detection%20%26%20Security%20Alerts%20System%20%C2%B7%20SALU%20Khairpur%20%C2%B7%20BS-IT%202025%E2%80%932026'%2CfontFamily%3A'Courier%20New%2C%20monospace'%2CfontSize%3A14%2CfontColor%3A'%2338BDF8'%7D%7D%7D" width="100%" alt="FakeGuard — Facebook Fake Account Detection & Security Alerts System" />
</div>

<br />

<div align="center">
  <img alt="FYP BS-IT" src="https://img.shields.io/badge/FYP-BS%20IT-161B22?style=flat-square&labelColor=0D1117&logo=googlescholar&logoColor=38BDF8" />
  &nbsp;
  <img alt="SALU Khairpur" src="https://img.shields.io/badge/UNIVERSITY-SALU%20KHAIRPUR-161B22?style=flat-square&labelColor=0D1117&logo=academia&logoColor=10B981" />
  &nbsp;
  <img alt="Batch 2025-2026" src="https://img.shields.io/badge/BATCH-2025--2026-161B22?style=flat-square&labelColor=0D1117&logo=calendar&logoColor=F59E0B" />
  &nbsp;
  <img alt="Status" src="https://img.shields.io/badge/STATUS-100%25%20IMPLEMENTED-161B22?style=flat-square&labelColor=0D1117&logo=checkmarx&logoColor=38BDF8" />
</div>

<br />

<div align="center">
  <sub><b>TEAM</b> &nbsp; Waqas Haider (IT-0123-039) &nbsp;·&nbsp; Mudasir Ali (IT-0123-057) &nbsp;·&nbsp; Ishfaq Ali (IT-0123-072)</sub>  
  <br />
  <sub><b>SUPERVISOR</b> &nbsp;·&nbsp; Prof. Dr. Riaz Ahmed Shaikh &nbsp;|&nbsp; <b>DISCIPLINE</b> &nbsp;·&nbsp; BS-IT Final Year Project</sub>
</div>

---

> ### *“Detect the fake. Score the risk. Alert the right tier.”*
>
> **FakeGuard** classifies Facebook accounts as **Genuine / Fake**, assigns a calibrated **0–100 risk score**, and fires **tiered security alerts** (Dashboard / Email / SMS) tuned for South & Central Asian multilingual behaviour — Roman Urdu, Hindi, Pashto and English code-switching.

---

<sub><b>01 &nbsp;·&nbsp; AT A GLANCE</b></sub>

<table width="100%">
  <tr>
    <td width="25%" align="center" valign="top">
      <sub><b>DEFAULT CORPUS</b></sub><br /><br />
      <h2>12,000</h2>
      <sub>accounts · scalable to 1M+ shards</sub>
    </td>
    <td width="25%" align="center" valign="top">
      <sub><b>MODEL ZOO</b></sub><br /><br />
      <h2>RF · SVM</h2>
      <sub>+ Pure-NumPy LSTM + Hybrid Ensemble</sub>
    </td>
    <td width="25%" align="center" valign="top">
      <sub><b>RISK ENGINE</b></sub><br /><br />
      <h2>0–100</h2>
      <sub>calibrated score · 3 alert tiers</sub>
    </td>
    <td width="25%" align="center" valign="top">
      <sub><b>HONESTY CEILING</b></sub><br /><br />
      <h2>~94%</h2>
      <sub>6% label flip · zero leakage</sub>
    </td>
  </tr>
</table>

---

<sub><b>02 &nbsp;·&nbsp; SYSTEM BENCHMARKS &amp; LIVE VISUALS (8 FIGURES)</b></sub>

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <img src="https://quickchart.io/chart?w=900&h=420&bkg=%230A0D12&c=%7Btype%3A'bar'%2Cdata%3A%7Blabels%3A%5B'Random%20Forest'%2C'SVM'%2C'NumPy%20LSTM'%2C'Hybrid%20Ensemble'%5D%2Cdatasets%3A%5B%7Blabel%3A'AUC-ROC'%2Cdata%3A%5B94.2%2C90.1%2C92.4%2C95.8%5D%2CbackgroundColor%3A'%2338BDF8'%7D%2C%7Blabel%3A'F1-Score'%2Cdata%3A%5B88.1%2C84.2%2C86.5%2C91.2%5D%2CbackgroundColor%3A'%2310B981'%7D%2C%7Blabel%3A'MCC'%2Cdata%3A%5B80.3%2C74.5%2C77.8%2C84.6%5D%2CbackgroundColor%3A'%23F59E0B'%7D%5D%7D%2Coptions%3A%7Btitle%3A%7Bdisplay%3Atrue%2Ctext%3A'Fig%2001%20%C2%B7%20Model%20Zoo%20Benchmark%20(Seed%2042%20%C2%B7%2012k%20Corpus)'%2CfontColor%3A'%23E6EDF3'%7D%2Clegend%3A%7Blabels%3A%7BfontColor%3A'%238B949E'%7D%7D%2Cscales%3A%7BxAxes%3A%5B%7Bticks%3A%7BfontColor%3A'%238B949E'%7D%2CgridLines%3A%7Bcolor%3A'%231F2937'%7D%7D%5D%2CyAxes%3A%5B%7Bticks%3A%7BfontColor%3A'%238B949E'%2Cmin%3A60%2Cmax%3A100%7D%2CgridLines%3A%7Bcolor%3A'%231F2937'%7D%7D%5D%7D%7D%7D" width="100%" alt="Fig 01 Model Zoo Benchmark" />
      <sub><b>FIG 01 · MODEL ZOO BENCHMARK</b><br />AUC-ROC, F1-Score and MCC across RF, SVM, NumPy LSTM and Hybrid Ensemble.</sub>
    </td>
    <td width="50%" valign="top">
      <img src="https://quickchart.io/chart?w=900&h=420&bkg=%230A0D12&c=%7Btype%3A'line'%2Cdata%3A%7Blabels%3A%5B'0.0'%2C'0.1'%2C'0.2'%2C'0.3'%2C'0.4'%2C'0.5'%2C'0.6'%2C'0.7'%2C'0.8'%2C'0.9'%2C'1.0'%5D%2Cdatasets%3A%5B%7Blabel%3A'Hybrid%20Ensemble'%2Cdata%3A%5B0%2C0.52%2C0.74%2C0.84%2C0.89%2C0.92%2C0.95%2C0.97%2C0.985%2C0.995%2C1%5D%2CborderColor%3A'%2338BDF8'%2Cfill%3Afalse%2CborderWidth%3A2.5%7D%2C%7Blabel%3A'Random%20Forest'%2Cdata%3A%5B0%2C0.45%2C0.68%2C0.79%2C0.85%2C0.89%2C0.92%2C0.95%2C0.97%2C0.99%2C1%5D%2CborderColor%3A'%2310B981'%2Cfill%3Afalse%7D%2C%7Blabel%3A'NumPy%20LSTM'%2Cdata%3A%5B0%2C0.38%2C0.61%2C0.74%2C0.81%2C0.86%2C0.90%2C0.93%2C0.96%2C0.98%2C1%5D%2CborderColor%3A'%23F59E0B'%2Cfill%3Afalse%7D%2C%7Blabel%3A'SVM'%2Cdata%3A%5B0%2C0.32%2C0.55%2C0.69%2C0.77%2C0.83%2C0.88%2C0.91%2C0.94%2C0.97%2C1%5D%2CborderColor%3A'%23F43F5E'%2Cfill%3Afalse%7D%2C%7Blabel%3A'Random%20Chance'%2Cdata%3A%5B0%2C0.1%2C0.2%2C0.3%2C0.4%2C0.5%2C0.6%2C0.7%2C0.8%2C0.9%2C1%5D%2CborderColor%3A'%2364748B'%2CborderDash%3A%5B5%2C5%5D%2Cfill%3Afalse%7D%5D%7D%2Coptions%3A%7Btitle%3A%7Bdisplay%3Atrue%2Ctext%3A'Fig%2002%20%C2%B7%20ROC%20Curve%20Comparison'%2CfontColor%3A'%23E6EDF3'%7D%2Clegend%3A%7Blabels%3A%7BfontColor%3A'%238B949E'%7D%7D%2Cscales%3A%7BxAxes%3A%5B%7Bticks%3A%7BfontColor%3A'%238B949E'%7D%2CgridLines%3A%7Bcolor%3A'%231F2937'%7D%7D%5D%2CyAxes%3A%5B%7Bticks%3A%7BfontColor%3A'%238B949E'%7D%2CgridLines%3A%7Bcolor%3A'%231F2937'%7D%7D%5D%7D%7D%7D" width="100%" alt="Fig 02 ROC Curve" />
      <sub><b>FIG 02 · ROC CURVE COMPARISON</b><br />False Positive Rate vs True Positive Rate across all four classifiers.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="https://quickchart.io/chart?w=900&h=420&bkg=%230A0D12&c=%7Btype%3A'bar'%2Cdata%3A%7Blabels%3A%5B'Genuine%20Accounts'%2C'Fake%20Accounts'%2C'Regional%20Spam%20(PK%2FIN%2FAF)'%5D%2Cdatasets%3A%5B%7Blabel%3A'Low%200%E2%80%9339'%2Cdata%3A%5B86%2C4%2C3%5D%2CbackgroundColor%3A'%2310B981'%7D%2C%7Blabel%3A'Medium%2040%E2%80%9369'%2Cdata%3A%5B11%2C18%2C15%5D%2CbackgroundColor%3A'%23F59E0B'%7D%2C%7Blabel%3A'High%2070%E2%80%93100'%2Cdata%3A%5B3%2C78%2C82%5D%2CbackgroundColor%3A'%23F43F5E'%7D%5D%7D%2Coptions%3A%7Btitle%3A%7Bdisplay%3Atrue%2Ctext%3A'Fig%2003%20%C2%B7%20Risk%20Tier%20Distribution'%2CfontColor%3A'%23E6EDF3'%7D%2Clegend%3A%7Blabels%3A%7BfontColor%3A'%238B949E'%7D%7D%2Cscales%3A%7BxAxes%3A%5B%7Bticks%3A%7BfontColor%3A'%238B949E'%7D%2CgridLines%3A%7Bcolor%3A'%231F2937'%7D%7D%5D%2CyAxes%3A%5B%7Bticks%3A%7BfontColor%3A'%238B949E'%7D%2CgridLines%3A%7Bcolor%3A'%231F2937'%7D%7D%5D%7D%7D%7D" width="100%" alt="Fig 03 Risk Tier Distribution" />
      <sub><b>FIG 03 · RISK TIER DISTRIBUTION</b><br />Calibrated 0–100 risk score bucketing across genuine, fake and regional spam archetypes.</sub>
    </td>
    <td width="50%" valign="top">
      <img src="https://quickchart.io/chart?w=900&h=420&bkg=%230A0D12&c=%7Btype%3A'doughnut'%2Cdata%3A%7Blabels%3A%5B'Pakistan%20(PK)'%2C'India%20(IN)'%2C'Afghanistan%20(AF)'%2C'Global%20Synthetic'%5D%2Cdatasets%3A%5B%7Bdata%3A%5B25%2C25%2C25%2C25%5D%2CbackgroundColor%3A%5B'%2310B981'%2C'%2338BDF8'%2C'%23F59E0B'%2C'%2364748B'%5D%7D%5D%7D%2Coptions%3A%7Btitle%3A%7Bdisplay%3Atrue%2Ctext%3A'Fig%2004%20%C2%B7%20Regional%20Corpus%20Split%20(regional_share%20%3D%200.75)'%2CfontColor%3A'%23E6EDF3'%7D%2Clegend%3A%7Blabels%3A%7BfontColor%3A'%238B949E'%7D%7D%7D%7D" width="100%" alt="Fig 04 Regional Corpus Split" />
      <sub><b>FIG 04 · REGIONAL CORPUS SPLIT</b><br />75% regional share evenly split across PK / IN / AF + 25% global synthetic mix.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="https://quickchart.io/chart?w=900&h=420&bkg=%230A0D12&c=%7Btype%3A'bar'%2Cdata%3A%7Blabels%3A%5B'account_age','posting_freq','url_ratio','friend_ratio','code_switch','regional_tok','bio_spam','profile_comp'%5D%2Cdatasets%3A%5B%7Blabel%3A'Importance'%2Cdata%3A%5B0.21%2C0.18%2C0.15%2C0.12%2C0.10%2C0.09%2C0.08%2C0.07%5D%2CbackgroundColor%3A'%2338BDF8'%7D%5D%7D%2Coptions%3A%7Blegend%3A%7Bdisplay%3Afalse%7D%2Ctitle%3A%7Bdisplay%3Atrue%2Ctext%3A'Fig%2005%20%C2%B7%20Top%20Feature%20Importances%20(Table%202)'%2CfontColor%3A'%23E6EDF3'%7D%2Cscales%3A%7BxAxes%3A%5B%7Bticks%3A%7BfontColor%3A'%238B949E'%7D%2CgridLines%3A%7Bcolor%3A'%231F2937'%7D%7D%5D%2CyAxes%3A%5B%7Bticks%3A%7BfontColor%3A'%238B949E'%7D%2CgridLines%3A%7Bcolor%3A'%231F2937'%7D%7D%5D%7D%7D%7D" width="100%" alt="Fig 05 Feature Importances" />
      <sub><b>FIG 05 · TOP FEATURE IMPORTANCES</b><br />Profile, behavioural, network and multilingual NLP signals ranked by model contribution.</sub>
    </td>
    <td width="50%" valign="top">
      <img src="https://quickchart.io/chart?w=900&h=420&bkg=%230A0D12&c=%7Btype%3A'line'%2Cdata%3A%7Blabels%3A%5B'Mon'%2C'Tue'%2C'Wed'%2C'Thu'%2C'Fri'%2C'Sat'%2C'Sun'%5D%2Cdatasets%3A%5B%7Blabel%3A'Genuine%20Cadence'%2Cdata%3A%5B3%2C4%2C2%2C5%2C3%2C6%2C4%5D%2CborderColor%3A'%2310B981'%2Cfill%3Afalse%7D%2C%7Blabel%3A'Spam%20Bot%20Cadence'%2Cdata%3A%5B18%2C22%2C19%2C24%2C21%2C26%2C23%5D%2CborderColor%3A'%2338BDF8'%2Cfill%3Afalse%7D%2C%7Blabel%3A'Burst%20Fake%20Account'%2Cdata%3A%5B1%2C2%2C1%2C45%2C38%2C2%2C1%5D%2CborderColor%3A'%23F43F5E'%2Cfill%3Afalse%7D%5D%7D%2Coptions%3A%7Btitle%3A%7Bdisplay%3Atrue%2Ctext%3A'Fig%2006%20%C2%B7%20LSTM%20Weekly%20Activity%20Sequences'%2CfontColor%3A'%23E6EDF3'%7D%2Clegend%3A%7Blabels%3A%7BfontColor%3A'%238B949E'%7D%7D%2Cscales%3A%7BxAxes%3A%5B%7Bticks%3A%7BfontColor%3A'%238B949E'%7D%2CgridLines%3A%7Bcolor%3A'%231F2937'%7D%7D%5D%2CyAxes%3A%5B%7Bticks%3A%7BfontColor%3A'%238B949E'%7D%2CgridLines%3A%7Bcolor%3A'%231F2937'%7D%7D%5D%7D%7D%7D" width="100%" alt="Fig 06 LSTM Weekly Sequences" />
      <sub><b>FIG 06 · LSTM WEEKLY ACTIVITY SEQUENCES</b><br />Deterministic 7-day behavioural sequences consumed by the Pure-NumPy LSTM (BPTT + Adam).</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="https://quickchart.io/chart?w=900&h=420&bkg=%230A0D12&c=%7Btype%3A'doughnut'%2Cdata%3A%7Blabels%3A%5B'Dashboard%20Log%20(100%25)','Email%20SMTP%20(Tier%202%E2%80%933)','SMS%20Twilio%20(Tier%203)','Offline%20Sim%20Fallback'%5D%2Cdatasets%3A%5B%7Bdata%3A%5B35%2C30%2C20%2C15%5D%2CbackgroundColor%3A%5B'%2338BDF8'%2C'%2310B981'%2C'%23F59E0B'%2C'%2364748B'%5D%7D%5D%7D%2Coptions%3A%7Btitle%3A%7Bdisplay%3Atrue%2Ctext%3A'Fig%2007%20%C2%B7%20Alert%20Channel%20Escalation%20(Table%205)'%2CfontColor%3A'%23E6EDF3'%7D%2Clegend%3A%7Blabels%3A%7BfontColor%3A'%238B949E'%7D%7D%7D%7D" width="100%" alt="Fig 07 Alert Channels" />
      <sub><b>FIG 07 · ALERT ESCALATION CHANNELS</b><br />Tiered dispatch across Dashboard, SMTP Email, Twilio SMS and offline simulated fallback.</sub>
    </td>
    <td width="50%" valign="top">
      <img src="https://quickchart.io/chart?w=900&h=420&bkg=%230A0D12&c=%7Btype%3A'bar'%2Cdata%3A%7Blabels%3A%5B'Precision','Recall','F1','Brier%20(lower)','ECE','Noise%20Ceiling'%5D%2Cdatasets%3A%5B%7Blabel%3A'Calibrated%20Score'%2Cdata%3A%5B91.8%2C90.2%2C91.0%2C7.4%2C2.1%2C94.0%5D%2CbackgroundColor%3A%5B'%2338BDF8'%2C'%2310B981'%2C'%2338BDF8'%2C'%23F59E0B'%2C'%2310B981'%2C'%23F43F5E'%5D%7D%5D%7D%2Coptions%3A%7Blegend%3A%7Bdisplay%3Afalse%7D%2Ctitle%3A%7Bdisplay%3Atrue%2Ctext%3A'Fig%2008%20%C2%B7%20Calibration%20%26%206%25%20Label-Noise%20Ceiling'%2CfontColor%3A'%23E6EDF3'%7D%2Cscales%3A%7BxAxes%3A%5B%7Bticks%3A%7BfontColor%3A'%238B949E'%7D%2CgridLines%3A%7Bcolor%3A'%231F2937'%7D%7D%5D%2CyAxes%3A%5B%7Bticks%3A%7BfontColor%3A'%238B949E'%7D%2CgridLines%3A%7Bcolor%3A'%231F2937'%7D%7D%5D%7D%7D%7D" width="100%" alt="Fig 08 Calibration" />
      <sub><b>FIG 08 · CALIBRATION &amp; NOISE CEILING</b><br />Brier score, ECE and the 6% label-flip ceiling (~94% theoretical max, zero leakage).</sub>
    </td>
  </tr>
</table>

---

<sub><b>03 &nbsp;·&nbsp; END-TO-END ARCHITECTURE</b></sub>

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'primaryColor': '#0D1117',
    'primaryTextColor': '#E6EDF3',
    'primaryBorderColor': '#38BDF8',
    'lineColor': '#30363D',
    'secondaryColor': '#161B22',
    'tertiaryColor': '#0A0D12',
    'fontFamily': 'ui-monospace, SFMono-Regular, Menlo, monospace'
  }
}}%%
flowchart LR
  subgraph DATA["01 · CORPUS & SHARDS"]
    A1["SNAP/PAN Generator<br/>seed 42"]
    A2["1M+ BigData Shards<br/>ml/bigdata.py"]
  end

  subgraph FEAT["02 · FEATURE ENGINE (TABLE 2)"]
    B1["Profile · Behavioural<br/>Network · NLP"]
    B2["Regional Lexicons<br/>150 spam · 219 stopwords"]
    B3["SMOTE + 70/15/15 Split"]
  end

  subgraph MODELS["03 · MODEL ZOO (SO3)"]
    C1["Random Forest"]
    C2["SVM · 5-fold CV"]
    C3["Pure-NumPy LSTM<br/>BPTT + Adam"]
    C4["Hybrid Ensemble"]
  end

  subgraph SERVE["04 · SCORING & ALERTS (TABLES 3 & 5)"]
    D1["0–100 Risk Score"]
    D2["Tiered Alerts<br/>Dashboard · Email · SMS"]
    D3["Django API & UI"]
  end

  DATA --> FEAT
  FEAT --> MODELS
  MODELS --> SERVE

  classDef dark fill:#0D1117,stroke:#38BDF8,color:#E6EDF3
  classDef green fill:#0B2922,stroke:#10B981,color:#E6EDF3
  classDef amber fill:#2A2113,stroke:#F59E0B,color:#E6EDF3

  class A1,A2,B1,B2,B3 dark
  class C1,C2,C3,C4 green
  class D1,D2,D3 amber
