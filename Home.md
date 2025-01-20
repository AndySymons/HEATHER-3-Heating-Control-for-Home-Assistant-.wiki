# The HEATHER 3 Heating Control User Manual

Most of this Wiki is written as if you are new to HEATHER and as if it is a new system. 
If you are already using the the previous release, HEATHER 2, a.k.a. Heating XYZ, then take a look at the migration notes. 

## Component overview 

HEATHER comprises no fewer than five blueprints, to make automations as follows

### HEATHER R3 = Room Heating Temperature Determination

This module decides what the Required temperature of the room should be, based on, in order of priority: 
 - if Away Mode is on: sets to the specified Away temperature until it is turned off 
 - (Optionally) if a door or window is open: sets to the specified Frost Temperature until all doors and windows are closed
 - (Optionally) if the room has been unoccupied for a set length of time: sets to the specified Background Temperature until the room becomes occupied again 
 - if there is a Manual Override in operation: sets to the specified Manual Temperature until the specified override period has expired  
 - is there is an active event in the Calendar: sets as specified in the Calendar Event, for the duration of the Event  
 - if none of the above: sets to the specified Background Temperature

