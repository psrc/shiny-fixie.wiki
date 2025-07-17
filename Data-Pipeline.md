## Step 1: Rulesy - Programmatic Data cleaning + Prep Trip Table for Shiny-Fixie

Important to make sure we updated every variable in the final dataset (e.g., number of trips per day/person/household, number of complete days) 

- Variables that will be edited in Shiny-Fixie 
- Variables that will be recalculated right after each edit 
- Variables that will be automatically assigned 
- Variables that should not be edited or changed 
- Variables that should be recalculated only after cleaning process is completed (Remove these variables from the editing trip table to avoid confusion)

## Step 2: Shiny-Fixie Trip Record Editor 

Create UI that provides information and activates functions 

 

## Step 3: Combinations of Update Query and Stored Procedures by Action

the steps to go through for each action to update tables in database

### Edit trip 

- Send update query to database: Identify edited variables and their values to write update queries 
- Trigger stored procedures: recalculate_after_edit, generate_error_flags 

 

### Add trip (create blank trip, add reverse trip, add return home trip) 

- Identify variables that can be inferred from previous trip record and their values to show in trip editor pane 
- Send update query to database 
- Trigger stored procedures: update_tripnum, recalculate_after_edit, generate_error_flags 

 

### Dismiss flag 

- Send update query to database: update psrc_resolved to 1 
- Trigger stored procedures: generate_error_flags   

 

### Delete trip 

- Trigger stored procedures: remove_trip, update_tripnum, generate_error_flags 

### Trip linking 

- Trigger stored procedure: link_trip_via_id (list of recid required) 


### Trip unlinking 

- require trace data!

## Step 4: Post Fixie data finalization

- recalculate all derived fields
- weighting