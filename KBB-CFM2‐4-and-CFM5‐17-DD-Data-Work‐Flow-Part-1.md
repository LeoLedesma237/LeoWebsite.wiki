# Overview



## Visualizing the WorkFlow

![KBB WorkFlow](https://github.com/LeoLedesma237/LeoWebsite/assets/81386436/17d85482-0269-4662-a27e-35e62e5457b8)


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


## Part 4: Identify HOH with no matches and with at least one match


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

# Return household with at least one potential match 
HOH.Matches <- Not.Excluded.Children.Mapped[do.call(c,Not.Excluded.Children.Mapped$matches),]

# Return households with no matches
HOH.No.Matches <- Not.Excluded.Children.Mapped[!do.call(c,Not.Excluded.Children.Mapped$matches),]

# Unnest bothdatasets so they can be saved as CSVs
HOH.Matches.unnested <- unnest(HOH.Matches, data)
HOH.No.Matches.unnested <- unnest(HOH.No.Matches, data)

# Remove unneeded variables
HOH.Matches.unnested <- select(HOH.Matches.unnested, -c(table, matches))
HOH.No.Matches.unnested <- select(HOH.No.Matches.unnested, -c(table, matches))
```

## Part 5: Save each data respectively (each is mutually exclusive)

```
# Set a save directory


```