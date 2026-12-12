# From Pacific Winters to Spring Tornadoes
---
* **Author:** Amapola Garcia
* **Course:** [EDS 222 - Statistics for Environmental Data Science](https://eds-222-stats-f26.github.io/)
* **Program:** [UCSB Master of Environmental Data Science](https://bren.ucsb.edu/masters-programs/master-environmental-data-science)
* **Term:** Fall 2026
* **Github Repository:** [ENSO Spring Tornadoes](https://github.com/Amapolaa/enso-spring-tornadoes)
 
![Typical formation of a possible developing tornado](https://i0.wp.com/www.bocaratontribune.com/wp-content/uploads/2026/11/fb809ad5-322a-4f36-8154-47cf706da57d.webp?w=1024&ssl=1)
 
*Typical formation of a possible developing tornado. Image: [Boca Raton Tribune](https://www.bocaratontribune.com/).*


# About

*Can winter conditions in the tropical Pacific provide insight into spring tornado activity in Texas, Oklahoma, and Kansas?*

Texas, Oklahoma and Kansas are in the heart of "Tornado Alley," where spring tornadoes are a constant threat to life, property and infrastructure. El Niño and La Niña are the warm and cool phases of the El Niño–Southern Oscillation (ENSO) which is the pattern of tropical Pacific Ocean temperatures (Becker, 2014). 
 
ENSO affects the position of the jet stream over North America in winter and spring. The jet stream controls the movement of storm systems and fronts and in turn affects the amount of warm, moist air from the Gulf of Mexico that will interact with the cold, dry air coming in from Canada which is of course vital to the formation of a tornado (Allen et al., 2015).

Previous work has looked at the ENSO-tornado link in the US. Allen et al. (2015) found that La Niña is associated with more tornadoes and El Niño with fewer. Lepore et al. (2017) used ENSO to forecast March-May tornado and hail activity. In this post I look at the relationship between winter ENSO and monthly tornadoes (March-May) in Texas, Oklahoma and Kansas from 1950 to 2025.

## Purpoose

This repository contains a technical blog post for EDS 222 that asks whether winter conditions in the tropical Pacific can provide insight into spring tornado activity in Texas, Oklahoma, and Kansas. The analysis pairs monthly reported tornado counts from March through May (1950–2025) with the preceding winter's Oceanic Niño Index (ONI) and uses a negative binomial regression to test for an association, while accounting for state and month.

## Highlights of the Analysis
* Counted reported tornadoes in Texas, Oklahoma, and Kansas for each spring month from 1950 to 2025, including months with zero reports
* Paired each spring month with the preceding winter's (December–February) ONI and grouped winters into La Niña, neutral, and El Niño phases
* Explored tornado counts over time, against ONI, and by month with summary statistics and figures
* Fit a negative binomial regression of monthly tornado counts on ONI, state, and month
* Found no clear evidence of a link between winter ONI and spring tornado counts (p = 0.402), while month and state strongly shaped counts

## Data

**Tornado reports**
NOAA Storm Prediction Center's [Severe Weather Database](https://www.spc.noaa.gov/wcm/#data), *1950–2025 All Tornadoes* CSV. Each row is one reported tornado (or tornado segment) in the United States.
 
**ENSO conditions**
NOAA's [Oceanic Niño Index (ONI)](https://psl.noaa.gov/data/correlation/oni.csv), the three-month average sea surface temperature anomaly (°C) in the Niño 3.4 region of the tropical Pacific.
 
Both datasets are read directly from their URLs in the blog post, so no download is needed to run the analysis.
 
## Software
This analysis was written in **R** (version 4.4.2) and rendered with **Quarto**.
 
**R packages used:**
 
* `tidyverse`: data cleaning, summarizing, and plotting (includes `dplyr` and `ggplot2`)
* `lubridate`: working with dates in the ONI data
* `MASS`: fitting the negative binomial regression (`glm.nb()`)
 
## Repository Structure
```text
enso-spring-tornadoes/
├── README.md
├── _quarto.yml                   # Quarto project settings
├── figures/
│   ├── Supercell.png
│   └── tornado.png
├── reports/
│   └── enso-tornado-blog.qmd     # Blog post: text, figures, and analysis
└── docs/                         # Rendered blog post (published with GitHub Pages)
```

## References
Allen, J. T., Tippett, M. K., & Sobel, A. H. (2015). Influence of the El Niño/Southern Oscillation on tornado and hail frequency in the United States. *Nature Geoscience, 8*, 278–283. https://doi.org/10.1038/ngeo2385
 
Barnston, A. G., Chelliah, M., & Goldenberg, S. B. (1997). Documentation of a highly ENSO-related SST region in the equatorial Pacific: Research note. *Atmosphere-Ocean, 35*(3), 367–383. https://doi.org/10.1080/07055900.1997.9649597
 
Becker, E. (2014, May 5). *What is the El Niño–Southern Oscillation (ENSO) in a nutshell?* Climate.gov. https://www.climate.gov/news-features/blogs/enso/what-el-nino-southern-oscillation-enso-nutshell
 
Lepore, C., Tippett, M. K., & Allen, J. T. (2017). ENSO-based probabilistic forecasts of March–May U.S. tornado and hail activity. *Geophysical Research Letters, 44*(17), 9093–9101. https://doi.org/10.1002/2017GL074781
 
Nouri, N., Devineni, N., Were, V., et al. (2021). Explaining the trends and variability in the United States tornado records using climate teleconnections and shifts in observational practices. *Scientific Reports, 11*, 1741. https://doi.org/10.1038/s41598-021-81143-5
 
## Acknowledgments
This project was completed for EDS 222: Statistics for Environmental Data Science in the Master of Environmental Data Science program at UC Santa Barbara.
 