We still need to figure out a good approach for the autocomplete function.

What we will probably do is build the token stream and AST for the current line and get a list of possibilities for the last token.

Examples:

$ cd nod<TAB>
COMMAND:cd
    ARG:nod*
Completing a literal argument starting with "nod".
Get normal completions for command arguments and filter them by prefix.
It should be possible to define specific completions for specific commands, so the completion for command "cd" will override the normal argument completion and return only directories.

$ git checkout mast<TAB>
Basically the same

$ mvn install && mvn ru<TAB>
AND_LIST
    COMMAND:mvn
        ARG:install
    COMMAND:mvn
        ARG:ru*
We have to complete the last child of the last child of the root node.

$ mvn install && mv<TAB>
AND_LIST
    COMMAND:mvn
        ARG:install
    COMMAND:mv*
We have to complete a command name.

$ mvn install && <TAB>
AND_LIST
    COMMAND:mvn
        ARG:install
It gets trickier. This is not even a valid AST. We have to catch the error in parsing the line and check that error for the tokens that would be allowed next.