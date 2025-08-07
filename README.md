# PostfixCalculator
A Java-based calculator that evaluates postfix (Reverse Polish Notation) expressions using a stack-based algorithm. This project demonstrates core data structure concepts and algorithmic thinking.

🚀 Features
Parses and evaluates postfix expressions with support for:

Multi-digit integers

Basic arithmetic operators: +, -, *, /, %

Implements a custom stack for operand management

Includes error handling for invalid expressions and insufficient operands

📦 How It Works
Postfix notation places operators after operands, eliminating the need for parentheses. The calculator uses a stack to evaluate expressions in a single pass.

Example:

Input: 3 4 + 2 *
Output: 14
🧠 Pseudocode
Function evaluatePostfix(expression):
    Create an empty stack

    Set index = 0
    While index < length of expression:
        If character at index is a digit:
            Initialize num = 0
            While character at index is a digit:
                num = num * 10 + digit value
                Increment index
            Push num onto stack
        Else if character is an operator (+, -, *, /, %):
            If stack has fewer than 2 elements:
                Return error
            Pop operand2 from stack
            Pop operand1 from stack
            Compute result = operand1 operator operand2
            Push result onto stack
        Else:
            Return error (invalid character)
        Increment index

    If stack has exactly one element:
        Return top of stack as result
    Else:
        Return error (invalid expression)
🧪 Sample Input/Output
Expression	Result
5 1 2 + 4 * + 3 -	14
10 2 /	5
3 4 + 2 *	14
📸 Screenshots
Add screenshots here to show your UI or console output.

📚 Documentation
PostfixCalculator.java: Main logic for parsing and evaluating expressions

Stack.java: Custom stack implementation

Main.java: Entry point with sample expressions

🛠️ How to Run
Clone the repository

Compile with javac *.java

Run with java Main

🙌 Author
Created by Lynn Delancey — passionate about data structures, algorithms, and making code readable and reusable.
