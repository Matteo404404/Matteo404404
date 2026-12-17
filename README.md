<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/network-dark.png">
  <img align="right" width="360" src="assets/network-light.png" alt="Network of political Reddit users: the 800 best-connected accounts, coloured by detected community">
</picture>

# Matteo Melis

Data science student at TU Eindhoven, data scientist at [TS Housing](https://github.com/TSHousing).

Below are tools I use myself and a few research projects, each with what actually came out. The same projects, with a figure drawn from each one's data, are on [my portfolio](https://matteo404404.github.io).

<sub>Pictured: political users on Reddit, coloured by community, from <a href="https://github.com/Matteo404404/reddit-polarization-lab">reddit-polarization-lab</a>.</sub>

<br clear="right">

## Tools

- [marea](https://github.com/Matteo404404/marea). Desktop app for learning a language by assimilation: one short dialogue a day, heard and repeated aloud. Written in Rust.
- [diamond-eq](https://github.com/Matteo404404/diamond-eq). Equalizes headphones and IEMs to the PEQdB Diamond target, system-wide on PipeWire and on Android, from about 24,500 measured models.
- [eu-parl-observatory](https://github.com/Matteo404404/eu-parl-observatory). Searchable archive of EU Parliament lobbying and MEP declaration data: 18,144 register organisations, 747 MEPs, 10,803 conflict declarations, the declared interests of 738 MEPs, 651 legislative files and ten topic trackers. [Live site](https://matteo404404.github.io/eu-parl-observatory/).
- [transparent-scrape](https://github.com/Matteo404404/transparent-scrape). The Python toolkit and CLI that collects the observatory's data.
- [ai-pertrophy](https://github.com/Matteo404404/ai-pertrophy). Local-first Android tracker for strength training, cardio, food, sleep and bodyweight, reading and writing Health Connect.

## Research projects

| Project | Question | What came out |
|---|---|---|
| [optiver‑volatility‑gnn](https://github.com/Matteo404404/optiver-volatility-gnn) | Does a graph model of stock correlations help predict realized volatility? | RMSPE 0.279 for LightGBM, 0.294 for GraphSAGE, 0.269 for a blend of the two. |
| [reddit‑polarization‑lab](https://github.com/Matteo404404/reddit-polarization-lab) | How separated are the two political sides in Reddit interactions? | Assortativity 0.76; 88% of interactions stay within one side. |
| [econlab‑causal‑macro‑rl](https://github.com/Matteo404404/econlab-causal-macro-rl) | Can a learning central bank beat a Taylor rule in a simulated economy? | SAC reaches a mean episode reward of -15.2 against -20.9 for the rule, from one training seed. |
| [smart‑hvac‑rl‑lab](https://github.com/Matteo404404/smart-hvac-rl-lab) | Does RL heating control beat a PID controller? | SAC matches PID on cold days and both beat a thermostat; the policy does not transfer to mild days. |
| [deep‑rl‑market‑maker‑lob](https://github.com/Matteo404404/deep-rl-market-maker-lob) | Does a DQN market maker beat Avellaneda-Stoikov quotes? | Not over 50 seeded episodes: no policy is clearly better. |

## At TU/e

Group projects from my degree.

- **[Alliance networks and innovation in cars and batteries](https://github.com/Matteo404404/auto-alliance-networks)** (Business Insights and Networks, Nov to Dec 2026). We built the 2016-2021 alliance network of 644 car, car-parts and battery firms and tested whether their position in it predicts their granted US patents the next year: it does not, once earlier patents are counted.
- **[Cropland mapping in South Sudan](https://github.com/Matteo404404/cropland-flood-trigger)** (Capstone with Zero Hunger Lab, Sep to Oct 2026). We estimated cropland area in Aweil and Bor South from 450 hand-labelled sample points and compared it with public land-cover maps: about 3.8% of Aweil is cropland, more than any of the public maps show.
- **[Crime forecasting for fair police allocation](https://github.com/Matteo404404/CBL020_group29)** (Challenge-based learning, Apr to Jun 2026). We forecast harm-weighted crime per neighbourhood in England and Wales with XGBoost on police.uk data, summed it to 41 police forces, and computed an alpha-fair allocation of officers, shown on a dashboard map.
- **[Chest X-ray classification](https://github.com/Matteo404404/JBG040-Group13)** (Advanced Data Challenge, Feb to Apr 2026). A custom CNN for chest X-ray diagnosis, with contrast preprocessing, class-weighted loss, per-disease decision thresholds and temperature scaling, studying the trade-off between accuracy and clinical safety.
