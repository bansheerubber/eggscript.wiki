Nobody likes doing vector math in TorqueScript. Inevitably, you will have some nightmare next of vector operations that is difficult to read, even if you split the function calls between multiple lines. Eggscript provides a special vector operations mode for performing vector operations using standard mathematical operators.  

The vector operations mode is entered by using the backtick characters. For instance, adding two vectors may look like this:  
```%final = `%vector1 + %vector2`;```  
Any operator inside of the backticks is specified as a special vector operation overload. The supported operators, sorted by precedence, are listed here:  
|Operator|Description|
|--------|-----------|
|(...)|functions as standard parentheses|
|{...}|exits vector operations mode temporarily and allows normal number calculations to be made|
|\|\|...\|\||gets the vector length of the expression inside of it|
|%vector * %scalar|multiply a vector by a scalar|
|%vector / %scalar|multiply a vector by a scalar|
|%vector . %vector|find the dot product between two vectors|
|%vector + %vector|add together two vectors|
|%vector - %vector|subtract together two vectors|