Overall [whitepaper](https://github.com/cmgvesth/300asp/wiki/Whitepaper).

Handling errors in code can mean many things and the importance of different error handles depend on the individual project. 
Having said that, some error handling is always useful.
Verifying the format of inputs is crucial to a proper data manipulation code. 
These verifications are mostly about checking the assumptions you already have about the data.
- You expect the input to be a file, python has modules for this so that is easy enough. 
- You expect the file to be a FASTA, TAB or other format - these sort of check are a little more tricky and we will make reusable functions for this. 
- You expect some of the fields in the data to be DNA sequences and other to be numbers - again, this is something that will have to be checked for a lot of codes and we should make reusable functions for this.

When checking for errors decide what is to be considered a fatal error. Such problems could be s DNA sequence where a amino acid sequence is mandatory. Warnings are non fatal errors, such as ambiguous bases in DNA like `N`. When the program encounters a fatal error, use `sys.exit("# ERROR: error message")` to kill the script. Do not let the code try to fix the data, handling problems like that will mask possible problems with the data usually arising when the assumptions about the data do not hold.  
