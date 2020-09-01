Template strings allow a programmer to forgo TorqueScript's string concatenation operators and instead include expressions inside the string itself. A template string is simply a normal string with a ```$``` in-front of the first quotation mark, i.e. ```%myString = $""```. To include an expression inside of a template string, we escape out of the string by using the ```{}``` characters. We will put our expression inside of these characters.

For instance, we can declare a string template as so:  
```%variable = $"Welcome to {%client.getPlayerName()}'s server!";```  
This declaration will polyfill down to:  
```%variable = "Welcome to " @ %client.getPlayerName() @ "'s server!";```  

Any expression can be performed inside of the template string's escape, making designing user interfaces much easier.