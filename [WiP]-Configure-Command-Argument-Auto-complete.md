For each command there is a configuration value which lets the autocompleter determine possible completions.

    cmdConfig = {
        git: [configuration],
        cd: [configuration]
    };

The configuration value may have one of the following types:


**Function**  
The function will be called with the command name, the array of arguments in order, and the prefix.


**Array**  
An array of possible literal values to be used as completions. If one of the elements is a function, it will be called just as described above.


**Object**  
The keys of the object will be possible literal completions. The corresponding value will be used to generate possible completions for arguments following the current one. That value may be any one of the three different types, making the configuration nest-able.


Notice that only the object configuration allows defining order between arguments, and then it only allows so if all the leading arguments are literal.
There is also no way to define relations between arguments, such as arguments being mutually exclusive, nor is it possible to express that an argument should only be shown once.
Using a function as the top-level configuration allows getting around this.


Pre-built functions should be provided for common completions, namely completing file and directory names.


It would probably be a good idea to have a function that takes Unix-like command synopsis description and transforms it into a completion configuration.