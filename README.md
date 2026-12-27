<p align="center">
  <img src="assets/banner.svg" alt="Hi, I'm Joseph Ye. Computer Science at Northeastern University. Applied AI, software engineering and simulation." width="100%">
</p>

## 👋 About me

I'm Hanlin (Joseph) Ye, a Computer Science student at Northeastern University in Boston, concentrating in Artificial Intelligence.

I'm interested in software engineering, applied machine learning, information retrieval and simulation. I like building systems that connect real-world data to something useful, from modeling winter driving conditions to helping golfers find people to play with.

Outside of coding, you'll usually find me snowboarding, playing golf or tennis, or taking photos.

## 🏔️ Featured projects

### [SlopeAware](https://github.com/Josephyhl/SlopeAware)

A research project on how terrain, road geometry, weather and surface conditions affect simulated winter driving risk.

<p>
  <a href="https://github.com/Josephyhl/SlopeAware"><img src="https://raw.githubusercontent.com/Josephyhl/SlopeAware/main/frontend/screenshots/desktop-analysis.jpg" alt="SlopeAware route analysis: a winter route near Stowe, Vermont, colored by simulated difficulty, with an elevation profile" width="49%"></a>
  <a href="https://github.com/Josephyhl/SlopeAware"><img src="https://raw.githubusercontent.com/Josephyhl/SlopeAware/main/frontend/screenshots/desktop-compare.jpg" alt="SlopeAware vehicle comparison: simulated exceedance for each drivetrain and tire combination, with the route's ice profile" width="49%"></a>
</p>

- Built a Monte Carlo simulator covering synthetic roads and terrain, weather, snow and ice on the road surface, tire–road friction and vehicle dynamics. Each scenario runs 2,000 trials.
- Trained an XGBoost surrogate on 30,000 simulated scenarios from 6,000 synthetic roads. On a held-out test split grouped by road it reaches **R² 0.981** and runs about **71× faster** than the simulator with prepared inputs.
- Added real routes from OpenStreetMap through Nominatim and OSRM, plus a React and MapLibre demo planner.

<sub>All results measure agreement with the simulator. Nothing has been validated against real-world driving data, and it is not a safety tool.</sub>

**Stack:** Python · XGBoost · scikit-learn · pandas · GeoPandas · Shapely · rasterio · React · TypeScript · MapLibre GL

### [Golfer](https://github.com/Josephyhl/Golfer-Golf-Partner-Finder) · [live demo](https://golfer-partner-finder.fly.dev)

A map-based web app for finding golf partners: browse nearby courses, post or join rounds with open spots, message the host and log your score.

<p>
  <a href="https://golfer-partner-finder.fly.dev"><img src="https://raw.githubusercontent.com/Josephyhl/Golfer-Golf-Partner-Finder/main/docs/screenshots/home.jpg" alt="Golfer home page: a map of Greater Boston golf courses with the nearby rounds list" width="49%"></a>
  <a href="https://golfer-partner-finder.fly.dev"><img src="https://raw.githubusercontent.com/Josephyhl/Golfer-Golf-Partner-Finder/main/docs/screenshots/round.jpg" alt="Golfer round details: course map, players, spots left and buttons to leave or message the host" width="49%"></a>
</p>

- Wrote the backend on Node's built-in HTTP server and SQLite with no web framework. Transactions and unique indexes keep two players from taking the last spot at the same time.
- Loads golf courses from OpenStreetMap as the map moves and caches them in SQLite. The app has argon2id passwords, hashed session cookies and a strict Content Security Policy, and runs in English and Chinese.
- 19 end-to-end tests run on GitHub Actions. It ships as a Docker image on Fly.io.

**Stack:** JavaScript · Node.js · SQLite · MapLibre GL · Docker · Fly.io · GitHub Actions

### [Cross-Language Python Tutorial Retrieval](https://github.com/Josephyhl/cs4220-Hanlin-Ye)

A small information retrieval study: given a question in Chinese, find relevant Python tutorial passages in English and Chinese.

- Built a BM25 index over 431 passages from 50 English and Chinese documentation pages, with jieba for Chinese tokenization.
- Expanding each Chinese query with its English translation raised **nDCG@10 from 0.456 to 0.539** over 15 queries and 246 manually judged query–passage pairs.

**Stack:** Python · rank-bm25 · jieba · Beautiful Soup

### [Chairlift & Co.](https://github.com/Josephyhl/ChairliftAndCo) · *in development*

A ski resort management simulation in Unity, built milestone by milestone.

- So far: a deterministic simulation clock, a procedurally generated mountain with forests, and a trail tool that lets you draw runs, measure their pitch, rate their difficulty, price them and build them. Chairlifts come next.
- The simulation core is plain C# with no engine dependency, kept separate from the Unity layer. More than 400 automated EditMode and PlayMode tests check it, including the assembly boundaries.

**Stack:** C# · Unity 6 · URP

<details>
<summary><b>More projects</b></summary>
<br>

- [**Photo Selection Assistant**](https://github.com/Josephyhl/photo-selection-assistant): groups near-duplicate photos, ranks each group and suggests the best shot to edit. *Python*
- [**Breast cancer classification**](https://github.com/Josephyhl/DS4420-finalproject): an MLP and a Bayesian logistic regression, both written from scratch in NumPy and compared on the Wisconsin dataset. *Python · NumPy*
- [**Travel Cost Optimizer**](https://github.com/Josephyhl/travel-cost-optimizer): searches flexible dates for the cheapest flight and hotel combination, with a Streamlit dashboard. *Python · Streamlit*

</details>

## 🛠️ Tech stack

<p>
  <img src="https://skillicons.dev/icons?i=py,java,ts,js,cs,react,nodejs,unity,docker,git&perline=10" alt="Python, Java, TypeScript, JavaScript, C#, React, Node.js, Unity, Docker, Git" height="40">
</p>

| Area | Tools |
|---|---|
| **Languages** | Python, Java, TypeScript, JavaScript, C#, SQL |
| **ML & data** | scikit-learn, XGBoost, NumPy, pandas |
| **Geospatial & simulation** | GeoPandas, Shapely, rasterio, MapLibre GL, Unity |
| **Web** | React, Node.js, Vite, Tailwind CSS |
| **Tools** | Git, GitHub Actions, Docker, SQLite, pytest |

## 🏂 Off the keyboard

<p align="center">
  <img src="assets/snowboard.svg" alt="Snowboarding: fresh powder, first chair, last run." width="48%">
  <img src="assets/golf.svg" alt="Golf: fairways, greens, the odd bunker." width="48%">
</p>
<p align="center">
  <img src="assets/tennis.svg" alt="Tennis: serve, rally, repeat." width="48%">
  <img src="assets/photography.svg" alt="Photography: golden hour, mountains, people." width="48%">
</p>

<!--
## 📫 Connect with me

- LinkedIn: ADD-LINK
- Email: ADD-EMAIL
-->
