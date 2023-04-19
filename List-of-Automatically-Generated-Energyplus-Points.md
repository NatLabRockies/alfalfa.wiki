## Zone Points
| Display Name Format | Key Type | Variable Type | Measure Type |
|---|---|---|--|
| `<zone> Air Temperature` | `Zone` | `Zone Mean Air Temperature` | E+ |
| `<zone> Humidity` | `Zone` | `Zone Air Relative Humidity` | E+ |
| `<zone> Temperature Setpoint` | `ZoneHVAC:EquipmentConnections > Zone Air Node` | `System Node Setpoint` | E+ |

## Loop Points
| Display Name Format | Key Type | Variable Type | Measure Type |
|---|---|---|--|
| `<loop> Discharge Air Temp Sensor` | `AirLoopHVAC.supplyOutletNode` | `System Node Temperature` | OS |
| `<loop> Discharge Air Flow Sensor` | `AirLoopHVAC.supplyOutletNode` | `System Node Mass Flow Rate` | OS |
| `<loop> Mixed Air Temp Sensor` | `Mixed Air Node` | `System Node Temperature` | OS |
| `<loop> Mixed Air Flow Sensor` | `Mixed Air Node` | `System Node Mass Flow Rate` | OS |
| `<loop> Outdoor Air Temp Sensor` | `Outdoor Air Node` | `System Node Temperature` | OS |
| `<loop> Outdoor Air Flow Sensor` | `Outdoor Air Node` | `System Node Mass Flow Rate` | OS |
| `<loop> Return Air Temp Sensor` | `Return Air Node` | `System Node Temperature` | OS |
| `<loop> Return Air Flow Sensor` | `Return Air Node` | `System Node Mass Flow Rate` | OS |
| `<loop> Exhaust Air Temp Sensor` | `Relief Air Node` | `System Node Temperature` | OS |
| `<loop> Exhaust Air Flow Sensor` | `Relief Air Node` | `System Node Mass Flow Rate` | OS |
| `<loop> Outside Air Damper Sensor` | `Relief Air Node` | `Air System Outdoor Air Flow Fraction` | OS |

| Display Name Format | Actuator Type | Control Type | Measure Type |
|---|---|---|--|
| `<loop>_Outside_Air_Damper_CMD>` | `Controller Outdoor Air` | `Air Mass Flow Rate` | OS |
| Note: Air damper cmd is normalized to percentage control |


## Site Points

| Display Name Format | Meter | Measure Type |
|---|---|--|
| `Whole Building Electricity` | `Electricity:Facility` | E+ |

## Schedule Points
| Display Name Format | Actuator Type | Control Type | Measure Type |
|---|---|---|--|
| `<schedule>` | `Schedule:Compact`, `Schedule:Day:Interval`, and `Schedule:Year` | `Schedule Value` | `E+` |

## 