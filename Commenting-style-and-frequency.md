Overall [whitepaper](https://github.com/cmgvesth/300asp/wiki/Whitepaper).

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