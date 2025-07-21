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