---
layout: page
title: Research
description: "Research by Qindan Zhu on OH and methane trends, ozone pollution in a warming climate, urban vegetation, TEMPO satellite air quality science, and airborne NOx flux measurements."
---

## Overview

My research bridges the atmospheric chemistry and climate communities. I combine satellite remote sensing, field observations, and machine learning with chemical transport and chemistry-climate models to understand how human activity and the biosphere shape chemistry-climate interactions, and to identify policies that deliver co-benefits for air pollution control and climate mitigation. Two questions guide this work:

<div class="cards">
  <div class="card"><h3>TEMPO-driven science</h3><p>How can the geostationary TEMPO satellite address air pollution problems that earlier satellites could not reach?</p></div>
  <div class="card"><h3>Chemistry-climate interaction</h3><p>How are atmospheric chemistry and climate connected?</p></div>
</div>

## Research themes

### OH and methane trends

![placeholder](/assets/oh-trend-climate.png "OH trends in CESM2 climate model")

The hydroxyl radical (OH) sets the oxidizing capacity of the troposphere and controls the lifetime of methane, a major greenhouse gas responsible for about one-half of the warming of carbon dioxide since pre-industrial times. OH varies strongly in space and time, and its response to a warming climate remains uncertain.

Using a 13-member ensemble of the CESM2-WACCM6 chemistry-climate model (1950–2014), we found substantial regional variation in tropospheric OH trends between 2005 and 2014 and showed how internal climate variability shapes them. We built a machine learning emulator of OH chemistry to identify the dominant drivers of these regional trends, and a simplified model (AquaChem) to study how OH responds to idealized surface warming. We found that uncertain natural emissions dampen the increase in OH under warming.

*Current work:* OH chemistry kinetics, lightning NOx, and a process-based methane emissions scheme.

