### Signal Exchange Blocks

Signal exchange blocks allow model parameters to be accessed by external programs which are commonly used in BopTest and Alfalfa. The Buildings Library has both Overwrite and Read blocks for signal exchanges.
They are both located in MBL->Utilities->IO->SingalExchange package. Currently, both models only take Real type as inputs and outputs.

**Overwrite block:** 
The diagram of Overwrite model includes one input signal, one output signal, one Switch block and two additional input signals (activate and uExt) to the switch block. 
![image](https://user-images.githubusercontent.com/89460432/186254187-6666ab1c-6d6e-4f66-a5ad-33021789fb3e.png)

Under default conditions, the overwrite block sets activate to be false. As a result, the signal flow through the Overwrite block will not be impacted at all by the block itself. The output signal y will be the same as the input u. However, when an external program sets the activate signal to be true, the connection between y and u will be overridden. The external program can then set the output via uExt block. As an example, if an Overwrite block is connected between the reading of room temperature and a controller and in default case, the room temperature will be sent to the controller. However, when the external program sets the activate block to be true, it can then sets the room temperature to be arbitrary values as wish, mimicking a hacker hijacked the controller by feeding false room temperature readings.

**Read block:**

The diagram of Read model includes one input signal and one output signal. It enables the reading of a signal by an external program. The model also supports categorizing the input signal according to built-in kPI types. The current built-in type includes air temperature, radiative zone temperature, operative temperature, relative humidity and CO2 concentration. These types help BopTest to automatically output thermal comfort evaluations of the model. Users connect the Read block downstream of the Modelica output and select the corresponding kPI. kPI has been constantly updated from the work at LBL.

![image](https://user-images.githubusercontent.com/89460432/186254788-b57694dc-d821-4e2f-86f0-e4b5b70abb64.png)
