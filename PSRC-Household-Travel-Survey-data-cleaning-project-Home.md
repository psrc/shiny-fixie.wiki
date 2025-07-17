# Project Purpose

- create tools to clean consultant delivered Household Travel Survey data 

# Goals

- get the data to a certain level of quality for PSRC analysis and modeling purposes 

# Scope of work

## Assessment of data quality 

- develop metrics (number of error flags, NAs) to assess if the data needs cleaning, how much cleaner the data is after each process 
 

## Rulesy 

- a set of scripts in SQL for automatic data cleaning process, identifying error flags and generating tables ready for Shiny-Fixie (manual data cleaning)
 

## Shiny-Fixie 

Shiny-Fixie includes
- a shiny app designed for manual data cleaning
- a set of [stored procedures](https://github.com/psrc/travel-survey-QC-Clean/tree/main/survey_data_cleaning) that update tables in database

 
## Data cleaning tracker

- temporal data tables in `hhts_cleaning_temporal` database that tracks all data edits (includes all data edits and when the edits are made, but not who made the edits)


