- make sure `trip_id` stays the same throughout data pipeline

## Data Delivery and Prep

- materials: 
    - raw data tables
    - data cleaning codebook

### Processes

1. (Add additional fields, including geometry; create indices)
2. (Determine legitimate home and standard work location)


## Step 1: Rulesy

Rulesy cleans data programmatically, performs trip linking and preps tables for Shiny-Fixie

- complete documentation on Rulesy ([Issue #35](https://github.com/psrc/shiny-fixie/issues/35))

### Processes

1. Prep trip table

    - create a trip table for data cleaning: the table should only include variables relevant to data cleaning
    - development at [Issue #25](https://github.com/psrc/shiny-fixie/issues/25)
    - Processes: [rulesy_setup_triptable.sql](https://github.com/psrc/travel-survey-QC-Clean/blob/main/survey_data_cleaning/rulesy_setup_triptable.sql)

2. Run HHSurvey.recalculate_after_edit

3. (Corrections to purpose)

4. Trip Linking

5. Mode number standardization, including access and egress characterization

6. Harmonize trips where possible

7. Revise travel times for excessive speed trips 

8. Flag inconsistencies for further scrutiny

### Prep Tables for Shiny-Fixie

- save tables as temporal tables
- double check if values in all variables match with codebook (example: -995 in hhmember variables)


## Step 2: Shiny-Fixie App

The Shiny-Fixie app collects data edits and executes update query/ stored procedures to update tables in database


### Combinations of Update Query and Stored Procedures by Action

These are the steps to go through for each action to update tables in database

1. Edit trip 
    - Send update query to database: Identify edited variables and their values to write update queries 
    - Trigger stored procedures: recalculate_after_edit, generate_error_flags 

 

2. Add trip (create blank trip, add reverse trip, add return home trip) 
    - Identify variables that can be inferred from previous trip record and their values to show in trip editor pane 
    - Send update query to database 
    - Trigger stored procedures: update_tripnum, recalculate_after_edit, generate_error_flags 

 

3. Dismiss flag 
    - Trigger stored procedures: dismiss_flag

 

4. Delete trip 
    - Trigger stored procedures: remove_trip, update_tripnum, generate_error_flags 

5. Trip linking 
    - Trigger stored procedure: link_trip_via_id (list of recid required) 

6. Trip unlinking 
    - require trace data!

## Step 4: Post Fixie data finalization

- recalculate all derived fields: make sure we updated every variable in the final dataset (e.g., number of trips per day/person/household, number of complete days) 
- weighting