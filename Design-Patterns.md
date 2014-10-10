**Desing Patterns**

The definitions of how to code the FSMDriver will be built over the premise that the pilot is programmed in the C++ language, so, it goes without saying that the commands and pieces of code provided in this Design Patterns section are valid for C++ arquives of extension ".cpp" and ".h" inside this repository.

1. _Structural Design Patterns_

This sections defines the format in which the variables, constants, methods and other parameters of the codes should be created and referred to.

1.1. _Variables and Methods/Functions declarations_

Variables and Methods/Functions will start with lower case letters and from the second word and on, capital letters at the beginning of every word, as follows:

`type_T nameOfVariable;`    <br />
`type_T nameOfMethod (type_T nameOfParameter1, type_T nameOfParameter2);`

1.2. _Constants declarations_

Constants will have their names in capital letter, to their full extent, as follows:

`const type_T NAMEOFCONSTANT = value;`

1.3. _Indentation style_

The size of a _tab_ inside the codes will be defined as 4, that is, an indentation is what could be replaced as 4 spaces, in a visual matter. Further on, _indentation_ style will be defined as **_K&R style_**[3], which consists of: the **command** (header), followed by the **opening brace** in the same line, then the **statements within the command** (inside the braces, beginning in the line after the header) are indented (+1 _tab_ difference related to the header of the command), and finally the **closing brace** in the same indentation level as the header, one separate line further, as follows:

`int main (int argc, char *argv[])`    <br />
`{`    <br />
&nbsp;&nbsp;&nbsp;&nbsp;`...`    <br />
&nbsp;&nbsp;&nbsp;&nbsp;`while (x == y) {`    <br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`...`    <br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`doSomething ();`    <br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`if (error) {`    <br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`correctError ();`    <br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`} else {`    <br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`continueNormally ();`    <br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`}`    <br />
&nbsp;&nbsp;&nbsp;&nbsp;`}`    <br />
`}`    <br />

Observations: The `main` method will have the opening brace in the following line instead of the same line. Any `else` conditions will be inserted in the same line of their corresponding `if`'s closing brace. Also, instructions will have **_spaces_** between **parenthesis**, **braces**, **mathematical operations**, etc, with the exception of the _first and last letters inside of them_, as follows:

`if (x + y == 15) {`    <br />
&nbsp;&nbsp;&nbsp;&nbsp;`callMethod1 (parameter1, parameter2);`    <br />
&nbsp;&nbsp;&nbsp;&nbsp;`callMethod2 (parameter);`    <br />
`} else {`    <br />
&nbsp;&nbsp;&nbsp;&nbsp;`x = (y + 15) / 15;`    <br />
&nbsp;&nbsp;&nbsp;&nbsp;`callMethod3 (x);`    <br />
`}`    <br />

Conditions that have only one or no statements will be allowed to omit their braces within, as follows:

`for (i = 0; i < n; i++)`    <br />
&nbsp;&nbsp;&nbsp;&nbsp;`if (i = x) // Note that if is only 1 statement, even if it has 2 lines`    <br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`callMethod (x);`    <br />

1.3. _Pointers_

Pointers will have their symbols immediately before variables, **NOT TYPES OF VARIABLES**, as follows:

`type_T *variable1, *variable2, *variable3;`    <br />

The same definition goes for the situations where a pointer argument is passed, the reference sign will be attached to the variable name, as follows:

`type_T callMethod (typeAddress &address)`    <br />

[to be continued...]