Publications: [Zhu et al., 2026, JAMES](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1029/2025MS005248); [Zhu et al., 2024, ERL](https://iopscience.iop.org/article/10.1088/1748-9326/ad4b47); [Fiore et al., 2024, Annu. Rev.](https://www.annualreviews.org/content/journals/10.1146/annurev-earth-032320-090307); [Duncan et al., 2024, ACP](https://acp.copernicus.org/articles/24/13001/2024/)

### Ozone pollution in a warmer climate

![placeholder](/assets/vocs.webp "VOC in cities")

Reactions of volatile organic compounds (VOCs) with OH and nitrogen oxides (NOx) fuel the production of ozone and particulate matter. We combine satellite observations, machine learning, and WRF-Chem to study how ozone formation responds to changes in emissions and climate.

With NOAA CSL, we developed RACM2B-VCP, a chemical mechanism for WRF-Chem that better represents oxygenated VOC chemistry and the impact of volatile chemical products (VCPs) and cooking emissions in cities such as Los Angeles. We evaluated it against airborne (RECAP-CA), mobile and in-situ (SUNVEX), and AQS network observations from summer 2021, and used it to show that including cooking emissions changes the simulated ozone benefits of California's zero-emission vehicle (ZEV) adoption in the LA Basin. Earlier, we used machine learning with satellite inputs to diagnose ozone sensitivity to NOx across 49 North American cities.

*Current work:* ozone precursor emissions, extreme ozone events, and the air quality and climate co-benefits of ZEV adoption.

Publications: [Zhu et al., 2025, EST](https://pubs.acs.org/doi/full/10.1021/acs.est.5c00902); [Zhu et al., 2024, ACP](https://acp.copernicus.org/articles/24/5265/2024/); [Pfannerstill et al., 2024, Science](https://www.science.org/doi/10.1126/science.adg8204)

### Urban vegetation and forests

Biogenic VOCs emitted by trees and other vegetation contribute to ozone and aerosol formation, including in cities, where urban greening is expanding and temperature-dependent emissions can dominate pollutant formation. We study how urban vegetation affects urban air pollution, and use satellite constellations to project how biogenic emissions will change.

## Past research (Ph.D.)

### Airborne NO<sub>x</sub> flux measurement (RECAP-CA)

![placeholder](/assets/airplane.png "NPSTwinOtteraircraft")

Nitrogen oxides (NO<sub>x</sub>) are principle components of air pollution and serve as important ozone precursors. As the San Joaquin Valley (SJV) experiences some of the worst air quality in the United States, reducing NO<sub>x</sub> emissions is a pressing need, yet quantifying current emissions is complicated due to a mixture of mobile and agriculture sources. We performed airborne eddy covariance flux measurements during the Re-Evaluating the Chemistry of Air Pollutants in CAlifornia (RECAP-CA) field campaign in June 2021. Combining footprint calculations and land cover statistics, we disaggregate the observed fluxes into component fluxes characterized by three different land cover types. 

The calculated NO<sub>x</sub> emissions using flux observations are utilized to evaluate anthropogenic emission inventories and soil NO<sub>x</sub> emission schemes. We show that two anthropogenic inventories for mobile sources, EMFAC (EMssion FACtor) and FIVE (Fuel-based Inventory for Vehicle Emissions), yield strong agreement with emissions derived from measured fluxes over urban regions. Three soil NO<sub>x</sub> schemes, including MEGAN v3 (Model of Emissions of Gases and Aerosols from Nature), BEIS v3.14 (Biogenic Emission Inventory System) and BDISNP (Berkeley Dalhousie Iowa Soil NO Parameterization), show substantial underestimates over the study domain. Compared to the cultivated soil NO<sub>x</sub> emissions derived from measured fluxes, MEGAN and BEIS are lower by more than one order of magnitude and BDISNP is lower by a factor of 2.2. Despite the low bias, observed soil NO<sub>x</sub> emissions and BDISNP present a similar spatial pattern as well as temperature dependence. We conclude that soil NO<sub>x</sub> is a key feature of the NO<sub>x</sub> emissions in the SJV and that a biogeochemical process-based model of these emissions is needed to simulate emissions for modeling air quality in the region.

Publication: [Zhu et al., 2023](https://acp.copernicus.org/articles/23/9669/2023/acp-23-9669-2023.html)

### Estimate urban OH trends using ML

![placeholder](/assets/oh-urban.png "Estimated OH trends")

The OH radical is the most influential tropospheric oxidant. OH in urban areas is of great significance as it controls the fate and lifetime of pollutants such as NOx and VOCs and it initiates reactions leading to the formation of secondary photochemical pollutants such as ozone and organic aerosol. In this study we utilize machine learning with satellite remote sensing observational inputs to predict surface OH in 49 North American cities from 2005 to 2014. We discuss the decadal changes of summertime OH and probe the shifts of the chemical regime. We conclude that the cities in this analysis are all either already in the NOx limited regime or at the transition point between a NO<sub>x</sub> suppressed regime to NOx limited regime. The result emphasizes that controlling NOx emissions will be especially effective in regulating the ozone pollution over North American cities.

Publication: [Zhu et al., 2022a](https://pubs.acs.org/doi/10.1021/acs.est.1c05636), [Zhu et al., 2022b](https://www.pnas.org/doi/10.1073/pnas.2117399119) 

### Lightning NO<sub>2</sub> simulation over the Contiguous US and its effects on satellite NO<sub>2</sub> retrievals

![placeholder](/assets/lighting.jpeg "lightning")

Lightning is an important NOx source representing ~10% of the global source of odd N and a much larger percentage in the upper troposphere. The poor understanding of spatial and temporal patterns of lightning contributes to large uncertainty in understanding upper tropospheric chemistry. We implement a lightning parameterization using the product of convective available potential energy (CAPE) and convective precipitation rate (PR) into Weather Research and Forecasting-Chemistry (WRF-Chem) model for 5 North America. We show that the CAPE-PR parameterization with a regional scaling factor of 0.5 in the southeastern US yields an improved representation of lightning flashes in WRF when compared against flash density from the Earth Networks Total Lightning Network. Compared to the cloud top height (CTH) lightning parameterization used in WRF-Chem, simulated NO2 profiles using the CAPE-PR parameterization exhibit better agreement with aircraft observations in the middle and upper troposphere. While the lightning NOx production rate is 500 mol NO flash −1, using the a priori NO2 10 profile generated by the simulation with the CAPE-PR parameterization reduces the air mass factor for NO2 retrievals by 16% on average in the southeastern US on the late spring and early summer; yielding an overall 20% enhancement of the NO2 vertical column density compared to simulations using the CTH lightning parameterization.

Publication: [Zhu et al., 2019](https://acp.copernicus.org/articles/19/13067/2019/) 
