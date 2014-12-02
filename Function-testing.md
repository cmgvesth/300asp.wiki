Overall [whitepaper](https://github.com/cmgvesth/300asp/wiki/Whitepaper).

The concept of function testing is derived from some of the ideas behind test-driven development. 
The underlying idea is that each function or script has a known behaviour under some assumptions. 
When writing the function the developer already knows what the function is supposed to do with a specific input. 
By hard-coding input and output data examples each function can be tested on the assumed input as well as testing if the output is as expected. 
If the function runs perfectly with he test data and not on the actual data, there is something wrong with the assumptions for the input. 

Each function should have a corresponding test function with hard coded input and output examples. 
Testing the function is a separate stage does not exclude the need to test the output of the function when run on the actual data. It simply highlights that if the function runs on its own data and not the new data, the new data does not full fill the assumptions.  