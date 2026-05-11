# Create new project from command line

dotnet new console -o ./CsharpProjects/TestProject

dotnet run

The dotnet run command runs source code without any explicit compile or launch commands. It provides a convenient option to run your application from the source code with one command.

# Random

Random dice = new Random();
int roll = dice.Next(1, 7);
Console.WriteLine(roll);

An instance of a class is called as an object.

Random dice = new Random();

The new operator does several important things:
- It first requests an address in the computer's memory large enough to store a new object based on the Random class.
- It creates the new object, and stores it at the memory address.
- It returns the memory address so that it can be saved in the dice object.

Newest .Net Runtime allows you to do this:

Random dice = new();


When calling a stateless method, you don't need to create a new instance of its class first.
When calling a stateful method, you need to create an instance of the class, and access the method on the object.

# Math Library

Basically the same as Python. Just use Math. and browse through all shown in the IDE.
Math.Max()


# if, else if, else

if (condition)
{
    // code to be executed if the condition is true
}



else if (another condition)
{
    // code to be executed if the previous condition is false and this condition is true
}


else
{
    // code to be executed if all previous conditions are false
}

# Arrays

string[] fraudulentOrderIDs = new string[3];

Both of the following are valid code:
string[] fraudulentOrderIDs = [ "A123", "B456", "C789" ];
string[] fraudulentOrderIDs = { "A123", "B456", "C789" };

Use array.Length to get the length of the array.

# foreach

string[] names = { "Bob", "John", "Jack" };
foreach (string name in names)
{
    Console.WriteLine(name);
}

# Trim

string value1 = " a";
string value2 = "A ";
Console.WriteLine(value1.Trim().ToLower() == value2.Trim().ToLower());

Remove any leading or trailing blank spaces using the Trim() helper method on any string value.

To remove leading spaces only: Use TrimStart()

# Split

string data = "123,456,789";
string[] numbers = data.Split(",");

Output:

123
456
789

# Contains

string pangram = "The quick brown fox jumps over the lazy dog.";
Console.WriteLine(pangram.Contains("fox"));
Console.WriteLine(pangram.Contains("cow"));

# Lambda expressions

int discount = saleAmount > 1000 ? 100 : 50;

# Switch Statement
```Python
switch (fruit)
{
    case "apple":
        Console.WriteLine($"App will display information for apple.");
        break;

    case "banana":
        Console.WriteLine($"App will display information for banana.");
        break;

    case "cherry":
        Console.WriteLine($"App will display information for cherry.");
        break;
}

Optional default keyword to create a label and a switch section that will be used when no other case labels match.


# For vs Foreach

string[] names = { "Alex", "Eddie", "David", "Michael" };
foreach (var name in names)
{
    // Can't do this:
    if (name == "David") name = "Sammy";
}


string[] names = { "Alex", "Eddie", "David", "Michael" };
for (int i = 0; i < names.Length; i++)
    if (names[i] == "David") names[i] = "Sammy";

foreach (var name in names) Console.WriteLine(name);

# Do While

do
{
    // This code executes at least one time
} while (true);

Do while will ALWAYS execute a code block at least once 

The for statement: executes its body while a specified Boolean expression (the 'condition') evaluates to true.
The foreach statement: enumerates the elements of a collection and executes its body for each element of the collection.
The do-while statement: conditionally executes its body one or more times.
The while statement: conditionally executes its body zero or more times

# Nullable strings

string? readResult;
Console.WriteLine("Enter a string:");
do
{
    readResult = Console.ReadLine();
} while (readResult == null);


# Convert String to int 

int numericValue = 0;
bool validNumber = false;

validNumber = int.TryParse(readResult, out numericValue);

# Instead of splitting 

string[] myStrings = new string[2] { "I like pizza. I like roast chicken. I like salad", "I like all three of the menu choices" };
int stringsCount = myStrings.Length;

string myString = "";
int periodLocation = 0;

for (int i = 0; i < stringsCount; i++)
{
    myString = myStrings[i];
    periodLocation = myString.IndexOf(".");

    string mySentence;

    while (periodLocation != -1)
    {
        mySentence = myString.Remove(periodLocation);
        Console.WriteLine(mySentence);

        myString = myString.Substring(periodLocation + 1);
        myString = myString.TrimStart();
        periodLocation = myString.IndexOf(".");
    }
 
    mySentence = myString.Trim();
    Console.WriteLine(mySentence);
}

# Find min and max values for data types 

Console.WriteLine("Signed integral types:");

Console.WriteLine($"sbyte  : {sbyte.MinValue} to {sbyte.MaxValue}");
Console.WriteLine($"short  : {short.MinValue} to {short.MaxValue}");
Console.WriteLine($"int    : {int.MinValue} to {int.MaxValue}");
Console.WriteLine($"long   : {long.MinValue} to {long.MaxValue}");

# Heap vs Stack
A value type variable stores its values directly in an area of storage called the stack. The stack is memory allocated to the code that is currently running on the CPU (also known as the stack frame, or activation frame). When the stack frame has finished executing, the values in the stack are removed.

A reference type variable stores its values in a separate memory region called the heap. The heap is a memory area that is shared across many applications running on the operating system at the same time. The .NET Runtime communicates with the operating system to determine what memory addresses are available, and requests an address where it can store the value. The .NET Runtime stores the value, and then returns the memory address to the variable. When your code uses the variable, the .NET Runtime seamlessly looks up the address stored in the variable, and retrieves the value that's stored there.

# Data types

String data type is a reference type, while int is a value type. String variables can have a null value, but int variables cannot.

Arrays are also reference types

int[] ref_A= new int[1];
ref_A[0] = 2;
int[] ref_B = ref_A;
ref_B[0] = 5;

Console.WriteLine("--Reference Types--");
Console.WriteLine($"ref_A[0]: {ref_A[0]}");
Console.WriteLine($"ref_B[0]: {ref_B[0]}");

--Reference Types--
ref_A[0]: 5
ref_B[0]: 5

