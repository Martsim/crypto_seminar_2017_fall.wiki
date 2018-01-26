### Requirements
The code was tested with Python 2.7

## Using Huffman coding
File: huffman.py

### Functions:
* _hc_encode_(text) - encodes the text and returns the codeword.
* _demo_dickens_() - encodes the first 200 characters from a text file 'dickens', that must be in the same directory as the codefile. Prints the resulting code and the number of bytes it takes.

### Run:
Either import the prementioned functions or comment in one of the tests. Then run from command line (or terminal) with command `python huffman.py`

## Using ranged ANS coding
File: rANS.py

Note: When encoding symbols, the code migh fail to decode with more than 50 encoded symbols. This makes this implementation a bit unreliable. Using the Java implementation is recommended.

### Functions:
#### Lower level:
* _encode_(_symbol_, _x_) - encodes the symbol to the given _x_ and returns the new _x_.
* _decode_(_x_) - decodes a symbol and returns the new _x_.

#### Higher level:
* _encode_text_with_dict_(_text_, possible x value) - calculates probabilities of symbols in given text and then encodes the text based on this. Returns the variable into which the text is encoded. Default starting _x_ is 0.

#### Example:
* _demo_dickens_() - requires text file 'dickens' to exist at the same directory. Encodes the first 200 characters of the file and presents the resulting code, and the number of bytes it takes to store.

### Run:
Either import the prementioned functions or comment in one of the tests. Then run from command line (or terminal) with command `python rANS.py`

## Comparing Huffman coding and rANS
File: compare.py

### Function:
* _run_tests_() - used for running tests. Additional possible parameters - block size for tests, file name for text source.

### Run:
Run from command line (or terminal) with command `python compare.py`
Requires text file 'dickens' in running directory. Can modify and use other files.