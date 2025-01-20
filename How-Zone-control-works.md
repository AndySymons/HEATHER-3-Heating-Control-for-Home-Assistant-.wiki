The purpose of zone control in HEATHER is to turn on a zone valve if one or more TRVs or Thermostats in the zone has as heat demand, and off if none do. 'Heat demand' means simply that the set temperature is higher than the current ambient temperature. Heat is demanded to increase the temperature. 

Zone control works in the following step. The steps are described for one zone -- i.e. those radiators that are fed by the same hot water circuit controlled by one zone valve. Therefore, repeat these for each zone if there are more than one. 
 
1. For each TRV or other type of thermostat there is a "<Room TRV> Heat Demand" template binary sensor in the sub-package YAML file for the room. It has a state of On if the TRV is known and available, and its set temperature is higher than the current ambient temperature. It is off if the TRV is unknown, or unavailable, or its set temperature is lower than or equal to the current ambient temperature. 

2. The heat demand sensors for all the TRVs and Thermostats in the same zone are gathered into a "<Zone> Heat Demand" Binary Sensor Group defined in _binary\_sensors.yaml_. Following the standard Home Assistant group logic, the group is On if at least one sensor is known and available and on. The group is Off if at least one sensor is known and available but none are on. The group is Unknown if at least one sensor is Unknown and available and the rest are either Unknown or Unavailable. The group is Unavailable if all the sensors are Unavailable.   

3. An instance of module **Z3** (an automation based on blueprint Z3) is set up for the zone. It takes the "<Zone> Heat Demand" Binary Sensor Group as its main input, but also provides for an optional Kill Switch. **Z3** sets the "<Zone Valve> Required State" as in the module description.   

3. An instance of module **S3** (an automation based on blueprint S3) is set up for the zone valve switch. It takes the "<Zone Valve> Required State" as its input and sets the actual <Zone Valve> Switch as in the module description. 

