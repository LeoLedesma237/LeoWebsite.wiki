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

## Part 2: Creating Screener IDs

In further down processing scripts, we will need to keep track of which child is which. This is very important for the matching stage. Additionally, the children will need to be matched with other children that are within the same household. Thus, we will need to create a variable that function as this. We will create screener IDs for the households and for each child.

```
CFM5_17.HOH.ID <- CFM5_17.cleaned.date %>%
  mutate(HOH_ID = paste(HOH_First_Name, 
                        HOH_Last_Name, 
                        HOH_Date_of_Birth),
         Child_ID = paste(Child_First_Name,
                          Child_Last_Name,
                          Child_Date_of_Birth,
                          Child_Gender))

``` 

## Part 3: Transforming numeric value responses back to characters

There are up to 24 questions that could be asked from the CFM5-17 (this means not everyone gets asked the same number of questions). Some of these questions have binary responses (0 = No; 1 = Yes), but the majority have four possible responses (1 = No Difficulty; 2 = Some Difficulty; 3 = A lot of Difficulty; 4 = Cannot at All). The questions not asked universally are the ones related to physical related difficulties while using some type of assistive equipment. Additionally, the last two questions, which are related to affective have five possible responses (1 = Daily; 2 = Weekly; 3 = Monthly; 4 = A few times a year; 0 = Never). 

We will be changing these numeric values to these strings mentioned. Below are the questions asked and what their possible responses are (2 for binary responses; 4 for four responses; 5 four five responses):

- CF1: wearing glasses (2)
- CF2: difficulty seeing while wearing glasses (4; not asked universally)
- CF3: difficulty seeing (4)
- CF4: using a hearing aid (2)
- CF5: difficulty hearing while using a hearing aid (4; not asked universally)
- CF6: difficulty hearing (4)
- CF7: uses assistive equipment for walking (2)
- CF8: difficulty walking 100 yards *without* using assistive equipment (4; not asked universally)
- CF9: difficulty walking 500 yards *without* using assistive equipment (4; not asked universally)
- CF10: difficulty walking 100 yards *while* using assistive equipment (4; not asked universally)
- CF11: difficulty walking 500 yards *while* using assistive equipment (4; not asked universally)
- CF12: difficulty walking 100 yards (4)
- CF13: difficulty walking 500 yards (4)
- CF14: difficulty feeding or dressing (4)
- CF15: difficulty being understood inside (4)
- CF16: Difficulty being understood outside (4)
- CF17: Difficulty learning (4)
- CF18: Difficulty remembering (4)
- CF19: Difficulty concentrating (4)
- CF20: Difficulty accepting routine change (4)
- CF21: Difficulty controlling behavior (4)
- CF22: Difficulty making friends (4)
- CF23: Difficulty with anxiousness (5)
- CF24: Difficulty with depression (5)


```


```