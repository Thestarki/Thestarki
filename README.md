# Fabrício Martins

**Mechanical Engineer (R&D) · CAD/CAE (SolidWorks & HyperMesh FEA) · Industrial ML & Predictive Maintenance**

[LinkedIn](https://www.linkedin.com/in/fabr%C3%ADcio-martins-6b043a220/) · [Published Paper (A1 Journal)](https://www.sciencedirect.com/science/article/abs/pii/S2352710226003190?via%3Dihub) · [Email](mailto:fabriciomartins095@gmail.com)

I'm a Mechanical Engineer (UFLA) and MSc candidate in Engineering (UNIFEI), currently working as an **R&D Engineer at [MVPower](https://www.mvpower.com.br/)** developing robotic field mowers — from 3D mechanical design (SolidWorks) and structural FEA / fatigue / topology optimization (HyperMesh) to production anomaly-detection services for solar inverters.

My background bridges hands-on engineering and software: **7 years diagnosing and repairing heavy yellow-line machinery** in workshop and field, **manufacturing execution at John Deere** (shop-floor continuous improvement, Python Sankey part-flow mapping, SAP HANA), and building **typed, tested, containerized ML systems** for industrial fault detection.

---

## Mechanical Engineering, R&D & Research Highlights

Not all mechanical engineering work lives in Git repositories — here is a summary of my core engineering work alongside the software projects below:

- **Robotic Field Machines & Structural FEA ([MVPower](https://www.mvpower.com.br/)):** Mechanical design, technical documentation, and supervision of robotic rotary mower systems (SolidWorks), plus structural finite-element analysis in **Altair HyperMesh** (linear, non-linear, fatigue, and topology optimization) and sensor/actuator integration.
- **Published Research — A1 Journal ([ScienceDirect](https://www.sciencedirect.com/science/article/abs/pii/S2352710226003190?via%3Dihub)):** Sparse-autoencoder anomaly detector for unlabeled faults in building thermal systems combined with thermoeconomic analysis, developed in cooperation between **UFLA** and the **University of the Basque Country (UPV/EHU, Bilbao, Spain)** ([training](https://github.com/Thestarki/ThermoAE-Training) · [inference](https://github.com/Thestarki/Thestarki-ThermoAE_Inference)).
- **Manufacturing Execution (John Deere, Catalão):** Built complex Python Sankey flow diagrams to map manufactured part flow for a plant-wide restructuring, implemented a workstation-level continuous improvement program, and automated Excel reports and SAP HANA transactions.
- **Formula SAE Hybrid & Electric/Hydrogen (UFLA):** Designed and built the vehicle instrument cluster (display selection, HMI, installation, full technical documentation) and led sensor/actuator integration.
- **Heavy Machinery & Industrial Hydraulics:** 7 years of workshop and field diagnostics/repair on loaders, bulldozers, backhoes, and tractors, plus **Bosch Rexroth Industrial Hydraulics (HIR, 40h)**.

---

## Industrial Fault & Anomaly Detection Portfolio

Seven production-structured services detecting equipment faults from process and field sensor telemetry. The *"Projeto Integrador"* group shares a simulated tank / boiler / heat-exchanger plant from a university capstone so each approach can be compared side by side; the RRCF service runs on real solar-inverter telemetry.

| Project | Approach | What it detects |
|---|---|---|
| [`mvpower-rrcf-anomaly-detector`](https://github.com/Thestarki/mvpower-rrcf-anomaly-detector) | Robust Random Cut Forest | Abnormal solar-inverter behavior at [MVPower](https://www.mvpower.com.br/), weather-aware via Open-Meteo to rule out cloud-driven drops |
| [`ae-gbm-fault-classifier`](https://github.com/Thestarki/ae-gbm-fault-classifier) | Autoencoder + LightGBM | *Which* subsystem is failing (tank / boiler / heat-exchanger / normal), not just that something is wrong |
| [`autoencoder-tank-anomaly-detector`](https://github.com/Thestarki/autoencoder-tank-anomaly-detector) | Autoencoder reconstruction error | Anomalies across 11 tank process signals |
| [`gan-thermal-fault-detector`](https://github.com/Thestarki/gan-thermal-fault-detector) | GAN discriminator score | 5 injected fault types across tank, boiler, and heat-exchanger |
| [`perceptron-virtual-sensor-tank`](https://github.com/Thestarki/perceptron-virtual-sensor-tank) | Perceptron virtual sensor | Tank faults via prediction error on 2 signals predicted from 6 others |
| [`perceptron-virtual-sensor-boiler`](https://github.com/Thestarki/perceptron-virtual-sensor-boiler) | Perceptron virtual sensor | Boiler faults using the same virtual-sensor residual architecture |
| [`perceptron-virtual-sensor-heat-exchanger`](https://github.com/Thestarki/perceptron-virtual-sensor-heat-exchanger) | Perceptron virtual sensor | Heat-exchanger faults using the same virtual-sensor residual architecture |

**Research repositories (UFLA × UPV/EHU, Bilbao — A1 Publication):**
[`ThermoAE-Training`](https://github.com/Thestarki/ThermoAE-Training) · [`Thestarki-ThermoAE_Inference`](https://github.com/Thestarki/Thestarki-ThermoAE_Inference)

---

## Engineering Rigor ("How I built these")

What I care about most isn't picking a model — it's what happens *after* the notebook works: turning it into something typed, tested, logged, and containerized, and being explicit about which parts of the original analysis were actually sound.

Each service started as an exploratory Jupyter notebook (kept sanitized in `notebooks/original_exploration.ipynb` for provenance) and was refactored into a consistent production layout:

- **`src/` package architecture** cleanly separating data loading, preprocessing, model, training, and serving.
- **Pydantic / `pydantic-settings`** for typed configuration instead of hardcoded constants.
- **Loguru** for structured console and rotating-file logging.
- **FastAPI + Docker** serving each trained model as a reproducible microservice.
- **pytest + GitHub Actions** testing the parts most likely to hide silent bugs: splitting, scaling, and labeling.
- **Poetry** for deterministic dependency management.

Going through each notebook line by line surfaced real bugs — a missing `optimizer.zero_grad()`, scalers re-fit on test data instead of reused from training, a shuffle applied to one array without its labels. Every one of those is documented in the project's own README alongside the design trade-offs, rather than quietly patched.

---

## Technical Stack

- **CAD / CAE & Mechanical Systems:** SolidWorks (3D Modeling & Technical Documentation) · Altair HyperMesh (Linear/Non-linear FEA, Fatigue, Topology Optimization) · MATLAB · Bosch Rexroth Industrial Hydraulics
- **Manufacturing & Operations:** SAP HANA · Excel (Advanced) · Shop-Floor Continuous Improvement · Process Flow Mapping
- **Software & ML Engineering:** Python · C · PyTorch · LightGBM · scikit-learn · Pandas · FastAPI · Docker · Pydantic · Poetry · pytest · GitHub Actions
