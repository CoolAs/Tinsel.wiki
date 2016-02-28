## Stage #1 - The Tokenizer

The tokenizer is the first stage in the compilation of a tinsel program. It reads a tinsel program's source code, and identifies keywords, giving them to the next stages in the compiler.

Below is an explanation of the whole tokenizer stage of the tinsel compiler.

***

The first file of interest [TokenType.tnl](http://github.com/CoolAs/Tinsel/blob/master/src/Tokenizer/TokenType.tnl) contains an enum of all the possible token types that are available in tinsel, along with their textual representation in comments to the side. 

[Token.tnl](http://github.com/CoolAs/Tinsel/blob/master/src/Tokenizer/Token.tnl) defines the Token type. The token type simply holds a set of variables that describe a Token that as been read. The token class also has a `print(IOStream)` method, which prints information about a Token into an IOStream. The definitions of the major components of the Token class is below for reference.

    /// Holds the type of the token
    TokenType type;
    /// Holds the string value of the token
    String str;
    /// Holds the integer value of the token
    s32 value;
    /// Holds the line number that the token first appeared on
    u32 linenum;
    
    /// Prints the token to a stream in the form:
    ///  {TOKEN_TYPE} {INT_VALUE} {STR_VALUE} {LINENUM} \n
    //@ return true on success (always)
    bool print(IOStream stream)
        ...

Most TokenTypes correspond directly to a textual representation. In these cases, `str` and `value` are set to "" and 0 respectively. The table below describes their use for other cases.
<table>
<tr><th>Token</th><th>Use of str</th><th>Use of value</th><th>Meaning</th></tr>
<tr><td>TOKEN_COMMENT</td><td>Holds the string of the comment text</td><td>Always 0.</td><td>Used to comment code, has no meaning to the compiler.</td></tr>
<tr><td>TOKEN_DOC_COMMENT</td><td>Holds the string of the comment text</td><td>64 if //@<br> 47 if /// (ASCII character of the last character)</td><td>Used to comment code, is also parsed by a documentor.</td></tr>
<tr>
</table>
