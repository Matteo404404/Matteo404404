<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/network-dark.png">
  <img align="right" width="360" src="assets/network-light.png" alt="Network of political Reddit users: the 800 best-connected accounts, coloured by detected community">
</picture>

# Matteo Melis

Data science student at TU Eindhoven and data scientist at [TS Homesharing](https://github.com/TSHomesharing).

I build tools I use myself, and small research projects in quantitative finance, reinforcement learning and network analysis. Results are written up as they came out, including the ones where the fancier model did not win.

<sub>Pictured: political users on Reddit, coloured by community, from <a href="https://github.com/Matteo404404/reddit-polarization-lab">reddit-polarization-lab</a>.</sub>

<br clear="right">

## Tools

- [marea](https://github.com/Matteo404404/marea): desktop app for learning a language by assimilation, one short dialogue a day, heard and repeated aloud. Written in Rust.
- [diamond-eq](https://github.com/Matteo404404/diamond-eq): equalizes headphones and IEMs to the PEQdB Diamond target, system-wide on PipeWire and on Android, from about 24,500 measured models.
- [eu-parl-observatory](https://github.com/Matteo404404/eu-parl-observatory): searchable archive of EU Parliament lobbying and MEP declaration data, covering 18,144 register organisations, 747 MEPs and 10,803 conflict declarations. [Live site](https://matteo404404.github.io/eu-parl-observatory/).
- [transparent-scrape](https://github.com/Matteo404404/transparent-scrape): the Python toolkit and CLI that collects the observatory's data.
- [ai-pertrophy](https://github.com/Matteo404404/ai-pertrophy): PyQt6 training log with a fitness-fatigue forecast per exercise.

## Research projects

| Project | Question | What came out |
|---|---|---|
| [optiver-volatility-gnn](https://github.com/Matteo404404/optiver-volatility-gnn) | Does a graph model of stock correlations help predict realized volatility? | RMSPE 0.279 for LightGBM, 0.294 for GraphSAGE, 0.269 for a blend of the two |
| [reddit-polarization-lab](https://github.com/Matteo404404/reddit-polarization-lab) | How separated are the two political sides in Reddit interactions? | Assortativity 0.76; 88% of interactions stay within one side |
| [econlab-causal-macro-rl](https://github.com/Matteo404404/econlab-causal-macro-rl) | Can a learning central bank beat a Taylor rule in a simulated economy? | SAC reaches a mean episode reward of -15.2 against -20.9 for the rule, from one training seed |
| [smart-hvac-rl-lab](https://github.com/Matteo404404/smart-hvac-rl-lab) | Does RL heating control beat a PID controller? | SAC matches PID on cold days and both beat a thermostat; the policy does not transfer to mild days |
| [deep-rl-market-maker-lob](https://github.com/Matteo404404/deep-rl-market-maker-lob) | Does a DQN market maker beat Avellaneda-Stoikov quotes? | Not over 50 seeded episodes: no policy is clearly better |
