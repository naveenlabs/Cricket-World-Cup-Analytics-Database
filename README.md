<div align="center">

<img src="Assets/hero.svg" width="100%" alt="Cricket World Cup Analytics Database — animated banner"/>

<a href="#-boot-sequence"><img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=17&duration=2600&pause=700&color=00E5FF&center=true&vCenter=true&width=760&lines=%3E+INITIALISING+CRICSHEET+UPLINK...;%3E+142%2C218+DELIVERIES+NORMALISED+INTO+11+TABLES;%3E+15+SQL+INVESTIGATIONS+ONLINE;%3E+KOHLI+DETECTED+AT+RANK+%2301+%E2%80%94+BOTH+FORMATS" alt="Typing terminal"/></a>

<br/>

<img src="https://img.shields.io/badge/CM3010-Databases_%26_Advanced_Data_Techniques-0b1022?style=for-the-badge&labelColor=00e5ff&color=0b1022" alt="CM3010"/>
<img src="https://img.shields.io/badge/Assessment-Midterm-0b1022?style=for-the-badge&labelColor=ff2d95&color=0b1022" alt="Midterm"/>

<img src="https://img.shields.io/badge/MySQL-3NF_·_11_tables-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL"/>
<img src="https://img.shields.io/badge/Node.js-Express_5-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node + Express"/>
<img src="https://img.shields.io/badge/EJS-templates-B4CA65?style=flat-square&logo=ejs&logoColor=black" alt="EJS"/>
<img src="https://img.shields.io/badge/Chart.js-visuals-FF6384?style=flat-square&logo=chartdotjs&logoColor=white" alt="Chart.js"/>
<img src="https://img.shields.io/badge/Python-ETL-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/>
<img src="https://img.shields.io/badge/Cricsheet-ball--by--ball_JSON-111827?style=flat-square" alt="Cricsheet"/>
<img src="https://img.shields.io/badge/license-MIT-22c55e?style=flat-square" alt="MIT"/>

<sub><b>BSc Computer Science · University of London</b></sub>

</div>

<br/>

> **Every ball of every men's ODI and T20 World Cup from 2010 to 2024**, pulled out of raw Cricsheet JSON, normalised into a 3NF MySQL schema, then interrogated with 15 analytical SQL queries and served through an Express + Chart.js dashboard.

<img src="Assets/scoreboard.svg" width="100%" alt="Live scoreboard: 398 matches, 142,218 deliveries, 5,370 wickets, 831 players, 23 nations, 74 venues, 11 tournaments, 15 SQL investigations"/>

<div align="center">

