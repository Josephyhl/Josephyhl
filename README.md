<p align="center">
  <img src="assets/banner.svg" alt="Hi, I'm Joseph Ye. Computer Science at Northeastern University. Applied AI, software engineering and simulation." width="100%">
</p>

## 👋 About me

I'm Hanlin (Joseph) Ye, a Computer Science student at Northeastern University in Boston, concentrating in Artificial Intelligence.

I'm interested in software engineering, applied machine learning, information retrieval and simulation. I like building systems that connect real-world data to something useful, from modeling winter driving conditions to helping golfers find people to play with.

Outside of coding, you'll usually find me snowboarding, playing golf or tennis, or taking photos.

## 🏔️ Featured projects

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

### [Chairlift & Co.](https://github.com/Josephyhl/ChairliftAndCo) · *in development*

A ski resort management game in Unity where every skier is a simulated guest.

<p>
  <a href="https://github.com/Josephyhl/ChairliftAndCo"><img src="https://raw.githubusercontent.com/Josephyhl/ChairliftAndCo/main/docs/images/trail-map.jpg" alt="Chairlift and Co. demo resort from above, with five lifts and every trail colored by difficulty" width="49%"></a>
  <a href="https://github.com/Josephyhl/ChairliftAndCo"><img src="https://raw.githubusercontent.com/Josephyhl/ChairliftAndCo/main/docs/images/follow-a-guest.jpg" alt="Chairlift and Co. camera following a skier down a blue run, with the guest's mood, energy, money and last decision" width="49%"></a>
</p>

- **Playable management loop.** Build lifts, trails and buildings on a procedurally generated mountain, set prices, run the day at four speeds, read the accounts, borrow and expand.
- **Agent-based guests.** Each guest has a mood, energy, appetite, budget and a reason for every choice. Their spending and each facility's costs feed the daily accounts.
- **Engineering.** The simulation core is plain C#, separate from the Unity layer. About 670 automated EditMode and PlayMode tests run from a batch verification script. Calendar, weather, snow and saved games are still to come.

**Stack:** C# · Unity 6 · URP

### [SlopeAware](https://github.com/Josephyhl/SlopeAware) · *in development*

A research project on winter driving in mountain areas: where steep grades, curves and stops meet snow and ice, and how likely a given vehicle is to hit a traction, braking, cornering or hill-start limit.

<p>
  <a href="https://github.com/Josephyhl/SlopeAware"><img src="https://raw.githubusercontent.com/Josephyhl/SlopeAware/main/frontend/screenshots/desktop-analysis.jpg" alt="SlopeAware route analysis: a winter route near Stowe, Vermont, colored by simulated difficulty, with an elevation profile" width="49%"></a>
  <a href="https://github.com/Josephyhl/SlopeAware"><img src="https://raw.githubusercontent.com/Josephyhl/SlopeAware/main/frontend/screenshots/desktop-live-analysis.jpg" alt="SlopeAware live analysis of a route from Lincoln to Warren, Vermont, with lidar terrain, estimated surface condition and the elevation profile" width="49%"></a>
</p>

- **Real-data pipeline.** A FastAPI backend analyzes US routes of up to 500 km. It combines OSRM routing, USGS 3DEP lidar elevation, OpenStreetMap road attributes matched to the route, and NWS and Open-Meteo weather, then reconstructs the road surface hour by hour.
- **Simulation and ML.** A Monte Carlo simulator of tire–road friction, snow resistance and vehicle dynamics labels 50,000 scenarios on real and synthetic roads. An XGBoost surrogate approximates it: the released model scores **R² 0.981** on a held-out test split and runs about **71× faster** than the simulator.
- **Checked against reality where possible.** I verified the physics independently from first principles and compared two winters of hourly output with 15 road-weather sensors. Pavement temperature is within about 2.6–2.9 °C (MAE), but detection of snow and ice states is poor, so the app presents surfaces as untreated-road scenarios.

<sub>Risk values are simulated limit exceedance, not crash or accessibility probabilities. No public data shows whether real vehicles got through, so accessibility itself is not validated.</sub>

**Stack:** Python · FastAPI · XGBoost · scikit-learn · pandas · GeoPandas · Shapely · rasterio · React · TypeScript · MapLibre GL

### [Cross-Language Python Tutorial Retrieval](https://github.com/Josephyhl/cs4220-Hanlin-Ye)

A small information retrieval study: given a question in Chinese, find relevant Python tutorial passages in English and Chinese.

- Built a BM25 index over 431 passages from 50 English and Chinese documentation pages, with jieba for Chinese tokenization.
- Expanding each Chinese query with its English translation raised **nDCG@10 from 0.456 to 0.539** over 15 queries and 246 manually judged query–passage pairs.

**Stack:** Python · rank-bm25 · jieba · Beautiful Soup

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
| **Web** | React, Node.js, FastAPI, Vite, Tailwind CSS |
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
