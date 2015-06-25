We still need to figure out a good approach for the autocomplete function.

What we will probably do is build the token stream and AST for the current line and get a list of possibilities for the last token.

Examples:

`$ cd nod<TAB>`

Tokenizing succeeds.  
Parsing succeeds.  

    COMMAND:cd
        ARG:nod*

Completing a literal argument starting with "nod".
Get normal completions for command arguments and filter them by prefix.
It should be possible to define specific completions for specific commands, so the completion for command "cd" will override the normal argument completion and return only directories.

`$ git checkout mast<TAB>`
Basically the same

`$ mvn install && mvn ru<TAB>`

    AND_LIST
    COMMAND:mvn
            ARG:install
        COMMAND:mvn
            ARG:ru*

We have to complete the last child of the last child of the root node.

`$ mvn install && mv<TAB>`

    AND_LIST
        COMMAND:mvn
            ARG:install
        COMMAND:mv*

We have to complete a command name.

`$ mvn install && <TAB>`

    AND_LIST
        COMMAND:mvn
            ARG:install

It gets trickier. This is not even a valid AST. We have to catch the error in parsing the line and check that error for the tokens that would be allowed next.

`$ git commit -a -m (messages.<TAB>`
Completing a JS node which is not even finished. Again, we have to let an error be thrown and then check the list of possible tokens allowed. The top-level parser will try to match a JS argument and pass control to the appropriate matcher. A naïve JS matcher will simply complain that the argument is not finished because there is no closing paren, and so the completion would simply be to add the closing paren. This is probably fine as an initial solution, provided there is a way to fix it in the future. A proper completion would be to actually parse the JS string, evaluate the referred object (careful with side-effects...) and return the list of properties for that object.


Tentative Algorithm
-------------------
1. Attempt to tokenize
2. If successful, remove last token, possibly replace with a special COMPLETION token
3. Attempt parsing
4. All parsing nodes should either return list of expected tokens on error, or return that specifically when encountering the COMPLETION token

5. If tokenization not successful?
We could follow the same approach: either require a list of expectations on error, or append a special COMPLETION symbol to hint matchers that instead of matching they should rather return that list.


Here's something more generic instead:
It seems there are two error situations when tokenizing or parsing; the first one is when EOF was found and a token/symbol was expected; the second is when a symbol other than EOF was found that was not allowed. In the first situation the matching could have succeeded if the stream had not been interrupted; in the second one, it could not. We could use this not only to do auto-completion but also to support multi-line (detecting incomplete lines vs. lines that are necessarily erroneous)

In any case the next step seems clear. All token matchers and parsers of any kind must return errors with details in the form {found: TOKEN, expected: [TOKEN_1, TOKEN_2, ...]}