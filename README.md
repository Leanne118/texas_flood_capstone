# Project Title - Mapping Flood Risk, Infrastructure Needs, and Public Investment in Texas
# Description - 
I propose to integrate environmental, spatial, and financial data to understand how
infrastructure investment relates to hazard risk and community needs in the state of Texas.
More state and local governments are identifying flood hazard mitigation needs, but
getting those projects funded and built remains a huge challenge.

# Research Questions - 
1. Where in Texas are communities at highest risk from flooding?
2. What projects are being proposed to reduce flood risks, and what priorities have been identified?
3. Where is public funding being committed to flood risk reduction projects and how does that compare to where risk and proposed projects are located?
4. Are there gaps in public data that limit our ability to track flood risk reduction projects from planning to funded?

   # Data -
   I plan to use the following datasets: Texas Flood Infrastructure Fund (FIF) Project Reporting Dashboard data, from the Texas Water Development Board (TWDB), data to be added include Public Water Systems Service Area boundaries and Texas State Flood Plan data (including flood risk/exposure layer)

   # Repository Organization -
   -'scripts/1_data_clean.ipynb - downloads the FIF data from TWDB website and cleans it
   -'raw_data/' - the original FIF Excel file, do not edit!
   -'clean_data/' - the cleaned FIF data

   # Requirements
   R
   dplyr
   readr
   janitor
   readxl

   # Contact - Leanne Spaulding
   # License - For academic and educational purposes only.

   # Next Steps
1. Load and clean the Texas State Flood Plan project data
2. Join it to the FIF funding data by county
3. Make summary charts and one map comparing funding with need
4. Write up the findings
