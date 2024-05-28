# Overview 

dsfsdf
sd
fdsf


## Part 1: General data cleaning

The script below will be:

1) loading in the data
2) Renaming variables and keeping variables that are of interest
3) Cleaning string variables (date related)
4) Creating the variable Child_age from DOE since only DOB is collected


```
library(tidyverse)
library(readxl)
library(lubridate)


# Set working directory to import data
setwd("~/KBB_new_2/1_screener/raw_data")

# Load in CFM2_4 files
CFM5_17.uncleaned <- read_excel(list.files(pattern = "5_18"))

# Remove any redundant rows
CFM5_17.uncleaned <- unique(CFM5_17.uncleaned)

CFM5_17.removed.variables <- CFM5_17.uncleaned %>%
  select(GPS.lat = `_GPS_latitude`,
         GPS.long = `_GPS_longitude`,
         Date_of_Evaluation = start,
         Evaluator_ID,
         Name_of_the_Village,
         Location_Type,
         HOH_First_Name,
         HOH_Last_Name,
         HOH_Date_of_Birth = HOH_Date_of_birth,
         Respondant_First_Name,
         Respondant_Last_Name,
         Child_First_Name,
         Child_Last_Name,
         Child_Gender,
         Child_Date_of_Birth,
         BF = Child_s_Biological_Father,
         BM = Child_s_Biological_Mother,
         Respondant_relationship = `_08_Respondent_Relationship_to`,
         CF1,
         CF2,
         CF3,
         CF4,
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
         CF17,
         CF18,
         CF19,
         CF20,
         CF21,
         CF22,
         CF23,
         CF24,
         E1 = `_25_Mumwaka_wamana_akakozyeka_kulesegwa`,
         E2 = `_26_Mmwaka_wamana_m_uwa_akucinca_cikanda`,
         E3 = `_27_Mumwaka_wamana_m_oyu_kuli_na_nyongene`,
         E4 = `_28_Mumwaka_wamana_kazilukide_kumizeezo`,
         E5 = `_29_Mumwaka_wamana_akuwa_akuluma_mulaka`,
         E6 = `_30_Mumwaka_wamana_ilwa_kulijata_kusuba`,
         E7 = `_31_Mumwaka_wamana_umaulu_nokuba_kumeso`,
         E8 = `_32_Mumwaka_wamana_limwi_akuvwa_kununka`,
         E9 = `_33_Mumwaka_wamana_idwe_bulwazi_bwakuwa`,
         EN10 = `_34_Eeli_penzi_lyaka_na_buyo_ciindi_comwe`,
         EN11 = `_35_Ipenzi_eeli_lyak_o_wakalivwide_ampeyo`,
         EN12 = `_36_Ipenzi_eeli_lyak_e_mumalo_kucibbadela`)


# Cleaning variables with date data 
CFM5_17.cleaned.date <- CFM5_17.removed.variables %>%
  mutate(Date_of_Evaluation = substr(Date_of_Evaluation, start = 1, stop = 10),
         HOH_Date_of_Birth = substr(HOH_Date_of_Birth, start = 1, stop = 10),
         Child_Date_of_Birth = substr(Child_Date_of_Birth, start = 1, stop = 10))

# Creating the variable age
dob <- ymd(CFM5_17.cleaned.date$Child_Date_of_Birth)
doe <- ymd(CFM5_17.cleaned.date$Date_of_Evaluation)

age_weeks <- as.numeric(difftime(doe, dob, units = "weeks"))
age <- age_weeks/52
CFM5_17.cleaned.date$Child_age <- round(age,1)
```