### Introduction:
The measures are designed to force equipment such as air conditioners, heat pumps, water heaters and other electric equipment to operate at reduced levels of electricity consumptions when an Alfalfa demand-response signal is received. 

The demand-response signal is sent to the simulation from external programs which can be VTN/VEN devices. Two EnergyPlus EMS global variables are defined to allow the signal exchange: an Enable variable and an Enable Value variable. The Enable variable informs the EnergyPlus whether an overwrite happens or not. If an overwrite happens, the Enable Value variable will carry the value for EnergyPlus to use. If an overwrite does not happen, “null” will be used to inform EnergyPlus to simulate with existing settings.

The latest measures are here: https://github.com/NREL/CCTwin-scripts/tree/esif-demo-01/bldg_models/esif-demo-01/measures
