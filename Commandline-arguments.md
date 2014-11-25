Overall [whitepaper](https://github.com/cmgvesth/300asp/wiki/Whitepaper).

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
