# Stylesheet

1. Use the opennig brace in the same line as the function's signature.

1. There must be code at the first line of the functions.  

 **Exemple (1 and 2):**

  ![](http://i.imgur.com/8nnVaN6.png)


1. Simple comments (the ones with only one line) starts with a capital letter and ends with a period.

  Exemple: 

  ![](http://i.imgur.com/rOw2tIk.png)

1. Multiple line comments starts with "/*", the comment comes below and it ends with a period and the last line should only have "*/".

  Exemple:

  ![](http://i.imgur.com/IaqT3FV.png)

1. All the variables of the same type must be together.

1. Initialize all the declared variables.

  Exemple itens (5 and 6):

  ![](http://i.imgur.com/YY0RT88.png)
	
1. Use "import" only for specific funcions and never for the whole library.

   Exemple:

   ![](http://i.imgur.com/ElikwgZ.png)

1. The "cases" of a "switch" must have braces.

1. Similar blocks of code must be together. 

    Exemple:

    ![](http://i.imgur.com/mz8IZWP.png)

1. The beginning of all functions must have multiple line comments starting with "/*" to tell the purpose of the function and it's return (if it has), except for the main. Besides that, if it recives parameters, specify them.

   Exemple 1:

       ![](http://i.imgur.com/Sx0obnB.png)

   Exemple 2:

       ![](http://i.imgur.com/Y2dnPEk.png)

1. Mathematical operator symbols must be separated by spaces before and after.

1. Identation must be done with 1 tab (tab size: 4) and the braces of the biginning of the functions or classes must have 1 space.

1. At the beginning of a class, or after the imports (if it has), there must be a simple general comment if it is a simple class, otherwise it must be a multiple line comment.

1. The exceptions must show an error message and ask the user for another input.

1. To debug **(create logs)**, make elegant messages so you won't have to remove it after.

1. Function names must have a verb that describes what it does.

1. Every "if" must have an "else", and "switch" must have a "default", even if it isn't used, in that case just make a comment.
  Example: //do nothing


1. The main flows must be on the "if" and the alternative flows on the "else".

1. Even if it has only one line (if, for, while...) put braces and ident it.

1. The code must be on the standard language as the programming language was based upon.

Exemple: 
    Java – Everything in english (variables, comments, etc).

1. Use constants for significant numbers.
Exemple: 
  ID_ADMIN = 7 

  if(usuario = ID_ADMIN)…

1. Bad code that must be improved should be followed by an standad comment.

Exemple: //BAD CODE