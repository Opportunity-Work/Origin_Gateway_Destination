# **Methodology: Origin/Gateway/Destination**

This page gives the technical rules used to assign Origin / Gateway / Destination categories. Classifications are assigned at the IPUMS OCC2010 level; the SOC version is derived from them by crosswalk (see data/occ2010\_soc\_crosswalk.xlsx). Input data are listed in the README. 

## **Key terms**

**STARs.** US workers aged 25 and up, active in the civilian labor force, and are Skilled Through Alternative Routes (hold a high school diploma or equivalent but no bachelor's degree).  
**National median hourly wage.** \$27.02, derived from the 2024 1-Year American Community Survey. This was the weighted median for all civilian, noninstitutionalized workers aged 25 and up who were active in the US labor force (employed or actively seeking work).[^1]  
**Wage group.** Occupations are grouped by their median hourly wage relative to the national median: low (\< ⅔; less than \$18.01), middle (⅔ to \< 4⁄3; \$18.01 to less than \$36.03), upper (4⁄3 to \< 2×; \$36.03 to less than \$54.04) and high (≥ 2×; \$54.04 and up).  
**Transitions.** Weighted counts of moves between a worker's occupation last year and their current occupation, derived from the CPS-ASEC for years 2016–2025. 

### **Pathway criteria**

A transition from occupation A to occupation B is **upwardly mobile** if either of the following hold:

* B is in a higher wage group than A and its median hourly wage is  ≥ \$2 higher than A’s median hourly wage OR   
* B’s median hourly wage is ≥ \$5 higher than A’s median hourly wage.

An upwardly mobile transition is a **qualifying pathway** if it is “STAR-established”, skill-similar, or both.

* STAR-established pathways are those that have demonstrated accessibility to STARs, defined by:  
  * At least 2,000 STAR transitions in the ten years observed (2016–2025); AND  
  * At least 5% of workers in the  next occupation are STARs  
* Skill-similar pathways are those with demonstrated connections between occupations based on skill similarity and observed worker transitions, as defined by any of the 3 schemes in the table below: 

| Skill distance (O\*NET Skills, 30.1) | Minimum average annual transitions  (CPS-ASEC, 2016-2025; weighted count of all workers) |
| :---- | :---- |
| \< 2.25 | 200 |
| 2.25 to \< 3 | 1,500 |
| ≥ 3 | 10,000 |

## **Category assignment rules**

The Origin/Gateway/Destination categories are assigned based on occupation-level criteria with respect to wages, number of upwardly mobile pathways in and out, and STAR accessibility.   
   
The rules are applied in the following order. The first rule an occupation meets determines its category.

| Order | Category | Wages | % STAR  | % employed full-time  | \# pathways in | \# pathways out |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| 1 | Gateway | Middle wage or above | ≥ 20% | ≥ 60%  | ≥ 5 | ≥ 5 |
| 2 | Destination | Median wage ≥ national median (\$27.02) | ≥ 10%  | ≥ 60%  | ≥ 3, **or** ≥ 1 where STARs make up ≥ 60% of upwardly mobile transitions into the occupation | None required |
| 3 | Origin | Low wage, **or** median wage \< national median (\$27.02) | ≥ 10% | Not applicable | None required | ≥ 3 |
| 4 | Unclassified | All remaining occupations, including occupations requiring graduate or professional education (e.g. attorneys and physicians) or those with no 2024 ACS wage data |  |  |  |  |

![Category assignment rules](images/category_assignment_rules.png)

## **Examples**

The following examples demonstrate how occupations (OCC2010 level) are assigned to each of the Origin/Gateway/Destination categories. Up to three example pathways into and out of each occupation are shown.

| Category | Occupation | Wage group (Median hourly wage) | % STAR  | % employed full-time  | \# pathways in | \# pathways out |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| Origin | Social and human service assistants | Middle-wage (\$23.12) | 47% | 86% | 3<br>ex) Waiters and waitresses<br>ex) maids and housekeeping cleaners<br>ex) receptionists and information clerks  | 4<br>ex) Counselors<br>ex) Social workers<br>ex) Probation officers and correctional treatment specialists |
| Gateway | Bookkeeping, accounting, auditing clerks | Middle-wage (\$23.89) | 72% | 81% | 13<br>ex) Receptionists and information clerks<br>ex) Library assistants, clerical<br>ex) Tellers | 18<br>ex) Procurement clerks<br>ex) Human resources assistants, except payroll and timekeeping<br>ex) Financial clerks, all other |
| Destination | Database administrators | Upper-wage (\$50.37) | 21% | 97% | 4<br>ex) Web developers<br>ex) Computer support specialists<br>ex) Computer occupations, all other  | 1<br>ex) Software developers, applications and systems software |
| Unclassified | Library technicians | Low (\$17.42) | 58% | 60% | 0 | 1<br>ex) Other education, training, and library workers |

[^1]:  The American Community Survey and Current Population Survey are conducted on a subset of the US population. The U.S. Census Bureau assigns a person-level weight to each survey respondent to approximate how many total people in the entire U.S. population each survey respondent represents. For more information, please refer to the IPUMS definitions of the [perwt](https://usa.ipums.org/usa-action/variables/perwt#description_section) and [asecwt](https://cps.ipums.org/cps-action/variables/ASECWT#codes_section) variables.
