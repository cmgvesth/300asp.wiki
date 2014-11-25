Overall [whitepaper](https://github.com/cmgvesth/300asp/wiki/Whitepaper).

All programs must use functionally meaningful variable names, names like `i` and `x` may be used as counters if the counting loop spans less than 10 lines of code (not comments). Otherwise counters must be named to reflect what they are counting, for example `seq_counter` or `total_seq_counter`.
Variable names may include underscores `seq_counter` or "camel" letters `seqCounter`.

Naming of scripts and files should reflect the use of the file. The word `utils` is reserved for python functions of generic use. This includes argument parsers, format checkers and so on. It will be a joined effort to make sure these parsers are up to data and use descriptive function names as well as comments. 
