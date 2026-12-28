# CVE 505 G1: Water Quality Analysis

A single-page web application that compares water test results with **NAFDAC (NIS 554:2015)** and **WHO** drinking water limits. It was built for the CVE 505 practical, Group 1, Federal University of Technology, Akure.

**Live app:** https://adetanol.github.io/cve505g1_waterqualityanalysis/

## What it does
- Takes sample values for five core parameters: pH, Turbidity, Total Dissolved Solids, Total Hardness and Iron.
- Offers more than 80 optional parameters, which stay unticked until the user selects them.
- Compares each value with the NAFDAC (NIS 554) and WHO limits, and labels it **Within**, **Above** or **Below** range.
- Gives a remark, the implication of any deviation, and a treatment recommendation.
- Shows an overall verdict per standard (Potable / Safe or Requires Treatment), a combined "What to do next" list, demo presets, and a printable report.

## How the comparison works
Each parameter has a minimum and maximum limit for each standard. The function `classify(value, min, max)` returns `below` if the value is under the minimum, `above` if it is over the maximum, and `within` otherwise. A blank limit means that side is not checked.

## How to run
Open `index.html` in any web browser. No installation or internet connection is needed, except for the page fonts.

## Sources
- Standards Organisation of Nigeria. *Nigerian Standard for Drinking Water Quality, NIS 554:2015.*
- World Health Organization. *Guidelines for Drinking-water Quality.*

Some WHO values are aesthetic guide levels, not health-based limits. Limits are editable in the app.

## Group members
| Name | Matric number |
|------|---------------|
|      |               |
