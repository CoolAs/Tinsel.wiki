--- Stage #1 - The Tokenizer ---

The tokenizer is the first stage in the compilation of a tinsel program. It reads a tinsel program's source code, and identifies keywords, giving them to the next stages in the compiler.

There are 5 source code files relating to the Tokenizer stage, all withing src/Tokenizer. A directory listing is below, sorted by dependency. (Lower depends on upper files). The first file of interest TokenType.tnl contains an enum of all the possible token types that are available in tinsel, along with their textual representation in comments to the side. 