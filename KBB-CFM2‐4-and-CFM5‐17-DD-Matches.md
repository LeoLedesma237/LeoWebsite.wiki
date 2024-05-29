# Overview


## Part 1: General data cleaning

The script below will be

1. Loading in the scored CFM2-4 and CFM5-17 datasets
2. Selecting and renaming variables that are present in both datasets
3. Add a screener type variable
4. Bind both datasets together

```
library(tidyverse)
library(readxl)
library(lubridate)
library(openxlsx) # To save excel files with multiple tabs

# Set working directory
setwd("~/KBB_new_2/1_screener/processed_data")

# Load in all data to be matched
CFM2_4 <- read.csv("CFM2_4_clean.csv")
CFM5_17 <- read.csv("CFM5_17_clean.csv")

# Select the variables that both datasets have in common
CFM2_4 <- CFM2_4 %>%
  select(HOH_ID, 
         Date_of_Evaluation, 
         Evaluator_ID, 
         Name_of_the_Village,
         Location_Type,
         HOH_First_Name,
         HOH_Last_Name,
         Respondant_First_Name,
         Respondant_Last_Name,
         Respondant_relationship,
         Child_First_Name,
         Child_Last_Name,
         Child_Gender,
         Child_age,
         Child_Date_of_Birth,
         BF,
         BM,
         glasses,
         hearing.aid,
         walking.equipment,
         Seeing = CF3_Seeing,
         Hearing = CF6_Hearing,
         Walking = CF10_Walking,
         Physical_difficulty_type,
         CFM_DD,
         KBB_CFM_DD,
         CFM_DD_type,
         KBB_CFM_DD_type,
         Epilepsy,
         KBB_DD_status,
         Child_ID)

CFM5_17 <- CFM5_17 %>%
  select(HOH_ID, 
         Date_of_Evaluation, 
         Evaluator_ID, 
         Name_of_the_Village,
         Location_Type,
         HOH_First_Name,
         HOH_Last_Name,
         Respondant_First_Name,
         Respondant_Last_Name,
         Respondant_relationship,
         Child_First_Name,
         Child_Last_Name,
         Child_Gender,
         Child_age,
         Child_Date_of_Birth,
         BF,
         BM,
         glasses,
         hearing.aid,
         walking.equipment,
         Seeing = CF3_Seeing,
         Hearing = CF6_Hearing,
         Walking = CF13_Walking_500,
         Physical_difficulty_type,
         CFM_DD,
         KBB_CFM_DD,
         CFM_DD_type,
         KBB_CFM_DD_type,
         Epilepsy,
         KBB_DD_status,
         Child_ID)

# Create a variable indicating the screener type
CFM2_4$Screener.Type <- rep("CFM2_4", nrow(CFM2_4))
CFM5_17$Screener.Type <- rep("CFM5_17", nrow(CFM5_17))

# Bind the datasets
Binded.data <- rbind(CFM2_4, CFM5_17)
```