# Unified MUN Committee Dashboard (v2.2)

![Version](https://img.shields.io/badge/version-2.2-38bdf8?style=flat-square)
![Architecture](https://img.shields.io/badge/architecture-single--file%20HTML-22c55e?style=flat-square)
![Dependencies](https://img.shields.io/badge/dependencies-none-a855f7?style=flat-square)
![Offline Ready](https://img.shields.io/badge/offline-100%25%20client--side-f59e0b?style=flat-square)

A zero-dependency, offline-first Model United Nations (MUN) chairing and committee management suite built in a single HTML file. Originally engineered for **EPS MUN Chapter VIII** (Eastern Public School, Bhopal), the dashboard consolidates roll call, parliamentary motion precedence, dual-clock debate timers, rule-enforced voting, chit tracking, and timestamped session logging into one dark-mode interface.

---

## Quick Start

No build step, server, or internet connection is required.

1. Download `V2.2 Dashboard (Redacted)` (or clone this repository).
2. Open the file in any modern browser (**Chrome, Edge, Firefox, or Safari**).
3. Select your committee in **Roll Call** mode and begin chairing. All session data persists automatically in the browser's `localStorage`.

---

## Parliamentary Debate Modes

The dashboard dynamically adapts its grid layout across **7 operational modes**:

| Mode | Capabilities |
| :--- | :--- |
| **Roll Call** | Tracks delegate status across **Present (P)**, **Present & Voting (PV)**, and **Absent (A)**. Automatically calculates **Simple Majority (`50% + 1`)** and **2/3rds Majority** in real time, supports live roster additions/removals, and feeds the global country autocomplete index. |
| **Motions on Floor** | **Disruptiveness Precedence Engine** that auto-sorts raised motions: **Extension** → **Unmoderated Caucus** → **Moderated Caucus** (tie-broken by descending total duration). Includes a full-screen Voting Hero interface: passing a motion auto-configures and launches the corresponding caucus; failing cascades to the next motion. Supports manual drag-and-drop override. |
| **General Speakers List (GSL)** | Dual-clock interface (individual speaker + total session timer), HTML5 drag-and-drop speaker queue, keyboard progression, and auto-logged floor yields. |
| **Moderated Caucus** | Supports decimal speaking times (e.g., `1.0` min, `1.5` min) with a dedicated moderated caucus topic preserved independently of the main committee agenda. |
| **Unmoderated Caucus** | Replaces the speaker queue with a high-visibility single countdown clock for open-floor lobbying and drafting. |
| **Vote (Roll Call)** | Supports **Procedural** (Simple Majority, abstentions disabled) and **Substantive** (Simple or 2/3rds Majority, abstentions enabled) voting. Features a live split progress bar with a dynamic pass-threshold marker and **automated rule enforcement** that blocks Absent (`A`) delegates from voting and Present & Voting (`PV`) delegates from abstaining. |
| **Suspended Debate** | High-visibility adjournment/break countdown displaying when the committee will reconvene. |

---

## Core Operational Subsystems

* **Drag-and-Drop Queue Management:** Reorder speakers or parliamentary motions via mouse using the HTML5 Drag and Drop API, with single-click removal and autocomplete input (`<datalist>`) synced to the active committee roster.
* **Floor Yield Protocols:** Dedicated one-click and hotkey controls to yield remaining time to the **Chair** or to **Points/Questions**, automatically advancing the queue and logging the yield.
* **Pending Chits Tracker:** Monitors delegate/administrative chits with live countdown badges that shift to **yellow** (≤ 60s) and **red** (overdue negative time) as deadlines pass.
* **Points & Motions Audit Logger:** Reverse-chronological live feed with 24-hour timestamps (`[HH:MM:SS]`) recording committee switches, motion outcomes, blocked vote attempts, yields, and custom chair notes. Includes one-click **Copy All**, **Clear**, and **Export TXT** (`{Committee}_Session_Log_{YYYY-MM-DD}.txt`).
* **Inline Editable Headers:** Committee titles and agendas are `contenteditable` and save changes directly to `localStorage`.

---

## Preloaded Committee Database

The application ships with **8 pre-configured committees** using anonymized placeholder delegate entries (`Delegate 1` – `Delegate N`) so it can be demoed immediately or adapted for any conference. Column headers adapt dynamically (e.g., switching *Country* to *Portfolio / Politician* for Lok Sabha):

| Committee | Full Name | Preloaded Agenda |
| :--- | :--- | :--- |
| **UNGA** | UN General Assembly | Institutional failure, veto paralysis, and the future of collective security |
| **UNSC** | UN Security Council | UNSC institutional collapse and subversion of global diplomacy |
| **UNHRC** | UN Human Rights Council | Double standards on human rights violations (US vs. Iran) |
| **ICJ** | International Court of Justice | Subversion of international courts and ICC mandate prosecution |
| **UNEP** | UN Environment Programme | Environmental impact of infrastructure destruction during armed conflict |
| **Lok Sabha** | Indian Parliament (Lok Sabha) | Union Budget allocation towards Health and Education sectors |
| **WHO** | World Health Organization | Mental health frameworks and support for refugees and IDPs |
| **UNODC** | UN Office on Drugs & Crime | International legal cooperation to combat illicit drug trafficking |

---

## Chair Keyboard Shortcuts

| Hotkey | Action | Active Mode Context |
| :--- | :--- | :--- |
| `Space` | Start / Pause active clocks | GSL, Moderated, Unmoderated, Suspended |
| `R` | Reset current speaker or caucus timer | Active debate modes |
| `→` (Right Arrow) | Advance to next speaker in queue | GSL, Moderated Caucus |
| `C` | Yield floor to Chair (auto-logged) | GSL, Moderated Caucus |
| `P` / `Q` | Yield floor to Points / Questions (auto-logged) | GSL, Moderated Caucus |
| `1` / `2` / `3` | Cast vote: **Yes** (`1`), **No** (`2`), **Abstain** (`3`) | Roll Call Voting Center (input focused) |

---

## Customization & Resetting State

* **Populating Your Conference Roster:** Open `V2.2 Dashboard (Redacted).html` in any code editor and update the `committeeDB` object inside the `<script>` tag to replace the `Delegate 1..N` placeholders with your delegates, portfolios, and agendas. You can also add or remove delegates live during a session from the **Roll Call** tab.
* **Clearing Saved Session State:** Because all state is stored in `localStorage` (keys prefixed with `mun_`), open your browser's Developer Tools (`F12`) → **Application** → **Local Storage** and clear the entries to reset the dashboard to its defaults.

---

## Tech Stack

* **Frontend:** Vanilla HTML5, CSS3 (Responsive CSS Grid, dark Slate UI), ES6 JavaScript
* **Browser APIs:** Web Storage API (`localStorage`), HTML5 Drag and Drop API, Clipboard API, Blob File Export

---

## Documentation

For a full operational walkthrough, see [`Unified_MUN_Dashboard_Operational_Manual_v3.pdf`](./Unified_MUN_Dashboard_Operational_Manual_v3.pdf).

## Author

**Fuzail Ali** — Built for EPS MUN Chapter VIII (Eastern Public School, Bhopal).
