### Introduction:
The measures are designed to force equipment such as air conditioners, heat pumps, water heaters and other electric equipment to operate at reduced levels of electricity consumptions when an Alfalfa demand-response signal is received. 

The demand-response signal is sent to the simulation from external programs which can be VTN/VEN devices. Two EnergyPlus EMS global variables are defined to allow the signal exchange: an Enable variable and an Enable Value variable. The Enable variable informs the EnergyPlus whether an overwrite happens or not. If an overwrite happens, the Enable Value variable will carry the value for EnergyPlus to use. If an overwrite does not happen, “null” will be used to inform EnergyPlus to simulate with existing settings.

The latest measures are here: https://github.com/NREL/CCTwin-scripts/tree/esif-demo-01/bldg_models/esif-demo-01/measures

**Measures:**
The measures contain three main methods: collect relevant objects; create EMS actuators and sensors; create EMS program calling manager.
In the collect relevant objects method, do loop is used to loop through EnergyPlus 
space/space_type and get method is used to get schedules of all relevant equipment such as air conditioners and water heaters. 

```ruby
space_types.each do |space_type|
```

In the shed_lights measure, model.getLights returns all instances related to lights in each space. Schedule.get further returns all schedules associated with each light object.

```ruby
model.getLightss.each do |light|
      light_sch = light.schedule.get
      new_schedule = light_sch.clone(model)
      new_schedule = new_schedule.to_Schedule.get
      new_schedule.setName(light_sch.nameString() + '_clone')
      light_schs << light_sch
end
```
In the thermostat_adj measure, `model.getThermostatSetpointDualSetpoints` obtained all dual setpoint thermostat instances. Depending on heating and cooling equipment, `coolingSetpointTemperatureSchedule.get` returns cooling setpoint schedules of each thermostat; `heatingSetpointTemperatureSchedule.get` returns heating setpoint schedules of each thermostat.

```ruby
model.getThermostatSetpointDualSetpoints.each do |thermostat|
        clgPoint_sch = thermostat.coolingSetpointTemperatureSchedule.get 
        htgPoint_sch = thermostat.heatingSetpointTemperatureSchedule.get
```
In the waterheater measure, `model.getWaterHeaterMixeds` returns all instances of mixed type water heaters; `model.getWaterHeaterStratifieds` returns all instances of stratified type water heaters; `model.getWaterHeaterHeatPumps` returns all instances of heat pump water heater and `model.getWaterHeaterHeatPumpWrappedCondensers` get all instances of heat pump water heaters that have wrapped condensers. `setpointTemperatureSchedule` returns water heater’s setpoint schedule for mixed type water heater. `compressorSetpointTemperatureSchedule` returns compressor setpoint schedule of heat pump water heaters and heat pump water heater using wrapped condensers.
`Heater1SetpointTemperatureSchedule` and `heater2SetpointTemperatureschedule` return upper and lower heater setpoint of stratified water heaters.
```ruby
water_heaters = model.getWaterHeaterMixeds + model.getWaterHeaterStratifieds + model.getWaterHeaterHeatPumps + model.getWaterHeaterHeatPumpWrappedCondensers 
```
```ruby
temp_limit_sched = water_heater.setpointTemperatureSchedule.get.to_ScheduleRuleset.get
temp_limit_sched = water_heater.compressorSetpointTemperatureSchedule.to_ScheduleRuleset.get
temp_limit_sched = water_heater.heater1SetpointTemperatureSchedule.to_ScheduleRuleset.get
temp_limit_sched = water_heater.heater2SetpointTemperatureSchedule
```

In the equipment_adj measure, `model.getSpaceTypes/model.getSpaces` returns all space types and space. Do loop is then used to loop through all electricEquipment associated with space/space type. schedule returns all schedules of the electric equipment.
```ruby
plug_objects =  space_type.electricEquipment
```
