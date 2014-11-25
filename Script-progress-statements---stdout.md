Overall [whitepaper](https://github.com/cmgvesth/300asp/wiki/Whitepaper).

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

When processing large files it is a good idea to print out every 1000 sequence or so, so the user can see that the script is running. 
Adjust these print statements according to the project at hand. 
