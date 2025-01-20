This module decides whether a zone valve should be on or off, then delegates to **S3** to securely operate the switch(es).    

It is somewhat similar in structure to C3 and R3. 

# State determination
The required zone state is determined as follows, in order of priority: 
1. if the Kill Switch is on: sets to the specified state to Off 
1. if there is a Manual Override in operation: sets to the specified Manual State until the specified override period has expired  
1. if there is an active event in the Calendar: sets to On for the duration of the Event  
1. if none of the above: sets to Off

_Note that a 'Kill switch' directly turns off all zones, i.e. turns off all heating, whereas an Away switch (Away Mode) simply tells all heating to go to a set temperature. Normally when away, a frost setting would be used, so Zones should be left to operate as usual, so that there is heat when required._

# Output to module **S3 Secure Switch Control** 

The **Z3** module 
 - sets the determined required state into the <Zone Valve> Required State helper 
 - signals the change (or revision of circumstances) by putting a timestamp in the <Zone Valve> Required State Changed helper. 

S3 does not respond directly to the change in value of the Required State, but to the change in the Required State Change helper. This facilitates clarity when circumstances change but the outcome (required state) happens to be the same. 

# Input from module **S3 Secure Switch Control** 
The **S3** module identifies a manual change of state when a user changes the setting of the Zone Valve switch by hand or using the Home Assistant dashboard. S3 then: 
 - sets the determined manual state into the <Zone Valve> Manual State helper 
 - signals the change (or revision of circumstances) in the  <Zone Valve> Manual State Change helper. 

Z3 does not respond directly to the change in value of the Manual State, but to the change in the Manual State Change helper. This facilitates clarity when circumstances change but the outcome (manual state) happens to be the same. 

Z3 does not actually allow manual changes in state. 

# Notes on the state determination logic 
Z3 is triggered by any change in the input sensors ... (except Manual State, see above)
1. The Kill Switch overrides everything. When it is turned on, the required state is Off. When it is turned off, the required state is determined by running down the priority list again. 
1. When a Manual Override is first signalled, a warning message is displayed for 5 seconds, then it reverts the setting to what is was before by going back to the top of this list.
1. An 'on' state of the Demand Group makes the state On, and an 'off' state of the Demand Group makes the state Off, 
1. The state Off is used when the Demand Group is unknown or unavailable, i.e. not one of the demand sensors is available (meaning either none of the TRVs is available, or an error has been made in defining the template sensors). 

The 'state' of the Zone Valve is therefore not simple but a kind of pyramid of the above states. Moving to a 'higher' state (one that is higher on the priority list) does not cancel a lower one; they all remain in place until ended by their own criteria. 

Consider, for example the following scenario: 
1. The Zone Valve starts in the 'idle' state, reported as 'Set to Off because there is no heat demand...'
1. A TRV demands heat; the demand group turns on; we move to the state reported as 'Set to On because there is a heat demand'
1. Manual override is operated. We have briefly 'Set manually to xx', but then it will revert to 'Set to On because there is a heat demand'.  
1. The Kill Switch is turned on. The state is 'Set to Off because Kill Switch is on.'     
1. The Kill Switch is turned off. If there is a heat demand, the state will be On, otherwise the Off state will be adopted. 

This is an arbitrary order, but intended to illustrate how the pyramid of states operates - hopefully as you would intuitively expect. The effect of other sequences should now be clear - by all means test it yourself! 
