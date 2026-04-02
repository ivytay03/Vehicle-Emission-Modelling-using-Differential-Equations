## Vehicle Emission Modelling using Differential Equations ##

### Overview

This project develops a mathematical model to analyze the relationship between the number of road vehicles and CO₂ emissions. The model applies differential equations to capture how emissions evolve over time based on vehicle growth and emission factors.

### Objective

- To model the relationship between vehicle growth and CO₂ emissions

- To apply differential equations for emission rate analysis

- To validate the model using real-world data

### Methodology

***Vechicle Growth Model***

The number of vechiles follows a Malthusian growth model:  ***dt/dN​ = r(t)⋅ N(t)***

- N(t): Number of vehicles at time 

- r(t): Growth rate

***CO₂ Emission Model***

Total emissions are defined as: ***E(t) = N(t)⋅ EF(t)***

- E(t): Total emissions

- EF(t): Emission factor per vehicle

*** Rate of Change of Emissions ***
***dt/dE ​= r(t)N(t)EF(t) + N(t)dEF/dt***​

### Key Insight

- Emissions increase proportionally with vehicle growth

- The rate of change is influenced by:

  i. Growth in number of vehicles

  ii. Changes in emission factor

- Emissions may increase faster over time due to compounding effects

### Data Sources

- Malaysia vehicle registration data 

https://data.gov.my/dashboard/vehicle-registrations
  

- CO₂ emission datasets from international sources

https://www.iea.org/data-and-statistics/charts/transport-sector-co2-emissions-by-mode-in-the-sustainable-development-scenario-2000-2030

https://www.worldometers.info/co2-emissions/malaysia-co2-emissions/


- Government and research reports


### Conlusion ###

This study demonstrates that ***CO₂ emissions are strongly linked to vehicle growth***, and highlights the importance of sustainable transportation policies. The model provides insights into how emissions evolve dynamically over time.
