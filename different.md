Strings, string literals:  
   rather than being parsed by a lead-in word, like " or ." or s" and placed as add, len pair on stack,  
   strings are, akin to numbers, compiler recognized: When a word can't be found in the dictionary, it  
   will be test for its numeral characteristics. Conventionally, there it then stops, or additional tests  
   for misc string qualities are executed, like first character examined for matching radix specificator.  

   Exactly this is done with double quoted strings:  Upon finding a non-dictionary string with leading  
   double quotes, input is parsed to the closing double quotes. The characters in between are then pushed  
   to an additional stack, the string stack, as one single item.  

   This currently affect stack effect of words, dealing with strings, nota bene of type.  Rather than removing
   two items from user stack, type now removed one single item from string stack, without effect on data stack.

   It is considered to provide an additional set of words, rather than repurposing standard words.
