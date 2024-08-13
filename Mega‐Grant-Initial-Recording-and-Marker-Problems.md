# Overview

This script is NOT saved on the server. The purpose really is to create the **EEG Raw File Names.xlsx** file. This excel file has information about the status of each resting-state EEG recording such as:

- File Names
- Whether they contain all three needed files (.eeg, .vhdr, .vmrk)
- Whether the needed markers are present ('S 1', 'S 2', 'S 3')
- Whether 'S 2' is present for those that are missing at least one of the markers
- Separate file names by those that have all markers vs those that can be by with only 'S 2'


## Part 1: Identifying complete files (3) present

The code below identifies which IDs contain all three files (.eeg, .vhdr, .vmrk) and need to be binded (aka there is a '_2'). 

```
# Load in packates
library(tidyverse)
library(openxlsx)

# Set working directory
setwd("Y:/STUDY 1/All EEG Files Organized/RAW")

# Load in all .eeg, .vmrk, .vhdr files 
all.eeg <- list.files(pattern = ".eeg")
all.vmrk <- list.files(pattern = ".vmrk")
all.vhdr <- list.files(pattern = ".vhdr")

# Tranforms each into a dataframe
all.eeg.df <- tibble(all.eeg) %>% mutate(file.name = gsub("\\..*", "", all.eeg ))
all.vmrk.df <- tibble(all.vmrk) %>% mutate(file.name = gsub("\\..*", "", all.vmrk ))
all.vhdr.df <- tibble(all.vhdr) %>% mutate(file.name = gsub("\\..*", "", all.vhdr ))
 
# Combine them all
all.files <- all.eeg.df %>%
  full_join(all.vmrk.df, by = "file.name") %>%
  full_join(all.vhdr.df, by = "file.name") %>%
  select(file.name, everything())

# Create a variable indicating all files are present
all.files <- mutate(all.files, complete.files = ifelse(rowSums(is.na(all.files)) > 0, "Missing.Files", "Completed.Files"))

# Need binding?
all.files <- all.files %>%
  mutate(need.binding = case_when(
    grepl(pattern = "W2", file.name) ~ "Need,Binding",
    grepl(pattern = "_2", file.name) ~ "Need,Binding",
    grepl(pattern = "\\(2)", file.name) ~ "Need,Binding",
    TRUE ~ "No.Binding.Needed"
  ))
     
# Create a dataset of complete recordings that do not need binding
all.files <- mutate(all.files, marker.check = case_when(
                    complete.files == "Completed.Files" & need.binding == "No.Binding.Needed" ~ "Yes",
                    TRUE ~ "No"
))


complete.no.binding <- filter(all.files, marker.check == "Yes")
```

## Part 2: Identify the number of markers per file

From the files that had no issues from above (aka completed and do not need binding), we investigated if they have the required number of markers to be split into eyes-open and eyes-closed conditions. 

```
# Load in the .vmrk files of completed datasets
vmrk.files <- complete.no.binding$all.vmrk

# Load them each one by one
marker.list <- list()

for(ii in 1:length(vmrk.files)) {

  data <- read.csv(vmrk.files[[ii]], skip = 11)
  names(data) <- c("rem", "marker", "latency", "rem2", "rem3")
  
  if(nrow(data) == 0) {
    empty.data <- data.frame(rem = NA,
                             marker = NA,
                             latency = NA,
                             rem2 = NA,
                             rem3 = NA)
    
    data= rbind(data, empty.data)
  }
  data$ID <- sub("\\..*", "", vmrk.files[[ii]])
  marker.list[[ii]] <- select(data, ID, marker, latency)

}

# Combine all into one
marker.df <- tibble(do.call(rbind, marker.list))

# Remove the 'R 1' marker
marker.df <- filter(marker.df, marker != "R  1")

# Convert to wide format
marker.df2 <- select(marker.df, -latency)

# What markers are avaiable in the data
table(marker.df2$marker)

# Remove rows with odd makers or that have blanks for markers
marker.df2 <- marker.df2 %>%
  filter(marker != "" & marker != "S 16")

# Remove problematic file name for having two S 1 in the data
marker.df2 <- filter(marker.df2, ID != "47255_RAW")

# Create a row number variable
marker.df2$value <- 1

# Transform the data into wide format 
marker.df2.wide <- 
  pivot_wider(marker.df2, names_from = marker, values_from = value)

# Change the names of the dataset
names(marker.df2.wide) <- c("file.name", "S1", "S2", "S3")

# How many are missing markers?
marker.df2.wide <- mutate(marker.df2.wide, complete.markers = ifelse(rowSums(is.na(marker.df2.wide)) > 0, "No", "Completed.Markers"))

```

## Part 3 Creating a Comprehensive Dataset

```
# Bind this dataset to the other one that did not make the cut for a comprehensive dataset
# Create a status variable, which is the take away descriptor for the row
all.files2 <- all.files %>%
  full_join(marker.df2.wide, by = "file.name")

# Data cleaining with the complete.markers variable
all.files2 <- mutate(all.files2, complete.markers = ifelse(is.na(complete.markers), "-", complete.markers))

# Interpolate marker variable
all.files2 <- all.files2 %>%
  mutate(Status = case_when(
         need.binding == "Need.Binding" ~ "Need.Binding",
         complete.files == "Missing.Files" ~ "Missing.Files",
         is.na(S2) ~ "Missing 'S 2'",
         complete.markers == "Completed.Markers" ~ "Completed.Markers",
         complete.markers == "No" & S2 == 1 ~ "Interpolate.Markers",
         complete.markers == "No" & is.na(S2) ~ "Cant.Interpolate.Markers",
        TRUE ~ "No"
  ))

unique(all.files2$need.binding)

# Print a table to understand this better
data.frame(table(all.files2$Status))
```

## Part 4: Saving this information as an excel

```
# Save this information
setwd("Y:/STUDY 1/All EEG Files Organized/Preprocessed_RAW")

# Save this data for preprocessing
all.files2.completed.markers <- filter(all.files2, Status == "Completed.Markers")
all.files2.interpolated.markers <- filter(all.files2, Status == "Interpolate.Markers")

write.xlsx(list(Complete.Markers = all.files2.completed.markers,
                Has.S2.Marker = all.files2.interpolated.markers),
           file = "EEG Raw File Names.xlsx")
```