## Cleaning Notes (in-progress)

- Airport trips: link the drive to park-n-fly with the final leg to Sea-Tac airport, but not the flight. 
    - How should we flag the airport trip for air travel? (not working at the airport)
- "Driver" field: make sure to fill in this field for vehicle trips (add validation?). After error flag cleared: check if all vehicle trips have one driver


## Shiny-Fixie

The Shiny-Fixie app collects data edits and executes update query/ stored procedures to update tables in database


### Main features

These are the full list of update queries and stored procedures to go through for each action to update tables in database

1. Edit trip 
    - Data Validation: validate if data edits are accurate, complete, and have consistent data type before executing update query
        - must be positive value: `distance_miles`
        - longitude value (`origin_lng`, `dest_lng`) must be between -180 and 180 inclusive
        - latitude value (`origin_lat`, `dest_lat`) must be between -90 and 90 inclusive
        - arrival time must be later than departure time
        - More validations? ([Issue #30](https://github.com/psrc/shiny-fixie/issues/30))
    - Send update query to database: Identify edited variables and their values to write update queries 
    - Trigger stored procedures: after_edits(recalculate_after_edit, generate_error_flags)

 

2. Add trip (create blank trip, add reverse trip, add return home trip)
    - Identify variables that can be inferred from previous trip record and their values to show in trip editor pane 
    - Same data validation process as Edit trip
    - Send update query to database 
    - Trigger stored procedures: update_tripnum, recalculate_after_edit, generate_error_flags 


3. Dismiss flag 
    - Trigger stored procedures: dismiss_flag(update `psrc_resolved` value, generate_error_flags)

4. Delete trip 
    - Trigger stored procedures: remove_trip, update_tripnum, generate_error_flags 

5. Link Trip
    - Trigger stored procedure: link_trip_via_id (list of recid required) 

6. Unlink Trip
    - unlink trips that were linked in the trip linking process

### Potential improvements

- identify when origin or destination is home/work/school (change map place icon to corresponding locations)
- enter home/work/school coordinates in origin and destination with buttons
- add link to google map from trip table (so that people won't need to go into edit trip all the time)
- additional tab for going through user input values: dest_purpose_other/ mode_specify_other/ other race

[Mike email on 10/17/2025]
The one other feature I’d love to have is more involved—a map to show travel pattern across multiple trips. The design choices involved would be worth having a discussion between the three of us, I think. Some of those would be whether to:
- Feature it on a separate tab, or a pane on the editor tab (if space could be consolidated)
- Display only trips selected by clicking (as prior to linking), or a full day at a time (with control to move between days)
- Only show coordinates, or show trips as arrows
- Use color ramp for earlier -> later, or label with timestamps (or perhaps color plus hover labels)

