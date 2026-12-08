<p align="center">
  <b>🌐 Choose your language · Escolha o idioma</b><br/><br/>
  <img src="https://img.shields.io/badge/✓_English-current-1F6FEB?style=for-the-badge" alt="English (current)"/>
  <a href="README.pt-BR.md"><img src="https://img.shields.io/badge/Português-clique_para_ler_→-2EA043?style=for-the-badge" alt="Ler em português"/></a>
</p>

<div align="center">

# 🏭 RPA — Cutting Plan Automation

![Power Automate](https://img.shields.io/badge/Power_Automate_Desktop-0066FF?style=for-the-badge&logo=powerautomate&logoColor=white)
![RPA](https://img.shields.io/badge/RPA-Screen_robot-8A2BE2?style=for-the-badge)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![Status](https://img.shields.io/badge/status-under_study-FFD54F?style=for-the-badge)

**Robots that read the cutting plan PDF, organize all of its information and — the goal —
type it into the ERP to generate the production order on their own.**

</div>

---

## 🧭 Navigation

- [🎯 Overview](#-overview)
- [⚙️ What already works](#-what-already-works)
- [🤖 How the robot reads the plan](#-how-the-robot-reads-the-plan)
- [🏗️ Planned architecture](#-planned-architecture)
- [🧰 Technologies](#-technologies)
- [🗺️ Roadmap](#-roadmap)
- [📁 Repository structure](#-repository-structure)

---

## 🎯 Overview

| ❌ Problem | 💡 Solution | ✅ Expected result |
|---|---|---|
| The cutting plan arrives as a PDF and is **retyped by hand** into the ERP to generate the production order (OF) | A robot (RPA) **reads the PDF** and **fills in the ERP screen** | No more double typing, fewer errors, OF created in minutes |
| Nobody sees at a glance **the status of each plan** × delivery date | Each plan read becomes a record with a status (OF generated? cut? weighed?) | Dashboard 🔴 late / 🟡 at risk / 🟢 on time |
| Alerts and follow-ups depend on **someone remembering** | Automated flows send email/Teams messages | What used to depend on memory now happens on its own, with a record (ISO 9001 / IATF) |

```mermaid
mindmap
  root((Cutting plan RPA))
    Input
      Cutting plan PDF
      Outlook email
    Reading
      Extract text from the PDF
      All plan fields
      Spreadsheet of plans read
    RPA in the ERP
      Open the OF screen
      Fill in fields
      Read the OF number
    Alerts
      Daily deadline email
      Human review
    Visibility
      Status dashboard
      Power BI
```

---

## ⚙️ What already works

- [x] **Power Automate Desktop robot** reads all PDFs in a folder, extracts the text and writes
      **all the fields** of the plan to a spreadsheet (one row per cut).
- [x] **RPA training** (Windows Calculator): open the program, click, **read the screen**,
      clean the data, display it and close — the same recipe that will go to the ERP.
- [x] **n8n test**: the flow triggers on its own when a PDF lands in a watched folder and extracts
      the plan data.
- [x] **Analysis of the ERP's OF screen**: the fields match what the plan carries — the robot
      can fill them in.

<details>
<summary>📋 Fields extracted from the cutting plan</summary>

| From the plan | From each cut | Totals |
|---|---|---|
| date, material, thickness, coil width, coil, lot, OV-Benef, coil weight | code, width, description, thickness ± tolerance, width ± tolerance, number of rolls, %, net weight, deliveries (date and quantity) | cuts (mm and kg), scrap (mm and kg), yield, notes |

</details>

---

## 🤖 How the robot reads the plan

```mermaid
flowchart LR
    A[📂 PDF in the<br/>input folder] --> B[📄 Extract text<br/>from PDF]
    B --> C[⚙️ PowerShell script<br/>search rules]
    C --> D[📊 planos_lidos.csv<br/>one row per cut]
    D -. next .-> E[🖱️ RPA fills in<br/>the OF screen]
    E -. next .-> F[📧 Notice for<br/>review]
```

1. The PDF is turned into text and the line breaks are joined.
2. **Regular expressions** find each piece of information by its neighboring label (e.g. the lot
   comes right after the coil code) and each cut line by the pattern *code · width · description ·
   rolls · % · net weight · deliveries*.
3. If the PDF is not the known template, the robot records a **"template not recognized"** notice
   instead of making up data.

<details>
<summary>🧩 Details that came up along the way</summary>

- In Power Automate, everything between `%…%` is a variable — the percent sign in the rules was
  written as `\x25` to avoid confusion.
- On Windows 11, `calc.exe` opens another program and closes itself: the robot cannot "wait for
  the application to load", it has to wait for the window.
- In n8n, the folder watcher needs **polling** on Windows (a freshly copied file is locked for a
  moment and the fast watcher gives up).
- Empty text in Power Automate is written as `%''%`.

</details>

---

## 🏗️ Planned architecture

```mermaid
flowchart TB
    subgraph Input
        E1[📧 Plan by email]
        E2[📂 Plans folder]
    end
    subgraph Robot[Power Automate Desktop]
        R1[Read PDF] --> R2[Extract fields]
        R2 --> R3[RPA on the ERP OF screen]
    end
    subgraph Output
        S1[📊 Spreadsheet / database of plans]
        S2[📧 Summary for review]
        S3[📈 Status × delivery dashboard]
    end
    E1 --> R1
    E2 --> R1
    R2 --> S1
    R3 --> S2
    S1 --> S3
```

| Layer | Plan |
|---|---|
| **Input** | plan as a PDF via Outlook → saved to the input folder |
| **ERP data** | ERP export, if available; otherwise RPA to check the OF and weighing |
| **Shop floor** | Power Apps on mobile/tablet: record cutting and weighing |
| **Alerts** | daily email with late and at-risk plans |
| **Visibility** | Power BI with the status of each plan × delivery date |

---

## 🧰 Technologies

| Technology | Application in the project |
|---|---|
| **Power Automate Desktop** | main flow: read PDFs, call the script, RPA on the ERP screen |
| **PowerShell** | plan reading rules and spreadsheet writing |
| **Regular expressions** | find each field in the PDF text |
| **n8n** | first test: watched folder → PDF → data |
| **Microsoft Entra** | app registration for email (awaiting approval) |
| **UiPath** (study) | market-leading RPA, studied in parallel |
| **Claude Code** | programming partner: step-by-step guidance, scripts and tests |

---

## 🗺️ Roadmap

- [x] n8n test: watched folder → PDF → data
- [x] Power Automate Desktop: read PDFs and write all fields to a spreadsheet
- [x] First RPA (Calculator): open, click, read the screen, close
- [ ] RPA on a demo form with the data from the spreadsheet
- [ ] Move the PDFs already read to the `lidos` folder
- [ ] Summary email through Outlook
- [ ] Mapping of the ERP fields (product, reference, customer…)
- [ ] RPA on the ERP OF screen — at first only filling in, with human review
- [ ] Plan status × delivery date (🔴 🟡 🟢)
- [ ] Power BI dashboard

---

## 📁 Repository structure

```
RPA/
├── README.md
├── docs/decisoes/          # decision records (ADR)
├── power-automate/         # Power Automate Desktop flows (text copied from the editor)
├── robo/ler_plano.ps1      # plan reading rules, called by Power Automate
└── n8n/                    # n8n test: exported flow and node code
```

---

<div align="center">

**What today depends on someone copying, pasting and remembering, the robot will do on its own — with a record.**

</div>
