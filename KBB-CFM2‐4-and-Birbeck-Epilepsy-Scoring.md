# Overview

The following R script has been broken down to several parts to give quick overviews of how the data is being transformed. The original raw data contains information about the following:

- Location of where the data was collected from GPS units and Village
- Information about the data collector
- Information about the family such as head of household and respondent
- Demographic information about the child
- Responses for the 16 CFM Questions
- Responses for the 12 Birbeck Epilepsy Questions

**Goal:** Clean and score the data to make it more interpretable for each child screened. 

## Part 1: General data cleaning

The script below will be:

1) loading in the data
2) Renaming variables and keeping variables that are of interest
3) Cleaning string variables (date related)
4) Creating the variable Child_age from DOE since only DOB is collected

```
# Load in packages
library(tidyverse)
library(readxl)
library(lubridate)


# Set working directory to import data
setwd("~/KBB_new_2/1_screener/raw_data")

# Load in CFM2_4 files
CFM2_4.uncleaned <- read_excel(list.files(pattern = "3_4"))

# Remove any redundant rows
CFM2_4.uncleaned <- unique(CFM2_4.uncleaned)

# Selecting and renaming variables to keep
CFM2_4.removed.variables <- CFM2_4.uncleaned %>%
  select(GPS.lat = `_GPS_latitude`,
         GPS.long = `_GPS_longitude`,
         Date_of_Evaluation = start,
         Evaluator_ID,
         Name_of_the_Village,
         Location_Type,
         HOH_First_Name,
         HOH_Last_Name,
         HOH_Date_of_Birth,
         Respondant_First_Name,
         Respondant_Last_Name,
         Child_First_Name,
         Child_Last_Name,
         Child_Gender,
         Child_Date_of_Birth,
         BF = Child_s_Biological_Father,
         BM = Child_s_Biological_Mother,
         Respondant_relationship = `_08_Respondant_s_Relationship_`,
         CF1,
         CF2,
         CF3,
         CF4 = `_04_SENA_ZYINA_ULABESYA_KANC`,
         CF5,
         CF6,
         CF7,
         CF8,
         CF9,
         CF10,
         CF11,
         CF12,
         CF13,
         CF14,
         CF15,
         CF16,
         E1 = `_17_Mumwaka_wamana_akakozyeka_kulesegwa`,
         E2 = `_18_Mwaka_wamana_mw_uwa_akucinca_cikanda`,
         E3 = `_19_Mumwaka_wamana_m_oyu_kuli_nakayongene`,
         E4 = `_20_Mumwaka_wamana_kazilukide_kumizeezo`,
         E5 = `_21_Mumwaka_wamana_akuwa_akuluma_mulaka`,
         E6 = `_22_Mumwaka_wamana_ilwa_kulijata_kusuba`,
         E7 = `_23_Mumwaka_wamana_umaulu_nokuba_kumeso`,
         E8 = `_24_Mumwaka_wamana_limwi_akuvwa_kununka`,
         E9 = `_25_Mumwaka_wamana_idwe_bulwazi_bwakuwa`,
         EN10 = `_26_Eeli_penzi_lyaka_na_buyo_ciindi_comwe`,
         EN11 =`_27_Ipenzi_eeli_lyak_o_wakalivwide_ampeyo`,
         EN12 = `_28_Ipenzi_eeli_lyak_e_mumalo_kucibbadela`)

# Cleaning variables with date data 
CFM2_4.cleaned.date <- CFM2_4.removed.variables %>%
  mutate(Date_of_Evaluation = substr(Date_of_Evaluation, start = 1, stop = 10),
         HOH_Date_of_Birth = substr(HOH_Date_of_Birth, start = 1, stop = 10),
         Child_Date_of_Birth = substr(Child_Date_of_Birth, start = 1, stop = 10))

# Creating the variable age
dob <- ymd(CFM2_4.cleaned.date$Child_Date_of_Birth)
doe <- ymd(CFM2_4.cleaned.date$Date_of_Evaluation)

age_weeks <- round(as.numeric(difftime(doe, dob, units = "weeks"))/52,1)
age <- age_weeks/52
CFM2_4.cleaned.date$Child_age <- round(age,1)
```