### Requirements
The code was tested with Java8

## Using Huffman coding
File: src/Huffman.java

### Functions:
* _hcEncode_(text) - encodes the text and returns the codeword.
* _decode_(encoded string) - decodes a bitstring. Assumes that it was previously encoded with the same object.

### Run:
Modify the content of the main method or import the class, create an object and encode.

## Using ranged ANS coding
File: src/RANSimpl.java

### Functions:
#### Lower level:
* _encode_(_symbol_, _x_) - encodes the symbol to the given _x_ and returns the new _x_.
* _decode_(_x_) - decodes a symbol and returns the new _x_.

#### Higher level:
* _encode_text_with_dict_(_text_, possible x value) - calculates probabilities of symbols in given text and then encodes the text based on this. Returns the variable into which the text is encoded. Default starting _x_ is 0.
* _encode_text_with_dict_check_(_text_) - encodes the text and checks if it can be decoded as well. Returns the coded value.
* _decode_text_(_x_, _nr_of_symbols_) - takes the encoded _x_ and the number of symbols to read from this _x_.

#### Example:
* _demo_dickens_(_blockSize_) - expects 'dickens' text file to exist in the running directory. Encodes the text into given block size pieces.


### Run:
Either import the prementioned functions or run the main method for a test.

## Comparing Huffman coding and rANS
File: src/CompareTwo.java

### Classes:
* ComparisonValues - used by the comparer for storing calculated values during the test.
* CompareTwo - class which runs the tests.

### Function:
* _runTests_(block_size, filename) - used for running tests. Reads chunks of block_size from given file and encodes them with Huffman coding and rANS. Calculates the average compression rates, how many times which algorithm was better.

### Run:
Run from the main method or import the class and use _runTests_.