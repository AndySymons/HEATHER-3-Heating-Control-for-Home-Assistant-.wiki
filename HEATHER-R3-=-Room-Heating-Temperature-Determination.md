This module decides what the Required temperature of the room should be. 

# Temperature determination
The required temperature is determined as follows, in order of priority: 
1. if Away Mode is on: sets to the specified Away temperature until it is turned off 
1. (Optionally) if a door or window is open: sets to the specified Frost Temperature until all doors and windows are closed
1. (Optionally) if the room has been unoccupied for a set length of time: sets to the specified Background Temperature until the room becomes occupied again 
1. if there is a Manual Override in operation: sets to the specified Manual Temperature until the specified override period has expired  
1. is there is an active event in the Calendar: sets as specified in the Calendar Event, for the duration of the Event  
1. if none of the above: sets to the specified Background Temperature

# Output to module **T3 TRV Control** 

The **R3** module 
 - sets the determined required value into the <Room> Required Temperature helper 
 - signals the change (or revision of circumstances) by putting a timestamp in the  <Room> Required Temperature Changed helper. 

T3 does not respond directly to the change in value of the Required Temperature, but to the change in the Required Temperature Change helper. This facilitates clarity when circumstances change but the outcome (required temperature) happens to be the same. 

# Input from module **T3 TRV Control** 
The **T3** module identifies a manual change of temperature when a user changes the setting of the TRV by hand or using the Home Assistant dashboard. T3 then: 
 - sets the determined manual value into the <Room> Manual Temperature helper 
 - signals the change (or revision of circumstances) in the  <Room> Manual Temperature Change helper. 

T3 does not respond directly to the change in value of the Manual Temperature, but to the change in the Manual Temperature Change helper. This facilitates clarity when circumstances change but the outcome (manual temperature) happens to be the same. 

# Notes on the temperature determination logic 
R3 is triggered by any change in the input sensors ... (except Manual temperature, see above)
1. Away Mode overrides everything. When it is turned off, the required temperature is determined by running down the priority list again  
1. If no door or window sensors are used, them the module operates as if they are always shut is 
1. If there is more than one door or window open sensor, and any one of them is open for the specified period (default 3 minutes), then the door or window open state is entered. It is only exited when they are all closed.   
1. If no room occupancy sensor is used, the the module acts as if the room is always occupied.  
1. If there are more than room unoccupancy sensors in use, them any one of them showing 'detected' is taken to mean that the room is occupied. Only if they are all off continuously for the specified period (default 1 hour) is the 'room unoccupied' state entered. It is exited if any one of the occupancy sensors shows 'detected'  
1. When a Manual Override is first signalled, a manual override timer is started with the specified manual override period (default 2 hours). The manual override state remains in force until the timer is cancelled by the user or Away Mode is invoked. When the timer expires the new required temperature is determined by running down the list again.   
1. An active event in the Calendar indicates the temperature for that event, effective from the start to the end of the event. Overlapping events are allowed. In that case, the current event is the one that started latest, until it ends. It will then revert to the previous event if that is still running, otherwise no calendar state. 
1. The specified Background Temperature is used when none of the above apply. 

The 'state' of the Room is therefore not simple but a kind of pyramid of the above states. Moving to a 'higher' state (one that is higher on the priority list) does not cancel a lower one; they all remain in place until ended by their own criteria. 

Consider, for example the following scenario: 
1. A Room starts in the 'idle' state, reported as 'Set to Background temperature xx because there is no calendar event...'
1. A Calendar Event starts. We move to the state reported as 'Set to temperature xx by calendar event Aaa'
1. Another, overlapping, Calendar Event starts. We move to the state reported as 'Temperature set to yy.yC by calendar event Bbb' 
1. Yet another overlapping, Calendar Event starts. We move to the state reported as 'Temperature set to xx.xC by calendar event Ccc' 
1. Calendar event Bbb finishes. Nothing happens because event Ccc started later. 
1. Calendar event Ccc finishes, but event Aaa is still running. We move back to 'Temperature set to xx.xC by calendar event Aaa'. 
1. Manual override is operated. We now have 'Temperature set manually to mm.nC'. 
1. Calendar event Ddd starts. Nothing happens because the manual override has priority.
1. We sense that the room has been unoccupied for an hour. We move to 'Temperature set to Background bb.bC because the room is unoccupied.'
1. The room becomes occupied again. We revert to 'Temperature set manually to mm.nC'. 
1. Someone opens a window. We now have 'Set to Frost Temperature ff.fC because a door or window is open.'
1. Away Mode is invoked. The state is 'Set to Away temperature aa.aC because Away Mode is on.' The timers for manual override, door or window open and unoccupancy are all cancelled.     
1. Away Mode is turned off. If there is a Calendar event active, that will take effect, otherwise the background temperature will be adopted. 

This is an arbitrary order, but intended to illustrate how the pyramid of states operates - hopefully as you would intuitively expect. The effect of other sequences should now be clear - by all means test it yourself! 

   

   
  