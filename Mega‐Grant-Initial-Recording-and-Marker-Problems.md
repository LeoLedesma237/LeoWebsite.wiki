
## Part 1

```
# Load in packates
library(tidyverse)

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
all.files <- mutate(all.files, complete.files = ifelse(rowSums(is.na(all.files)) > 0, "No", "Yes"))

# Need binding?
all.files <- all.files %>%
  mutate(need.binding = case_when(
    grepl(pattern = "W2", file.name) ~ "Yes",
    grepl(pattern = "_2", file.name) ~ "Yes",
    grepl(pattern = "\\(2)", file.name) ~ "Yes",
    TRUE ~ "No"
  ))
     
# Create a dataset of complete recordings that do not need binding
complete.no.binding <- all.files %>%
  filter(complete.files == "Yes" & need.binding == "No")
```
