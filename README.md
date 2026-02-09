# -automotive-quality-analysis--sanjeev
Automotive quality Inspection Data Analysis Capstone Project 
   library(tidyverse)

# Load Data
data <- read.csv("data/quality_data.csv")

# Cleaning
data_clean <- data %>%
  drop_na()

# Defect Count by Part
defect_summary <- data_clean %>%
  group_by(Part.Type) %>%
  summarise(Total_Defects = sum(Defect.Count))

print(defect_summary)

# Rejection Rate by Line
line_rejection <- data_clean %>%
  group_by(Production.Line) %>%
  summarise(Rejection = mean(Rejection.Rate))

print(line_rejection)

# Visualization
ggplot(defect_summary, aes(x=Part.Type, y=Total_Defects)) +
  geom_bar(stat="identity") +
  theme_minimal() +
  labs(title="Defect Count by Part Type", x="Part Type", y="Total Defects")

ggplot(line_rejection, aes(x=Production.Line, y=Rejection)) +
  geom_col(fill="steelblue") +
  theme_minimal() +
  labs(title="Average Rejection Rate by Production Line", x="Production Line", y="Rejection Rate")
# Automotive Quality Inspection Analysis

## Tools Used
R, tidyverse, ggplot2, Excel

## Project Goal
Analyze defect patterns in automotive manufacturing lines and provide actionable insights.

## Insights
- Line 2 has the highest average rejection
- Door Panels show maximum defects
