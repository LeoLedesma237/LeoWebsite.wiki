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
         Excluded,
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
         Excluded,
         Child_ID)

# Create a variable indicating the screener type
CFM2_4$Screener.Type <- rep("CFM2_4", nrow(CFM2_4))
CFM5_17$Screener.Type <- rep("CFM5_17", nrow(CFM5_17))

# Bind the datasets
Binded.data <- rbind(CFM2_4, CFM5_17)
```
## Part 1.5: (Optional) Manipulating the time of the data

This could be used if we want to reconstruct reports from earlier times. Be very careful with this code- if forgotten that it is in place it will prevent new numbers from being processed by the following code chunks. 

```
# Halt children after this date
Day = '10'
Month = '09'
Year =  '2023'

#Binded.data <- Binded.data %>% 
#  filter(Date_of_Evaluation < paste(Year, Month, Day, sep="-"))

```
## Part 2: Identify incorrect CFM screener used

There is a small possibility that some of the children screened were done so with an incorrect screener. The code below check to see if that is the case. Only those with correct screeners will be saved for further data processing since their data is reliable. We created a function that used if else statements to see if each CFM screener had the age expected range. To do this we implemented `mapply` function in conjunction with `mutate`. 

```
# Correct screener used?
Screener.Test.fun <- function(Age, Screener.Type) {
  
  if(is.na(Age)) {
    return("Age is missing")
    
  }
  
  if(Screener.Type == "CFM2_4") {
    
    if(between(Age,1.8,5)) {
      return("Correct: CFM2-4")
    } else if(Age > 5) {
      return("Incorrect: Should have used CFM5-17")
    } else {
      return("Incorrect: Too young for the study")
    }
    
    
  } else if(Screener.Type == "CFM5_17") {
    
    if(between(Age,4.5,19)) {
      return("Correct: CFM5-17")
    } else if(Age > 19) {
      return("Incorrect: Too old for the study")
      
    } else {
      return("Incorrect: Should have used CFM5-17")
      
    }
  }
  
}

Binded.data <- Binded.data %>%
  mutate(Screener.Test = mapply(Screener.Test.fun, Child_age, Screener.Type))

# Print a data frame with the frequency of screener errors
data.frame(Frequency = cbind(table(Binded.data$Screener.Test)))

# Save the correct screeners 
Correct.Screeners <- Binded.data %>%
  filter(Screener.Test %in% c("Correct: CFM2-4", "Correct: CFM5-17"))

```


## Part 3: Create a dataset without excluded children

We need to match children within households that meet criteria. Thus, children with an excluded label from the previous scripts will not be saved in the object Not.Excluded.Children

```
Not.Excluded.Children <- Correct.Screeners %>%
  filter(Excluded == "No")

```


## Part 4: Identify Households that have at least one match


From the children that do not have an exclusion label, we can nest our data by the HOH_IDs we created in previous scripts. This groups our data by HOH and allows us to run functions within these households. The code below is extracting households that have at least one DD and one non-DD pair. 

```
# Nest the data by HOH_IDs
Not.Excluded.Children.Nested <- Not.Excluded.Children %>%
  group_by(HOH_ID) %>%
  nest()

# Run a function using the map from Purr to see if there are DD and non-DD status
Not.Excluded.Children.Mapped <- Not.Excluded.Children.Nested %>%
  mutate(table = map(.x = data, .f = ~table(.x$KBB_DD_status))) %>%
  mutate(matches = map(.x = table, .f = ~length(.x) == 2))

# Return only the households with matches
HOH.Matches <- Not.Excluded.Children.Mapped[do.call(c,Not.Excluded.Children.Mapped$matches),]
```

## Part 5: Matching potentially biological siblings by age

The code below is pretty difficult to interpret. Essentially, it is taking potentially biological siblings (in reality just children within HOH) and is matching a DD child to a non-DD child while prioritizing those closet in age to each other. All children that were matched are present below. 

```
# Create two lists
matched_names_per_household_DD_small <- list()
matched_names_per_household_noDD_small <- list()

# Match by closest of age
for(i in 1:nrow(HOH.Matches)) {
  
  current_eligible_household <- HOH.Matches$data[[i]]
  dd_df <- current_eligible_household %>% filter(KBB_DD_status == "Yes")
  nodd_df <- current_eligible_household %>% filter(KBB_DD_status == "No")
  
  dd_df <- dd_df %>%
    select(DD_Child = Child_ID,
           Child_age)
  
  
  nodd_df <- nodd_df %>%
    select(nonDD_Child= Child_ID,
           Child_age)
  
  DD_small_matched_names <- list()
  noDD_small_matched_names <- list()
  
  
  if(nrow(nodd_df) < nrow(dd_df)) {
    for (ii in 1:nrow(nodd_df)) {
      # Returns the observation of the DD child that is aged closest to noDD in que
      DD_match <- dd_df[which.min(abs(dd_df$Child_age - nodd_df$Child_age[ii])), ] #needs ii
      DD_match_no_age <- DD_match %>% select(-Child_age)
      
      # Returns the noDD child in que
      noDD_match <- nodd_df[ii,] # needs ii
      noDD_match_no_age <- noDD_match %>% select(-Child_age)
      
      # Convert into one observation
      Final_match <- cbind(noDD_match_no_age,DD_match_no_age)
      noDD_small_matched_names[[ii]] <- Final_match
      
      
      # Remove the DD child chose for matching from the DD pool
      dd_df <- dd_df[-which(dd_df$DD_Child == Final_match$DD_Child), ]
      
    }
  } else if (nrow(nodd_df) >= nrow(dd_df)) {
    for (ii in 1:nrow(dd_df)) {
      ii = 1
      # Returns the observation of the DD child that is aged closest to DD in que
      noDD_match <- nodd_df[which.min(abs(nodd_df$Child_age - dd_df$Child_age[ii])), ] #needs ii
      noDD_match_no_age <- noDD_match %>% select(-Child_age)
      
      # Returns the DD child in que
      DD_match <- dd_df[ii,] # needs ii
      DD_match_no_age <- DD_match %>% select(-Child_age)
      
      # Convert into one observation
      Final_match <- cbind(noDD_match_no_age,DD_match_no_age)
      DD_small_matched_names[[ii]] <- Final_match
      
      
      # Remove the DD child chose for matching from the DD pool
      nodd_df <- nodd_df[-which(nodd_df$nonDD_Child == Final_match$nonDD_Child), ]
      
    }
  }
  
  matched_names_per_household_DD_small[[i]] <- do.call(rbind,DD_small_matched_names)
  matched_names_per_household_noDD_small[[i]] <- do.call(rbind,noDD_small_matched_names) 
  
}

# Bind all of the matched children into one dataset
matched_data <- rbind(do.call(rbind,matched_names_per_household_DD_small),
                      do.call(rbind,matched_names_per_household_noDD_small))

# Convert it into long format
matched_data.long <- matched_data %>%
  pivot_longer(everything(),
               names_to = "DD_Status",
               values_to = "Child_ID")

```

## Part 7 Using the




## Part 8: Saving the data for . 

We need to start making sense of all of our data in order to create reports to share with other researchers. From all of the datasets we created from different preprocessing stages, we can use them for the following purposes.


1) Binded.data = a number that informs on the total number of screened children
2) Incorrect Screener table = a table that indicates the frequency of tester error for the screeners
3) Correct.Screeners = a dataset used for the main reporting of our DD/noDD numbers
4) Excluded Children table = a table of excluded and not excluded children by their DD status
5) HOH_Matches = a number that gives us the total number of HOH that will be asked to be recruited
6) matched_data.long = all children that were able to be matched

```


```
