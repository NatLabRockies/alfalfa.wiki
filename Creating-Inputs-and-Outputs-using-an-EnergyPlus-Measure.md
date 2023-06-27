This tutorial will lead you through the process of creating a measure which creates an output that reads the electricity consumption of the heating coils in the model as well as an input which controls the outdoor air drybulb temperature.

### 1. Set up
If you are going to be testing your measure locally it is recommended that you follow the [Alfalfa ruby gem installation instructions](https://github.com/NREL/alfalfa/wiki/Getting-Started-With-Alfalfa-Measures#installing-the-alfalfa-ruby-gem). 

For the purpose of this tutorial a model folder has been prepared, available for download [here](replaceme.com). Download the zip file and move it to a folder to work on. You should see within the `measures` folder two folders, for this tutorial we will be working within the `example_ep_measure` folder.


### 2. Adding Measure to the OSW
In the top level of the `point_demo` folder open the `workflow.osw` file. This file is what Alfalfa reads from when setting up a site. A measure, even if included in the uploaded folder, will not be run unless it is included within the `steps` list below.

Take the step below and copy it into your `workflow.osw`
```JSON
  "steps" : [
    {
      "measure_dir_name" : "example_ep_measure",
      "name" : "Example EnergyPlus Measure",
      "description" : "An Example Measure to act as a starting point for a tutorial",
      "modeler_description" : "An Example Measure to act as a starting point for a tutorial"
    }
  ]
```

### 3. Adding an Output
Open the `measure.rb` file from within the `example_ep_measure` folder and scroll down to the `run(...)` method declaration.

The following code within the `run(...)` method will create an output for each `Coil:Heating:DX:SingleSpeed` in the model which reports the electrical consumption

```Ruby
# Get a list of all of the heating coils in the model of type Coil:Heating:DX:SingleSpeed
heating_coils = workspace.getObjectsByType('Coil:Heating:DX:SingleSpeed'.to_IddObjectType)

# Iterate through each heating coil in the list
heating_coils.each do |heating_coil|
  # Get the name of the component, which is needed to refer to it
  name = heating_coil.name.get

  # Create an output variable which is connected to the 'Heating Coil Electricity Rate' of the heating coil
  heating_electricity = create_output_variable(name, 'Heating Coil Electricity Rate')

  # Set the name that will be displayed in Alfalfa to '<coil_name> Heating Electricity'
  heating_electricity.display_name = "#{name} Heating Electricity"

  # Tell Alfalfa that you would like to the output variable to be exposed. Without this line the output will not show up
  register_output(heating_electricity)
end
```

### 4. Confirming that Points are Being Generated
In order to test that a measure is working properly without uploading to Alfalfa you can run your model as follows. For more information about running locally see [this guide](https://github.com/NREL/alfalfa/wiki/Getting-Started-With-Alfalfa-Measures#running-your-workflow-locally).


It is recommended to run with the `-m` flag to only run the measures.
```
openstudio --gem_path <path_to_gems> run -m
```

If this runs correctly you should find a `report_outputs.json` file within the `*_example_ep_measure` folder in the `run` folder. In this file you should see several entries which look something like the example below.

```JSON
{
    "1f479e1c-d8a4-4120-a1f3-984b672e6500": {
        "id": "1f479e1c-d8a4-4120-a1f3-984b672e6500",
        "component": "Perimeter_ZN_3 ZN HP Htg Coil 20 Clg kBtu/hr 8.0HSPF",
        "variable": "Heating Coil Electricity Rate",
        "display_name": "Perimeter_ZN_3 ZN HP Htg Coil 20 Clg kBtu/hr 8.0HSPF Heating Electricity"
    },
    "b1587d7c-87eb-4607-96cf-e1cb8a31558d": {
        "id": "b1587d7c-87eb-4607-96cf-e1cb8a31558d",
        "component": "Perimeter_ZN_2 ZN HP Htg Coil 17 Clg kBtu/hr 8.0HSPF",
        "variable": "Heating Coil Electricity Rate",
        "display_name": "Perimeter_ZN_2 ZN HP Htg Coil 17 Clg kBtu/hr 8.0HSPF Heating Electricity"
    },
    "3fe14f9a-abb5-4837-8ac4-f806685b1ee6": {
        "id": "3fe14f9a-abb5-4837-8ac4-f806685b1ee6",
        "component": "Perimeter_ZN_4 ZN HP Htg Coil 20 Clg kBtu/hr 8.0HSPF",
        "variable": "Heating Coil Electricity Rate",
        "display_name": "Perimeter_ZN_4 ZN HP Htg Coil 20 Clg kBtu/hr 8.0HSPF Heating Electricity"
    },
    "c9d277c8-d201-4d11-a2f1-76e3dd7d66ce": {
        "id": "c9d277c8-d201-4d11-a2f1-76e3dd7d66ce",
        "component": "Perimeter_ZN_1 ZN HP Htg Coil 23 Clg kBtu/hr 8.0HSPF",
        "variable": "Heating Coil Electricity Rate",
        "display_name": "Perimeter_ZN_1 ZN HP Htg Coil 23 Clg kBtu/hr 8.0HSPF Heating Electricity"
    },
    "0edfb982-9d2c-4c81-b475-228c330fe4aa": {
        "id": "0edfb982-9d2c-4c81-b475-228c330fe4aa",
        "component": "Core_ZN ZN HP Htg Coil 21 Clg kBtu/hr 8.0HSPF",
        "variable": "Heating Coil Electricity Rate",
        "display_name": "Core_ZN ZN HP Htg Coil 21 Clg kBtu/hr 8.0HSPF Heating Electricity"
    }
}
```

If you do not see the file check that the run completed successfully. If the file exists but there are no entries check that you have registered all of your outputs.

### 5. Adding an Input
Beneath the code added to generate an Output we will create an input which allows the outdoor air temperature to be controlled through Alfalfa.

```Ruby
# Find the outdoor air node
outdoor_air_node = workspace.getObjectsByType('OutdoorAir:Node'.to_IddObjectType)[0]

# Get the name of the outdoor air node component
outdoor_air_node_name = outdoor_air_node.name.get

# Create an Actuator 
outdoor_air_temp_actuator_input,_ = create_actuator(create_ems_str("Outdoor Air Temperature"), outdoor_air_node_name, "Outdoor Air System Node", "Drybulb Temperature", true)

outdoor_air_temp_actuator_input.display_name = 'Outdoor Air Temperature'
register_input(outdoor_air_temp_actuator_input)

outdoor_air_temp_actuator_output = create_output_variable(outdoor_air_node_name, 'System Node Temperature')
outdoor_air_temp_actuator_input.echo = outdoor_air_temp_actuator_output

register_output(outdoor_air_temp_actuator_output)
```