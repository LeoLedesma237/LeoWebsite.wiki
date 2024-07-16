# Overview

This script has a main manual component where that matching between DD and non-DD pairs occurs by hand. The first few chunks of code get the data prepared for visual inspection and categorization. Once that is done and saved, this script is rerun to create a comprehensive scored screener. This will be the dataset used for any future descriptive statistic plans of the sample.

- Part 1: Running previous scripts
- Part 2: Loading in mutually exclusive datasets
- Part 3: Partialling out IDs from the datasets above by the categorizations in the Final ID Tracker
- Part 4: Saving the partialled out HOH potential matches dataset
- Part 5: Visual inspection and categorization of children
- Part 6: Combining all datasets into one dataset
- Part 7: Saving the created comprehensive screener
- Part 8: Saving a version to send to colleagues

There is also a **Quality Control** section where visual data inspection confirms the code from these chunks are functioning as intended.

## Visualizing the WorkFlow

![KBB WorkFlow2](https://github.com/LeoLedesma237/LeoWebsite/assets/81386436/1eec1c15-dfdc-4cb5-8df5-8395e1561e04)


## Part 1: Run the previous screener preprocessing scripts.

You can view each one in more depth by clicking on the following:
- [KBB CFM2‐4 and Birbeck Epilepsy Scoring](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-CFM2%E2%80%904-and-Birbeck-Epilepsy-Scoring)
- [KBB CFM5‐17 and Birbeck Epilepsy Scoring](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-CFM5%E2%80%9017-and-Birbeck-Epilepsy-Scoring)
- [KBB CFM2‐4 and CFM5‐17 DD Data Work‐Flow Part 1](https://github.com/LeoLedesma237/LeoWebsite/wiki/KBB-CFM2%E2%80%904-and-CFM5%E2%80%9017-DD-Data-Work%E2%80%90Flow-Part-1)
 
```
# Part 1: Run Previous Scripts
setwd("~/GitHub/LeoWebsite/KBB.Scripts")

source("CFM2_4.Scoring.R")
source("CFM5_17.Scoring.R")
source("CFM.Before.Matching.R")

# Remove all global environment objects to declutter
rm(list=ls())

```

## Part 2: Load in the mutual exclusive datasets and the Final ID Tracker datasets

We are going to be loading the four mutually exclusive datasets

- Incorrect Screener
- Excluded
- HOH No Matches
- HOH Potential Matches

Additionally, we will be loading datasets from the Final ID Tracker. These are the categories that children were placed into after visual inspection.

- Siblings
- Half-Siblings
- Other (Unable to match)

```
# Set the working directory
setwd("~/KBB_new_2/1_screener/final_data")

# Load in each dataset
Incorrect.Screeners <- read_excel("1) Incorrect Screeners (level 1).xlsx")
Excluded.Children <- read_excel("2) Excluded Children (level 1).xlsx")
HOH.No.Matches.unnested <- read_excel("3) HOH No Matches (level 1).xlsx")
HOH.Potential.Matches.unnested <- read_excel("4) HOH Potential Matches (level 1).xlsx")

# Set the working directory
setwd("~/KBB_new_2/matched_siblings")

# Load in the ID Tracker (each tab) 
Siblings <- read_excel("Final ID Tracker.xlsx", sheet= "Siblings")
Half_Siblings <- read_excel("Final ID Tracker.xlsx", sheet= "Half-Siblings")
Other <- read_excel("Final ID Tracker.xlsx", sheet= "Other")
```

## Part 3: Partialling out IDs from mutual exclusive datasets that are in the Final ID Tracker tabs  

We need to remove the children that have already been categorized/grouped by the Final ID Tracker datasets from the screeners. We are mostly interested in partialling out IDs from potential matches because the output will be potential matches that yet to be visually categorized. For the other datasets, we need to partial out IDs as well because even though the code was designed to produce mutually exclusive datasets, some children that were supposed to be excluded or were screened incorrectly made it to the Final ID Tracker dataset. 

```
# Combine these ID's into accounted for IDs
accounted.for.IDs <- c(Siblings$Child_ID, Half_Siblings$Child_ID, Other$Child_ID)

# Remove rows from these datasets if the Child_ID is present in the Final_ID_Dataset
Incorrect.Screeners.final <- Incorrect.Screeners %>%
  filter(!(Child_ID %in% accounted.for.IDs))

Excluded.Children.final <- Excluded.Children %>%
  filter(!(Child_ID %in% accounted.for.IDs))
  
HOH.No.Matches.unnested.final <- HOH.No.Matches.unnested %>%
  filter(!(Child_ID %in% accounted.for.IDs))  

HOH.Potential.Matches.unnested.final <- HOH.Potential.Matches.unnested %>%
  filter(!(Child_ID %in% accounted.for.IDs))  
```

## Part 4: Save the HOH Potential Matches dataset

We save this dataset now that it has been partialled out and investigate if there any children present. If so then they will be categorized in the Final ID Tracker excel sheet. When the HOH Potential Matches dataset is empty we can go to the next step.

```
# Set working directory
setwd("~/KBB_new_2/matched_siblings")

# Save the partialled out HOH Potential Matches
HOH.Potential.Matches.unnested.final.shorted <- HOH.Potential.Matches.unnested.final %>%
  select(HOH_ID, Name_of_the_Village, Date_of_Evaluation, HOH_First_Name, HOH_Last_Name, Respondant_First_Name, Respondant_Last_Name, Respondant_relationship, BF, BM, Child_First_Name, Child_Last_Name, Child_Date_of_Birth, Child_age, Child_Gender, Epilepsy, KBB_DD_status, Child_ID, Overall.Summary) %>%
  arrange(HOH_ID)

# Save the dataset
write.xlsx(list(data = HOH.Potential.Matches.unnested.final.shorted), file =  "Subjects that need an ID.xlsx")
```

## Part 5: Manually grouping children

We need to open the 'Subjects that need an ID.xlsx' excel file and categorize any of the children there into the following groups:

1) Matched Siblings
2) Matched Half-Siblings
3) Unable to Match

