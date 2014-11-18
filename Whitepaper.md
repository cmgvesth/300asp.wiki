# Introduction
This is the whitepaper manual for the 300asp project.
The document includes information on how to write code for the project.

## Share Early, Share Often!
The 300asp project is both a biological and coding project but the main forcus is on the biological nowledge. 
For this reason, coding should not be in the way and all initiatives must be towards making coding easier and more efficient.
A great way to ensure this is to get help on the project you are working on.
Getting help on your code is mush easier when common structures are standerdized. 
Allowing people to look at your code early on also makes it easierf or people to help and understand your line of thought. 
This will allow you to catch oversights and common mistakes earl in the process and save you time in the long run. 

"But, my code's not ready!"
Oh, please. Think of it like this: software development is like a conversation. The conversation has to start somehow. Here's what you can do right now: create a new project, explaining your idea, commit your new code and push it to GitHub. Now, the conversation has already started, and people have a way to discuss your idea in a meaningful way based on your description and code. Before you know it, you'll be improving your code and idea, all because you put it out there and made it available for review early. Sounds like fun, doesn't it? That's because it is fun. Come, join the conversation!

Happy coding, and please ask for help if you find you need it! We are a community of developers, and we love to help.

The following document include instructions on:
- variable and file naming
- commandline arguments
- commenting style and frequency
- script progress statements
- error handling
- function testing

## Variable and file naming
All programs must use functionally meaningful variable names, names like `i` and `x` may be used as counters if the counting loop spans less than 10 lines of code (not comments). Otherwise counters must be named to reflect what they are counting, for example `seq_counter` or `total_seq_counter`.
Variable names may include underscores `seq_counter` or "camel" letters `seqCounter`.

Naming of scripts and files should reflect the use of the file. The word `utils` is reserved for python functions of generic use. This includes argument parsers, format checkers and so on. It will be a joined effort to make sure these parsers are up to data and use descriptive function names as well as comments. 

## Commandline arguments 

All scripts must take input as commandlline arguments. 
It is not allowed to use input redirected from the commandline.

```
Approved format:
$ program.py -a input.file -o value -b cutoff

Disapproved format:
$ program.py < input.file
```

For this project we will be using the module `argparse` with some slight customization. A special formatter and argument parser has been constructed to help wrap help text and display help information when no commandline argument is used or when a required argument is not used. These functions are not part of the standard argparse. The custom classes can be found in utilsArgparse.py (https://github.com/cmgvesth/300asp/blob/master/db_mysql/utilsArgparse.py)

Custom CustomArgumentParser and SmartFormatter: Classes for custom argument parser.
To include these in code import using the following:
```from utilsArgparse import *```
To use the custom parser create argument parser as follows:
```
parser = CustomArgumentParser(
	formatter_class=SmartFormatter, 
	description="Load data into local mysql database", 
	usage='%(prog)s -filetype filetype -action action -source filename\n')
```

To make use of the SmartFormatter add a "R|" to the beginning of the help text for each argument:
```
parser.add_argument('-action' , "-a", required=True, default = "test", choices=['load', 'test'],
					help='R|Test or test and load data\n'
					"-test\t: Read files and verify formats\n"
					"-load\t: Read files and verify formats followed by storing data in MySQL tables\n")
```


## Commenting style and frequency

All scripts must have in-line comments.
All scripts must have an initial comment section describing the use of the program, input and output format examples. 
Comments may not be written at the end of code lines.
In line comments should be followed by a tail of dash characters for increased visibility.
Primary sections of the code should be marked with character lines (-).
Functions should be marked with character lines (#).
For sections of codes or loops, multi-line comments should be put at the beginning of the code to explain the general function of the code. 
Add comments for TO DO items. 

```
Approved format:
#!/usr/bin/python

#------------------------------------------------------------------
# Imports -> this is a primary sections comment
#------------------------------------------------------------------

#######################################################################
# Fetch or create organism _id, auto increment - this block marks the beginning of a function -> this is a function comment
#######################################################################

# Unzip file and store in list ------------------------------------ -> this is an inline comment
records = gzip_fasta_file(filepath) 

# Read GO accession numbers  ------------------------------------ -> this is a code block comment
# Move 'j' backward because of break
while(i<j):
	if(segments[j] != "|"):
		acc_list.append(segments[j])
		if(segments[j-1] != "|"):
			break
	j-= 1
j -= 1	

# TO DO : add check for number of fields in TAB line
```
## Script progress statements
Progress statements are the text written to the screen when the script is running. 
If a script contains multiple parts or runs for a considerable time these statements are useful. 
It is also good to initially show the user what values have been stored from the user input, such as showing which file name is stored as the input. 
This both allows the user to check that they did the input they intended and lets you debug your code. 
For this project we will use labels to mark what sort of statement is being shown.

```
# WARNING: this sequence only contains A, C, T and G, might be DNA and not protein
# ERROR: this sequence is protein and not DNA
# INFO: now processing protein FASTA file

#--------------------------------------------------------------
# ARGUMENTS :
# source	:/home/tcve/Aspergillus_aculeatus_ATCC16872_v1.1_[Aspac1]/
# filetype	:dir
# action	:test
# prefix	:None
# Database	:aspminedb
# Organism key	:None
#--------------------------------------------------------------
```

## Error handling
Handling errors in code can mean many things and the importance of different error handles depend on the individual project. 
Having said that, some error handling is always useful.
Verifying the format of inputs is crucial to a proper data manipulation code. 
These verifications are mostly about checking the assumptions you already have about the data.
- You expect the input to be a file, python has modules for this so that is easy enough. 
- You expect the file to be a FASTA, TAB or other format - these sort of check are a little more tricky and we will make reusable functions for this. 
- You expect some of the fields in the data to be DNA sequences and other to be numbers - again, this is something that will have to be checked for a lot of codes and we should make reusable functions for this.

When checking for errors decide what is to be considered a fatal error. Such problems could be s DNA sequence where a amino acid sequence is mandatory. Warnings are non fatal errors, such as ambiguous bases in DNA like `N`. When the program encounters a fatal error, use `sys.exit("# ERROR: error message")` to kill the script. Do not let the code try to fix the data, handling problems like that will mask possible problems with the data usually arising when the assumptions about the data do not hold.  
