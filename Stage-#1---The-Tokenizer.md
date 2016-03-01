# Stage #1 - The Tokenizer

The tokenizer is the first stage in the compilation of a tinsel program. It reads a tinsel program's source code, and identifies keywords, giving them to the next stages in the compiler.

Below is an explanation of the whole tokenizer stage of the tinsel compiler.

***

## Boilerplating - TokenType & Token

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

## TokenStream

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

### Helper functions
The functions `bool open(String filename)` and `bool close()` initialize and reset these variables respectively to ensure that the Stream is in a valid state. The function `Token getToken()` matches the next token in the stream, and returns it. These three functions are the only publically accessable methods in the TokenStream class.

The next function of interest is most likely `void safe_getchar()`, which obtains the next character in the stream, skips whitespace, and maintains the linenum and lookahead. Due to these extra capabilities, the function is used all throughout TokenStream instead of `Stream.getchar()`, except in a few notable cases. 

The function `s32 parse_integer_literal(int base)` serves to parse integer literals in binary, decimal and hex, as this functionality is not provided by the most basic stdlib used in the tinsel C++ environment. 

There are three other notable helper functions, two of these `void print_error(String error_string, int linenum)` and `void print_warning(String warn_string, int linenum)` are quite self explanatory - they simply print error and warning messages in a more user friendly mannor. The last boiler plate function - `void unecape_lookahead()` reads and simplifies string escape codes like `\n` or `\t`.

### Strong Tokens

Strong Tokens are the tokens in tinsel that seperate other tokens without the need for whitespace. They are usually non-alphanumeric - IE: symbols.<br> The function `bool attempt_match_strong_token(TokenType type)` attempts to match a strong token, returning true if successful. The `type` variable is modified to the matched type. There are two main types of strong tokens, ones that consist of a single character, and ones that consist of two characters. These two cases are pased slightly differently, with an example of each case depicted below.

		if (lookahead=='(')
			type = TOKEN_OBRACKET;
		else if (lookahead=='=')
		{
			type = TOKEN_ASSIGN;
			safe_getchar();
			if (lookahead=='=' && found_whitespace==false)
			{
				type = TOKEN_EQUAL;
				safe_getchar();
			}
			return true;
		}


### String Tokens
The function `bool attempt_match_string_token(TokenType type, String str_token)` attempts to match a string to a string token type (tokens consisting of only alphanumeric characters). It returns true if a string token was matched, and false if a token could not be matched. In this case, the TokenStream will return the string as a TOKEN_NAME type Token. Matching these tokens is very straight forward, an example of string token matching is below.

    bool attempt_match_string_token(TokenType type, String str_token)
    {
        if (str_token.compare("u8"))
            type = TOKEN_U8;
        ...
        else return false;
        return true;
    }

### getToken() function
The getToken function is the heart and soul of the tokenizer. It takes no arguments, and returns a matched token from the file stream. It initially creates a default token, of type `TOKEN_UNKNOWN`, and checks for errors and that the file is open. In these cases it sets the token type to `TOKEN_ERROR` and `TOKEN_ENDOFSTREAM` respectively, and does not continue with any parsing attempt. Otherwise, it matches strong tokens, by calling the function detailed above.

Comments are handled a little strangely in the tinsel tokenizer. The function `attempt_match_strong_token` properly matches the `//` token and sets the token.type to TOKEN_COMMENT correctly, however does not handle the token. Instead it returns false, and allows `getToken` to handle it. The reason for this is due to the fact that `/` is a valid strong token for division, and that the entirety of the returning Token object is not in the scope of `attempt_match_strong_token`. Comment handling is the first thing that happens if false is returned from `attempt_match_strong_token`. Comments can have a maximum length of 256 characters

Integer literals are next parsed. The tokenizer simply looks at the lookahead character to check that it is in the range '0' to '9'. If so, the base is calculated and `parse_integer_literal` is called to do the actual parsing. Names and String tokens are parsed at the same time. A String object (of maximum length 256) is filled until whitespace or a non alphanumeric character (excluding _) is found. Then if the string could not be match as a string token, it is returned will a filled str parameter as a TOKEN_NAME object. String literals and char literals are parsed in much the same way, simply quitting when the respective closing tag is found. Strings can have a maximum length of 512 characters, and char literals can have a maximum length of 1 character. If all token matching fails, `getToken` calls safe_getchar(), ignoring the current character and returns an TOKEN_UNKNOWN token.


## Standalone Tokenizer
; TODO

## Unit tests
; TODO

The complete source for the tinsel tokenizer can be found [here](https://github.com/CoolAs/Tinsel/tree/master/src/Tokenizer)