Matched siblings share the same biological mother and father. They will be given an ID and recruited into the study. Matched Half-Siblings will be available as back-ups if we run into issues with recruitment of biological siblings. Lastly, any child that was unable to be matched from this dataset will be placed in the unable to match (Other) category. This information is saved in 'Final ID Tracker.xlsx'

```
# There is no code for this chunk
```

## Part 6: Combining all datasets into a Final Dataset

```
# Creating a final dataset
Manual.Groupings <- rbind(Siblings,
                    Half_Siblings,
                    Other)

# Bind the mutually exclusive datasets back into one
Reconstructed.data.final <- rbind(Incorrect.Screeners.final,
                                  Excluded.Children.final,
                                  HOH.No.Matches.unnested.final,
                                  HOH.Potential.Matches.unnested.final)

# Give it an empty variable that represents ID
Reconstructed.data.final$ID <- NA

# Keep the same variables in the same order as ID. Tracker
Reconstructed.data.final <- Reconstructed.data.final[, c(names(Manual.Groupings))]

# Merge everything into one Final Dataset
Final.Data <- rbind(Manual.Groupings,
                    Reconstructed.data.final)

# Set the order of the overall summary
Final.Data <- Final.Data %>%
  mutate(Overall.Summary = factor(Overall.Summary,
                                  levels = c("Incorrect Screener",
                                             "Excluded Children",
                                             "No Matches Within HOH",
                                             "Recruited With Incorrect Screener",
                                             "Control for Incorrect Screener",
                                             "Should have been Excluded",
                                             "Control for Excluded Child",
                                             "Manual: Unable to Match",
                                             "Manual: Match Half-Siblings",
                                             "Manual: Matched Siblings")))
```

## Part 7: Save the Final Dataset

This saved dataset contains almost all of the information needed to write a report. Use this dataset to do descriptive statistics on your data. The best variable by far is Overall.Summary.

```
# Set the working directory
setwd("~/KBB_new_2")

# Save the data
write.xlsx(list(data = Final.Data), file =  "Comprehensive Screener Scoring.xlsx")
```

## Part 8: Saving a version to send to colleagues

```
# Quick modification
setwd("~/KBB_new_2/matched_siblings")
Siblings.DOE.arranged <- read_excel("Final ID Tracker.xlsx", sheet= "Siblings") %>%
  arrange(Date_of_Evaluation)

# Save the data
write.xlsx(list(data = Siblings.DOE.arranged), file =  "Final ID Tracker send to A.xlsx")
```


# Quality Control

## Check for duplicates

```
## Quality Control
sum(duplicated(Final.Data$Child_ID))
Final.Data$Child_ID[duplicated(Final.Data$Child_ID)]
```

## All initial children present in final

```
# Set the save directory
setwd("~/KBB_new_2/1_screener/final_data")

# Load in data
Binded.data <- read_excel("All Children.xlsx")

# Compare ID's (should equal 0)
setdiff(Final.Data$Child_ID, Binded.data$Child_ID)
setdiff(Binded.data$Child_ID, Final.Data$Child_ID)

# Same size (should be TRUE)
length(Final.Data$Child_ID) == length(Binded.data$Child_ID)
```

## Does every HOH recruited sibling have a pair?

These should all be 0's
```
# Does every HOH Siblings have a DD and no DD pair?
Siblings %>%
  group_by(HOH_ID) %>%
  transmute(n = n_distinct(KBB_DD_status)) %>%
  filter(n <2)

# Quality checker- a mismatch between DD and no DD
Siblings %>%
  group_by(HOH_ID) %>%
  count(HOH_ID) %>%
  filter(n %% 2 != 0)

# Quality checker- checks for 4 children HOH where one is DD and three are not (vice versa)
Siblings %>%
  group_by(HOH_ID) %>%
  count(KBB_DD_status) %>%
  pivot_wider(names_from = KBB_DD_status, values_from = n) %>%
  mutate(mistmach = ifelse(No == Yes, "No", "Yes")) %>%
  filter(mistmach == "Yes")
```

## Were correct IDs given?

These should all be 0's
```
## Quality Control
sum(duplicated(Siblings$ID))
Siblings$ID[duplicated(Siblings$ID)]

# Compare ID's (should equal 0)
setdiff(1:length(Siblings$Child_ID), Siblings$ID)
```

## Is all Overall.Summary present?


```
# Any overall summary missing?
sum(is.na(Final.Data$Overall.Summary))
```
