- make sure `trip_id` stays the same throughout data pipeline

## Data Delivery and Prep

- materials: 
    - raw data tables
    - data cleaning codebook

## Step 1: Rulesy

Rulesy cleans data programmatically, performs trip linking and preps tables for Shiny-Fixie

- complete documentation on Rulesy ([Issue #35](https://github.com/psrc/shiny-fixie/issues/35))

### Processes

1. Prep trip table

    - create a trip table for data cleaning: the table should only include variables relevant to data cleaning
    - development at [Issue #25](https://github.com/psrc/shiny-fixie/issues/25)
    - Processes: [rulesy_setup_triptable.sql](https://github.com/psrc/travel-survey-QC-Clean/blob/main/survey_data_cleaning/rulesy_setup_triptable.sql)
        - (Add additional fields, including geometry; create indices)
        - (Determine legitimate home and standard work location)

2. Procedure to recalculate derived fields (This is used both in Rulesy and Fixie.) 

    - Run HHSurvey.recalculate_after_edit

3. Data Corrections

    - Revise travelers count to reflect passengers
    - Classify origin purpose when ‘other’ or missing
    - Classify destination purposes

4. [Trip Linking](https://github.com/psrc/shiny-fixie/wiki/Trip-Linking)

5. Mode number standardization, including access and egress characterization

    - Eliminate repeated values for modes, transit_systems, and transit_lines 
    - Characterize access and egress trips, separately for 1) transit trips and 2) auto trips.  (Bike/Ped trips have no access/egress) 
    - Remove access/egress modes from 1) transit and 2) auto trip strings--not only at the ends, but also the middle. 
    - Split the concatenated field into separate mode fields (same for transit systems & transit lines) 

6. Harmonize trips where possible

    - add trips for non-reporting cotravelers 
    - missing trips between destinations 
    - remove duplicates 
    - Recode driver flag when mistakenly applied to passengers and a hh driver is present 
    - Recode work purpose when mistakenly applied to passengers and a hh worker is present 
    - Add trips where destinations are more than 500m distant 

7. Revise travel times for excessive speed trips 

    - Adjust (preferentially departure, but also arrival if necessary) using results from Bing Travel Matrix API 
    - Mode changed from non-vehicular to vehicular if travel window is too narrow and vehicular time approximates reported time 

8. Flag inconsistencies for further scrutiny

### Prep Tables for Shiny-Fixie

- save tables as temporal tables
- double check if values in all variables match with codebook (example: -995 in hhmember variables)


## Step 2: Shiny-Fixie App

The Shiny-Fixie app collects data edits and executes update query/ stored procedures to update tables in database


### Main features

These are the full list of update queries and stored procedures to go through for each action to update tables in database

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