<h1 align="center">Nikhil Sunder</h1>
<h3 align="center">Quantitative Economics &amp; Finance · Open-Source Scientific Software</h3>

<p align="center">
  <a href="https://nikhilxsunder.github.io"><img src="https://img.shields.io/badge/website-nikhilxsunder.github.io-2a7ae2?style=flat" alt="Website"></a>
  <a href="https://orcid.org/0009-0007-3323-1760"><img src="https://img.shields.io/badge/ORCID-A6CE39?style=flat&logo=orcid&logoColor=white" alt="ORCID"></a>
  <a href="https://pypi.org/user/nikhil.sunder"><img src="https://img.shields.io/badge/PyPI-3776AB?style=flat&logo=pypi&logoColor=white" alt="PyPI"></a>
  <a href="https://www.linkedin.com/in/nikhil-sunder"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:nsunder724@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white" alt="Email"></a>
</p>

---

I build open-source infrastructure for computational economics, and research that needs it. Undergraduate in Quantitative Economics & Finance at the **University of Miami Herbert Business School**, Research Fellow at **ICSRI**, founder of **[toros-dev](https://github.com/toros-dev)**.

The packages form one stack: **acquisition** libraries pull from primary sources, **representation** layers give the data typed structure, a **data** layer gathers the clients under one import, and **modeling** libraries sit on top of a separately published numerical **engine**. Every released top-level package is typed, doctested, signed, and archived on Zenodo with a citable DOI; `cultivars-data` and `cultivars-engine` are component distributions of cultivars and are cited through it.

### Packages

| Layer | Project | | Status |
|---|---|---|---|
| Acquisition | **[fedfred](https://github.com/nikhilxsunder/fedfred)** | FRED / ALFRED / GeoFRED / FRASER client | [![PyPI](https://img.shields.io/pypi/v/fedfred.svg?label=)](https://pypi.org/project/fedfred/) [![Downloads](https://static.pepy.tech/badge/fedfred)](https://pepy.tech/projects/fedfred) |
| Acquisition | **[edgar-sec](https://github.com/toros-dev/edgar-sec)** | SEC EDGAR REST API client | [![PyPI](https://img.shields.io/pypi/v/edgar-sec.svg?label=)](https://pypi.org/project/edgar-sec/) [![Downloads](https://static.pepy.tech/badge/edgar-sec)](https://pepy.tech/projects/edgar-sec) |
| Representation | **[toros](https://github.com/toros-dev/toros)** | Self-validating financial DataFrames | ![In development](https://img.shields.io/badge/-in%20development-orange.svg) |
| Data access | **[cultivars-data](https://github.com/nikhilxsunder/cultivars-data)** | Data layer for cultivars: the provider clients re-exported under one import | [![PyPI](https://img.shields.io/pypi/v/cultivars-data.svg?label=)](https://pypi.org/project/cultivars-data/) |
| Numerics | **[cultivars-engine](https://github.com/nikhilxsunder/cultivars-engine)** | Numerical engine behind cultivars: primitives, state-space substrates, estimators, samplers and result records | [![PyPI](https://img.shields.io/pypi/v/cultivars-engine.svg?label=)](https://pypi.org/project/cultivars-engine/) [![Downloads](https://static.pepy.tech/badge/cultivars-engine)](https://pepy.tech/projects/cultivars-engine) |
| Modeling | **[cultivars](https://github.com/nikhilxsunder/cultivars)** | Time series econometrics on one estimation surface: ARIMA to state space, VAR to structural identification, Bayesian and spectral methods. Installs with its engine and data layer | [![PyPI](https://img.shields.io/pypi/v/cultivars.svg?include_prereleases&label=)](https://pypi.org/project/cultivars/) [![Downloads](https://static.pepy.tech/badge/cultivars)](https://pepy.tech/projects/cultivars) |
| Modeling | **[ns-sdn](https://github.com/nikhilxsunder/ns-sdn)** | Neural spectral state-space model and its spectral-state diagnostics | [![PyPI](https://img.shields.io/pypi/v/ns-sdn.svg?label=)](https://pypi.org/project/ns-sdn/) [![Downloads](https://static.pepy.tech/badge/ns-sdn)](https://pepy.tech/projects/ns-sdn) |
| Application | **[autofed](https://github.com/erskordi/Autonomous_Fed)** | RL for monetary policy under model uncertainty | ![Research](https://img.shields.io/badge/-research-blueviolet.svg) |

### Research

State-space models, spectral decomposition of non-stationary time series, and reinforcement learning for monetary policy.

- **NS-SDN** — neural state-space architecture decomposing a time series into a time-varying trend plus adaptive spectral components, read back as spectral-state coordinates. [FLAIRS-39, 2026](https://doi.org/10.32473/flairs.39.1.141588) · [IEEE ORSS, 2026](https://doi.org/10.1109/ORSS71174.2026.11684282) · implemented as [`ns-sdn`](https://github.com/nikhilxsunder/ns-sdn), [DOI 10.5281/zenodo.23368625](https://doi.org/10.5281/zenodo.23368625)
- **[Autonomous Fed](https://github.com/erskordi/Autonomous_Fed)** — RL agents learning a central bank's reaction function across linear TVP-SVAR and nonlinear state-space economies

### Tools

<p>
  <img src="https://img.shields.io/badge/Python-3.13-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white"/>
  <img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white"/>
  <img src="https://img.shields.io/badge/Polars-CD792C?style=flat-square&logo=polars&logoColor=white"/>
  <img src="https://img.shields.io/badge/Dask-FC6E6B?style=flat-square&logo=dask&logoColor=white"/>
  <img src="https://img.shields.io/badge/Swift-FA7343?style=flat-square&logo=swift&logoColor=white"/>
  <img src="https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white"/>
</p>

---

![GitHub Stats Card](https://ghstats.dev/api/card?username=nikhilxsunder&theme=midnight_sakura)
![Top Languages](https://ghstats.dev/api/langs?username=nikhilxsunder&theme=midnight_sakura)