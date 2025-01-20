The way modules are split up in HEATHER relies on pairs of modules reliably communicating with each other the Required Temperature or State and a Manual Temperature or State. 

## Communication Channels 

Each communication 'channel' consists of two helpers 
* The value to be transmitted (Required or Manual Temperature or State) -- an input_number or input_boolean helper 
* A corresponding timestamp -- a datetime helper 

The timestamp value is always set to the time and date now. The value is not important (though helpful for debugging); the point is that it a unique value, so guaranteed to change whenever it is set. The value (input_number or input_boolean helper), however, is not guaranteed to change because circumstances might change but still lead to the same value. Triggering by using a change in the timestamp is a way of saying 'take a fresh look at this value, even if it is the same as before'. 

## Use of the communication channels 

In the HEATHER architecture a higher level module R3, C3, or Z3 send the Required Temperature or State to the corresponding lower level module. The lower level module sends the Manual Temperature or State to the corresponding higher level module. 

Thus 
- module **R3** sends the _Required Temperature_ to one or more corresponding **T3** modules  
  - each **T3** module sends the _Manual Temperature_ to the corresponding **R3** module
- module **C3** sends the _Required State_ to one or more corresponding equipment **S3** modules  
  - each equipment **S3** module sends the _Manual State_ to the corresponding **C3** module 
- module **Z3** sends the _Required State_ to one or more corresponding zone switch **S3** modules  
  - each zone switch **S3** module sends the _Manual State_ to the corresponding **Z3** module (though it is not used in this case) 

The correspondences are established simply by the use of the same helpers, as illustrated by the following... 

## Example 1 - A Room 
For example if there is room "Living Room" with three TRVs then the **R3** module and three **T3** modules will all use the same helpers, called something like:
- Living Room Heating Required Temperature (input_number)
- Living Room Heating Required Temperature Change (datetime)
- Living Room Heating Manual Temperature (input_number)
- Living Room Heating Manual Temperature Change (datetime)

The one **R3** module will use one Calendar, and one set of door and window sensors and occupancy sensors. 
Each **T3** module, while using the same Required and Manual Temperature helpers will have separate helpers for (say):
- Living Room North 
  - Living Room North TRV response timer (timer) 
  - Living Room North TRV retry counter (counter) 
  - Living Room North TRV retry wait timer (timer) 
  - Living Room North TRV status text (input_text) 
- Living Room East 
  - Living Room East TRV response timer (timer) 
  - Living Room East TRV retry counter (counter) 
  - Living Room East TRV retry wait timer (timer) 
  - Living Room East TRV status text (input_text) 
- Living Room South 
  - Living Room South TRV response timer (timer) 
  - Living Room South TRV retry counter (counter) 
  - Living Room South TRV retry wait timer (timer) 
  - Living Room South TRV status text (input_text) 

See the module descriptions for more details of the helpers and other blueprint inputs 


## Example 2 - An Immersion Heater 

If there is switched device called "Immersion Heater" with just one switch then a **C3** module and one **S3** module will communicate through helpers, called something like 
- Immersion Heater Required State (input_boolean)
- Immersion Heater Required State Change (datetime)
- Immersion Heater Manual State (input_boolean)
- Immersion Heater Manual State Change (datetime)

The **C3** module will use one Calendar "Immersion Heater Schedule".

The **S3** module, while using the same Required and Manual State helpers will have additional helpers for the Immersion Heater Switch, called something like
- Immersion Heater Switch 
  - Immersion Heater Switch response timer (timer) 
  - Immersion Heater Switch retry counter (counter) 
  - Immersion Heater Switch retry wait timer (timer) 
  - Immersion Heater Switch status text (input_text)

See the module descriptions for more details of the helpers and other blueprint inputs 

## Example 3 - A Zone Control Valve

If there is zone control valve called "Ground Floor" with just one switch then a **Z3** module and one **S3** module will communicate through helpers, called something like 
- Ground Floor Required State (input_boolean)
- Ground Floor Required State Change (datetime)
- Ground Floor Manual State (input_boolean)
- Ground Floor Manual State Change (datetime)

The **Z3** module will use one Heat Demand Binary Group "Ground Floor Heat Demand".
See the separate page on how heat demand works.  

The **S3** module, while using the same Required and Manual State helpers will have additional helpers for the zone valve switch, called something like
- Ground Floor Zone Valve Switch 
  - Ground Floor Zone Valve Switch response timer (timer) 
  - Ground Floor Zone Valve Switch retry counter (counter) 
  - Ground Floor Zone Valve Switch retry wait timer (timer) 
  - Ground Floor Zone Valve Switch status text (input_text)

See the module descriptions for more details of the helpers and other blueprint inputs 
