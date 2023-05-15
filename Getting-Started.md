
# Overview
## What is Alfalfa?

Alfalfa is an open source web application forged in the melting pot of Building Energy Modeling (BEM), Building Controls, and Software Engineering domain expertise.​ Alfalfa transforms a Building Energy Models (BEMs) into virtual buildings by providing industry standard building control interfaces for interacting with models as they run.​  From a software engineering perspective, Alfalfa leverages widely adopted open source products and is architected according to best practices for a robust, modular, and scalable architecture.

The main goals of Alfalfa include the following:
1.	Provide an industry-standard API for co-simulation through which an OpenStudio/EnergyPlus, Spawn, or Modelica model can be interacted with.  Alfalfa supports upload of osw, fmu, or zip (a zipped-up version of the OpenStudio workflow directory structure) files.
2.	Support large-scale parallel building simulation using commodity cloud computing resources such as AWS.
3.	Provide a RESTful interface for uploading, starting, and stopping simulation(s), as well as a simple user interface for these tasks.

## Why use Alfalfa?

### Consolidation
Alfalfa handles all the details for running energy models with a variety of engines, including IO to the running model.  These implementation details are obscure, time consuming, and error prone when tackled on a project-by-project basis. ​Similarly, Alfalfa handles the details of implementing industry standard control interfaces.  The modular architecture allows you to pick and choose the right engine and interface for your application.  

Need something new? Consider contributing to the project instead of re-inventing to stand something up end-to-end for your application.

### Abstraction
For project workflows that leverage Alfalfa, the entire model, including modeling engine, can be swapped out without affecting other components in the workflow. Replacing an OpenStudio model with a Modelica-generated FMU is as simple as uploading a different file.

# Getting Started
## Getting an Alfalfa Instance
Alfalfa is a web service that must be deployed onto a server before models can be uploaded and interacted with. 
### Internal NREL Users
There are existing Alfalfa instances available to you if this supports your use case. Please refer to the CBRI user guide or contact Anya Petersen(anya.petersen@nrel.gov) or Tobias Shapinsky(tobias.shapinsky@nrel.gov) for access instructions.

### External Users
If you do not have access to an existing Alfalfa instance, or require a standalone deployment for your use case, refer to the [deployment guide](https://github.com/NREL/alfalfa/wiki/Deployment) for instructions to deploy via docker-compose, Docker Swarm, or Kubernetes.

## Running your first model
Once you have a properly configured simulation model, you are ready to upload this model to an alfalfa server and interactively run simulations. Refer to [[Uploading and Running a Model (UI)]] for a an overview of uploading and running model with the UI and refer to [[Uploading-and-Running-a-Model-with-Python]] for an overview of interacting with models with alfalfa-client.

# Documentation Overview
This documentation is organized according to the Diataxis framwork (CITE), which is separated into Tutorials, How-to Guides, Reference Articles, and Topic articles. All document pages are grouped accordingly in the wiki sidebar. 

The sections below will describe a general workflow for using Alfalfa, and link to relevant documentation for these steps.

# Next Steps
## Alfalfa Workflow
Though Alfalfa can support a variety of deployment architectures and use cases, a majority of projects using Alfalfa will generally follow the following workflow:  
1. Configure a model 
2. Run and interact with your model
3. Acess simulation results
## Configure Your Models

### Model Setup
If you do not already have a model configured for use with Alfalfa, several steps must be taken in order to enable OpenStudio/EnergyPlus, Spawn, or Modelica models to interact with Alfalfa. 
Refer to the following how-to guides for each simulation engine: 

[OpenStudio Model Setup](https://github.com/NREL/alfalfa/wiki/OpenStudio-Model-Setup)

[Modelica Model Setup](https://github.com/NREL/alfalfa/wiki/Modelica-Model-Setup)

A simple OpenStudio example file is available is available [here](https://github.com/NREL/alfalfa-notebooks/tree/main/twobldgs) which is pre-configured for upload to Alfalfa and can be used for testing purposes.

### Choosing a Simulation Engine
For new users, OpenStudio models are the most straightforward to set up and there are a variety of pre-built reference models available that may be configured for use with alfalfa, including the [Prototype Building Models](https://www.energycodes.gov/prototype-building-models) maintained by PNNL. 

However, there are some limitations in regards to controls modeling with OpenStudio models. Therefore it is important to understand these limitations, as described in the [Running Experiments guide](https://github.com/NREL/alfalfa/wiki/Running-Experiments). If advanced controls analysis is required, it may be necessary to utilize a different simulation engine, such as Modelica. 


## Interact with Your Models
Once you have a properly configured simulation model, you are ready to upload this model to an alfalfa server and interactively run simulations. 
Alfalfa servers can be interacted with in 3 ways: 
1. Alfalfa GUI
2. alfalfa-client
3. Alfalfa API

All three of these methods enable you to upload models and step through the simulations in real time, at a specified timescale, or via an external call. Refer to "[Stepping Through Simulations](https://github.com/NREL/alfalfa/wiki/Running-Experiments#stepping-through-simulations)" for a detailed description of these three ways of stepping through a model. 

### Alfalfa GUI
The Alfalfa GUI is available at the URL of your alfalfa server ('[http://localhost](http://localhost/)' by default). This is the simplest way to quickly upload model and run a simulation. However, the GUI does not have functionality to change input points, so typically the best way to do so is through `alfalfa-client`.

Refer to the "Uploading and Running a Model with Alfalfa GUI" (TODO) tutorial to get started. 

### alfalfa-client
The `alfalfa-client` is available as a python package (github repo available [here](https://github.com/NREL/alfalfa-client)). This package has built-in functionality to step through a model, change input points, access simulation outputs, among others. Code documentation detailing all functionality is available [here](https://nrel.github.io/alfalfa-client/). 

A getting started tutorial detailing the process of uploading and interacting with a model is available at "[Uploading and Running a Model with Python](https://github.com/NREL/alfalfa/wiki/Uploading-and-Running-a-Model-with-Python)".

### Alfalfa API
Alfalfa also enables interaction over a REST API. API documentation is available at 
[http://localhost/docs](http://localhost/docs).

## Access Simulation Results
TODO


## Troubleshooting

Several common issues  are outlined in the guide [Troubleshooting Models](https://github.com/NREL/alfalfa/wiki/Troubleshooting-Models). If your issue is not described here, or if you encounter any bugs, please [submit an issue](https://github.com/NREL/alfalfa/issues) on github.
