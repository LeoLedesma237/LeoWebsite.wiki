# Overview

The function of this page is to report is to identify the number (proportion) of children screened for DD that have ID. Additionally, we are also interested in identifying the proportion of non-cognitive difficulties (visual, hearing, seeing) in this sample. This will help us understand what the expected number for recruitment will be by the end of the study. For right now, we will be using data from the screener (CFM5-17 and Birbeck Epilepsy Screener) to determine dry-EEG eligibility. The CFM responses will inform us who is eligible for rsEEG (eyes-open and eyes-closed), MMN, and CPT, the Birbeck Epilepsy responses will inform us who is eligible for rsEEG only. 

- The following descriptives were collected on *9/13/2024*. Since data collection is still on-going, the numbers may slightly change in script re-runs on a later date. 

## CFM5-17 data cleaning

- We have collected data from 2590 children with the CFM5_17
- 14 of these screeners were removed for contained inaccurate information (2576 remaining)
- 141 children were excluded (blind, deaf, or immobile for DD, any hearing, seeing or moving problems for noDD; 2435 remaining)
- 134 children were removed for potentially having epilepsy (2301 remaining)
- 1503 children were removed for being under the age of 13 years (798 remaining)

```
# Load in packages
library(tidyverse)
library(readxl)

# Set the working directory
setwd("~/KBB_new_2/1_screener/final_data")

# Load in the data
All_Children <- read_excel("All Children.xlsx")

# Keep only the CFM5-17 data
CFM5_17 <- filter(All_Children, Screener.Type == "CFM5_17")

# Number of children screened
nrow(CFM5_17)

# Number of children with incorrect screener data
incorrect.screener <- filter(CFM5_17, Screener.Test != "Correct: CFM5-17")
nrow(incorrect.screener)

# Remove incorrect screeners from the dataset
CFM5_17.correct <- filter(CFM5_17, !(Child_ID %in% incorrect.screener$Child_ID))
nrow(CFM5_17.correct)

# Number of children excluded
CFM5_17.excluded <- filter(CFM5_17.correct, Excluded == "Yes")
nrow(CFM5_17.excluded)

# Remove excluded children
CFM5_17.not.excluded <- filter(CFM5_17.correct, !(Child_ID %in% CFM5_17.excluded$Child_ID))
nrow(CFM5_17.not.excluded)  

# Number of children suspected having epilepsu
CFM5_17.epilepsy <- filter(CFM5_17.not.excluded, Epilepsy == "Yes")
nrow(CFM5_17.epilepsy)

# Remove number of children with suspected epilepsy
CFM5_17.noEpilepsy <- filter(CFM5_17.not.excluded, !(Child_ID %in% CFM5_17.epilepsy$Child_ID))
nrow(CFM5_17.noEpilepsy)

# Number of children younger than the age of 13
CFM5_17.under13 <- filter(CFM5_17.noEpilepsy, Child_age < 13)
nrow(CFM5_17.under13)

# Remove the number of children under the age of 13
CFM5_17.final <-  filter(CFM5_17.noEpilepsy, !(Child_ID %in% CFM5_17.under13$Child_ID))
nrow(CFM5_17.final)
```
## CFM5-17 data scoring

- From the remaining 798 children, 167 have CFM-DD and 631 have no-DD
- We will now create the following groups: `ID`, `other-DD`, and `no-DD`
- `ID` will include anyone with at least some difficulty for **two** of the following four questions from the CFM5_17 (CF15_Understood_Inside, CF16_Understood_Outside, CF17_Learning, CF18_Remembering). Additionally, children who have problems with CF15 or CF16 must also have difficulties with CF17 or CF18. 
- Any children with DD that do not meet criteria for `ID` will be labeled as `other-DD`.
- The data was visually inspected to confirm that the grouping was successful and work as intended.
- The final numbers for each group are ID (44), other-DD(123), no-DD (631). 


```
# Number of DD children from 5_17 screener
table(CFM5_17.final$KBB_DD_status)

# All possible problems
sort(unique(do.call(c,str_split(CFM5_17$KBB_CFM_DD_type[!is.na(CFM5_17$KBB_CFM_DD_type)],pattern = "; "))))

# Creating the ID Group 
CFM5_17.final <- CFM5_17.final %>%
  mutate(EEG.Group = case_when(
    grepl("CF15|CF16", KBB_CFM_DD_type) & grepl("CF17", KBB_CFM_DD_type) ~ "ID",
    grepl("CF15|CF16", KBB_CFM_DD_type) & grepl("CF18", KBB_CFM_DD_type) ~ "ID",
    grepl("CF17", KBB_CFM_DD_type) & grepl("CF18", KBB_CFM_DD_type) ~ "ID",
    KBB_DD_status == "No" ~ "no-DD",
    TRUE~ "other-DD"
    
  ))

# Count the sample size for subgroups
table(CFM5_17.final$EEG.Group)
```

## Prevalence of physical difficulties comorbid with group

- Since we are collecting EEG data during an MMN (auditory) and CPT (visual) task, we need to know how prevalent seeing and hearing problems are in these subgroups. If they are not too prevalent, then we can exclude individuals with hearing or seeing problems from undergoing dry-EEG testing. However, if there is a large percentage of difficulty in these children, then we should test them as is.
- Looking at the percentage of seeing difficulties (**Table 1**) and hearing difficulties (**Table 2**), both `ID` and `other-DD` seems to have at least some difficulties for either seeing or hearing ~20% of the time. Based on these numbers, I think prioritizing children without seeing or hearing problems would be best.

#### Table 1
![Table1](https://github.com/user-attachments/assets/a8821c37-a826-446b-871f-a968515258c5)

#### Table 2
![Table 2](https://github.com/user-attachments/assets/061584c8-8cd3-4e68-8022-13fd4aafb42a)


