**Signal Exchange Blocks**

Signal exchange blocks allow model parameters to be accessed by external programs which are commonly used in BopTest and Alfalfa. The Buildings Library has both Overwrite and Read blocks for signal exchanges.
They are both located in MBL->Utilities->IO->SingalExchange package. Currently, both models only take Real type as inputs and outputs.

**Overwrite block:** 
The diagram of Overwrite model includes one input signal, one output signal, one Switch block and two additional input signals (activate and uExt) to the switch block. 
![image](https://user-images.githubusercontent.com/89460432/186254187-6666ab1c-6d6e-4f66-a5ad-33021789fb3e.png)
