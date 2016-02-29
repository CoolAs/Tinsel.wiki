## Stage #1 - The Tokenizer

The tokenizer is the first stage in the compilation of a tinsel program. It reads a tinsel program's source code, and identifies keywords, giving them to the next stages in the compiler.

Below is an explanation of the whole tokenizer stage of the tinsel compiler.

***

### Boilerplating - TokenType & Token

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
<tr><td>TOKEN_DOC_COMMENT</td><td>Holds the string of the comment text</td><td>64 if //@<br> 47 if ///<br>(ASCII value of the last character)</td><td>Used to comment code, is also parsed by a documentor, has no meaning to the compiler</td></tr>
<tr><td>TOKEN_STRING_LIT</td><td>Holds the string of the string literal</td><td>Always 0.</td><td></td></tr>
<tr><td>TOKEN_CHAR_LIT</td><td>Holds a string representation of the character</td><td>Holds the character code of the char literal.</td><td></td></tr>
<tr><td>TOKEN_INT_LIT</td><td>Always ""</td><td>Holds the integer representation of the literal</td><td></td></tr>
<tr><td>TOKEN_NAME</td><td>String of the name parsed</td><td>Always 0</td><td>A token type used to represent strings that could not be matched to any other tokens. They are used for variable names for instance. They can consist of [a-zA-Z0-9_]</td></tr>
<tr><td>TOKEN_ENDOFSTREAM</td><td>Always ""</td><td>Always 0</td><td>A token type returned at the end of a file, or if the token stream has not been opened. Should not appear in .ttok files</td></tr>
<tr><td>TOKEN_ERROR</td><td>Always ""</td><td>Potentially an error code, but currently always 0. (as of 2016-02-28)</td><td>Returned after an error has occured. Will be returned on subsequent requests, until the token stream is closed</td></tr>
<tr><td>TOKEN_UNKNOWN</td><td>Always ""</td><td>Always 0</td><td>Returned when a token could not be matched</td></tr>
</table>

***

### TokenStream

The TokenStream (located in [TokenStream.tnl](https://github.com/CoolAs/Tinsel/blob/master/src/Tokenizer/TokenStream.tnl)) is the core of the tokenizer. It opens .tnl files, parses and matches tokens, and fills in Token objects. There are only a few variables that describe the internal state, which are described below.


	/// The file stream of the .tnl input file
	File Stream;

	/// True if the input file has been opened
	bool _open = false;
	/// True if an error has occured
	bool _error = false;
	/// Holds the original filename of the input file
	String _filename;

	/// A lookahead, for the next character
	s32 lookahead;	
	/// The current line number
	u32 linenum;
	/// True if the stream reader has found whitespace between the last word character
	bool found_whitespace;