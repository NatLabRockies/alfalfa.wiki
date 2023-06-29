## Model Upload
Navigate to [http://localhost](http://localhost/)' for your Alfalfa deployment. You will see a prompt for upload of a model file from your local machine. Note the three tabs in the upper right corner of the home page: Sites, Completed Simulations, and API Docs.
 
![UI_1](https://github.com/NREL/alfalfa/assets/50309384/a9ee588b-0c13-45db-b4c2-839b1feef088)

Select a .zip file containing the model you would like to upload. This file must follow the structure outlined in [Required Structure of OpenStudio Workflow](https://github.com/NREL/alfalfa/wiki/Required-Structure-of-OpenStudio-Workflow) for a successful upload.  A sample directory with a model following this format is available [here](https://github.com/NREL/alfalfa-notebooks/tree/main/twobldgs).

![UI_2](https://github.com/NREL/alfalfa/assets/50309384/b2943ab6-eb3c-4d33-b578-be767630d31c)

## Start Simulation
Once the model is uploaded, it will appear under the "Sites" tab. This grid will display the building name, Site ID associated with the simulation run, the run status, and the current simulation time. Since we have not began the simulation, it will say "Ready".

Select the building you have uploaded, as shown below, and press the "Start Test" button. 

![UI_3](https://github.com/NREL/alfalfa/assets/50309384/f375998f-2048-4d29-b0fc-677242c3f651)

This will open a prompt which allows you to define simulation parameters for this run. Please see [Simulation Clock Advancement Modes](https://github.com/NREL/alfalfa/wiki/Simulation-Clock-Advancement-Modes) for more information on the different clock options. For this tutorial, we will select "Realtime Simulation". 

![UI_4](https://github.com/NREL/alfalfa/assets/50309384/20d21e31-eb81-49f7-b426-f451b7941de7)

Once the simulation has started, the status will switch to "Started" and the current simulation time displayed. For this simulation mode, we should see the clock advance 1 minute for every minute that occurs in real time. 

![UI_5](https://github.com/NREL/alfalfa/assets/50309384/8757efdf-5f6c-47a8-961d-bc623b19ab1c)

## View points and results
At any point in the simulation, all available points can be viewed by clicking the 3 vertical dots on the right side of the building's entry on the "Sites" tab. Clicking the dropdown for a point will display the point ID, the point type, and the current value.

![UI_6](https://github.com/NREL/alfalfa/assets/50309384/f820df94-e18b-4e82-9443-2430b5d3ff1e)

Once the simulation has completed, navigating to the "Completed Simulations" tab will allow you to select that building and download test results. This file will contain various output files, including EnergyPlus simulation results and logs from Alfalfa. 

![UI_7](https://github.com/NREL/alfalfa/assets/50309384/0cd7742f-3a4e-42c3-997a-7562f0ef22fa)


