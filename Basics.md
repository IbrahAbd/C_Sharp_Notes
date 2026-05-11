Doc for the basics in C# and as reference to look back on quickly


# Printing

Console.WriteLine("Hello"); // This will print "Hello" to the console and add a newline
Console.Write("Hello");   // This will print "Hello" to the console without a newline

# Literal Values

## Character Literals

A literal value is a constant value that never changes.

Console.WriteLine('b');  -> Print a character literal

## Integer Literals

Console.WriteLine(123);  -> Print an integer literal

## Floating-Point Literals

Float Type    Precision
----------------------------
float         ~6-9 digits
double        ~15-17 digits
decimal        28-29 digits

### Float Literals

Console.WriteLine(12.34f);
or
Console.WriteLine(12.34F);

The F is called a literal suffix. The literal suffix tells the compiler you wish to work with a value of float type. You can use either a lower-case f or upper-case F as the literal suffix for a float

### Decimal Literals

Console.WriteLine(12.34M);
or
Console.WriteLine(12.34m);

The m is called a literal suffix. The literal suffix tells the compiler you wish to work with a value of decimal type. You can use either a lower-case m or upper-case M as the literal suffix for a decimal.

Simlarly when declaring make sure to do the following:

decimal num = 6.74m; or decimal num = 6.74M;

### Boolean Literals

Console.WriteLine(true);
Console.WriteLine(false);

True
False

* Take care with the output, they return capital True and capital False unlike a standard string like "true" and "false". *


# Data types

string - for words, phrases, or any alphanumeric data for presentation, not calculation
char - for a single alphanumeric character
int - for a whole number
decimal - for a number with a fractional component
bool - for a true/false value

# Variable naming rules & Conventions

- Special characters like the hash symbol # or dollar symbol $ are not allowed.
- Variable names must begin with an alphabetical letter or an underscore, not a number.
- Variable names are case-sensitive, meaning that string Value; and string value; are two different variables.
- Variable names must not be a C# keyword. For example, you cannot use the following variable declarations: decimal decimal; or string string;.


# Implicitly Typed Local Variables

An implicitly typed local variable is created by using the var keyword followed by a variable initialization. For example:

var message = "Hello world!";

The var keyword tells the C# compiler that the data type is implied by the assigned value. After the type is implied, the variable acts the same as if the actual data type had been used to declare it. The var keyword is used to save on keystrokes when types are lengthy or when the type is obvious from the context.

var message = "Hello world!"; is typed to be a string so any change like:

var message = "Hello World!";
message = 10.703m;

Will produce a compilation error because you are trying to assign a decimal value to a string variable.

## Initilizing var

var message;

Will give the following output:

CS0818: Implicitly-typed variables must be initialized

* Make sure to assign a value *

# Escape Sequences

/t - tabs
\" = for " 
\\ = for paths \ when specifiying files
\u = Unicode characters like \u1234

# Verbatim String Literal

Will output it just as is without escaping any characters. See the example below:

Console.WriteLine(@"C:\Users\Ibrahim\Documents");


# String Interpolation

An interpolation expression is indicated by an opening and closing curly brace symbol { }. You can put any C# expression that returns a value inside the braces. The literal string becomes a template when it's prefixed by the $ character.

string name = "Aisha";
Console.WriteLine($"Hello {name}!");

# Combining Verbatim String Literal and Interpolation:

string projectName = "First-Project";
Console.WriteLine($@"C:\Output\{projectName}\Data");

# Backslash misconceptions

The backslash (\) is an escape character, meaning it normally modifies the character following it rather than being treated as text.

Standard strings like "\ " cause syntax errors because the backslash "escapes" the closing quote, leaving the string unfinished.

To fix this, you must either double the backslash ("\\") or use a verbatim literal (@"\") to tell the compiler to treat the symbol literally.

# Compound Assignment Operators

Operators like +=, -=, *=, ++, and -- are known as compound assignment operators because they compound some operation in addition to assigning the result to the variable. The += operator is specifically termed the addition assignment operator.

int value = 1;
value++;
Console.WriteLine("First: " + value);
Console.WriteLine($"Second: {value++}");

2
2

value++ first outputs the value then increments.


