# Fabrício Martins

Mechanical Engineering | Data Science

I'm a mechanical engineer who moved into building machine-learning systems for
industrial fault detection — starting from process simulations in a university
capstone project and carrying the same habits into a real production system.
What I care about most isn't picking a model, it's what happens *after* the
notebook works: turning it into something typed, tested, logged, and
containerized, and being explicit about which parts of the original analysis
were actually correct.

## Fault & anomaly detection portfolio

Seven small services, each detecting equipment faults from process sensor
data with a different approach. Four of them (the "Projeto Integrador" group)
share a simulated tank / boiler / heat-exchanger plant from a university
capstone project, so they're easiest to compare side by side; the RRCF one
runs on real solar-inverter telemetry in production.

| Project | Approach | What it detects |
|---|---|---|
| [`ae-gbm-fault-classifier`](https://github.com/Thestarki/ae-gbm-fault-classifier) | Autoencoder + LightGBM | *which* subsystem is failing (tank / boiler / heat-exchanger / normal), not just that something is wrong |
| [`autoencoder-tank-anomaly-detector`](https://github.com/Thestarki/autoencoder-tank-anomaly-detector) | Autoencoder reconstruction error | anomalies in 11 tank process signals |
| [`gan-thermal-fault-detector`](https://github.com/Thestarki/gan-thermal-fault-detector) | GAN discriminator score | 5 injected fault types across tank, boiler and heat-exchanger |
| [`perceptron-virtual-sensor-tank`](https://github.com/Thestarki/perceptron-virtual-sensor-tank) | Perceptron virtual sensor | tank faults, via prediction error on 2 signals predicted from 6 others |
| [`perceptron-virtual-sensor-boiler`](https://github.com/Thestarki/perceptron-virtual-sensor-boiler) | Perceptron virtual sensor | boiler faults, same virtual-sensor idea |
| [`perceptron-virtual-sensor-heat-exchanger`](https://github.com/Thestarki/perceptron-virtual-sensor-heat-exchanger) | Perceptron virtual sensor | heat-exchanger faults, same virtual-sensor idea |
| [`mvpower-rrcf-anomaly-detector`](https://github.com/Thestarki/mvpower-rrcf-anomaly-detector) | Robust Random Cut Forest | abnormal solar-inverter behavior at [MVPower](https://www.mvpower.com.br/), weather-aware to rule out cloud-driven drops |

## How I built these

Each repository started as one exploratory Jupyter notebook, which I kept
(sanitized) in `notebooks/original_exploration.ipynb` for provenance, and
refactored into the same small production shape, following the pattern from
Udemy's *"ML in Production: From Data Scientist to ML Engineer"* course:

- A `src/` package layout separating data loading, model, training and API.
- **Pydantic / pydantic-settings** for typed configuration instead of
  hardcoded constants.
- **Loguru** for structured logging.
- **FastAPI** serving the trained model, containerized with **Docker**.
- **pytest** unit tests around the parts most likely to hide silent bugs:
  splitting, scaling, labeling.
- **Poetry** for dependency management.

The refactor wasn't just a lift-and-shift: going through each notebook line
by line surfaced real bugs — a missing `optimizer.zero_grad()`, scalers
re-fit on test data instead of reused from training, a shuffle applied to
one array but not its labels. Every one of those is documented in the
project's own README instead of quietly patched, alongside the design
choices I made without a clear right answer in the original analysis.

## Stack

Python · PyTorch · scikit-learn · LightGBM · FastAPI · Docker · Pydantic ·
Poetry · pytest
