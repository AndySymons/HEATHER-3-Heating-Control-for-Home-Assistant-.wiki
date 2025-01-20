This module decides whether the equipment should be on or off. 
It is very similar in structure to R3. 

# State determination
The required state is determined as follows, in order of priority: 
1. if Away Mode is on: sets to the specified state to Off 
1. if there is a Manual Override in operation: sets to the specified Manual State until the specified override period has expired  
1. if there is an active event in the Calendar: sets to On for the duration of the Event  
1. if none of the above: sets to Off

# Output to module **S3 Secure Switch Control** 

The **C3** module 
 - sets the determined required state into the <Equipment> Required State helper 
 - signals the change (or revision of circumstances) by putting a timestamp in the <Equipment> Required State Changed helper. 

S3 does not respond directly to the change in value of the Required State, but to the change in the Required State Change helper. This facilitates clarity when circumstances change but the outcome (required state) happens to be the same. 

# Input from module **S3 Secure Switch Control** 
The **S3** module identifies a manual change of state when a user changes the setting of the equipment switch by hand or using the Home Assistant dashboard. S3 then: 
 - sets the determined manual state into the <Equipment> Manual State helper 
 - signals the change (or revision of circumstances) in the  <Equipment> Manual State Change helper. 

C3 does not respond directly to the change in value of the Manual State, but to the change in the Manual State Change helper. This facilitates clarity when circumstances change but the outcome (manual state) happens to be the same. 

# Notes on the state determination logic 
C3 is triggered by any change in the input sensors ... (except Manual State, see above)
1. Away Mode overrides everything. When it is turned on, the required state is Off. When it is turned off, the required state is determined by running down the priority list again. 
1. When a Manual Override is first signalled, a manual override timer is started with the specified manual override period (default 2 hours). The manual override state remains in force until the timer is cancelled by the user or Away Mode is invoked. When the timer expires the new required state is determined by running down the list again.
1. An active event in the Calendar makes the state On, effective from the start to the end of the event. Overlapping events are allowed. In that case, the current event is the one that started latest, until it ends. It will then revert to the previous event if that is still running, otherwise no calendar state. 
1. The state Off is used when none of the above apply. 

The 'state' of the Equipment is therefore not simple but a kind of pyramid of the above states. Moving to a 'higher' state (one that is higher on the priority list) does not cancel a lower one; they all remain in place until ended by their own criteria. 

Consider, for example the following scenario: 
1. The Equipment starts in the 'idle' state, reported as 'Set to Off because there is no calendar event...'
1. A Calendar Event starts. We move to the state reported as 'Set to On by calendar event Aaa'
1. Another, overlapping, Calendar Event starts. We move to the state reported as 'State set to On by calendar event Bbb' 
1. Yet another overlapping, Calendar Event starts. We move to the state reported as 'State set to On by calendar event Ccc' 
1. Calendar event Bbb finishes. Nothing happens because event Ccc started later. 
1. Calendar event Ccc finishes, but event Aaa is still running. We move back to 'State set to On by calendar event Aaa'. 
1. Manual override is operated. We now have 'Temperature set manually to On'. 
1. Calendar event Ddd starts. Nothing happens because the manual override has priority.
1. Away Mode is invoked. The state is 'Set to Off because Away Mode is on.' The timer for manual override is cancelled.     
1. Away Mode is turned off. If there is a Calendar event active, the state will be On, otherwise the Off state will be adopted. 

This is an arbitrary order, but intended to illustrate how the pyramid of states operates - hopefully as you would intuitively expect. The effect of other sequences should now be clear - by all means test it yourself! 

   

   
  