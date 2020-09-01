Nobody likes doing vector math in TorqueScript. Inevitably, you will have some nightmare next of vector operations that is difficult to read, even if you split the function calls between multiple lines. Eggscript provides a special vector operations mode for performing vector operations using standard mathematical operators.  

The vector operations mode is entered by using the backtick characters. For instance, adding two vectors may look like this:  
```%final = `%vector1 + %vector2`;```  
Any operator inside of the backticks is specified as a special vector operation overload. The supported operators, sorted by precedence, are listed here:  
|Operator|Description|
|--------|-----------|
|(|   |
|{|   |
|\||   |
|*|   |
|/|   |
|.|   |
|+|   |
|-|   |