This tutorial will lead you through the process of creating a measure which creates an output that reads the electricity consumption of the heating coils in the model as well as an input which controls the outdoor air drybulb temperature.

### 1. Set up
If you are going to be testing your measure locally it is recommended that you follow the [Alfalfa ruby gem installation instructions](https://github.com/NREL/alfalfa/wiki/How-to-Configure-Measures-for-Use-with-Alfalfa-Ruby-Gem#installing-the-alfalfa-ruby-gem). 

For the purpose of this tutorial a model folder has been prepared, available for download [here](https://github.com/NREL/alfalfa/files/11887524/point_demo.zip). Download the zip file and move it to a folder to work on. You should see within the `measures` folder two folders, for this tutorial we will be working within the `example_ep_measure` folder.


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
The code below is added to generate an Input which can be used to control other parts of the model.

```Ruby
# Create an string for the name of the input variable.
# create_ems_str takes any string and makes it a valid string that can be used in energyplus
input_variable_ems_name = create_ems_str('Example Variable')

# Create an external interface variable which is used as an input
input_variable = create_external_variable(input_variable_ems_name)

# Set the display name to 'Example Variable' this is how we'll find it in the site
input_variable.display_name = 'Example Variable'

# Tell Alfalfa that we want this variable to be exposed
register_input(input_variable)
```

At this point you can repeat step 4. and look at the `report_inputs.json` file to confirm that the input is properly generated. At this point you can write to this point in Alfalfa but you can't read the value of it out of the model. The next step will walk through the process of adding an echo to an input so its value can be interrogated.


### 6. Adding an Echo to an Input
The below code shows how to add an echo to the point we created in step 5. so that we can get the value out of the site.

```Ruby
# Create an output which listens to the value of the input variable
output_variable = create_ems_output_variable('Example Variable Echo', input_variable_ems_name)

# Set the output as the echo of the input.
input_variable.echo = output_variable

# Register the output with Alfalfa
register_output(output_variable)
```

At this point you should be able to run the model, write to the `Example Variable` input and see the value reflected in the `Example Variable` output.