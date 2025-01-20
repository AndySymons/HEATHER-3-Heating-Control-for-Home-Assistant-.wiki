This module operates the switch of a switched device (item equipment) such as an immersion heater, according to the Required State set by either C3 (calendar) or Z3 8zone heat demand). 
If signals any manual change in the switch's state as described below. 
 
It is very similar in structure to T3 (secure operation of a TRV). 

# Input from module **C3 Calendar Control** or **Z3 Zone Demand Control**  

The **C3** or **Z3** module 
 - sets the required state into the <Equipment> Required State helper 
 - signals the change (or revision of circumstances) by putting a timestamp in the <Equipment> Required State Change helper. 

S3 does not respond directly to the change in value of the Required State, but to the change in the Required State Change helper. This facilitates clarity when circumstances change but the outcome (required state) happens to be the same.

# Output to module **C3 Calendar Control** or **Z3 Zone Demand Control**  
The **S3** module identifies a manual change of state when a user changes the setting of the equipment switch by hand or using the Home Assistant dashboard. S3 then:
 - sets the manual state into the <Equipment> Manual State helper 
 - signals the change (or revision of circumstances) in the  <Equipment> Manual State Change helper

C3 and Z3 do not respond directly to the change in value of the Manual State, but to the change in the Manual State Change helper. This facilitates clarity when circumstances change but the outcome (manual state) happens to be the same. 

Note that while C3 allow manual override, Z3 does not. It will block the override and set the required state back as it was.  

# Logic

1. When a new required state is received, the retry counter is reset and the retry wait and response timers cancelled. The next attempt is therefore the 'first' attempt.   
1. An attempt to operate the switch is made, and the response timer started for the specified time (default 1 minute). This is logged as the 'First attempt' if the retry counter is 0, the 'nth retry' if the retry counter is 1 to 5, or 'retry n' for numbers above 5, if used (5 is the default maximum but it can be set higher).    
1. Usually the switch will respond quickly with its change of state. If that happens, and the state is as expected, the response timer is cancelled and the state is 'Set correctly to xx'.    
1. If the response is NOT as expected, then this is logged, a notification raised, and a retry attempted unless the maximum number of retries has been exceeded (see below) ...
1. If the response timer finishes that means there was no response. This is logged, a notification raised, and a retry attempted unless the maximum number of retries has been exceeded ... 
1. Before a retry is attempted, a check is made whether the maximum number of retries has been exceeded. If so, this is logged, a notification raised, and no further action taken. 
1. Otherwise, to start a retry, the retry counter is incremented and the retry wait timer started. 
1. When the retry wait timer finishes, then a new attempt to operate the switch is made as at 2 above ... and so on until either the state is set correctly, the maximum number of retries is reached, or a new Required State Change is received. 
 


   
  