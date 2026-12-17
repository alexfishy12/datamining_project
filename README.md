# NFL Injury Data Mining

<details>
<summary>Table of Contents</summary>

1. [Summary](#summary)
2. [Features](#features)
3. [Technologies](#technologies)
4. [What I Learned](#what-i-learned)
5. [Setup and Installation](#setup-and-installation)
6. [Team](#team)
7. [Contact](#contact)

</details>

## Summary
A data-mining study of NFL player-tracking and injury records, built for CPS 5721 (Data Mining) at Kean University, Spring 2023. It tests whether a player's speed and the type of playing surface relate to injuries, and presents the findings on a web page.

## Features
- **Balanced sampling**: compares every injury play with an equal number of randomly chosen non-injury plays.
- **Hypothesis tests**:
  - **Max speed**: a Pearson correlation test found a significant link (p < 0.05) between a player's top speed during a play and the chance of injury.
  - **Field type**: tests whether synthetic or natural turf relates to injury rates.
- **Visualizations**: histograms, bar charts and a box plot made with Matplotlib.
- **Results page**: an HTML page that walks through the code, charts and conclusions.

## Technologies
- Python (pandas, Matplotlib, SciPy, MySQL Connector)
- MySQL
- HTML, CSS and JavaScript

## What I Learned
- **Statistical testing**: stating null and alternative hypotheses and reading p-values.
- **Preprocessing**: joining play, player-tracking and injury tables and sampling fairly.
- **Communicating results**: turning an analysis into charts and a readable write-up.

## Setup and Installation
1. Clone the repo: `git clone https://github.com/alexfishy12/datamining_project.git`
2. Load the NFL injury dataset into MySQL (tables `InjuryRecord`, `PlayList` and `PlayerTrackData`).
3. Set the connection through environment variables: `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`.
4. Run `python _python/nfl_injury_stats.py`, then open `index.html`.

## Team
Alexander Fisher and [@PankatiPatel](https://github.com/PankatiPatel).

## Contact
- Alexander J. Fisher - alexfisher0330@gmail.com
- LinkedIn - www.linkedin.com/in/alexjfisher
