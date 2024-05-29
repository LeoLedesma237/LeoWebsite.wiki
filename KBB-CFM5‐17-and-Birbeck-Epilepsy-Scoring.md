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
CFM5_17.HOH.ID <- CFM5_17.HOH.ID %>%
  mutate(glasses = ifelse(CF1 == 1, "Yes", "No"),
         hearing.aid = ifelse(CF4 == 1, "Yes", "No"),
         walking.equipment = ifelse(CF7 == 1, "Yes", "No"))

# Create a function to change numeric values to the associate difficulty severity
difficulty_type_fun <- function(value) {
  case_when(
    value == 1 ~ "No difficulty",
    value == 2 ~ "Some Difficulty",
    value == 3 ~ "A lot of Difficulty",
    value == 4 ~ "Cannot at all",
    TRUE ~ as.character(value)
  )
}

# This is for the mental health related questions 
mental_health_freq_fun <- function(value) {
  case_when(
    value == 1 ~ "Daily",
    value == 2 ~ "Weekly",
    value == 3 ~ "Monthly",
    value == 4 ~ "A few times a year",
    value == 0 ~ "Never",
    TRUE ~ as.character(value)
  )
}

# Create new variables with these labels
CFM5_17.CFM.labeled <- CFM5_17.HOH.ID %>%
  mutate(CF3_Seeing = difficulty_type_fun(CF3),
         CF6_Hearing = difficulty_type_fun(CF6),
         CF12_Walking_100 = difficulty_type_fun(CF12),
         CF13_Walking_500 = difficulty_type_fun(CF13),
         CF14_Self_care = difficulty_type_fun(CF14),
         CF15_Understood_Inside = difficulty_type_fun(CF15),
         CF16_Understood_Outside = difficulty_type_fun(CF16),
         CF17_Learning = difficulty_type_fun(CF17),
         CF18_Remembering = difficulty_type_fun(CF18),
         CF19_Concentrating = difficulty_type_fun(CF19),
         CF20_Accepting_Challenge = difficulty_type_fun(CF20),
         CF21_Controlling_Behavior = difficulty_type_fun(CF21),
         CF22_Making_Friends = difficulty_type_fun(CF22),
         CF23_Anxiety = mental_health_freq_fun(CF23),
         CF24_Depression = mental_health_freq_fun(CF24)) 

```

## Part 4: Scoring DD from the CFM responses

This part is complex because not only are we grouping children by severity of difficulty type, but we also need to introduce the responses that come from the affective questions. Therefore we can have the following four groups + one of the five responses for the affective questions.

1. No difficulty
2. Some Difficulty
3. A lot of Difficulty
4. Cannot at all 


in combination with

1. Never
2. A few times a year
3. Monthly
4. Weekly
5. Daily


Two variables will be created categorizing both respectively. In accordance with the grant, the KBB study is defining DD as having at least 'Some Difficulty' in a cognitive/behavioral domain and or at least 'Weekly' in an affective domain. They are not interested in children with only physical difficulties. Thus, half of the code below is in place to capture the KBB definition of DD and the other half is defining DD the way the CFM does, with having only physical difficulties also being categorized as DD. 

```
# Weird ChatGPT function
CFM_opr_fun <- function(...) {
  # Use pmap to iterate over rows
  pmap_chr(list(...), function(...) {
    if ("Cannot at all" %in% c(...)) {
      return("Cannot at all")
      
    } else if ("A lot of Difficulty" %in% c(...)) {
      return("A lot of Difficulty")
      
    } else if ("Some Difficulty" %in% c(...)) {
      return("Some Difficulty")
      
    } else {
      return("No difficulty")
    }
  })
}

# Weird ChatGPT function
mental_health_opr_fun <- function(...) {
  # Use pmap to iterate over rows
  pmap_chr(list(...), function(...) {
    if ("Daily" %in% c(...)) {
      return("Daily")
      
    } else if ("Weekly" %in% c(...)) {
      return("Weekly")
      
    } else if ("Monthly" %in% c(...)) {
      return("Monthly")
      
    } else if ("A few times a year" %in% c(...)) {
      return("A few times a year")
      
    } else {
      return("Never")
    }
  })
}

CFM5_17 <- CFM5_17.CFM.labeled %>%
  mutate(CFM_DD = CFM_opr_fun(CF3_Seeing, 
                              CF6_Hearing, 
                              CF12_Walking_100, 
                              CF13_Walking_500,
                              CF14_Self_care,
                              CF15_Understood_Inside,
                              CF16_Understood_Outside,
                              CF17_Learning,
                              CF18_Remembering,
                              CF19_Concentrating,
                              CF20_Accepting_Challenge,
                              CF21_Controlling_Behavior,
                              CF22_Making_Friends))

CFM5_17 <- CFM5_17 %>%
  mutate(KBB_CFM_DD = CFM_opr_fun(CF14_Self_care,
                              CF15_Understood_Inside,
                              CF16_Understood_Outside,
                              CF17_Learning,
                              CF18_Remembering,
                              CF19_Concentrating,
                              CF20_Accepting_Challenge,
                              CF21_Controlling_Behavior,
                              CF22_Making_Friends))


CFM5_17 <- CFM5_17 %>%
  mutate(DD_mental = mental_health_opr_fun(CF23_Anxiety,
                                           CF24_Depression))

```


