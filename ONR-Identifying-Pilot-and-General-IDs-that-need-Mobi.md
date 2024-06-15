sdfsdf


## Part 1: Loading in file names that may need MoBi and those that don't

```
# Load in packages
library(tidyverse)
library(openxlsx)

# Set in working directory
# Load in all of the files in the EEG_DATA folder
setwd("M:/EEG_XDFs_Copy/EEG_DATA")
EEG_files <- list.files()

# Remove any files that have MoBi in the name (These are folders)
EEG_files <- EEG_files[!grepl(pattern = "MoBI", EEG_files)]

# Load in all of the data from the CSV folder 
setwd("M:/EEG_XDFs_Copy/EEG_DATA_CSV_Files")
CSV_files <- list.files()

# Remove the extensions from both file names
may_need_MoBi <- gsub(pattern = ".xdf", "", EEG_files)
have_MoBi <- gsub(pattern = ".txt", "", CSV_files)
```

## Part 2: Identifying file names that do need MoBi

```
# Obtain the files that need MoBi
need_MoBi <- setdiff(may_need_MoBi, have_MoBi)

# Obtain the ID numbers 
IDs <- sub("_.*", "", need_MoBi)
IDs <- as.numeric(IDs)

# Create a data frame with IDs and the file names
data <- data.frame(IDs = IDs,
                   files = need_MoBi)
```

## Part 3: Loading in Pilot ID information

```
# Load in Pilot data information
# Set working directory
setwd("C:/Users/lledesma.TIMES/Documents/ONR/ROTC_Military_IDs")

# Load in the Military IDs
Military.ROTC.IDs <- read.csv("Pilot.sample.csv")$ID
```


## Part 4: Identify which files that need MoBi are Pilot or not

```
# Create a function that lables files from Pilot IDs or General
data <- data %>%
  mutate(status = ifelse(IDs %in% Military.ROTC.IDs,
                         "Pilot",
                         "General"))


# Separate them by Status
Pilot.data <- filter(data, status == "Pilot")
General.data <- filter(data, status == "General")

```

## Part 5: Save the Pilot and General IDs that need MoBi respectively

```
# Set a saving directory
setwd("M:/EEG_XDFs_Copy")


# Save the Pilots IDs that need MoBi
write.xlsx(Pilot.data, "Pilot IDs need MoBi.xlsx")

# Save the general IDs that need MoBi
write.xlsx(General.data, "General IDs need MoBi.xlsx")

```