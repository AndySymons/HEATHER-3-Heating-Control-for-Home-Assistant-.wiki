This module operates a Thermostatic Radiator Valve (TRV) or any kind of Thermostat known to Home Assistant as device class 'climate'. 
For this text a TRV is assumed. 

If sets the TRV to the Required Temperature set by module **R3 = Room Heating Control**.
There will always be one **R3** for a room, but one **T3** for each TRV if there are more than one in the room. Each TRV thus follows its own retry cycles, but aims to be set to the same temperature. 

It is very similar in structure to S3 (secure operation of a switch). 

# Input from module **R3 Room Heating Control**  

The **R3** module 
 - sets the required temperature into the <Room> Required Temperature helper 
 - signals the change (or revision of circumstances) by putting a timestamp in the <Room> Required Temperature Change helper. 

**T3** does not respond directly to the change in value of the Required Temperature, but to the change in the Required Temperature Change helper. This facilitates clarity when circumstances change but the outcome (required temperature) happens to be the same.

# Output to module **R3 Room Heating Control**  
The **T3** module identifies a manual change of temperature when a user changes the setting of the TRV by hand or using the Home Assistant dashboard. T3 then:
 - sets the manual state into the <Room> Manual Temperature helper 
 - signals the change (or revision of circumstances) in the <Room> Manual Temperature Change helper

**R3** does not respond directly to the change in value of the Manual Temperature, but to the change in the Manual Temperature Change helper. This facilitates clarity when circumstances change but the outcome (manual temperature) happens to be the same. 

# Logic

1. When a new required temperature is received, the retry counter is reset and the retry wait and response timers cancelled. The next attempt is therefore the 'first' attempt.   
1. An attempt to operate the TRV is made, and the response timer started for the specified time (default 1 minute). This is logged as the 'First attempt' if the retry counter is 0, the 'nth retry' if the retry counter is 1 to 5, or 'retry n' for numbers above 5, if used (5 is the default maximum but it can be set higher).    
1. Usually the TRV will respond quickly with its change of temperature. If that happens, and the temperature is as expected, the response timer is cancelled and the status is 'Set correctly to xx'.    
1. If the response is NOT as expected (a different temperature), then this is logged, a notification raised, and a retry attempted unless the maximum number of retries has been exceeded (see below) ...
1. If the response timer finishes that means there was no response. This is logged, a notification raised, and a retry attempted unless the maximum number of retries has been exceeded ... 
1. Before a retry is attempted, a check is made whether the maximum number of retries has been exceeded. If so, this is logged, a notification raised, and no further action taken. 
1. Otherwise, to start a retry, the retry counter is incremented and the retry wait timer started. 
1. When the retry wait timer finishes, then a new attempt to operate the TRV is made as at 2 above ... and so on until either the temperature is set correctly, the maximum number of retries is reached, or a new Required Temperature Change is received. 

