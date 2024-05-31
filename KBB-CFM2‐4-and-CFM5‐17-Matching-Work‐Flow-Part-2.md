# Overview



## Run the previous screener preprocessing scripts.

```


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

#
HOH.Potential.Matches.unnested.final.shorted <- HOH.Potential.Matches.unnested.final %>%
  select(HOH_ID, Name_of_the_Village, Date_of_Evaluation, HOH_First_Name, HOH_Last_Name, Respondant_First_Name, Respondant_Last_Name, Respondant_relationship, BF, BM, Child_First_Name, Child_Last_Name, Child_Date_of_Birth, Child_age, Child_Gender, Epilepsy, KBB_DD_status, Child_ID, Overall.Summary) %>%
  arrange(HOH_ID)

# Save the dataset
write.xlsx(list(data = HOH.Potential.Matches.unnested.final.shorted), file =  "Subjects that need an ID.xlsx")
```

##