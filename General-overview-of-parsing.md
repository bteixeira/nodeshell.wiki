The `shell.js` instantiates a `LineReader`.

When that `LineReader` receives ("accepts") a line of text, that line is passed to a `DescentParser` instance (method `parseCmdLine`).

That method simply passes the whole text line into a `CommandLineTokenizer` which simply returns an array of tokens.

Tokenizing
==========

The `CommandLineTokenizer` works by consuming one single character, and based on that character passes the line at its current position (the `Tape`) to one of several _matchers_.

A matcher simply tries to match the portion of text at a specific position against a specific pattern. Currently we have the following:

- Double quote string matcher

  Expects any string of characters starting and ending in double quotes. Allows escaping double quotes with a backslash. Will return an error if EOF is reached before a closing double quote

- Javascript matcher

  Expects a string which seems like a JS block enclosed in parentheses. The algorithm to find a JS block is simple and naive: it keeps track of opening and closing braces, and expects braces to be closed in the same order they were opened. Double and single quote strings are also tolerated. Any other syntactic or semantic errors are not detected by this matcher. The Javascript matcher returns an error if a brace is closed when it was not opened, or if EOF is found before all the braces are closed (including the top-level enclosing parentheses)

- Chain matcher

  This matcher simply matches command chain operators (`&&`, `||`, `&` and `|`).

- Redirection matcher

  This matcher simply matches command line redirection operators (`<`, `>`, `>>`, `>&`, `<>`, `<&`).

- Glob matcher

  This matcher matches not only globs but any identifiers from the command line, such as command names and non-glob arguments. For actual globs, it also keeps an array of sub-tokens needed to compute the glob pattern (text-strings, path separators, asterisks and question marks)

Parsing
=======

When the `DescentParser` has obtained an array of tokens, it starts the recursive descent parsing. Each AST node type has an associated method which calls other lower-level methods to match different symbols. The grammar is the following:

(! is terminal)

    COMMAND_LINE:
        SUBSHELL <EOF>

    SUBSHELL:
        LIST
        LIST !AMP
        LIST !AMP SUBSHELL

    LIST:
        AND_LIST
        OR_LIST

    AND_LIST:
        PIPELINE
        PIPELINE !DAMP LIST

    OR_LIST:
        PIPELINE
        PIPELINE !DPIPE LIST

    PIPELINE:
        SIMPLE_COMMAND
        SIMPLE_COMMAND !PIPE PIPELINE

    SIMPLE_COMMAND:
        REDIRECTION* !GLOB (REDIRECTION | !GLOB | !JS | !DQSTRING)*

    REDIRECTION:
        !GT !GLOB
        !GTGT !GLOB
        !GTAMP !GLOB
        !LT !GLOB
        !LTGT !GLOB
        !LTAMP !GLOB

Some explanations:

    "AMP": "&"
    "DAMP": "&&"
    "DPIPE": "||"
    "GT": ">"
    "LT": "<"

There is essentially one method for each grammar rule. Whenever a method returns an error, that error is propagated to the calling method. This is how an error is visible by the main `shell.js` and can be displayed on the console.