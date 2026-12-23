# Awesome Renewable Energy [![Awesome Lists](https://srv-cdn.himpfen.io/badges/awesome-lists/awesomelists-flat.svg)](https://github.com/brandonhimpfen/awesome-lists)

[![Support Open Work](https://img.shields.io/badge/Support-Open%20Work-0A0A0A?style=flat&logo=github)](https://github.com/brandonhimpfen/support) 
[![GitHub Sponsor](https://srv-cdn.himpfen.io/badges/github/github-flat.svg)](https://github.com/sponsors/brandonhimpfen) 
[![Buy Me a Coffee](https://srv-cdn.himpfen.io/badges/buymeacoffee/buymeacoffee-flat.svg)](https://buymeacoffee.com/brandonhimpfen) 
[![Ko-Fi](https://srv-cdn.himpfen.io/badges/kofi/kofi-flat.svg)](https://ko-fi.com/brandonhimpfen) 
[![PayPal](https://srv-cdn.himpfen.io/badges/paypal/paypal-flat.svg)](https://www.paypal.com/donate/?hosted_button_id=3LLKRXJU44EJJ) <br />
[![X](https://srv-cdn.himpfen.io/badges/twitter/twitter-flat.svg)](https://x.com/ListsAwesome) 
[![Facebook](https://srv-cdn.himpfen.io/badges/facebook-pages/facebook-pages-flat.svg)](https://www.facebook.com/awesomelists)

> A curated list of resources for renewable energy, solar PV modeling, wind resource assessment, energy storage frameworks, grid integration tools, and open energy datasets.

Renewable energy technology encompasses generation modeling, resource forecasting, microgrid management, and clean energy storage analytics. By utilizing open-source Python libraries, grid simulation frameworks, and standardized weather feeds, developers and energy analysts can simulate photovoltaic yield, optimize wind farm layouts, track battery degradation, and analyze grid integration dynamics. This list is intended for renewable energy engineers, energy system modelers, sustainability researchers, and smart grid developers.

_Support ongoing maintenance and curation via [GitHub Sponsors](https://github.com/sponsors/brandonhimpfen)._

## Contents

- [Solar & Photovoltaics (PV)](#solar--photovoltaics-pv)
- [Wind & Hydro Energy](#wind--hydro-energy)
- [Energy Storage & Battery Systems](#energy-storage--battery-systems)
- [Energy System Modeling & Grid Integration](#energy-system-modeling--grid-integration)
  - [System Modeling & Optimization](#system-modeling--optimization)
  - [Grid Analysis & Microgrids](#grid-analysis--microgrids)
- [Open Energy Datasets & APIs](#open-energy-datasets--apis)
- [Related Awesome Lists](#related-awesome-lists)

## Solar & Photovoltaics (PV)

Simulation toolkits, irradiance calculators, and forecasting engines for photovoltaic and concentrating solar power (CSP) systems.

- [pvlib python](https://github.com/pvlib/pvlib-python) — Standard Python library for simulating the performance of photovoltaic energy systems and modeling solar irradiance.
- [Pysolar](https://github.com/pysolar/pysolar) — Collection of Python libraries for calculating high-precision solar positions and beam irradiation.
- [Quartz Solar Forecast](https://github.com/openclimatefix/quartz-solar-forecast) — Open-source machine learning model for short-term photovoltaic power generation forecasting.
- [solax](https://github.com/squishykid/solax) — Python library for fetching real-time generation and performance data directly from Solax solar inverters.
- [CSP.guru](https://github.com/CSP-guru/database) — Open-source database and analysis platform of global concentrating solar power plant installations.

## Wind & Hydro Energy

Wind resource assessment packages, turbine aerodynamics solvers, and ocean/hydropower simulation toolkits.

- [PyPSA-Eur Wind](https://github.com/PyPSA/pypsa-eur) — Open wind generation time series calculator using reanalysis weather datasets (ERA5) for regional energy models.
- [MHKiT-Python](https://github.com/MHKiT-Software/MHKiT-Python) — Marine Renewable Energy toolkit providing data processing, resource assessment, and device performance analysis for wave and tidal energy.
- [OpenHPL](https://github.com/OpenHPL/OpenHPL) — Open-source Modelica-based hydropower library providing unit models for dynamic hydraulic simulations.
- [WEC-Sim](https://github.com/WEC-Sim/WEC-Sim) — Wave Energy Converter Simulator built in MATLAB/Simulink for modeling rigid body motion and power take-off systems.

## Energy Storage & Battery Systems

Physics-based battery cell simulators, degradation predictors, and management system firmware.

- [PyBaMM](https://github.com/pybamm-team/PyBaMM) — Fast and flexible physics-based battery simulation framework in Python for modeling lithium-ion degradation and thermal behavior.
- [foxBMS](https://github.com/foxBMS/foxbms-2) — Free, open, and flexible development environment designed for hardware-independent battery management systems (BMS).
- [impedance.py](https://github.com/impedancefizz/impedance.py) — Python package for fitting and analyzing electrochemical impedance spectroscopy (EIS) data from batteries and fuel cells.
- 
- [power-electronics-calculators](https://github.com/mosser200/power-electronics-calculators) — Open-source Python package with 21 MIT-licensed engineering calculators for BESS sizing and aging, BMS balancing/shunt/IMD, Bernardi battery heat generation, PV strings, MPPT, and power conversion.

- [simses](https://github.com/tum-ens/simses) — Open-source tool for techno-economic simulation of stationary energy storage systems within distribution grids.

## Energy System Modeling & Grid Integration

Capacity expansion models, power flow calculation engines, and real-time microgrid operation platforms.

### System Modeling & Optimization

- [PyPSA](https://github.com/PyPSA/PyPSA) — Python package for simulating and optimizing modern power systems with high shares of variable renewable generation.
- [pandapower](https://github.com/e2ncls/pandapower) — Open-source power system modeling and analysis tool leveraging pandas and PYPOWER for automated load flow calculations.
- [oemof](https://github.com/oemof/oemof-solph) — Open energy modelling framework for linear optimization of multi-regional sector-coupled energy systems.

### Grid Analysis & Microgrids

- [EVerest](https://github.com/EVerest/everest) — Open-source software stack for EV charging infrastructure hosted by LF Energy to manage charge point operations.
- [OpenSTEF](https://github.com/OpenSTEF/openstef) — Python framework developed for short-term energy forecasting of load and net renewable generation on power grids.
- [FlexMeasures](https://github.com/FlexMeasures/flexmeasures) — Intelligent energy management system platform providing real-time flexibility optimization for microgrids and storage.

## Open Energy Datasets & APIs

Standardized market feeds, global generation inventories, and satellite-derived irradiance archives.

- [gridstatus](https://github.com/gridstatus/gridstatus) — Python library providing a unified API for querying real-time and historical electricity grid data across major US ISOs.
- [Global Energy Monitor](https://globalenergymonitor.org/) — Open databases tracking solar, wind, hydropower, and energy infrastructure projects worldwide.
- [NREL National Solar Radiation Database (NSRDB)](https://nsrdb.nrel.gov/) — Serially complete collection of meteorological and solar irradiance fields across the globe.

## Related Awesome Lists

- [Awesome Energy Grids](https://github.com/brandonhimpfen/awesome-energy-grids) — Smart grid control software, power systems analysis, and SCADA infrastructure.
- [Awesome Sustainability](https://github.com/brandonhimpfen/awesome-sustainability) — Open technology projects targeting climate action, resource tracking, and circular economy.
- [Awesome Open Data](https://github.com/brandonhimpfen/awesome-open-data) — Public datasets, environmental spatial layers, and scientific data portals.
- [Awesome Open Source](https://github.com/brandonhimpfen/awesome-open-source) — Best practices, licensing standards, and community governance for open repositories.

## Contribute

Contributions are welcome. Please ensure your submission fully follows the requirements outlined in [`CONTRIBUTING.md`](CONTRIBUTING.md), including formatting, scope alignment, and category placement.

Pull requests that do not adhere to the contribution guidelines may be closed.

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/by-sa.svg)](http://creativecommons.org/licenses/by-sa/4.0/)
