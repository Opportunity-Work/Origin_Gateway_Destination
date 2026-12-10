# **Origin / Gateway / Destination (OGD) Occupation Classifications**

Opportunity@Work's Origin / Gateway / Destination (OGD) classifications assign each U.S. occupation to a mobility category. The categories describe how each occupation connects to upwardly mobile career pathways for **STARs**, workers Skilled Through Alternative Routes. STARs are workers in the noninstitutionalized, civilian labor force, aged 25 and up, and who have a high school diploma or equivalent but no bachelor's degree.

This repository contains the OGD classifications and corresponding data dictionaries for both the IPUMS OCC2010 and U.S. Bureau of Labor Statistics’ Standard Occupational Classification (SOC), released with our 2026 report [*Changing Routes to Opportunity*](https://opportunityatwork.org/topics/reports/changing-routes-to-opportunity). 

The crosswalk used to convert from OCC2010 to SOC is also provided (data/occ2010\_soc\_crosswalk.xlsx).

## **The categories**

| Category | Plain-language definition |
| :---- | :---- |
| **Origin** | STAR-accessible occupations that build skills relevant to higher-wage work. They are lower-wage roles with proven, skills-based connections up into higher-wage work. |
| **Gateway** | Occupations with strong skills-based connections both *from* lower-wage roles and *to* higher-wage roles. They can be a stable job in their own right or a stepping stone to the next role. |
| **Destination** | Occupations with strong skills-based connections from lower-wage roles that offer higher earnings and economic stability, but have fewer connections to higher-wage roles.  |
| **Unclassified** | Occupations that are not accessible to STARs, offer limited mobility pathways, or lack sufficient data to be categorized.  |

**The categories are not a required sequence, and they are not wage tiers.** Workers do not have to move from Origin to Gateway to Destination. Many pathways may move back and forth between occupations spanning these categories, and some Origin occupations pay more than some Gateway occupations. The categories describe each occupation's *mobility content*, not their wage levels alone. Please see docs/methodology.md for more technical definitions.

## **Category counts** 

### **OCC2010**

| Category | Occupations | Workers  (% of total) | STARs  (% of total) |
| :---: | :---: | :---: | :---: |
| Origin | 93 | 29.7 million (19.6%) | 19.5 million (25.8%) |
| Gateway | 78 | 62.9 million (41.6%) | 39.2 million (51.9%) |
| Destination | 133 | 39.9 million (26.4%) | 13.5 million (17.9%) |
| Unclassified | 170 | 18.7 million (12.4%) | 3.5 million (4.6%) |
| Total | 474 | 151.2 million | 75.6 million |

18 of the 170 Unclassified occupations had no 2024 ACS observations. Their occupation-level metrics are blank.

### **SOC**

| Category | Occupations | Workers  (% of total) | STARs  (% of total) |
| :---: | :---: | :---: | :---: |
| Origin | 148 | 37.9 million (25.3%) | 25.3 million (30.9%) |
| Gateway | 153 | 61 million (40.7%) | 40 million (48.8%) |
| Destination | 222 | 34 million (22.7%) | 12.4 million (15.1%) |
| Unclassified | 306 | 16.8 million (11.2%) | 4.3 million (5.2%) |
| **Total** | 829 | 149.7 million\* | 82 million |

\*Worker and STAR totals for SOC differ from the OCC2010 because the occupation counts are sourced from the U.S. Bureau of Labor Statistics, Occupational Employment and Wage Statistics, 2024\. The number of STARs is estimated using the ACS-derived percentage of workers who are STARs for the SOC’s corresponding OCC2010.

## **Repository contents**

```
├── data/
│   ├── ogd_occ2010.{csv,dta,xlsx}        OGD category by OCC2010 occupation
│   ├── ogd_soc.{csv,dta,xlsx}            OGD category by SOC occupation
│   ├── ogd_codebook.xlsx                Data dictionary for ogd_occ2010 and ogd_soc
│   └── occ2010_soc_crosswalk.xlsx         OCC2010 ↔ SOC mapping used to build ogd_soc
├── docs/
│   └── methodology.md                    technical definitions and input data
├── CITATION.cff
└── LICENSE
```

Each dataset is provided in .csv, .xlsx, and .dta (Stata) formats, and all three contain the same data. To preview a dataset on GitHub, click its .csv version; GitHub does not preview .xlsx or .dta files.

## **Quick start**

**Stata**  
```
import delimited "https://raw.githubusercontent.com/Opportunity-Work/Origin_Gateway_Destination/HEAD/data/ogd_occ2010.csv", clear
* or, with labels:
use "https://raw.githubusercontent.com/Opportunity-Work/Origin_Gateway_Destination/HEAD/data/ogd_occ2010.dta", clear
merge m:1 occ2010 using ...   // join to your own OCC2010-coded microdata
```

**R**  
```
ogd     <- read.csv("https://raw.githubusercontent.com/Opportunity-Work/Origin_Gateway_Destination/HEAD/data/ogd_occ2010.csv")
ogd_soc <- read.csv("https://raw.githubusercontent.com/Opportunity-Work/Origin_Gateway_Destination/HEAD/data/ogd_soc.csv")
```

**Python**  
```
import pandas as pd
ogd     = pd.read_csv("https://raw.githubusercontent.com/Opportunity-Work/Origin_Gateway_Destination/HEAD/data/ogd_occ2010.csv")
ogd_soc = pd.read_csv("https://raw.githubusercontent.com/Opportunity-Work/Origin_Gateway_Destination/HEAD/data/ogd_soc.csv")
```

## **Input data**

| Source | Use |
| :---- | :---- |
| American Community Survey (ACS), 1-year, 2024 (IPUMS) | Occupation-level workers, STARs, BA+ workers, median hourly wage, wage group, full-time share |
| Current Population Survey, Annual Social and Economic Supplement (CPS-ASEC), 2016–2025 (IPUMS) | Occupation-to-occupation transitions (occupation last year → current occupation), for all workers and for STARs |
| O\*NET Skills, version 30.1 | Skill vectors per occupation and the Euclidean skill distance between occupations |

The 2024 national median hourly wage used for all wage thresholds is **\$27.02**.

## **Important caveats**

* **Classifications are assigned at the OCC2010 level; SOC-level classifications are derived from their corresponding OCC2010’s assignment.** The SOC version is not an independent estimate because it is derived by crosswalking from OCC2010 to SOC. The only SOC-specific estimates are the counts of workers, STARs, and BA+ workers per occupation.  
* **Cross-occupational mobility is estimated from survey data.** Transitions come from 10 pooled years of the CPS-ASEC, and many occupation-to-occupation moves are observed for only a few survey respondents. Category assignments aggregate many such moves and are more robust than any single one.  
* **Smaller occupations are more likely to be Unclassified.** Fewer survey respondents work in them, so less mobility into and out of them can be observed in the CPS-ASEC.

## **Citation**

If you use these data, please cite:  
Opportunity@Work (2026). *Origin / Gateway / Destination Occupation Classifications.* 

A machine-readable citation is available in CITATION.cff.

## **License**

The data are released under the Creative Commons Attribution 4.0 International (CC BY 4.0) license (see LICENSE). You may share and adapt them with attribution.

## **Questions**

This research was conducted by the Research & Data Production team at Opportunity@Work. We welcome feedback.

For questions, comments, or concerns about this repository, please contact connie@opportunityatwork.org.

For broader questions about the [*Changing Routes to Opportunity*](https://opportunityatwork.org/topics/reports/changing-routes-to-opportunity) report, please contact joseph@opportunityatwork.org, andrea@opportunityatwork.org, connie@opportunityatwork.org, or justin@opportunityatwork.org.