[**⟁ Hall of Fame**](#-01--hall-of-fame) &nbsp;·&nbsp; [**⟁ Dashboard**](#-02--the-dashboard) &nbsp;·&nbsp; [**⟁ Signals**](#-03--signals-from-the-data) &nbsp;·&nbsp; [**⟁ 15 Investigations**](#-04--the-15-investigations) &nbsp;·&nbsp; [**⟁ Schema**](#-05--the-schema) &nbsp;·&nbsp; [**⟁ Boot Sequence**](#-boot-sequence)

</div>

<br/>

## ⟁ 01 // HALL OF FAME

The players who topped the query leaderboards. Every number on these cards is a real query output; the `SRC` tag says which query it came from.

<img src="Assets/hall-of-fame.svg" width="100%" alt="Holographic player cards: Kohli, Bumrah, Starc, de Villiers, Rohit Sharma, Boult"/>

<table>
<tr>
<td width="50%" valign="top">

**🏆 Virat Kohli is #1 in both formats.** He has the top weighted impact score in ODIs (53.33) and in T20s (58.38), and the top knockout impact of anyone in the dataset (7.73 over 14 knockout games). Next best is Dilshan on 5.76.

</td>
<td width="50%" valign="top">

**🎯 Bumrah owns the death overs.** He has the best economy at the death in both formats: 5.43 in ODIs and 5.70 in T20s. Starc is close behind on 5.54, and his 21 death-over ODI wickets are the most of anyone.

</td>
</tr>
</table>

## ⟁ 02 // THE DASHBOARD

A real recording of the app, running on a fresh MariaDB load of the full dataset. It shows the category filters, live search, the ODI ⇄ T20 format switch, the Q1 impact leaderboard, the Q7 knockout ranking and the Q11 death-over economy chart.

<div align="center">
<img src="Assets/dashboard-tour.webp" width="100%" alt="Dashboard tour: filtering, searching, opening queries and switching ODI/T20"/>
</div>

<table>
<tr>
<td width="33%"><img src="Assets/hub.webp" alt="Query hub"/><p align="center"><sub><b>HUB</b> · 15 queries in 3 categories</sub></p></td>
<td width="33%"><img src="Assets/q7.webp" alt="Q7 knockout impact"/><p align="center"><sub><b>Q7</b> · knockout impact ranking</sub></p></td>
<td width="33%"><img src="Assets/q11.webp" alt="Q11 death-over economy"/><p align="center"><sub><b>Q11</b> · the miser's leaderboard</sub></p></td>
</tr>
</table>

<details>
<summary><b>⚙️ How a request flows through the system</b></summary>
<br/>

```mermaid
flowchart LR
    A[("🗂️ Cricsheet JSON<br/>398 matches")] -->|load_data.py| B[("🐬 MySQL<br/>cricket_wc · 11 tables")]
    U(["🧑‍💻 Browser"]) -->|"GET /"| E["⚡ Express 5<br/>routes.js"]
    U -->|"GET /query/:id"| E
    E -->|"app_queries.js · mysql2"| B
    B -->|rows| E
    E -->|"EJS · q1–q15_results"| V["📊 Chart.js<br/>ODI ⇄ T20 toggle"]
    V --> U
```

</details>

## ⟁ 03 // SIGNALS FROM THE DATA

<img src="Assets/phase-pulse.svg" width="100%" alt="Run rate by phase for the top teams, ODI and T20"/>

> **Q9 · Phase pulse.** In ODIs the powerplay and middle overs run at almost the same rate (5–6 an over), then the death overs jump to 7.7–9.9. T20 teams start much faster, and India finish fastest of all at 10.10 an over at the death.

<img src="Assets/chase-reactor.svg" width="100%" alt="Chase success rings for the top 3 teams in each format"/>

> **Q14 · Chase reactor.** India are the best chasers in both formats: they won 14 of 17 ODI chases and 12 of 15 T20 chases.

<table>
<tr>
<td align="center" width="25%"><h3>179.97</h3><sub>Q3 · T20 top-order strike rate at the death. The same batters strike at 106.28 in the powerplay.</sub></td>
<td align="center" width="25%"><h3>~60%</h3><sub>Q6 · Share of wickets that are catches. It stays between 59% and 62% in every phase of both formats.</sub></td>
<td align="center" width="25%"><h3>100%</h3><sub>Q12 · Australia's win rate when the top order makes more than 60% of the runs (ODI 8/8, T20 12/12).</sub></td>
<td align="center" width="25%"><h3>391.5</h3><sub>Q10 · Highest average first-innings ODI score at a venue (Manuka Oval, 2 matches).</sub></td>
</tr>
</table>

## ⟁ 04 // THE 15 INVESTIGATIONS

Each query lives in [`Project/sql/queries.sql`](Project/sql/queries.sql) and is mirrored in [`Project/app/app_queries.js`](Project/app/app_queries.js) for the web app. Click a query to see its top results.

<sub>🏏 BATTING</sub>

<details><summary><b>Q1</b> · High-impact batters by format</summary><br/>

| Format | Player | Matches | High-impact innings | Weighted impact |
|:--|:--|--:|--:|--:|
| ODI | **V Kohli** | 35 | 15 | **53.33** |
| ODI | RG Sharma | 26 | 12 | 39.10 |
| T20 | **V Kohli** | 31 | 17 | **58.38** |
| T20 | JC Buttler | 31 | 12 | 41.21 |

Kohli tops both formats. In T20s, 54.8% of his innings were high-impact.
</details>

<details><summary><b>Q2</b> · Phase-based batting productivity</summary><br/>

In the ODI death overs, **AB de Villiers scored 165 off 61 balls (SR 270.49)**. In the T20 death overs, Kohli made the most runs (237 at SR 189.60) and Buttler had a strike rate of 197.06.
</details>

<details><summary><b>Q3</b> · Strike rate by batting order and phase</summary><br/>

| Format | Role | Powerplay | Middle | Death |
|:--|:--|--:|--:|--:|
| ODI | Top order | 77.52 | 90.11 | 144.77 |
| ODI | Middle order | 54.36 | 82.52 | 137.78 |
| T20 | Top order | 106.28 | 126.84 | **179.97** |
| T20 | Middle order | 81.93 | 115.78 | 157.68 |
</details>

<details><summary><b>Q4</b> · Powerplay impact in wins vs losses</summary><br/>

ODI West Indies scored 36.3% of their runs in the powerplay when they won, against 21.8% when they lost. England's T20 split is 39.1% vs 31.8%.
</details>

<sub>🎯 BOWLING & FIELDING</sub>

<details><summary><b>Q5</b> · Wicket-taking effectiveness by phase</summary><br/>

In the ODI powerplay, **Boult took the most wickets (21, one every 32.6 balls)** and Shami struck most often (17 wickets, one every 20.8 balls). In the ODI death overs, Starc took 21 wickets at one every 10.6 balls. In the T20 powerplay, van Meekeren took a wicket every 11.3 balls.
</details>

<details><summary><b>Q6</b> · Dismissal type distribution</summary><br/>

Catches make up 59.3%–62.5% of wickets in every phase of both formats. Bowled comes second in ODIs (16.0% in the powerplay, 18.6% in the middle overs).
</details>

<details><summary><b>Q8</b> · Fielding contributions by team</summary><br/>

India lead the ODIs with 46 catches and 3 run-outs (5.75 catches a match). England lead the T20s with 41 catches and 5 run-outs.
</details>

<details><summary><b>Q11</b> · Death-over bowling economy</summary><br/>

| Format | Bowler | Balls | Wkts | Economy |
|:--|:--|--:|--:|--:|
| ODI | **JJ Bumrah** | 220 | 13 | **5.43** |
| ODI | MA Starc | 223 | 21 | 5.54 |
| T20 | **JJ Bumrah** | 99 | 8 | **5.70** |
| T20 | TA Boult | 104 | 10 | 6.00 |
</details>

<sub>🧠 TEAM STRATEGY</sub>

<details><summary><b>Q7</b> · Knockout match impact players</summary><br/>

| # | Player | Team | Role | KO matches | Impact |
|:--|:--|:--|:--|--:|--:|
| 👑 | **V Kohli** | India | Batter | 14 | **7.73** |
| 2 | TM Dilshan | Sri Lanka | Batter | 9 | 5.76 |
| 3 | MA Starc | Australia | Bowler | 8 | 5.36 |
</details>

<details><summary><b>Q9</b> · Team scoring progression by phase</summary><br/>

See the **phase pulse** chart above. South Africa have the fastest ODI death-over rate (9.91) and India have the fastest in T20s (10.10).
</details>

<details><summary><b>Q10</b> · 1st vs 2nd innings scoring by venue</summary><br/>

Averages cover 77 venue × format rows. Wankhede has a first-innings average of 347.4 in ODIs (7 matches) and 201.0 in T20s (3 matches).
</details>

<details><summary><b>Q12</b> · Top-order stability vs win rate</summary><br/>

When the top order makes more than 60% of the team's runs, ODI win rates are Australia 8/8, England 6/6, Pakistan 4/4 and India 7/8.
</details>

<details><summary><b>Q13</b> · Extras contribution by team</summary><br/>

Kenya, the UAE and Canada each conceded extras worth around 9% of their ODI runs. In T20s, Uganda's extras made up 17.8% of their runs.
</details>

<details><summary><b>Q14</b> · Chase efficiency and success</summary><br/>

New Zealand had the highest chase efficiency, scoring at 1.73× the required rate in ODIs. India were the most reliable chasers: 82.35% in ODIs and 80.00% in T20s.
</details>

<details><summary><b>Q15</b> · Run-rate change around wickets</summary><br/>

A wicket costs Australia about 0.98 runs an over in ODIs, and India about 0.97. The biggest drop is in T20s, where Nepal lose 1.80 runs an over after a wicket.
</details>

<p align="right"><sub>SQL toolkit: <b>CTEs</b> · <b>window functions</b> (<code>ROW_NUMBER() OVER (PARTITION BY …)</code>) · <b>CASE</b> phase bucketing · multi-table joins · <code>HAVING</code> filters</sub></p>

## ⟁ 05 // THE SCHEMA

**11 tables in 3NF.** Lookups (`Format`, `Venue`, `Team`) are kept separate from entities (`Player`, `Match`). A junction table (`MatchTeam`) resolves the Team ⇄ Match many-to-many, and the ball-by-ball events sit under `Delivery`.

```mermaid
erDiagram
    Format ||--o{ Match : "played as"
    Venue ||--o{ Match : hosts
    Team ||--o{ Match : "wins (winner_team_id)"
    Team ||--o{ MatchTeam : plays
    Match ||--|{ MatchTeam : features
    Team ||--o{ Player : "squad of"
    Match ||--|{ Innings : contains
    Team ||--o{ Innings : bats
    Innings ||--|{ Delivery : "ball by ball"
    Player ||--o{ Delivery : "bowls / faces"
    Delivery ||--o{ DeliveryExtra : "may carry"
    Delivery ||--o| Wicket : "may take"
    Player ||--o{ Wicket : dismissed
    Wicket ||--o{ FieldingEvent : "credited to"
    Player ||--o{ FieldingEvent : fields

    Match {
        int match_id PK
        int format_id FK
        int venue_id FK
        varchar match_stage
        date match_date
        int winner_team_id FK
        varchar result_type
    }
    Delivery {
        int delivery_id PK
        int innings_id FK
        int over_number
        int ball_number
        int bowler_id FK
        int striker_id FK
        int non_striker_id FK
        int runs_batsman
        int runs_total
    }
    Wicket {
        int wicket_id PK
        int delivery_id FK
        int dismissed_player_id FK
        varchar dismissal_type
    }
```

<details>
<summary><b>📦 Dataset coverage · 398 Cricsheet matches</b></summary>
<br/>

| Tournament | 2010 | 2011 | 2012 | 2014 | 2015 | 2016 | 2019 | 2021 | 2022 | 2023 | 2024 | Total |
|:--|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| **ODI World Cup** | | 49 | | | 42 | | 36 | | | 39 | | **166** |
| **T20 World Cup** | 25 | | 25 | 32 | | 27 | | 40 | 39 | | 44 | **232** |

</details>

## 🚀 BOOT SEQUENCE

> **Needs** MySQL 8 or MariaDB 10.6+, Node.js 18+ and Python 3.8+

```bash
git clone https://github.com/naveenlabs/Cricket-World-Cup-Analytics-Database.git
cd Cricket-World-Cup-Analytics-Database/Project

# 1 · build the schema (creates the cricket_wc database and 11 tables)
mysql -u root -p < sql/schema.sql

# 2 · load all 398 matches (about 45 s)
pip install -r ../requirements.txt
python scripts/load_data.py

# 3 · launch the dashboard
npm install
cd app && node server.js        # → http://localhost:3000
```

> [!NOTE]
> Both `scripts/load_data.py` and `app/db.js` connect as `root` with an empty password. Edit them if your MySQL login is different. The loader reads from `data/`, but the folder is named `Data/`. That works on macOS and Windows; on Linux, run `ln -s Data data` first.

<details>
<summary><b>🗂️ Repository map</b></summary>

```text
Cricket-World-Cup-Analytics-Database/
├── Project/
│   ├── Data/                 Cricsheet JSON · ODI_WC/ (2011–2023) · T20_WC/ (2010–2024)
│   ├── sql/
│   │   ├── schema.sql        11-table 3NF schema
│   │   └── queries.sql       the 15 analytical queries
│   ├── scripts/load_data.py  JSON → MySQL ETL
│   ├── app/                  Express 5 server · routes · EJS views · CSS
│   └── package.json
├── Report/Project Report.pdf
├── Assets/                   README visuals
└── requirements.txt
```

</details>

## 📄 THE REPORT

The full write-up is in [**`Report/Project Report.pdf`**](Report/Project%20Report.pdf). It covers dataset choice, the E/R model and normalisation, the query design behind each question, and the analysis.

<br/>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:05060f,50:00e5ff,100:ff2d95&height=110&section=footer" width="100%" alt=""/>

<sub>Built for <b>CM3010 Databases and Advanced Data Techniques</b> (midterm) · BSc Computer Science, University of London</sub><br/>
<sub>Data: <a href="https://cricsheet.org/">Cricsheet</a> · MIT License · <a href="https://github.com/naveenlabs">@naveenlabs</a></sub>

</div>
