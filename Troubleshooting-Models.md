## Common Issues With EnergyPlus Models

### Uploaded model never shows up
This can occur when the uploaded model is malformed, this causes the job to exit before a site entry is created (This is a known issue and will be fixed in upcoming releases).

### Site Errors on start

This can be a result of several possible issues. Below are some common ones.

#### 1. Missing Python dependencies
If you see an error which looks similar to this you need to add you python requirements to your model. Instruction for doing so can be found [here](https://github.com/NREL/alfalfa/wiki/OpenStudio-Model-Setup#using-python-measures-with-alfalfa).
```
   ** Severe  ** Failed to import module "simple_plugin"
   **   ~~~   ** Python error description follows: 
   **   ~~~   ** ModuleNotFoundError("No module named 'sklearn'")
```