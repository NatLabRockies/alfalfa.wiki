# Introduction
To use OpenStudio models with Alfalfa, it must be within an [OpenStudio Workflow](https://nrel.github.io/OpenStudio-user-documentation/reference/command_line_interface/#osw-structure) (OSW). If a user just has an OpenStudio Model (OSM), this section will show how a simple OSW can be created that utilizes the user's OSM and one OpenStudio measure (described in detail here) for Alfalfa. If a user already has an OSW, they can integrate the measure described in detail here into their existing workflow.

# Measure Background
This measure modifies an OpenStudio model by creating readable and writeable points in that OpenStudio Model so that Alfalfa can create its `ExternalInterface` objects.  This DOES NOT define how the appropriate tags should be applied to 'type' something. That is TODO.

## Readable Points (Alfalfa Output)
The following steps should be taken in the OpenStudio model in order to expose readable points from simulation to Alfalfa to acquire `ExternalInterface` objects needed for co-simulation, as well as Project Haystack points with tags associated with the readable points:
1.	Create an `Output:Variable` object for the simulation point whose value you wish to read
1.	Set the `Output:Variable` object attributes including name, reporting frequency, and key value as required
1.	Set the `exportToBCVTB` method to true

A ruby measure method for this is as follows:
```ruby
def create_output(model, var, key, name, freq)

  # create reporting output variable
  new_var = OpenStudio::Model::OutputVariable.new(
    var, # from variable dictionary (eplusout.rdd)
    model
  )
  new_var.setName(name)
  new_var.setReportingFrequency(freq) # Detailed, Timestep, Hourly, Daily, Monthly, RunPeriod, Annual
  new_var.setKeyValue(key) # from variable dictionary (eplusout.rdd)
  new_var.setExportToBCVTB(true)

end
```

## Writeable Points (Alfalfa Input)
The following steps should be taken in the OpenStudio model in order to expose writeable points in simulation to Alfalfa in order to acquire `ExternalInterface` objects needed for co-simulation, as well as Project Haystack points and tags associated with the writeable points.
1. Create two (2) `EnergyManagementSystem:GlobalVariable` objects for the simulation actuator point you wish to expose
1. Set the name of the first object (e.g. `Fan_Mass_Flow`)
1. Set the name of the second object the same as the first but include `_Enable` (e.g. `Fan_Mass_Flow_Enable`)
1. Set `exportToBCVTB` method to true for both

A ruby measure method for this is as follows:
```ruby
def create_input(model, name, freq)

  # create global variable
  global_var = OpenStudio::Model::EnergyManagementSystemGlobalVariable.new(
    model,
    name
  )
  global_var.setExportToBCVTB(true)

  # create EMS output variable of global variable
  ems_out_var = OpenStudio::Model::EnergyManagementSystemOutputVariable.new(
    model,
    global_var
  )
  ems_out_var.setName(name + '_EMS_Value')
  ems_out_var.setUpdateFrequency('SystemTimestep')

  # create reporting output variable of EMS output variable of global variable
  global_out_var = OpenStudio::Model::OutputVariable.new(
    ems_out_var.nameString(),
    model
  )
  global_out_var.setName(name + '_Value')
  global_out_var.setReportingFrequency(freq) # Detailed, Timestep, Hourly, Daily, Monthly, RunPeriod, Annual
  global_out_var.setKeyValue('EMS')
  global_out_var.setExportToBCVTB(true)

  # create enable of global variable
  global_var_enable = OpenStudio::Model::EnergyManagementSystemGlobalVariable.new(
    model,
    name + "_Enable"
  )
  global_var_enable.setExportToBCVTB(true)

  # create EMS output variable of enable global variable
  ems_out_var_enable = OpenStudio::Model::EnergyManagementSystemOutputVariable.new(
    model,
    global_var_enable
  )
  ems_out_var_enable.setName(name + '_Enable_EMS_Value')
  ems_out_var_enable.setUpdateFrequency('SystemTimestep')

  # create reporting output variable of EMS output variable of enable global variable
  global_out_var_enable = OpenStudio::Model::OutputVariable.new(
    ems_out_var_enable.nameString(),
    model
  )
  global_out_var_enable.setName(name + '_Enable_Value')
  global_out_var_enable.setReportingFrequency(freq) # Detailed, Timestep, Hourly, Daily, Monthly, RunPeriod, Annual
  global_out_var_enable.setKeyValue('EMS')
  global_out_var_enable.setExportToBCVTB(true)

end
```
The following step should be taken in the OpenStudio model EnergyPlus EMS Programs and Subroutines that reference this writeable point:
- EnergyPlus EMS Programs and Subroutines should reference the `<NAME>_Enable` variable by String name whose Boolean value (True or False) dictates whether or not EnergyPlus should write the value from Alfalfa to the associated EnergyPlus EMS actuator. For example:
```
IF Fan_Mass_Flow_enable == 1
  SET EMS_fanmassflow_actuator = Fan_Mass_Flow
ELSE,
  SET EMS_fanmassflow_actuator = NULL
ENDIF,
```
Where 1 is True and 0 is False.

## Using Python Measures with Alfalfa
If your model includes python measures which have package dependencies you need to tell alfalfa what the dependencies are so that it can install them for your project. To do this you just need to create a [python requirements file](https://pip.pypa.io/en/stable/reference/requirements-file-format/) called `requirements.txt`


Contents of an example requirements.txt (most basic is just the names of each of your packages). 
```
sklearn
pysindy
CoolProp
```
Note: you may be running a different version of python from alfalfa so specifying exact versions of packages may not work properly.

## Putting It All Together
The run method of the measure would then be something like:
```ruby
def run(model, runner, user_arguments)

  # call the parent class method
  super(model, runner, user_arguments)

	# alfalfa outputs
  create_output(
    model,
    "Facility Total Purchased Electricity Energy", # from variable dictionary (eplusout.rdd)
    "Whole Building", # from report data dictionary (eplusout.rdd)
    "MyElectricMeter",
    "Timestep" # Detailed, Timestep, Hourly, Daily, Monthly, RunPeriod, Annual
  )

  # alfalfa inputs
  create_input(
    model,
    "MyInput",
    "Timestep" # Detailed, Timestep, Hourly, Daily, Monthly, RunPeriod, Annual
  )

  return true

end
```

# Setting up an OSW
Alfalfa's OpenStudio support is exclusively through an [OpenStudio Workflow](https://nrel.github.io/OpenStudio-user-documentation/reference/command_line_interface/#osw-structure) (OSW). An OSW can be designed using the OpenStudio application or by correctly defining a directory structure with the necessary components. For those familiar with creating workflows, this is the standard directory structure. It generally takes the form:
- path/to/my_model.osm
- path/to/my_model/workflow.osw
- path/to/my_model/measures/…[insert measure directories]
- path/to/my_model/files/desired_weather_file.epw

An example of the OSW is also provided below, with the steps being the measure described above:
```json
{
  "seed_file" : "myModel.osm",
  "weather_file": "USA_CO_Denver.Intl.AP.725650_TMY3.epw",
  "measure_paths": [
    "./measures/"
  ],
  "file_paths": [
    "./weather/"
  ],
  "run_directory": "./run/",
  "steps" : [
    {
      "measure_dir_name": "alfalfa_measure",
      "name": "Alfalfa Measure",
      "description": "Add variable(s) for Alfalfa",
      "modeler_description": "Add EMS global variable(s) required for Alfalfa"
    }
  ]
}
```
For existing workflows, simply add the measure described above to your measures directory and the step to your OSW (preferably as one of the first measures in the workflow).

# Uploading to Alfalfa
Once the workflow has been setup, the model and its associated files simply need to be zipped together. To do this, select the following:
1. The measure directory containing the measure(s)
 - the measure described above if the user only has an OpenStudio model
 - all the measures (including the measure described above) if the user already has an OpenStudio workflow
1. The weather directory containing the weather file
1. The OpenStudio model (.osm)
1. The OpenStudio workflow (.osw)

Then (typically) right click, and the operating system will provide options for compressing. This zipped (.zip) folder can then be directly uploaded to Alfalfa.