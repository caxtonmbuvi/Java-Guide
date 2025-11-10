# Complete Java Programming Guide: Beginner to Advanced

**Total Duration: 12-16 Weeks**
**Study Commitment: 10-15 hours per week**

---

## Table of Contents

1. [Section 1: Java Fundamentals](#section-1-java-fundamentals) - Week 1-2
2. [Section 2: Data Types and Variables](#section-2-data-types-and-variables) - Week 2-3
3. [Section 3: Operators and Control Flow](#section-3-operators-and-control-flow) - Week 3-4
4. [Section 4: Object-Oriented Programming Basics](#section-4-object-oriented-programming-basics) - Week 5-6
5. [Section 5: Advanced OOP Concepts](#section-5-advanced-oop-concepts) - Week 7-8
6. [Section 6: Collections and Data Structures](#section-6-collections-and-data-structures) - Week 9-10
7. [Section 7: Exception Handling and File I/O](#section-7-exception-handling-and-file-io) - Week 11-12
8. [Section 8: Advanced Topics](#section-8-advanced-topics) - Week 13-16

---

## Section 1: Java Fundamentals
**Duration: 2 Weeks (20-25 hours)**

### Learning Objectives
- Understand what Java is and its ecosystem
- Set up Java development environment
- Write, compile, and run your first Java program
- Understand basic Java syntax and program structure

### 1.1 Introduction to Java

Java is a high-level, object-oriented programming language developed by Sun Microsystems (now Oracle) in 1995. It follows the principle of "Write Once, Run Anywhere" (WORA), meaning compiled Java code can run on any platform that supports Java.

**Key Features of Java:**
- Platform Independent
- Object-Oriented
- Secure
- Robust
- Multi-threaded
- Simple and Familiar

### 1.2 Setting Up Java Development Environment

**Step 1: Install JDK (Java Development Kit)**

1. Visit [Oracle's official website](https://www.oracle.com/java/technologies/downloads/)
2. Download the latest JDK for your operating system
3. Install the JDK following the installation wizard

**Step 2: Set Environment Variables**

**For Windows:**
```bash
# Add to System Variables
JAVA_HOME = C:\Program Files\Java\jdk-XX
Path = %JAVA_HOME%\bin
```

**For macOS/Linux:**
```bash
# Add to ~/.bash_profile or ~/.zshrc
export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk-XX.jdk/Contents/Home
export PATH=$JAVA_HOME/bin:$PATH
```

**Step 3: Verify Installation**
```bash
java -version
javac -version
```

### 1.3 Your First Java Program

**Understanding Java Program Structure:**

Every Java program consists of:
1. **Class Declaration**: Java code is organized into classes
2. **Main Method**: Entry point of the program
3. **Statements**: Instructions that perform actions

**Example 1: HelloWorld.java**

Create a file named `HelloWorld.java`:

```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```

**Understanding the Code:**

- `public class HelloWorld`: Declares a public class named HelloWorld
- `public static void main(String[] args)`: Main method where program execution begins
  - `public`: Accessible from anywhere
  - `static`: Can be called without creating an object
  - `void`: Doesn't return any value
  - `String[] args`: Command-line arguments
- `System.out.println()`: Prints text to console with a new line

**Compiling and Running:**

```bash
# Compile the Java file (creates HelloWorld.class)
javac HelloWorld.java

# Run the compiled class file
java HelloWorld
```

**Output:**
```
Hello, World!
```

### 1.4 Basic Java Syntax Rules

1. **Case Sensitivity**: Java is case-sensitive (`Hello` and `hello` are different)
2. **Class Names**: Should start with uppercase letter (PascalCase)
3. **Method Names**: Should start with lowercase letter (camelCase)
4. **File Names**: Must match the public class name
5. **Semicolons**: Every statement must end with a semicolon (;)
6. **Comments**:
   - Single-line: `// This is a comment`
   - Multi-line: `/* This is a multi-line comment */`
   - Documentation: `/** This is a documentation comment */`

### 1.5 Practice Examples

**Example 2: PrintMultipleLines.java**

```java
public class PrintMultipleLines {
    public static void main(String[] args) {
        // Printing multiple lines
        System.out.println("Welcome to Java Programming!");
        System.out.println("This is line 2");
        System.out.println("This is line 3");

        // Print without new line
        System.out.print("This is ");
        System.out.print("on the same line");
        System.out.println(); // Just a new line

        // Printing with escape sequences
        System.out.println("Quote: \"Java is awesome!\"");
        System.out.println("Backslash: \\");
        System.out.println("Tab:\tTabbed text");
    }
}
```

**How to Run:**
```bash
javac PrintMultipleLines.java
java PrintMultipleLines
```

**Example 3: BasicCalculation.java**

```java
public class BasicCalculation {
    public static void main(String[] args) {
        // Simple calculations
        int num1 = 10;
        int num2 = 5;

        int sum = num1 + num2;
        int difference = num1 - num2;
        int product = num1 * num2;
        int quotient = num1 / num2;

        System.out.println("Number 1: " + num1);
        System.out.println("Number 2: " + num2);
        System.out.println("Sum: " + sum);
        System.out.println("Difference: " + difference);
        System.out.println("Product: " + product);
        System.out.println("Quotient: " + quotient);
    }
}
```

### 1.6 Common Errors and Troubleshooting

**1. Class Name Mismatch**
```
Error: class HelloWorld is public, should be declared in a file named HelloWorld.java
```
**Solution**: Ensure filename matches the public class name exactly.

**2. Missing Semicolon**
```
Error: ';' expected
```
**Solution**: Add semicolon at the end of the statement.

**3. Main Method Not Found**
```
Error: Main method not found in class
```
**Solution**: Ensure main method signature is exactly: `public static void main(String[] args)`

### Section 1 Quiz

**Question 1:** What does JDK stand for?
- A) Java Development Kit
- B) Java Deployment Kit
- C) Java Design Kit
- D) Java Distribution Kit

**Question 2:** Which of the following is the correct signature for the main method?
- A) `public void main(String[] args)`
- B) `static void main(String[] args)`
- C) `public static void main(String[] args)`
- D) `public static int main(String[] args)`

**Question 3:** What is the file extension for Java source files?
- A) .class
- B) .java
- C) .jar
- D) .javac

**Question 4:** Which command is used to compile a Java program?
- A) java
- B) javac
- C) compile
- D) javacompile

**Question 5:** What does the following code print?
```java
System.out.print("Hello ");
System.out.println("World");
```
- A) Hello World (on same line)
- B) Hello World (on different lines)
- C) HelloWorld
- D) Error

**Question 6:** Java is case-sensitive. True or False?
- A) True
- B) False

**Question 7:** What character is used for single-line comments in Java?
- A) #
- B) //
- C) /* */
- D) --

**Question 8:** Which of the following is NOT a valid Java identifier?
- A) myVariable
- B) _variable
- C) 2ndVariable
- D) $variable

**Question 9:** What is the output of `System.out.println(10 + 20);`?
- A) 10 + 20
- B) 1020
- C) 30
- D) Error

**Question 10:** What does WORA stand for in Java?
- A) Write Once, Read Anywhere
- B) Write Once, Run Anywhere
- C) Write Only, Run Always
- D) Work Once, Repeat Always

### Quiz Answers
1. A, 2. C, 3. B, 4. B, 5. A, 6. A, 7. B, 8. C, 9. C, 10. B

### Section 1 Homework Assignments

1. Write a program that prints your name, age, and favorite hobby
2. Create a program that calculates the area of a rectangle (length � width)
3. Write a program that prints a simple ASCII art pattern

---

## Section 2: Data Types and Variables
**Duration: 1.5 Weeks (15-20 hours)**

### Learning Objectives
- Understand primitive and reference data types
- Declare and initialize variables
- Perform type conversion and casting
- Work with constants and literals

### 2.1 Understanding Variables

A variable is a container that holds data that can be changed during program execution. In Java, every variable must have a data type.

**Variable Declaration Syntax:**
```java
dataType variableName;
dataType variableName = value; // Declaration with initialization
```

### 2.2 Primitive Data Types

Java has 8 primitive data types:

| Data Type | Size    | Range                                    | Default | Example          |
|-----------|---------|------------------------------------------|---------|------------------|
| byte      | 1 byte  | -128 to 127                              | 0       | byte b = 100;    |
| short     | 2 bytes | -32,768 to 32,767                        | 0       | short s = 1000;  |
| int       | 4 bytes | -2^31 to 2^31-1                          | 0       | int i = 50000;   |
| long      | 8 bytes | -2^63 to 2^63-1                          | 0L      | long l = 100000L;|
| float     | 4 bytes | ~6-7 decimal digits                      | 0.0f    | float f = 5.75f; |
| double    | 8 bytes | ~15 decimal digits                       | 0.0d    | double d = 5.75; |
| char      | 2 bytes | 0 to 65,535 (Unicode characters)         | '\u0000'| char c = 'A';    |
| boolean   | 1 bit   | true or false                            | false   | boolean b = true;|

**Example 4: DataTypesDemo.java**

```java
public class DataTypesDemo {
    public static void main(String[] args) {
        // Integer types
        byte myByte = 100;
        short myShort = 5000;
        int myInt = 100000;
        long myLong = 15000000000L; // Note the 'L' suffix

        // Floating-point types
        float myFloat = 5.99f; // Note the 'f' suffix
        double myDouble = 19.99;

        // Character type
        char myChar = 'A';

        // Boolean type
        boolean myBoolean = true;

        // Printing all variables
        System.out.println("byte: " + myByte);
        System.out.println("short: " + myShort);
        System.out.println("int: " + myInt);
        System.out.println("long: " + myLong);
        System.out.println("float: " + myFloat);
        System.out.println("double: " + myDouble);
        System.out.println("char: " + myChar);
        System.out.println("boolean: " + myBoolean);
    }
}
```

**How to Run:**
```bash
javac DataTypesDemo.java
java DataTypesDemo
```

### 2.3 Reference Data Types

Reference types refer to objects. The most common reference type is `String`.

**Example 5: StringDemo.java**

```java
public class StringDemo {
    public static void main(String[] args) {
        // String declaration and initialization
        String greeting = "Hello, Java!";
        String name = "John Doe";

        // String concatenation
        String message = greeting + " My name is " + name;
        System.out.println(message);

        // String methods
        System.out.println("Length: " + greeting.length());
        System.out.println("Uppercase: " + greeting.toUpperCase());
        System.out.println("Lowercase: " + greeting.toLowerCase());
        System.out.println("Character at index 0: " + greeting.charAt(0));
        System.out.println("Substring: " + greeting.substring(0, 5));

        // String comparison
        String str1 = "Hello";
        String str2 = "Hello";
        String str3 = "hello";

        System.out.println("str1 equals str2: " + str1.equals(str2));
        System.out.println("str1 equals str3: " + str1.equals(str3));
        System.out.println("str1 equalsIgnoreCase str3: " + str1.equalsIgnoreCase(str3));
    }
}
```

### 2.4 Type Conversion and Casting

**Widening Casting (Automatic):** Converting smaller type to larger type
```
byte � short � int � long � float � double
```

**Narrowing Casting (Manual):** Converting larger type to smaller type
```
double � float � long � int � short � byte
```

**Example 6: TypeCastingDemo.java**

```java
public class TypeCastingDemo {
    public static void main(String[] args) {
        // Widening Casting (Automatic)
        int myInt = 9;
        double myDouble = myInt; // Automatic casting: int to double
        System.out.println("Int value: " + myInt);
        System.out.println("Double value: " + myDouble);

        // Narrowing Casting (Manual)
        double anotherDouble = 9.78;
        int anotherInt = (int) anotherDouble; // Manual casting: double to int
        System.out.println("Double value: " + anotherDouble);
        System.out.println("Int value: " + anotherInt); // Decimal part is lost

        // Be careful with narrowing
        int bigNumber = 130;
        byte byteNumber = (byte) bigNumber; // May lose data
        System.out.println("Original int: " + bigNumber);
        System.out.println("Casted byte: " + byteNumber); // Result: -126 (overflow)

        // Casting in expressions
        int x = 10;
        int y = 3;
        double result = (double) x / y; // Cast one operand to get decimal result
        System.out.println("Result: " + result);
    }
}
```

### 2.5 Constants and Final Variables

Constants are variables whose values cannot be changed once assigned. Use the `final` keyword.

**Example 7: ConstantsDemo.java**

```java
public class ConstantsDemo {
    public static void main(String[] args) {
        // Declaring constants
        final double PI = 3.14159;
        final int MAX_STUDENTS = 30;

        // Using constants
        double radius = 5.0;
        double area = PI * radius * radius;

        System.out.println("PI: " + PI);
        System.out.println("Maximum students: " + MAX_STUDENTS);
        System.out.println("Circle area: " + area);

        // This would cause an error:
        // PI = 3.14; // Error: cannot assign a value to final variable PI
    }
}
```

**Naming Convention for Constants:**
- Use UPPERCASE letters
- Separate words with underscores
- Example: `MAX_VALUE`, `MIN_AGE`, `DEFAULT_COLOR`

### 2.6 Variable Scope

**Example 8: VariableScopeDemo.java**

```java
public class VariableScopeDemo {
    // Class-level variable (instance variable)
    static int classVariable = 100;

    public static void main(String[] args) {
        // Method-level variable (local variable)
        int methodVariable = 50;

        System.out.println("Class variable: " + classVariable);
        System.out.println("Method variable: " + methodVariable);

        // Block scope
        if (true) {
            int blockVariable = 25;
            System.out.println("Block variable: " + blockVariable);
            System.out.println("Can access method variable: " + methodVariable);
        }

        // This would cause an error:
        // System.out.println(blockVariable); // Error: cannot find symbol
    }
}
```

### 2.7 Practice Exercise: Temperature Converter

**Example 9: TemperatureConverter.java**

```java
public class TemperatureConverter {
    public static void main(String[] args) {
        // Constants for conversion
        final double FAHRENHEIT_TO_CELSIUS_RATIO = 5.0 / 9.0;
        final int FAHRENHEIT_OFFSET = 32;

        // Temperature in Fahrenheit
        double fahrenheit = 98.6;

        // Convert to Celsius
        double celsius = (fahrenheit - FAHRENHEIT_OFFSET) * FAHRENHEIT_TO_CELSIUS_RATIO;

        // Convert Celsius back to Fahrenheit
        double backToFahrenheit = (celsius / FAHRENHEIT_TO_CELSIUS_RATIO) + FAHRENHEIT_OFFSET;

        System.out.println("Original Fahrenheit: " + fahrenheit);
        System.out.println("Converted to Celsius: " + celsius);
        System.out.println("Back to Fahrenheit: " + backToFahrenheit);

        // Kelvin conversion
        final double CELSIUS_TO_KELVIN_OFFSET = 273.15;
        double kelvin = celsius + CELSIUS_TO_KELVIN_OFFSET;
        System.out.println("Temperature in Kelvin: " + kelvin);
    }
}
```

### Section 2 Quiz

**Question 1:** What is the size of an `int` in Java?
- A) 2 bytes
- B) 4 bytes
- C) 8 bytes
- D) 16 bytes

**Question 2:** Which data type would you use to store the value 3.14159?
- A) int
- B) float
- C) double
- D) byte

**Question 3:** What is the output of the following code?
```java
int x = 5;
double y = x;
System.out.println(y);
```
- A) 5
- B) 5.0
- C) Error
- D) 5.00000

**Question 4:** Which keyword is used to declare a constant in Java?
- A) const
- B) constant
- C) final
- D) static

**Question 5:** What happens when you cast a double to an int?
- A) The decimal part is rounded
- B) The decimal part is truncated (removed)
- C) An error occurs
- D) Nothing changes

**Question 6:** Which of the following is NOT a primitive data type?
- A) int
- B) String
- C) boolean
- D) char

**Question 7:** What is the default value of a boolean variable?
- A) true
- B) false
- C) 0
- D) null

**Question 8:** Which suffix is used for long literals?
- A) l or L
- B) f or F
- C) d or D
- D) No suffix needed

**Question 9:** What is the range of a byte data type?
- A) 0 to 255
- B) -128 to 127
- C) -32768 to 32767
- D) -256 to 255

**Question 10:** Which method is used to find the length of a String?
- A) size()
- B) length()
- C) getLength()
- D) count()

### Quiz Answers
1. B, 2. C, 3. B, 4. C, 5. B, 6. B, 7. B, 8. A, 9. B, 10. B

### Section 2 Homework Assignments

1. Write a program that declares variables of all 8 primitive types and prints their values
2. Create a currency converter that converts USD to EUR, GBP, and JPY
3. Write a program that calculates the area and perimeter of a circle using constants

---

## Section 3: Operators and Control Flow
**Duration: 1.5 Weeks (15-20 hours)**

### Learning Objectives
- Master different types of operators
- Understand conditional statements (if, else, switch)
- Work with loops (for, while, do-while)
- Control loop execution with break and continue

### 3.1 Arithmetic Operators

| Operator | Description       | Example   | Result |
|----------|-------------------|-----------|--------|
| +        | Addition          | 5 + 3     | 8      |
| -        | Subtraction       | 5 - 3     | 2      |
| *        | Multiplication    | 5 * 3     | 15     |
| /        | Division          | 5 / 3     | 1      |
| %        | Modulus (Remainder)| 5 % 3    | 2      |

**Example 10: ArithmeticOperators.java**

```java
public class ArithmeticOperators {
    public static void main(String[] args) {
        int a = 10;
        int b = 3;

        System.out.println("a = " + a + ", b = " + b);
        System.out.println("a + b = " + (a + b));
        System.out.println("a - b = " + (a - b));
        System.out.println("a * b = " + (a * b));
        System.out.println("a / b = " + (a / b)); // Integer division
        System.out.println("a % b = " + (a % b)); // Remainder

        // Decimal division
        double c = 10.0;
        double d = 3.0;
        System.out.println("c / d = " + (c / d));

        // Increment and Decrement
        int x = 5;
        System.out.println("x = " + x);
        System.out.println("x++ = " + (x++)); // Post-increment: use then increase
        System.out.println("x = " + x);
        System.out.println("++x = " + (++x)); // Pre-increment: increase then use
        System.out.println("x = " + x);
    }
}
```

### 3.2 Comparison (Relational) Operators

| Operator | Description              | Example | Result |
|----------|--------------------------|---------|--------|
| ==       | Equal to                 | 5 == 5  | true   |
| !=       | Not equal to             | 5 != 3  | true   |
| >        | Greater than             | 5 > 3   | true   |
| <        | Less than                | 5 < 3   | false  |
| >=       | Greater than or equal to | 5 >= 5  | true   |
| <=       | Less than or equal to    | 5 <= 3  | false  |

### 3.3 Logical Operators

| Operator | Description | Example            | Result |
|----------|-------------|--------------------|--------|
| &&       | Logical AND | true && false      | false  |
| \|\|     | Logical OR  | true \|\| false    | true   |
| !        | Logical NOT | !true              | false  |

**Example 11: LogicalOperators.java**

```java
public class LogicalOperators {
    public static void main(String[] args) {
        int age = 25;
        boolean hasLicense = true;

        // AND operator
        if (age >= 18 && hasLicense) {
            System.out.println("You can drive!");
        }

        // OR operator
        boolean isWeekend = false;
        boolean isHoliday = true;

        if (isWeekend || isHoliday) {
            System.out.println("No work today!");
        }

        // NOT operator
        boolean isRaining = false;
        if (!isRaining) {
            System.out.println("Go for a walk!");
        }

        // Complex conditions
        int score = 85;
        if (score >= 90 && score <= 100) {
            System.out.println("Grade: A");
        } else if (score >= 80 && score < 90) {
            System.out.println("Grade: B");
        }
    }
}
```

### 3.4 If-Else Statements

**Syntax:**
```java
if (condition) {
    // code executed if condition is true
} else if (anotherCondition) {
    // code executed if anotherCondition is true
} else {
    // code executed if all conditions are false
}
```

**Example 12: GradeCalculator.java**

```java
public class GradeCalculator {
    public static void main(String[] args) {
        int score = 87;
        char grade;

        if (score >= 90) {
            grade = 'A';
        } else if (score >= 80) {
            grade = 'B';
        } else if (score >= 70) {
            grade = 'C';
        } else if (score >= 60) {
            grade = 'D';
        } else {
            grade = 'F';
        }

        System.out.println("Score: " + score);
        System.out.println("Grade: " + grade);

        // Nested if statements
        if (grade != 'F') {
            System.out.println("You passed!");
            if (grade == 'A') {
                System.out.println("Excellent work!");
            }
        } else {
            System.out.println("You need to study more.");
        }
    }
}
```

### 3.5 Ternary Operator

A shorthand for if-else statements.

**Syntax:** `variable = (condition) ? valueIfTrue : valueIfFalse;`

**Example 13: TernaryOperator.java**

```java
public class TernaryOperator {
    public static void main(String[] args) {
        int age = 20;

        // Using if-else
        String status1;
        if (age >= 18) {
            status1 = "Adult";
        } else {
            status1 = "Minor";
        }

        // Using ternary operator
        String status2 = (age >= 18) ? "Adult" : "Minor";

        System.out.println("Status: " + status2);

        // Finding maximum
        int a = 10, b = 20;
        int max = (a > b) ? a : b;
        System.out.println("Maximum: " + max);

        // Nested ternary (use sparingly for readability)
        int num = 0;
        String result = (num > 0) ? "Positive" : (num < 0) ? "Negative" : "Zero";
        System.out.println("Number is: " + result);
    }
}
```

### 3.6 Switch Statement

**Syntax:**
```java
switch (expression) {
    case value1:
        // code
        break;
    case value2:
        // code
        break;
    default:
        // code
}
```

**Example 14: DayOfWeek.java**

```java
public class DayOfWeek {
    public static void main(String[] args) {
        int day = 3;
        String dayName;

        switch (day) {
            case 1:
                dayName = "Monday";
                break;
            case 2:
                dayName = "Tuesday";
                break;
            case 3:
                dayName = "Wednesday";
                break;
            case 4:
                dayName = "Thursday";
                break;
            case 5:
                dayName = "Friday";
                break;
            case 6:
                dayName = "Saturday";
                break;
            case 7:
                dayName = "Sunday";
                break;
            default:
                dayName = "Invalid day";
        }

        System.out.println("Day " + day + " is " + dayName);

        // Switch with multiple cases
        char grade = 'B';
        switch (grade) {
            case 'A':
            case 'B':
                System.out.println("Excellent!");
                break;
            case 'C':
                System.out.println("Good!");
                break;
            case 'D':
                System.out.println("Passed!");
                break;
            case 'F':
                System.out.println("Failed!");
                break;
            default:
                System.out.println("Invalid grade");
        }
    }
}
```

### 3.7 While Loop

**Syntax:**
```java
while (condition) {
    // code to execute
}
```

**Example 15: WhileLoopDemo.java**

```java
public class WhileLoopDemo {
    public static void main(String[] args) {
        // Basic while loop
        int count = 1;
        while (count <= 5) {
            System.out.println("Count: " + count);
            count++;
        }

        // Sum of numbers
        int sum = 0;
        int num = 1;
        while (num <= 10) {
            sum += num;
            num++;
        }
        System.out.println("Sum of 1 to 10: " + sum);

        // User input simulation
        int attempts = 0;
        int password = 1234;
        int userInput = 0;

        while (userInput != password && attempts < 3) {
            attempts++;
            // Simulating user input (in real program, you'd use Scanner)
            userInput = (attempts == 2) ? 1234 : 0;

            if (userInput != password) {
                System.out.println("Wrong password. Attempt " + attempts);
            }
        }

        if (userInput == password) {
            System.out.println("Access granted!");
        } else {
            System.out.println("Access denied!");
        }
    }
}
```

### 3.8 Do-While Loop

**Syntax:**
```java
do {
    // code to execute
} while (condition);
```

**Key Difference:** Do-while executes at least once before checking the condition.

**Example 16: DoWhileDemo.java**

```java
public class DoWhileDemo {
    public static void main(String[] args) {
        // Basic do-while loop
        int count = 1;
        do {
            System.out.println("Count: " + count);
            count++;
        } while (count <= 5);

        // Do-while executes at least once
        int x = 10;
        do {
            System.out.println("This prints even though x > 5");
        } while (x < 5);

        // Menu simulation
        int choice = 0;
        int menuCount = 0;

        do {
            menuCount++;
            System.out.println("\n--- Menu ---");
            System.out.println("1. Option 1");
            System.out.println("2. Option 2");
            System.out.println("3. Exit");

            // Simulating user choice
            choice = (menuCount < 3) ? menuCount : 3;

            switch (choice) {
                case 1:
                    System.out.println("You selected option 1");
                    break;
                case 2:
                    System.out.println("You selected option 2");
                    break;
                case 3:
                    System.out.println("Exiting...");
                    break;
                default:
                    System.out.println("Invalid choice");
            }
        } while (choice != 3);
    }
}
```

### 3.9 For Loop

**Syntax:**
```java
for (initialization; condition; update) {
    // code to execute
}
```

**Example 17: ForLoopDemo.java**

```java
public class ForLoopDemo {
    public static void main(String[] args) {
        // Basic for loop
        for (int i = 1; i <= 5; i++) {
            System.out.println("Iteration: " + i);
        }

        // Loop in reverse
        for (int i = 10; i >= 1; i--) {
            System.out.println("Countdown: " + i);
        }

        // Loop with step
        for (int i = 0; i <= 20; i += 5) {
            System.out.println("Number: " + i);
        }

        // Nested loops - Multiplication table
        System.out.println("\nMultiplication Table:");
        for (int i = 1; i <= 5; i++) {
            for (int j = 1; j <= 5; j++) {
                System.out.print((i * j) + "\t");
            }
            System.out.println();
        }

        // Printing patterns
        System.out.println("\nStar Pattern:");
        for (int i = 1; i <= 5; i++) {
            for (int j = 1; j <= i; j++) {
                System.out.print("* ");
            }
            System.out.println();
        }
    }
}
```

### 3.10 Break and Continue Statements

**Example 18: BreakContinueDemo.java**

```java
public class BreakContinueDemo {
    public static void main(String[] args) {
        // Break statement - exits the loop
        System.out.println("Break example:");
        for (int i = 1; i <= 10; i++) {
            if (i == 6) {
                break; // Exit loop when i is 6
            }
            System.out.println(i);
        }

        // Continue statement - skips current iteration
        System.out.println("\nContinue example:");
        for (int i = 1; i <= 10; i++) {
            if (i % 2 == 0) {
                continue; // Skip even numbers
            }
            System.out.println(i);
        }

        // Break in nested loops
        System.out.println("\nBreak in nested loop:");
        for (int i = 1; i <= 3; i++) {
            for (int j = 1; j <= 3; j++) {
                if (j == 2) {
                    break; // Only breaks inner loop
                }
                System.out.println("i=" + i + ", j=" + j);
            }
        }

        // Labeled break
        System.out.println("\nLabeled break:");
        outer:
        for (int i = 1; i <= 3; i++) {
            for (int j = 1; j <= 3; j++) {
                if (i == 2 && j == 2) {
                    break outer; // Breaks outer loop
                }
                System.out.println("i=" + i + ", j=" + j);
            }
        }
    }
}
```

### 3.11 Enhanced For Loop (For-Each)

**Example 19: EnhancedForLoop.java**

```java
public class EnhancedForLoop {
    public static void main(String[] args) {
        // Array of numbers
        int[] numbers = {10, 20, 30, 40, 50};

        // Traditional for loop
        System.out.println("Traditional for loop:");
        for (int i = 0; i < numbers.length; i++) {
            System.out.println(numbers[i]);
        }

        // Enhanced for loop
        System.out.println("\nEnhanced for loop:");
        for (int num : numbers) {
            System.out.println(num);
        }

        // Array of strings
        String[] fruits = {"Apple", "Banana", "Orange", "Mango"};

        System.out.println("\nFruits:");
        for (String fruit : fruits) {
            System.out.println(fruit);
        }

        // Calculate sum using enhanced for loop
        int sum = 0;
        for (int num : numbers) {
            sum += num;
        }
        System.out.println("\nSum: " + sum);
    }
}
```

### 3.12 Practice: Number Guessing Game

**Example 20: NumberGuessing.java**

```java
public class NumberGuessing {
    public static void main(String[] args) {
        int secretNumber = 42;
        int maxAttempts = 5;
        boolean won = false;

        System.out.println("Number Guessing Game!");
        System.out.println("I'm thinking of a number between 1 and 100.");
        System.out.println("You have " + maxAttempts + " attempts.\n");

        // Simulating guesses
        int[] guesses = {25, 60, 40, 42, 50};

        for (int attempt = 1; attempt <= maxAttempts; attempt++) {
            int guess = guesses[attempt - 1];
            System.out.println("Attempt " + attempt + ": You guessed " + guess);

            if (guess == secretNumber) {
                System.out.println("Congratulations! You won!");
                won = true;
                break;
            } else if (guess < secretNumber) {
                System.out.println("Too low!");
            } else {
                System.out.println("Too high!");
            }
        }

        if (!won) {
            System.out.println("\nGame Over! The number was " + secretNumber);
        }
    }
}
```

### Section 3 Quiz

**Question 1:** What is the result of `10 % 3`?
- A) 3
- B) 1
- C) 0
- D) 3.33

**Question 2:** Which operator is used for logical AND?
- A) &
- B) &&
- C) ||
- D) |

**Question 3:** What is the output of `int x = 5; System.out.println(++x);`?
- A) 5
- B) 6
- C) 7
- D) Error

**Question 4:** Which loop always executes at least once?
- A) while
- B) for
- C) do-while
- D) None

**Question 5:** What does the `break` statement do?
- A) Skips the current iteration
- B) Exits the loop
- C) Restarts the loop
- D) Does nothing

**Question 6:** What is the ternary operator syntax?
- A) `condition ? true : false`
- B) `condition : true ? false`
- C) `true ? condition : false`
- D) `if condition then true else false`

**Question 7:** In a switch statement, what happens if you omit the `break` statement?
- A) Compilation error
- B) The program crashes
- C) Fall-through occurs (next case executes)
- D) The switch ends

**Question 8:** What does the `continue` statement do in a loop?
- A) Exits the loop
- B) Skips to the next iteration
- C) Restarts the loop from beginning
- D) Pauses the loop

**Question 9:** Which loop is best for iterating through an array when you don't need the index?
- A) for loop
- B) while loop
- C) enhanced for loop (for-each)
- D) do-while loop

**Question 10:** What is the output of:
```java
for (int i = 0; i < 5; i++) {
    if (i == 3) break;
}
System.out.println(i);
```
- A) 3
- B) 4
- C) 5
- D) Compilation error

### Quiz Answers
1. B, 2. B, 3. B, 4. C, 5. B, 6. A, 7. C, 8. B, 9. C, 10. D (i is out of scope)

### Section 3 Homework Assignments

1. Write a program that prints the Fibonacci sequence up to n terms
2. Create a program that checks if a number is prime
3. Write a program that prints a diamond pattern using nested loops
4. Create a simple calculator using switch statements

---

## Section 4: Object-Oriented Programming Basics
**Duration: 2 Weeks (20-30 hours)**

### Learning Objectives
- Understand classes and objects
- Learn about methods and constructors
- Master access modifiers
- Understand the principles of encapsulation
- Work with the `this` keyword

### 4.1 Introduction to OOP

Object-Oriented Programming (OOP) is a programming paradigm based on the concept of "objects" which contain data (fields) and code (methods).

**Four Pillars of OOP:**
1. **Encapsulation** - Bundling data and methods together
2. **Inheritance** - Creating new classes from existing ones
3. **Polymorphism** - Objects taking multiple forms
4. **Abstraction** - Hiding complex implementation details

### 4.2 Classes and Objects

**Class:** A blueprint or template for creating objects
**Object:** An instance of a class

**Syntax:**
```java
class ClassName {
    // Fields (attributes)
    // Methods (behaviors)
}
```

**Example 21: Person.java**

```java
// Define a class
class Person {
    // Fields (instance variables)
    String name;
    int age;
    String city;

    // Method to display information
    void displayInfo() {
        System.out.println("Name: " + name);
        System.out.println("Age: " + age);
        System.out.println("City: " + city);
    }

    // Method with parameters
    void greet(String greeting) {
        System.out.println(greeting + ", my name is " + name);
    }
}

public class PersonDemo {
    public static void main(String[] args) {
        // Creating objects
        Person person1 = new Person();
        person1.name = "John Doe";
        person1.age = 30;
        person1.city = "New York";

        Person person2 = new Person();
        person2.name = "Jane Smith";
        person2.age = 25;
        person2.city = "Los Angeles";

        // Using objects
        System.out.println("Person 1:");
        person1.displayInfo();
        person1.greet("Hello");

        System.out.println("\nPerson 2:");
        person2.displayInfo();
        person2.greet("Hi");
    }
}
```

**How to Run:**
```bash
javac PersonDemo.java
java PersonDemo
```

### 4.3 Constructors

A constructor is a special method used to initialize objects. It has the same name as the class and no return type.

**Example 22: Car.java**

```java
class Car {
    String brand;
    String model;
    int year;
    double price;

    // Default constructor
    Car() {
        brand = "Unknown";
        model = "Unknown";
        year = 0;
        price = 0.0;
    }

    // Parameterized constructor
    Car(String brand, String model, int year, double price) {
        this.brand = brand;
        this.model = model;
        this.year = year;
        this.price = price;
    }

    // Constructor with partial parameters
    Car(String brand, String model) {
        this.brand = brand;
        this.model = model;
        this.year = 2024;
        this.price = 25000.0;
    }

    void displayDetails() {
        System.out.println("Brand: " + brand);
        System.out.println("Model: " + model);
        System.out.println("Year: " + year);
        System.out.println("Price: $" + price);
    }
}

public class CarDemo {
    public static void main(String[] args) {
        // Using default constructor
        Car car1 = new Car();
        System.out.println("Car 1:");
        car1.displayDetails();

        // Using parameterized constructor
        Car car2 = new Car("Toyota", "Camry", 2023, 28000.0);
        System.out.println("\nCar 2:");
        car2.displayDetails();

        // Using partial constructor
        Car car3 = new Car("Honda", "Civic");
        System.out.println("\nCar 3:");
        car3.displayDetails();
    }
}
```

### 4.4 The `this` Keyword

`this` refers to the current object instance.

**Uses of `this`:**
1. Differentiate between instance variables and parameters
2. Call other constructors
3. Pass current object as parameter
4. Return current object

**Example 23: Employee.java**

```java
class Employee {
    String name;
    int id;
    double salary;

    // Using this to distinguish between fields and parameters
    Employee(String name, int id, double salary) {
        this.name = name;
        this.id = id;
        this.salary = salary;
    }

    // Constructor chaining
    Employee(String name, int id) {
        this(name, id, 50000.0); // Calls the main constructor
    }

    // Method that returns current object
    Employee updateSalary(double newSalary) {
        this.salary = newSalary;
        return this; // Returns current object for method chaining
    }

    Employee updateName(String newName) {
        this.name = newName;
        return this;
    }

    void displayInfo() {
        System.out.println("ID: " + this.id);
        System.out.println("Name: " + this.name);
        System.out.println("Salary: $" + this.salary);
    }
}

public class EmployeeDemo {
    public static void main(String[] args) {
        Employee emp1 = new Employee("Alice Johnson", 101, 60000);
        emp1.displayInfo();

        System.out.println("\nEmployee with default salary:");
        Employee emp2 = new Employee("Bob Williams", 102);
        emp2.displayInfo();

        System.out.println("\nMethod chaining:");
        Employee emp3 = new Employee("Charlie Brown", 103);
        emp3.updateName("Charles Brown").updateSalary(75000);
        emp3.displayInfo();
    }
}
```

### 4.5 Access Modifiers

Control the visibility of classes, methods, and fields.

| Modifier  | Class | Package | Subclass | World |
|-----------|-------|---------|----------|-------|
| public    |      |        |         |      |
| protected |      |        |         |      |
| default   |      |        |         |      |
| private   |      |        |         |      |

**Example 24: BankAccount.java**

```java
class BankAccount {
    // Private fields (encapsulation)
    private String accountNumber;
    private String accountHolder;
    private double balance;

    // Public constructor
    public BankAccount(String accountNumber, String accountHolder, double initialBalance) {
        this.accountNumber = accountNumber;
        this.accountHolder = accountHolder;
        this.balance = initialBalance;
    }

    // Public getter methods
    public String getAccountNumber() {
        return accountNumber;
    }

    public String getAccountHolder() {
        return accountHolder;
    }

    public double getBalance() {
        return balance;
    }

    // Public setter with validation
    public void setAccountHolder(String accountHolder) {
        if (accountHolder != null && !accountHolder.isEmpty()) {
            this.accountHolder = accountHolder;
        }
    }

    // Public methods for operations
    public void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
            System.out.println("Deposited: $" + amount);
        } else {
            System.out.println("Invalid deposit amount");
        }
    }

    public void withdraw(double amount) {
        if (amount > 0 && amount <= balance) {
            balance -= amount;
            System.out.println("Withdrawn: $" + amount);
        } else {
            System.out.println("Invalid withdrawal amount or insufficient funds");
        }
    }

    public void displayAccountInfo() {
        System.out.println("Account Number: " + accountNumber);
        System.out.println("Account Holder: " + accountHolder);
        System.out.println("Balance: $" + balance);
    }
}

public class BankAccountDemo {
    public static void main(String[] args) {
        BankAccount account = new BankAccount("123456789", "John Doe", 1000.0);

        account.displayAccountInfo();
        System.out.println();

        account.deposit(500);
        account.withdraw(200);
        System.out.println();

        account.displayAccountInfo();

        // Cannot access private fields directly
        // account.balance = 5000; // Error: balance has private access

        // Must use public methods
        System.out.println("\nCurrent balance: $" + account.getBalance());
    }
}
```

### 4.6 Static Members

Static members belong to the class rather than instances.

**Example 25: Counter.java**

```java
class Counter {
    // Static variable - shared by all instances
    static int count = 0;

    // Instance variable - unique to each instance
    int instanceNumber;

    // Constructor
    Counter() {
        count++; // Increment shared counter
        instanceNumber = count; // Assign unique number
    }

    // Static method
    static void displayTotalCount() {
        System.out.println("Total counters created: " + count);
    }

    // Instance method
    void displayInstanceNumber() {
        System.out.println("This is counter #" + instanceNumber);
    }
}

class MathUtils {
    // Static constant
    public static final double PI = 3.14159;

    // Static utility methods
    public static int add(int a, int b) {
        return a + b;
    }

    public static double circleArea(double radius) {
        return PI * radius * radius;
    }

    public static int max(int a, int b) {
        return (a > b) ? a : b;
    }
}

public class StaticDemo {
    public static void main(String[] args) {
        // Creating counter objects
        Counter c1 = new Counter();
        Counter c2 = new Counter();
        Counter c3 = new Counter();

        c1.displayInstanceNumber();
        c2.displayInstanceNumber();
        c3.displayInstanceNumber();

        // Calling static method using class name
        Counter.displayTotalCount();

        System.out.println();

        // Using static utility methods
        System.out.println("Addition: " + MathUtils.add(5, 3));
        System.out.println("Circle area: " + MathUtils.circleArea(5));
        System.out.println("Maximum: " + MathUtils.max(10, 20));
        System.out.println("PI value: " + MathUtils.PI);
    }
}
```

### 4.7 Method Overloading

Multiple methods with the same name but different parameters.

**Example 26: Calculator.java**

```java
class Calculator {
    // Overloaded add methods
    int add(int a, int b) {
        return a + b;
    }

    int add(int a, int b, int c) {
        return a + b + c;
    }

    double add(double a, double b) {
        return a + b;
    }

    // Overloaded multiply methods
    int multiply(int a, int b) {
        return a * b;
    }

    double multiply(double a, double b) {
        return a * b;
    }

    // Overloaded display methods
    void display(int num) {
        System.out.println("Integer: " + num);
    }

    void display(double num) {
        System.out.println("Double: " + num);
    }

    void display(String text) {
        System.out.println("String: " + text);
    }

    void display(int num1, int num2) {
        System.out.println("Two integers: " + num1 + ", " + num2);
    }
}

public class CalculatorDemo {
    public static void main(String[] args) {
        Calculator calc = new Calculator();

        // Calling overloaded methods
        System.out.println("Adding two ints: " + calc.add(5, 3));
        System.out.println("Adding three ints: " + calc.add(5, 3, 2));
        System.out.println("Adding two doubles: " + calc.add(5.5, 3.2));

        System.out.println("\nMultiplication:");
        System.out.println("Int multiply: " + calc.multiply(4, 5));
        System.out.println("Double multiply: " + calc.multiply(4.5, 2.0));

        System.out.println("\nDisplay methods:");
        calc.display(42);
        calc.display(3.14);
        calc.display("Hello Java");
        calc.display(10, 20);
    }
}
```

### 4.8 Arrays of Objects

**Example 27: StudentManagement.java**

```java
class Student {
    private int id;
    private String name;
    private double gpa;

    public Student(int id, String name, double gpa) {
        this.id = id;
        this.name = name;
        this.gpa = gpa;
    }

    public int getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public double getGpa() {
        return gpa;
    }

    public void displayInfo() {
        System.out.printf("ID: %d, Name: %s, GPA: %.2f%n", id, name, gpa);
    }
}

public class StudentManagement {
    public static void main(String[] args) {
        // Create array of Student objects
        Student[] students = new Student[5];

        // Initialize array
        students[0] = new Student(101, "Alice", 3.8);
        students[1] = new Student(102, "Bob", 3.5);
        students[2] = new Student(103, "Charlie", 3.9);
        students[3] = new Student(104, "Diana", 3.7);
        students[4] = new Student(105, "Eve", 3.6);

        // Display all students
        System.out.println("All Students:");
        for (Student student : students) {
            student.displayInfo();
        }

        // Find student with highest GPA
        Student topStudent = students[0];
        for (Student student : students) {
            if (student.getGpa() > topStudent.getGpa()) {
                topStudent = student;
            }
        }

        System.out.println("\nTop Student:");
        topStudent.displayInfo();

        // Calculate average GPA
        double totalGpa = 0;
        for (Student student : students) {
            totalGpa += student.getGpa();
        }
        double averageGpa = totalGpa / students.length;
        System.out.printf("%nAverage GPA: %.2f%n", averageGpa);
    }
}
```

### 4.9 Practical Project: Library Management System

**Example 28: LibrarySystem.java**

```java
class Book {
    private String isbn;
    private String title;
    private String author;
    private boolean isAvailable;

    public Book(String isbn, String title, String author) {
        this.isbn = isbn;
        this.title = title;
        this.author = author;
        this.isAvailable = true;
    }

    public String getIsbn() {
        return isbn;
    }

    public String getTitle() {
        return title;
    }

    public String getAuthor() {
        return author;
    }

    public boolean isAvailable() {
        return isAvailable;
    }

    public void borrowBook() {
        if (isAvailable) {
            isAvailable = false;
            System.out.println("Book borrowed successfully: " + title);
        } else {
            System.out.println("Book is not available: " + title);
        }
    }

    public void returnBook() {
        isAvailable = true;
        System.out.println("Book returned successfully: " + title);
    }

    public void displayInfo() {
        System.out.printf("ISBN: %s | Title: %s | Author: %s | Available: %s%n",
                         isbn, title, author, isAvailable ? "Yes" : "No");
    }
}

class Library {
    private Book[] books;
    private int bookCount;

    public Library(int capacity) {
        books = new Book[capacity];
        bookCount = 0;
    }

    public void addBook(Book book) {
        if (bookCount < books.length) {
            books[bookCount] = book;
            bookCount++;
            System.out.println("Book added: " + book.getTitle());
        } else {
            System.out.println("Library is full!");
        }
    }

    public void displayAllBooks() {
        System.out.println("\n=== Library Catalog ===");
        for (int i = 0; i < bookCount; i++) {
            books[i].displayInfo();
        }
    }

    public Book findBookByIsbn(String isbn) {
        for (int i = 0; i < bookCount; i++) {
            if (books[i].getIsbn().equals(isbn)) {
                return books[i];
            }
        }
        return null;
    }

    public void displayAvailableBooks() {
        System.out.println("\n=== Available Books ===");
        boolean found = false;
        for (int i = 0; i < bookCount; i++) {
            if (books[i].isAvailable()) {
                books[i].displayInfo();
                found = true;
            }
        }
        if (!found) {
            System.out.println("No books available.");
        }
    }
}

public class LibrarySystem {
    public static void main(String[] args) {
        // Create library
        Library library = new Library(10);

        // Add books
        library.addBook(new Book("978-0134685991", "Effective Java", "Joshua Bloch"));
        library.addBook(new Book("978-0596009205", "Head First Java", "Kathy Sierra"));
        library.addBook(new Book("978-0132350884", "Clean Code", "Robert Martin"));
        library.addBook(new Book("978-0201633610", "Design Patterns", "Gang of Four"));

        // Display all books
        library.displayAllBooks();

        // Borrow a book
        System.out.println();
        Book book = library.findBookByIsbn("978-0134685991");
        if (book != null) {
            book.borrowBook();
        }

        // Display available books
        library.displayAvailableBooks();

        // Return the book
        System.out.println();
        if (book != null) {
            book.returnBook();
        }

        // Display available books again
        library.displayAvailableBooks();
    }
}
```

**How to Run:**
```bash
javac LibrarySystem.java
java LibrarySystem
```

### Section 4 Quiz

**Question 1:** What is a class in Java?
- A) An instance of an object
- B) A blueprint for creating objects
- C) A method
- D) A variable

**Question 2:** What is the name of the method used to initialize an object?
- A) Initializer
- B) Starter
- C) Constructor
- D) Builder

**Question 3:** Which keyword refers to the current object?
- A) self
- B) current
- C) this
- D) me

**Question 4:** What is the default access modifier for a class member?
- A) public
- B) private
- C) protected
- D) package-private (default)

**Question 5:** Can you have multiple methods with the same name in a class?
- A) No, never
- B) Yes, if they have different parameters (overloading)
- C) Yes, if they have different return types
- D) Only in abstract classes

**Question 6:** What does the `static` keyword mean?
- A) The member belongs to the class, not instances
- B) The member cannot be changed
- C) The member is private
- D) The member is final

**Question 7:** Which access modifier makes a member accessible only within its own class?
- A) public
- B) private
- C) protected
- D) default

**Question 8:** What is encapsulation?
- A) Hiding implementation details and data
- B) Creating multiple classes
- C) Inheriting from parent classes
- D) Using static methods

**Question 9:** Can a constructor have a return type?
- A) Yes, it must return the object
- B) Yes, but only void
- C) No, constructors don't have return types
- D) Only if it's private

**Question 10:** What is the purpose of getter and setter methods?
- A) To make code longer
- B) To provide controlled access to private fields
- C) To create constructors
- D) To define static methods

### Quiz Answers
1. B, 2. C, 3. C, 4. D, 5. B, 6. A, 7. B, 8. A, 9. C, 10. B

### Section 4 Homework Assignments

1. Create a `Rectangle` class with length and width, including methods to calculate area and perimeter
2. Design a `ShoppingCart` class that can add items, remove items, and calculate total price
3. Build a `BankAccount` class with deposit, withdraw, and transfer methods
4. Create a `Student` class with methods to add grades and calculate average

---

*This guide continues with Sections 5-8 covering Advanced OOP, Collections, Exception Handling, and Advanced Topics...*

## Section 5: Advanced OOP Concepts
**Duration: 2 Weeks (20-30 hours)**

### Learning Objectives
- Master inheritance and its types
- Understand polymorphism (method overriding)
- Work with abstract classes
- Create and implement interfaces
- Learn about inner and anonymous classes

### 5.1 Inheritance

Inheritance allows a class to inherit properties and methods from another class.

**Key Terms:**
- **Superclass (Parent):** The class being inherited from
- **Subclass (Child):** The class that inherits
- **extends:** Keyword used for inheritance

**Example 29: Animal.java**

```java
// Superclass
class Animal {
    protected String name;
    protected int age;

    public Animal(String name, int age) {
        this.name = name;
        this.age = age;
    }

    public void eat() {
        System.out.println(name + " is eating.");
    }

    public void sleep() {
        System.out.println(name + " is sleeping.");
    }

    public void displayInfo() {
        System.out.println("Name: " + name);
        System.out.println("Age: " + age);
    }
}

// Subclass
class Dog extends Animal {
    private String breed;

    public Dog(String name, int age, String breed) {
        super(name, age); // Call parent constructor
        this.breed = breed;
    }

    // Additional method specific to Dog
    public void bark() {
        System.out.println(name + " is barking: Woof! Woof!");
    }

    // Override parent method
    @Override
    public void displayInfo() {
        super.displayInfo(); // Call parent method
        System.out.println("Breed: " + breed);
    }
}

// Another subclass
class Cat extends Animal {
    private String color;

    public Cat(String name, int age, String color) {
        super(name, age);
        this.color = color;
    }

    public void meow() {
        System.out.println(name + " is meowing: Meow! Meow!");
    }

    @Override
    public void displayInfo() {
        super.displayInfo();
        System.out.println("Color: " + color);
    }
}

public class InheritanceDemo {
    public static void main(String[] args) {
        Dog dog = new Dog("Buddy", 3, "Golden Retriever");
        System.out.println("=== Dog Info ===");
        dog.displayInfo();
        dog.eat();
        dog.sleep();
        dog.bark();

        System.out.println("\n=== Cat Info ===");
        Cat cat = new Cat("Whiskers", 2, "White");
        cat.displayInfo();
        cat.eat();
        cat.sleep();
        cat.meow();
    }
}
```

**How to Run:**
```bash
javac InheritanceDemo.java
java InheritanceDemo
```

### 5.2 Method Overriding

Method overriding allows a subclass to provide a specific implementation of a method already defined in its superclass.

**Rules for Overriding:**
1. Method name must be the same
2. Parameters must be the same
3. Return type must be the same or a subtype
4. Access modifier cannot be more restrictive
5. Cannot override static, final, or private methods

**Example 30: Shape.java**

```java
class Shape {
    protected String color;

    public Shape(String color) {
        this.color = color;
    }

    // Method to be overridden
    public double calculateArea() {
        return 0.0;
    }

    public void displayInfo() {
        System.out.println("This is a " + color + " shape");
    }
}

class Circle extends Shape {
    private double radius;

    public Circle(String color, double radius) {
        super(color);
        this.radius = radius;
    }

    @Override
    public double calculateArea() {
        return Math.PI * radius * radius;
    }

    @Override
    public void displayInfo() {
        super.displayInfo();
        System.out.println("Shape type: Circle");
        System.out.println("Radius: " + radius);
        System.out.println("Area: " + calculateArea());
    }
}

class Rectangle extends Shape {
    private double length;
    private double width;

    public Rectangle(String color, double length, double width) {
        super(color);
        this.length = length;
        this.width = width;
    }

    @Override
    public double calculateArea() {
        return length * width;
    }

    @Override
    public void displayInfo() {
        super.displayInfo();
        System.out.println("Shape type: Rectangle");
        System.out.println("Length: " + length);
        System.out.println("Width: " + width);
        System.out.println("Area: " + calculateArea());
    }
}

class Triangle extends Shape {
    private double base;
    private double height;

    public Triangle(String color, double base, double height) {
        super(color);
        this.base = base;
        this.height = height;
    }

    @Override
    public double calculateArea() {
        return 0.5 * base * height;
    }

    @Override
    public void displayInfo() {
        super.displayInfo();
        System.out.println("Shape type: Triangle");
        System.out.println("Base: " + base);
        System.out.println("Height: " + height);
        System.out.println("Area: " + calculateArea());
    }
}

public class PolymorphismDemo {
    public static void main(String[] args) {
        // Polymorphism - parent reference, child object
        Shape shape1 = new Circle("Red", 5.0);
        Shape shape2 = new Rectangle("Blue", 4.0, 6.0);
        Shape shape3 = new Triangle("Green", 3.0, 4.0);

        System.out.println("=== Circle ===");
        shape1.displayInfo();

        System.out.println("\n=== Rectangle ===");
        shape2.displayInfo();

        System.out.println("\n=== Triangle ===");
        shape3.displayInfo();

        // Array of shapes
        System.out.println("\n=== All Shapes ===");
        Shape[] shapes = {shape1, shape2, shape3};
        for (Shape shape : shapes) {
            System.out.println("Area: " + shape.calculateArea());
        }
    }
}
```

### 5.3 The `super` Keyword

`super` is used to:
1. Call parent class constructors
2. Access parent class methods
3. Access parent class variables

**Example 31: Vehicle.java**

```java
class Vehicle {
    protected String brand;
    protected int year;

    public Vehicle(String brand, int year) {
        this.brand = brand;
        this.year = year;
        System.out.println("Vehicle constructor called");
    }

    public void start() {
        System.out.println("Vehicle is starting...");
    }

    public void displayInfo() {
        System.out.println("Brand: " + brand);
        System.out.println("Year: " + year);
    }
}

class ElectricCar extends Vehicle {
    private int batteryCapacity;

    public ElectricCar(String brand, int year, int batteryCapacity) {
        super(brand, year); // Call parent constructor
        this.batteryCapacity = batteryCapacity;
        System.out.println("ElectricCar constructor called");
    }

    @Override
    public void start() {
        super.start(); // Call parent method
        System.out.println("Electric motor activated!");
    }

    @Override
    public void displayInfo() {
        super.displayInfo(); // Call parent method
        System.out.println("Battery Capacity: " + batteryCapacity + " kWh");
    }

    public void charge() {
        System.out.println("Charging " + brand + "...");
    }
}

public class SuperKeywordDemo {
    public static void main(String[] args) {
        ElectricCar tesla = new ElectricCar("Tesla", 2024, 100);
        System.out.println();

        tesla.displayInfo();
        System.out.println();

        tesla.start();
        System.out.println();

        tesla.charge();
    }
}
```

### 5.4 Abstract Classes

Abstract classes cannot be instantiated and may contain abstract methods (methods without implementation).

**Key Points:**
- Use `abstract` keyword
- Can have both abstract and concrete methods
- Abstract methods must be implemented by subclasses
- Can have constructors and instance variables

**Example 32: Employee.java**

```java
// Abstract class
abstract class Employee {
    protected String name;
    protected int id;
    protected double baseSalary;

    public Employee(String name, int id, double baseSalary) {
        this.name = name;
        this.id = id;
        this.baseSalary = baseSalary;
    }

    // Abstract method - must be implemented by subclasses
    public abstract double calculateSalary();

    // Abstract method
    public abstract String getJobTitle();

    // Concrete method
    public void displayInfo() {
        System.out.println("ID: " + id);
        System.out.println("Name: " + name);
        System.out.println("Job Title: " + getJobTitle());
        System.out.println("Salary: $" + calculateSalary());
    }

    // Concrete method
    public void clockIn() {
        System.out.println(name + " has clocked in.");
    }
}

class FullTimeEmployee extends Employee {
    private double bonus;

    public FullTimeEmployee(String name, int id, double baseSalary, double bonus) {
        super(name, id, baseSalary);
        this.bonus = bonus;
    }

    @Override
    public double calculateSalary() {
        return baseSalary + bonus;
    }

    @Override
    public String getJobTitle() {
        return "Full-Time Employee";
    }
}

class PartTimeEmployee extends Employee {
    private int hoursWorked;
    private double hourlyRate;

    public PartTimeEmployee(String name, int id, int hoursWorked, double hourlyRate) {
        super(name, id, 0);
        this.hoursWorked = hoursWorked;
        this.hourlyRate = hourlyRate;
    }

    @Override
    public double calculateSalary() {
        return hoursWorked * hourlyRate;
    }

    @Override
    public String getJobTitle() {
        return "Part-Time Employee";
    }
}

class Contractor extends Employee {
    private int projectsCompleted;
    private double ratePerProject;

    public Contractor(String name, int id, int projectsCompleted, double ratePerProject) {
        super(name, id, 0);
        this.projectsCompleted = projectsCompleted;
        this.ratePerProject = ratePerProject;
    }

    @Override
    public double calculateSalary() {
        return projectsCompleted * ratePerProject;
    }

    @Override
    public String getJobTitle() {
        return "Contractor";
    }
}

public class AbstractClassDemo {
    public static void main(String[] args) {
        // Cannot instantiate abstract class
        // Employee emp = new Employee("John", 1, 5000); // Error

        Employee emp1 = new FullTimeEmployee("Alice Johnson", 101, 60000, 5000);
        Employee emp2 = new PartTimeEmployee("Bob Smith", 102, 80, 25);
        Employee emp3 = new Contractor("Charlie Brown", 103, 5, 2000);

        System.out.println("=== Employee 1 ===");
        emp1.displayInfo();
        emp1.clockIn();

        System.out.println("\n=== Employee 2 ===");
        emp2.displayInfo();
        emp2.clockIn();

        System.out.println("\n=== Employee 3 ===");
        emp3.displayInfo();
        emp3.clockIn();

        // Polymorphism with abstract class
        System.out.println("\n=== Total Payroll ===");
        Employee[] employees = {emp1, emp2, emp3};
        double totalPayroll = 0;
        for (Employee emp : employees) {
            totalPayroll += emp.calculateSalary();
        }
        System.out.println("Total Payroll: $" + totalPayroll);
    }
}
```

### 5.5 Interfaces

An interface is a completely abstract class that contains only abstract methods and constants.

**Key Points:**
- Use `interface` keyword
- All methods are public and abstract by default
- All variables are public, static, and final
- A class can implement multiple interfaces
- Use `implements` keyword

**Example 33: Drawable.java**

```java
// Interface
interface Drawable {
    void draw(); // public abstract by default
}

interface Resizable {
    void resize(int width, int height);
}

// Class implementing single interface
class Circle implements Drawable {
    private double radius;

    public Circle(double radius) {
        this.radius = radius;
    }

    @Override
    public void draw() {
        System.out.println("Drawing a circle with radius: " + radius);
    }
}

// Class implementing multiple interfaces
class Rectangle implements Drawable, Resizable {
    private int width;
    private int height;

    public Rectangle(int width, int height) {
        this.width = width;
        this.height = height;
    }

    @Override
    public void draw() {
        System.out.println("Drawing a rectangle: " + width + "x" + height);
    }

    @Override
    public void resize(int width, int height) {
        this.width = width;
        this.height = height;
        System.out.println("Rectangle resized to: " + width + "x" + height);
    }
}

public class InterfaceDemo {
    public static void main(String[] args) {
        Circle circle = new Circle(5.0);
        circle.draw();

        System.out.println();

        Rectangle rect = new Rectangle(10, 20);
        rect.draw();
        rect.resize(15, 25);
        rect.draw();

        // Polymorphism with interfaces
        System.out.println("\n=== Drawing all shapes ===");
        Drawable[] shapes = {circle, rect};
        for (Drawable shape : shapes) {
            shape.draw();
        }
    }
}
```

### 5.6 Advanced Interface Features (Java 8+)

**Example 34: PaymentSystem.java**

```java
interface Payment {
    // Abstract method
    void processPayment(double amount);

    // Default method (Java 8+)
    default void printReceipt() {
        System.out.println("Payment receipt printed.");
    }

    // Static method (Java 8+)
    static void validateAmount(double amount) {
        if (amount <= 0) {
            System.out.println("Invalid amount!");
        } else {
            System.out.println("Amount validated: $" + amount);
        }
    }
}

class CreditCardPayment implements Payment {
    private String cardNumber;

    public CreditCardPayment(String cardNumber) {
        this.cardNumber = cardNumber;
    }

    @Override
    public void processPayment(double amount) {
        System.out.println("Processing credit card payment of $" + amount);
        System.out.println("Card: **** **** **** " + cardNumber.substring(12));
    }

    // Can override default method
    @Override
    public void printReceipt() {
        System.out.println("Credit card receipt printed.");
    }
}

class PayPalPayment implements Payment {
    private String email;

    public PayPalPayment(String email) {
        this.email = email;
    }

    @Override
    public void processPayment(double amount) {
        System.out.println("Processing PayPal payment of $" + amount);
        System.out.println("Account: " + email);
    }

    // Using default method as-is
}

public class PaymentSystemDemo {
    public static void main(String[] args) {
        // Validate amount using static method
        Payment.validateAmount(100.0);
        System.out.println();

        // Credit card payment
        Payment payment1 = new CreditCardPayment("1234567890123456");
        payment1.processPayment(100.0);
        payment1.printReceipt();

        System.out.println();

        // PayPal payment
        Payment payment2 = new PayPalPayment("user@example.com");
        payment2.processPayment(75.50);
        payment2.printReceipt(); // Uses default implementation
    }
}
```

### 5.7 Abstract Class vs Interface

| Feature | Abstract Class | Interface |
|---------|---------------|-----------|
| Methods | Can have abstract and concrete | All abstract (except default/static in Java 8+) |
| Variables | Can have any type | Only public static final |
| Constructor | Can have | Cannot have |
| Multiple Inheritance | No (extends one class) | Yes (implements multiple interfaces) |
| Access Modifiers | Any | Public only |
| When to Use | Shared code among related classes | Define a contract for unrelated classes |

### 5.8 Inner Classes

**Example 35: OuterClass.java**

```java
class OuterClass {
    private int outerValue = 100;

    // Member inner class
    class InnerClass {
        private int innerValue = 50;

        void display() {
            System.out.println("Outer value: " + outerValue);
            System.out.println("Inner value: " + innerValue);
        }
    }

    // Static nested class
    static class StaticNestedClass {
        private int nestedValue = 75;

        void display() {
            System.out.println("Static nested class value: " + nestedValue);
            // Cannot access outerValue directly
        }
    }

    // Method with local inner class
    void demonstrateLocalInnerClass() {
        final int localValue = 25;

        // Local inner class
        class LocalInnerClass {
            void display() {
                System.out.println("Local value: " + localValue);
                System.out.println("Outer value: " + outerValue);
            }
        }

        LocalInnerClass local = new LocalInnerClass();
        local.display();
    }
}

public class InnerClassDemo {
    public static void main(String[] args) {
        // Member inner class
        OuterClass outer = new OuterClass();
        OuterClass.InnerClass inner = outer.new InnerClass();
        System.out.println("=== Member Inner Class ===");
        inner.display();

        // Static nested class
        System.out.println("\n=== Static Nested Class ===");
        OuterClass.StaticNestedClass nested = new OuterClass.StaticNestedClass();
        nested.display();

        // Local inner class
        System.out.println("\n=== Local Inner Class ===");
        outer.demonstrateLocalInnerClass();
    }
}
```

### 5.9 Anonymous Classes

**Example 36: AnonymousClass.java**

```java
interface Greeting {
    void greet(String name);
}

abstract class Animal {
    abstract void makeSound();
}

public class AnonymousClassDemo {
    public static void main(String[] args) {
        // Anonymous class implementing interface
        Greeting greeting = new Greeting() {
            @Override
            public void greet(String name) {
                System.out.println("Hello, " + name + "!");
            }
        };
        greeting.greet("John");

        // Anonymous class extending abstract class
        Animal dog = new Animal() {
            @Override
            void makeSound() {
                System.out.println("Woof! Woof!");
            }
        };
        dog.makeSound();

        // Anonymous class with additional methods
        Animal cat = new Animal() {
            private String color = "White";

            @Override
            void makeSound() {
                System.out.println("Meow! Meow!");
                System.out.println("I am a " + color + " cat");
            }
        };
        cat.makeSound();
    }
}
```

### 5.10 Practical Project: E-Commerce System

**Example 37: ECommerceSystem.java**

```java
// Interface for payment processing
interface PaymentProcessor {
    boolean processPayment(double amount);
    String getPaymentMethod();
}

// Abstract class for products
abstract class Product {
    protected int id;
    protected String name;
    protected double price;
    protected int stock;

    public Product(int id, String name, double price, int stock) {
        this.id = id;
        this.name = name;
        this.price = price;
        this.stock = stock;
    }

    public abstract String getCategory();

    public boolean isAvailable(int quantity) {
        return stock >= quantity;
    }

    public void reduceStock(int quantity) {
        stock -= quantity;
    }

    public void displayInfo() {
        System.out.printf("ID: %d | Name: %s | Price: $%.2f | Stock: %d | Category: %s%n",
                         id, name, price, stock, getCategory());
    }

    public double getPrice() {
        return price;
    }

    public String getName() {
        return name;
    }
}

// Concrete product classes
class Electronics extends Product {
    private String brand;

    public Electronics(int id, String name, double price, int stock, String brand) {
        super(id, name, price, stock);
        this.brand = brand;
    }

    @Override
    public String getCategory() {
        return "Electronics";
    }
}

class Clothing extends Product {
    private String size;

    public Clothing(int id, String name, double price, int stock, String size) {
        super(id, name, price, stock);
        this.size = size;
    }

    @Override
    public String getCategory() {
        return "Clothing";
    }
}

// Payment implementations
class CreditCard implements PaymentProcessor {
    private String cardNumber;

    public CreditCard(String cardNumber) {
        this.cardNumber = cardNumber;
    }

    @Override
    public boolean processPayment(double amount) {
        System.out.printf("Processing credit card payment of $%.2f%n", amount);
        return true;
    }

    @Override
    public String getPaymentMethod() {
        return "Credit Card";
    }
}

class Cash implements PaymentProcessor {
    @Override
    public boolean processPayment(double amount) {
        System.out.printf("Processing cash payment of $%.2f%n", amount);
        return true;
    }

    @Override
    public String getPaymentMethod() {
        return "Cash";
    }
}

// Shopping cart item
class CartItem {
    private Product product;
    private int quantity;

    public CartItem(Product product, int quantity) {
        this.product = product;
        this.quantity = quantity;
    }

    public double getTotalPrice() {
        return product.getPrice() * quantity;
    }

    public Product getProduct() {
        return product;
    }

    public int getQuantity() {
        return quantity;
    }
}

// Shopping cart
class ShoppingCart {
    private CartItem[] items;
    private int itemCount;

    public ShoppingCart(int capacity) {
        items = new CartItem[capacity];
        itemCount = 0;
    }

    public void addItem(Product product, int quantity) {
        if (product.isAvailable(quantity)) {
            items[itemCount] = new CartItem(product, quantity);
            itemCount++;
            System.out.println("Added to cart: " + product.getName());
        } else {
            System.out.println("Insufficient stock for: " + product.getName());
        }
    }

    public double calculateTotal() {
        double total = 0;
        for (int i = 0; i < itemCount; i++) {
            total += items[i].getTotalPrice();
        }
        return total;
    }

    public void displayCart() {
        System.out.println("\n=== Shopping Cart ===");
        for (int i = 0; i < itemCount; i++) {
            CartItem item = items[i];
            System.out.printf("%s x %d = $%.2f%n",
                             item.getProduct().getName(),
                             item.getQuantity(),
                             item.getTotalPrice());
        }
        System.out.printf("Total: $%.2f%n", calculateTotal());
    }

    public boolean checkout(PaymentProcessor payment) {
        double total = calculateTotal();
        System.out.println("\n=== Checkout ===");
        System.out.println("Payment Method: " + payment.getPaymentMethod());

        if (payment.processPayment(total)) {
            // Reduce stock
            for (int i = 0; i < itemCount; i++) {
                CartItem item = items[i];
                item.getProduct().reduceStock(item.getQuantity());
            }
            System.out.println("Order completed successfully!");
            return true;
        }

        System.out.println("Payment failed!");
        return false;
    }
}

public class ECommerceSystem {
    public static void main(String[] args) {
        // Create products
        Product laptop = new Electronics(1, "Laptop", 999.99, 10, "Dell");
        Product phone = new Electronics(2, "Smartphone", 699.99, 15, "Samsung");
        Product shirt = new Clothing(3, "T-Shirt", 29.99, 50, "L");
        Product jeans = new Clothing(4, "Jeans", 59.99, 30, "32");

        // Display products
        System.out.println("=== Available Products ===");
        laptop.displayInfo();
        phone.displayInfo();
        shirt.displayInfo();
        jeans.displayInfo();

        // Create shopping cart
        ShoppingCart cart = new ShoppingCart(10);

        // Add items to cart
        System.out.println();
        cart.addItem(laptop, 1);
        cart.addItem(shirt, 2);
        cart.addItem(jeans, 1);

        // Display cart
        cart.displayCart();

        // Checkout
        PaymentProcessor payment = new CreditCard("1234-5678-9012-3456");
        cart.checkout(payment);

        // Display updated stock
        System.out.println("\n=== Updated Stock ===");
        laptop.displayInfo();
        shirt.displayInfo();
        jeans.displayInfo();
    }
}
```

**How to Run:**
```bash
javac ECommerceSystem.java
java ECommerceSystem
```

### Section 5 Quiz

**Question 1:** What keyword is used for inheritance in Java?
- A) inherits
- B) extends
- C) implements
- D) inherit

**Question 2:** Can a class extend multiple classes in Java?
- A) Yes
- B) No
- C) Only if they're abstract
- D) Only with interfaces

**Question 3:** What is the purpose of the @Override annotation?
- A) Required for method overriding
- B) Indicates method overriding for compiler checking
- C) Makes a method abstract
- D) Prevents method overriding

**Question 4:** Which keyword is used to call the parent class constructor?
- A) parent()
- B) base()
- C) super()
- D) this()

**Question 5:** Can an abstract class have a constructor?
- A) No, never
- B) Yes
- C) Only if it has no abstract methods
- D) Only if it's public

**Question 6:** How many interfaces can a class implement?
- A) Only one
- B) Only two
- C) Multiple (no limit)
- D) None

**Question 7:** What is the difference between abstract class and interface?
- A) No difference
- B) Abstract class can have concrete methods, interface cannot (before Java 8)
- C) Interface can have constructors
- D) Abstract class cannot have methods

**Question 8:** Can an interface extend another interface?
- A) Yes
- B) No
- C) Only if both are abstract
- D) Only in Java 8+

**Question 9:** What is polymorphism?
- A) Multiple constructors
- B) Objects taking multiple forms
- C) Multiple inheritance
- D) Method overloading

**Question 10:** Can you instantiate an abstract class?
- A) Yes
- B) No
- C) Only if it has no abstract methods
- D) Only with super()

### Quiz Answers
1. B, 2. B, 3. B, 4. C, 5. B, 6. C, 7. B, 8. A, 9. B, 10. B

### Section 5 Homework Assignments

1. Create a `BankAccount` hierarchy with `SavingsAccount` and `CheckingAccount` subclasses
2. Design an interface `Sortable` and implement it in a `Student` class
3. Build an abstract class `Game` with concrete subclasses for different game types
4. Create a vehicle hierarchy with interface for `Drivable` and `Refuelable`

---

## Section 6: Collections and Data Structures
**Duration: 2 Weeks (20-25 hours)**

### Learning Objectives
- Understand the Java Collections Framework
- Master ArrayList and LinkedList
- Work with HashSet and HashMap
- Learn about iterators
- Implement sorting and searching

### 6.1 Introduction to Collections

The Collections Framework provides interfaces and classes to store and manipulate groups of objects.

**Core Interfaces:**
- `List` - Ordered collection (can contain duplicates)
- `Set` - Collection that cannot contain duplicates
- `Map` - Object that maps keys to values
- `Queue` - Collection for holding elements prior to processing

### 6.2 ArrayList

Dynamic array that can grow or shrink.

**Example 38: ArrayListDemo.java**

```java
import java.util.ArrayList;
import java.util.Collections;

public class ArrayListDemo {
    public static void main(String[] args) {
        // Creating ArrayList
        ArrayList<String> fruits = new ArrayList<>();

        // Adding elements
        fruits.add("Apple");
        fruits.add("Banana");
        fruits.add("Orange");
        fruits.add("Mango");

        System.out.println("Fruits: " + fruits);

        // Adding at specific index
        fruits.add(1, "Grapes");
        System.out.println("After adding Grapes: " + fruits);

        // Accessing elements
        System.out.println("First fruit: " + fruits.get(0));
        System.out.println("Third fruit: " + fruits.get(2));

        // Size
        System.out.println("Number of fruits: " + fruits.size());

        // Checking if element exists
        System.out.println("Contains Banana? " + fruits.contains("Banana"));

        // Removing elements
        fruits.remove("Orange");
        System.out.println("After removing Orange: " + fruits);

        fruits.remove(0);
        System.out.println("After removing first element: " + fruits);

        // Iterating through ArrayList
        System.out.println("\nIterating through fruits:");
        for (String fruit : fruits) {
            System.out.println("- " + fruit);
        }

        // Sorting
        Collections.sort(fruits);
        System.out.println("\nSorted fruits: " + fruits);

        // Clear all elements
        fruits.clear();
        System.out.println("After clear: " + fruits);
        System.out.println("Is empty? " + fruits.isEmpty());
    }
}
```

### 6.3 LinkedList

Doubly-linked list implementation.

**Example 39: LinkedListDemo.java**

```java
import java.util.LinkedList;

public class LinkedListDemo {
    public static void main(String[] args) {
        LinkedList<Integer> numbers = new LinkedList<>();

        // Adding elements
        numbers.add(10);
        numbers.add(20);
        numbers.add(30);

        // Adding at beginning and end
        numbers.addFirst(5);
        numbers.addLast(40);

        System.out.println("LinkedList: " + numbers);

        // Accessing elements
        System.out.println("First: " + numbers.getFirst());
        System.out.println("Last: " + numbers.getLast());
        System.out.println("Element at index 2: " + numbers.get(2));

        // Removing elements
        numbers.removeFirst();
        numbers.removeLast();
        System.out.println("After removing first and last: " + numbers);

        // Using as a queue
        LinkedList<String> queue = new LinkedList<>();
        queue.offer("First");
        queue.offer("Second");
        queue.offer("Third");

        System.out.println("\nQueue: " + queue);
        System.out.println("Poll (remove head): " + queue.poll());
        System.out.println("After poll: " + queue);

        // Using as a stack
        LinkedList<String> stack = new LinkedList<>();
        stack.push("Bottom");
        stack.push("Middle");
        stack.push("Top");

        System.out.println("\nStack: " + stack);
        System.out.println("Pop: " + stack.pop());
        System.out.println("After pop: " + stack);
    }
}
```

### 6.4 HashSet

Collection that contains no duplicate elements.

**Example 40: HashSetDemo.java**

```java
import java.util.HashSet;

public class HashSetDemo {
    public static void main(String[] args) {
        HashSet<String> set = new HashSet<>();

        // Adding elements
        set.add("Java");
        set.add("Python");
        set.add("JavaScript");
        set.add("Java"); // Duplicate - won't be added

        System.out.println("Set: " + set);
        System.out.println("Size: " + set.size());

        // Checking existence
        System.out.println("Contains Java? " + set.contains("Java"));
        System.out.println("Contains C++? " + set.contains("C++"));

        // Removing element
        set.remove("Python");
        System.out.println("After removing Python: " + set);

        // Iterating
        System.out.println("\nIterating through set:");
        for (String language : set) {
            System.out.println("- " + language);
        }

        // Set operations
        HashSet<Integer> set1 = new HashSet<>();
        set1.add(1);
        set1.add(2);
        set1.add(3);

        HashSet<Integer> set2 = new HashSet<>();
        set2.add(3);
        set2.add(4);
        set2.add(5);

        // Union
        HashSet<Integer> union = new HashSet<>(set1);
        union.addAll(set2);
        System.out.println("\nUnion: " + union);

        // Intersection
        HashSet<Integer> intersection = new HashSet<>(set1);
        intersection.retainAll(set2);
        System.out.println("Intersection: " + intersection);

        // Difference
        HashSet<Integer> difference = new HashSet<>(set1);
        difference.removeAll(set2);
        System.out.println("Difference (set1 - set2): " + difference);
    }
}
```

### 6.5 HashMap

Stores key-value pairs.

**Example 41: HashMapDemo.java**

```java
import java.util.HashMap;
import java.util.Map;

public class HashMapDemo {
    public static void main(String[] args) {
        HashMap<String, Integer> scores = new HashMap<>();

        // Adding key-value pairs
        scores.put("Alice", 95);
        scores.put("Bob", 87);
        scores.put("Charlie", 92);
        scores.put("Diana", 88);

        System.out.println("Scores: " + scores);

        // Accessing values
        System.out.println("Alice's score: " + scores.get("Alice"));
        System.out.println("Bob's score: " + scores.get("Bob"));

        // Checking if key exists
        System.out.println("Contains Eve? " + scores.containsKey("Eve"));

        // Checking if value exists
        System.out.println("Contains score 95? " + scores.containsValue(95));

        // Updating value
        scores.put("Alice", 98); // Updates existing value
        System.out.println("Updated scores: " + scores);

        // Removing entry
        scores.remove("Bob");
        System.out.println("After removing Bob: " + scores);

        // Size
        System.out.println("Number of entries: " + scores.size());

        // Iterating through HashMap
        System.out.println("\nIterating through entries:");
        for (Map.Entry<String, Integer> entry : scores.entrySet()) {
            System.out.println(entry.getKey() + ": " + entry.getValue());
        }

        // Iterating through keys only
        System.out.println("\nAll students:");
        for (String name : scores.keySet()) {
            System.out.println("- " + name);
        }

        // Iterating through values only
        System.out.println("\nAll scores:");
        for (Integer score : scores.values()) {
            System.out.println("- " + score);
        }
    }
}
```

### 6.6 Iterators

**Example 42: IteratorDemo.java**

```java
import java.util.ArrayList;
import java.util.Iterator;

public class IteratorDemo {
    public static void main(String[] args) {
        ArrayList<String> cities = new ArrayList<>();
        cities.add("New York");
        cities.add("London");
        cities.add("Tokyo");
        cities.add("Paris");

        // Using Iterator
        System.out.println("Using Iterator:");
        Iterator<String> iterator = cities.iterator();
        while (iterator.hasNext()) {
            String city = iterator.next();
            System.out.println(city);
        }

        // Removing elements while iterating
        System.out.println("\nRemoving cities starting with 'L':");
        iterator = cities.iterator();
        while (iterator.hasNext()) {
            String city = iterator.next();
            if (city.startsWith("L")) {
                iterator.remove();
            }
        }
        System.out.println("After removal: " + cities);
    }
}
```

### 6.7 Practical Project: Student Management System

**Example 43: StudentManagementSystem.java**

```java
import java.util.*;

class Student {
    private int id;
    private String name;
    private double gpa;
    private ArrayList<String> courses;

    public Student(int id, String name, double gpa) {
        this.id = id;
        this.name = name;
        this.gpa = gpa;
        this.courses = new ArrayList<>();
    }

    public void addCourse(String course) {
        courses.add(course);
    }

    public int getId() { return id; }
    public String getName() { return name; }
    public double getGpa() { return gpa; }
    public ArrayList<String> getCourses() { return courses; }

    @Override
    public String toString() {
        return String.format("ID: %d, Name: %s, GPA: %.2f, Courses: %s",
                           id, name, gpa, courses);
    }
}

public class StudentManagementSystem {
    private HashMap<Integer, Student> students;

    public StudentManagementSystem() {
        students = new HashMap<>();
    }

    public void addStudent(Student student) {
        students.put(student.getId(), student);
        System.out.println("Student added: " + student.getName());
    }

    public void removeStudent(int id) {
        Student removed = students.remove(id);
        if (removed != null) {
            System.out.println("Student removed: " + removed.getName());
        } else {
            System.out.println("Student not found with ID: " + id);
        }
    }

    public Student findStudent(int id) {
        return students.get(id);
    }

    public void displayAllStudents() {
        System.out.println("\n=== All Students ===");
        for (Student student : students.values()) {
            System.out.println(student);
        }
    }

    public void displayTopStudents(int n) {
        ArrayList<Student> studentList = new ArrayList<>(students.values());
        studentList.sort((s1, s2) -> Double.compare(s2.getGpa(), s1.getGpa()));

        System.out.println("\n=== Top " + n + " Students ===");
        for (int i = 0; i < Math.min(n, studentList.size()); i++) {
            System.out.println(studentList.get(i));
        }
    }

    public static void main(String[] args) {
        StudentManagementSystem sms = new StudentManagementSystem();

        // Adding students
        Student s1 = new Student(101, "Alice Johnson", 3.8);
        s1.addCourse("Math");
        s1.addCourse("Physics");
        sms.addStudent(s1);

        Student s2 = new Student(102, "Bob Smith", 3.5);
        s2.addCourse("English");
        s2.addCourse("History");
        sms.addStudent(s2);

        Student s3 = new Student(103, "Charlie Brown", 3.9);
        s3.addCourse("Chemistry");
        s3.addCourse("Biology");
        sms.addStudent(s3);

        // Display all students
        sms.displayAllStudents();

        // Find specific student
        System.out.println("\n=== Finding Student 102 ===");
        Student found = sms.findStudent(102);
        System.out.println(found);

        // Display top students
        sms.displayTopStudents(2);

        // Remove student
        System.out.println();
        sms.removeStudent(102);
        sms.displayAllStudents();
    }
}
```

### Section 6 Quiz

**Question 1:** Which collection allows duplicate elements?
- A) HashSet
- B) ArrayList
- C) TreeSet
- D) HashMap

**Question 2:** What is the time complexity for accessing an element in ArrayList by index?
- A) O(1)
- B) O(n)
- C) O(log n)
- D) O(n²)

**Question 3:** Which collection stores key-value pairs?
- A) ArrayList
- B) HashSet
- C) HashMap
- D) LinkedList

**Question 4:** Can HashSet contain duplicate elements?
- A) Yes
- B) No
- C) Only if they're different types
- D) Only with custom equals()

**Question 5:** Which method adds an element to ArrayList?
- A) insert()
- B) add()
- C) put()
- D) append()

**Question 6:** What happens when you add a duplicate key to HashMap?
- A) Error occurs
- B) Duplicate is ignored
- C) Value is updated
- D) Two entries with same key exist

**Question 7:** Which is faster for frequent insertions/deletions in the middle?
- A) ArrayList
- B) LinkedList
- C) Both same
- D) Depends on size

**Question 8:** What interface must be implemented to use an enhanced for loop?
- A) Iterator
- B) Iterable
- C) Collection
- D) List

**Question 9:** Which collection maintains insertion order?
- A) HashSet
- B) HashMap (Java 8+: LinkedHashMap)
- C) ArrayList
- D) TreeSet

**Question 10:** What method checks if a HashMap contains a specific key?
- A) contains()
- B) hasKey()
- C) containsKey()
- D) exists()

### Quiz Answers
1. B, 2. A, 3. C, 4. B, 5. B, 6. C, 7. B, 8. B, 9. C, 10. C

### Section 6 Homework Assignments

1. Create a phonebook application using HashMap
2. Implement a to-do list manager using ArrayList
3. Build a unique word counter using HashSet
4. Create an inventory system using multiple collections

---

## Section 7: Exception Handling and File I/O
**Duration: 2 Weeks (20-25 hours)**

### Learning Objectives
- Understand exception handling mechanism
- Use try-catch-finally blocks
- Create custom exceptions
- Read and write files
- Work with file paths and directories

### 7.1 Introduction to Exceptions

An exception is an event that disrupts the normal flow of program execution.

**Types of Exceptions:**
- **Checked Exceptions** - Must be caught or declared (IOException, SQLException)
- **Unchecked Exceptions** - Runtime exceptions (NullPointerException, ArrayIndexOutOfBoundsException)
- **Errors** - Serious problems (OutOfMemoryError, StackOverflowError)

### 7.2 Try-Catch Blocks

**Example 44: ExceptionHandling.java**

```java
public class ExceptionHandling {
    public static void main(String[] args) {
        // Basic try-catch
        try {
            int result = 10 / 0; // ArithmeticException
            System.out.println("Result: " + result);
        } catch (ArithmeticException e) {
            System.out.println("Error: Cannot divide by zero");
            System.out.println("Exception message: " + e.getMessage());
        }

        System.out.println("Program continues...");

        // Multiple catch blocks
        try {
            int[] numbers = {1, 2, 3};
            System.out.println(numbers[5]); // ArrayIndexOutOfBoundsException
        } catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("Error: Array index out of bounds");
        } catch (Exception e) {
            System.out.println("Error: Something went wrong");
        }

        // Try-catch-finally
        try {
            String text = null;
            System.out.println(text.length()); // NullPointerException
        } catch (NullPointerException e) {
            System.out.println("Error: Null reference");
        } finally {
            System.out.println("Finally block always executes");
        }

        // Nested try-catch
        try {
            try {
                int[] arr = new int[-5]; // NegativeArraySizeException
            } catch (NegativeArraySizeException e) {
                System.out.println("Inner catch: Negative array size");
            }

            int x = 10 / 0;
        } catch (ArithmeticException e) {
            System.out.println("Outer catch: Division by zero");
        }
    }
}
```

### 7.3 Throwing Exceptions

**Example 45: ThrowingExceptions.java**

```java
class AgeValidator {
    public static void validateAge(int age) throws IllegalArgumentException {
        if (age < 0) {
            throw new IllegalArgumentException("Age cannot be negative");
        }
        if (age < 18) {
            throw new IllegalArgumentException("Must be 18 or older");
        }
        System.out.println("Age is valid: " + age);
    }
}

public class ThrowingExceptions {
    public static void main(String[] args) {
        // Using throw
        try {
            AgeValidator.validateAge(25);
            AgeValidator.validateAge(15); // Will throw exception
        } catch (IllegalArgumentException e) {
            System.out.println("Validation error: " + e.getMessage());
        }

        // Method that throws exception
        try {
            riskyMethod();
        } catch (Exception e) {
            System.out.println("Caught: " + e.getMessage());
        }
    }

    public static void riskyMethod() throws Exception {
        throw new Exception("Something went wrong in riskyMethod");
    }
}
```

### 7.4 Custom Exceptions

**Example 46: CustomExceptions.java**

```java
// Custom checked exception
class InsufficientFundsException extends Exception {
    private double amount;

    public InsufficientFundsException(double amount) {
        super("Insufficient funds. Needed: $" + amount);
        this.amount = amount;
    }

    public double getAmount() {
        return amount;
    }
}

// Custom unchecked exception
class InvalidAccountException extends RuntimeException {
    public InvalidAccountException(String message) {
        super(message);
    }
}

class BankAccount {
    private double balance;
    private String accountNumber;

    public BankAccount(String accountNumber, double balance) {
        this.accountNumber = accountNumber;
        this.balance = balance;
    }

    public void withdraw(double amount) throws InsufficientFundsException {
        if (amount > balance) {
            throw new InsufficientFundsException(amount - balance);
        }
        balance -= amount;
        System.out.printf("Withdrawn: $%.2f, New balance: $%.2f%n", amount, balance);
    }

    public void deposit(double amount) {
        if (amount <= 0) {
            throw new InvalidAccountException("Deposit amount must be positive");
        }
        balance += amount;
        System.out.printf("Deposited: $%.2f, New balance: $%.2f%n", amount, balance);
    }

    public double getBalance() {
        return balance;
    }
}

public class CustomExceptions {
    public static void main(String[] args) {
        BankAccount account = new BankAccount("123456", 1000.0);

        try {
            account.deposit(500);
            account.withdraw(800);
            account.withdraw(1000); // Will throw InsufficientFundsException
        } catch (InsufficientFundsException e) {
            System.out.println("Error: " + e.getMessage());
            System.out.printf("Short by: $%.2f%n", e.getAmount());
        }

        try {
            account.deposit(-100); // Will throw InvalidAccountException
        } catch (InvalidAccountException e) {
            System.out.println("Error: " + e.getMessage());
        }
    }
}
```

### 7.5 File Writing

**Example 47: FileWriting.java**

```java
import java.io.*;

public class FileWriting {
    public static void main(String[] args) {
        // Writing to file using FileWriter
        try {
            FileWriter writer = new FileWriter("output.txt");
            writer.write("Hello, World!\n");
            writer.write("This is a test file.\n");
            writer.write("Java File I/O is easy!\n");
            writer.close();
            System.out.println("Successfully wrote to file: output.txt");
        } catch (IOException e) {
            System.out.println("Error writing to file: " + e.getMessage());
        }

        // Writing using BufferedWriter (more efficient)
        try (BufferedWriter bw = new BufferedWriter(new FileWriter("buffered_output.txt"))) {
            bw.write("Line 1\n");
            bw.write("Line 2\n");
            bw.write("Line 3\n");
            System.out.println("Successfully wrote using BufferedWriter");
        } catch (IOException e) {
            System.out.println("Error: " + e.getMessage());
        }

        // Appending to file
        try (FileWriter writer = new FileWriter("output.txt", true)) {
            writer.write("Appended line\n");
            System.out.println("Successfully appended to file");
        } catch (IOException e) {
            System.out.println("Error: " + e.getMessage());
        }
    }
}
```

### 7.6 File Reading

**Example 48: FileReading.java**

```java
import java.io.*;
import java.util.Scanner;

public class FileReading {
    public static void main(String[] args) {
        // Reading using FileReader
        try {
            FileReader reader = new FileReader("output.txt");
            int character;
            while ((character = reader.read()) != -1) {
                System.out.print((char) character);
            }
            reader.close();
        } catch (IOException e) {
            System.out.println("Error reading file: " + e.getMessage());
        }

        System.out.println("\n---");

        // Reading using BufferedReader (more efficient)
        try (BufferedReader br = new BufferedReader(new FileReader("output.txt"))) {
            String line;
            int lineNumber = 1;
            while ((line = br.readLine()) != null) {
                System.out.println(lineNumber + ": " + line);
                lineNumber++;
            }
        } catch (IOException e) {
            System.out.println("Error: " + e.getMessage());
        }

        System.out.println("---");

        // Reading using Scanner
        try {
            File file = new File("output.txt");
            Scanner scanner = new Scanner(file);
            while (scanner.hasNextLine()) {
                String line = scanner.nextLine();
                System.out.println(line);
            }
            scanner.close();
        } catch (FileNotFoundException e) {
            System.out.println("File not found: " + e.getMessage());
        }
    }
}
```

### 7.7 Working with Files and Directories

**Example 49: FileOperations.java**

```java
import java.io.File;
import java.io.IOException;

public class FileOperations {
    public static void main(String[] args) {
        // File information
        File file = new File("output.txt");

        if (file.exists()) {
            System.out.println("File exists: " + file.getName());
            System.out.println("Absolute path: " + file.getAbsolutePath());
            System.out.println("Size: " + file.length() + " bytes");
            System.out.println("Can read: " + file.canRead());
            System.out.println("Can write: " + file.canWrite());
            System.out.println("Is file: " + file.isFile());
            System.out.println("Is directory: " + file.isDirectory());
        } else {
            System.out.println("File does not exist");
        }

        // Creating a new file
        try {
            File newFile = new File("newfile.txt");
            if (newFile.createNewFile()) {
                System.out.println("\nCreated new file: " + newFile.getName());
            } else {
                System.out.println("File already exists");
            }
        } catch (IOException e) {
            System.out.println("Error creating file: " + e.getMessage());
        }

        // Working with directories
        File dir = new File("testdir");
        if (dir.mkdir()) {
            System.out.println("\nCreated directory: " + dir.getName());
        }

        // Listing files in directory
        File currentDir = new File(".");
        System.out.println("\nFiles in current directory:");
        String[] files = currentDir.list();
        if (files != null) {
            for (String filename : files) {
                System.out.println("- " + filename);
            }
        }

        // Deleting file
        File toDelete = new File("newfile.txt");
        if (toDelete.delete()) {
            System.out.println("\nDeleted: " + toDelete.getName());
        }
    }
}
```

### Section 7 Quiz

**Question 1:** What is the difference between checked and unchecked exceptions?
- A) No difference
- B) Checked must be caught or declared, unchecked don't have to be
- C) Checked are more serious
- D) Unchecked can't be caught

**Question 2:** Which block always executes regardless of exception?
- A) try
- B) catch
- C) finally
- D) throw

**Question 3:** Which keyword is used to manually throw an exception?
- A) throws
- B) throw
- C) try
- D) catch

**Question 4:** What is the parent class of all exceptions?
- A) Error
- B) RuntimeException
- C) Exception
- D) Throwable

**Question 5:** Which class is used for efficient file reading?
- A) FileReader
- B) BufferedReader
- C) Scanner
- D) All of the above

**Question 6:** How do you append to a file using FileWriter?
- A) FileWriter("file.txt", true)
- B) FileWriter("file.txt", "append")
- C) FileWriter("file.txt").append()
- D) FileWriter("file.txt", APPEND)

**Question 7:** What exception is thrown when a file is not found?
- A) IOException
- B) FileException
- C) FileNotFoundException
- D) NullPointerException

**Question 8:** Can you have multiple catch blocks for one try block?
- A) Yes
- B) No
- C) Only for checked exceptions
- D) Maximum 2

**Question 9:** What does try-with-resources do?
- A) Catches all exceptions
- B) Automatically closes resources
- C) Retries failed operations
- D) Nothing special

**Question 10:** Which method checks if a file exists?
- A) exists()
- B) isFile()
- C) checkFile()
- D) fileExists()

### Quiz Answers
1. B, 2. C, 3. B, 4. D, 5. D, 6. A, 7. C, 8. A, 9. B, 10. A

### Section 7 Homework Assignments

1. Create a program that safely reads user input with exception handling
2. Build a file backup utility that copies files with error handling
3. Implement a custom exception for a specific business rule
4. Create a log file writer that appends timestamped messages

---

## Section 8: Advanced Topics
**Duration: 4 Weeks (30-40 hours)**

### Learning Objectives
- Master Java Generics
- Understand multithreading and concurrency
- Work with Lambda expressions
- Use Stream API for functional programming

### 8.1 Generics

Generics enable types (classes and interfaces) to be parameters when defining classes, interfaces, and methods.

**Example 50: GenericsDemo.java**

```java
// Generic class
class Box<T> {
    private T content;

    public void set(T content) {
        this.content = content;
    }

    public T get() {
        return content;
    }
}

// Generic class with multiple type parameters
class Pair<K, V> {
    private K key;
    private V value;

    public Pair(K key, V value) {
        this.key = key;
        this.value = value;
    }

    public K getKey() { return key; }
    public V getValue() { return value; }

    public void display() {
        System.out.println("Key: " + key + ", Value: " + value);
    }
}

// Generic method
class GenericMethods {
    public static <T> void printArray(T[] array) {
        for (T element : array) {
            System.out.print(element + " ");
        }
        System.out.println();
    }

    public static <T extends Comparable<T>> T findMax(T[] array) {
        if (array == null || array.length == 0) {
            return null;
        }
        T max = array[0];
        for (int i = 1; i < array.length; i++) {
            if (array[i].compareTo(max) > 0) {
                max = array[i];
            }
        }
        return max;
    }
}

public class GenericsDemo {
    public static void main(String[] args) {
        // Generic class usage
        Box<Integer> intBox = new Box<>();
        intBox.set(42);
        System.out.println("Integer box: " + intBox.get());

        Box<String> strBox = new Box<>();
        strBox.set("Hello Generics");
        System.out.println("String box: " + strBox.get());

        // Multiple type parameters
        Pair<String, Integer> pair1 = new Pair<>("Age", 25);
        pair1.display();

        Pair<Integer, String> pair2 = new Pair<>(1, "First");
        pair2.display();

        // Generic methods
        Integer[] numbers = {1, 5, 3, 9, 2};
        String[] words = {"apple", "zebra", "banana"};

        System.out.print("Numbers: ");
        GenericMethods.printArray(numbers);

        System.out.print("Words: ");
        GenericMethods.printArray(words);

        System.out.println("Max number: " + GenericMethods.findMax(numbers));
        System.out.println("Max word: " + GenericMethods.findMax(words));
    }
}
```

### 8.2 Multithreading Basics

**Example 51: MultithreadingDemo.java**

```java
// Method 1: Extending Thread class
class MyThread extends Thread {
    private String threadName;

    public MyThread(String name) {
        this.threadName = name;
    }

    @Override
    public void run() {
        for (int i = 1; i <= 5; i++) {
            System.out.println(threadName + ": " + i);
            try {
                Thread.sleep(500); // Sleep for 500ms
            } catch (InterruptedException e) {
                System.out.println(threadName + " interrupted");
            }
        }
        System.out.println(threadName + " finished");
    }
}

// Method 2: Implementing Runnable interface
class MyRunnable implements Runnable {
    private String threadName;

    public MyRunnable(String name) {
        this.threadName = name;
    }

    @Override
    public void run() {
        for (int i = 1; i <= 5; i++) {
            System.out.println(threadName + ": " + i);
            try {
                Thread.sleep(500);
            } catch (InterruptedException e) {
                System.out.println(threadName + " interrupted");
            }
        }
        System.out.println(threadName + " finished");
    }
}

public class MultithreadingDemo {
    public static void main(String[] args) {
        System.out.println("=== Using Thread class ===");
        MyThread t1 = new MyThread("Thread-1");
        MyThread t2 = new MyThread("Thread-2");

        t1.start();
        t2.start();

        try {
            t1.join(); // Wait for t1 to finish
            t2.join(); // Wait for t2 to finish
        } catch (InterruptedException e) {
            e.printStackTrace();
        }

        System.out.println("\n=== Using Runnable interface ===");
        Thread t3 = new Thread(new MyRunnable("Runnable-1"));
        Thread t4 = new Thread(new MyRunnable("Runnable-2"));

        t3.start();
        t4.start();

        try {
            t3.join();
            t4.join();
        } catch (InterruptedException e) {
            e.printStackTrace();
        }

        System.out.println("\nMain thread finished");
    }
}
```

### 8.3 Lambda Expressions (Java 8+)

**Example 52: LambdaExpressions.java**

```java
// Functional interface
@FunctionalInterface
interface Calculator {
    int calculate(int a, int b);
}

@FunctionalInterface
interface Greeting {
    void greet(String name);
}

@FunctionalInterface
interface StringProcessor {
    String process(String str);
}

public class LambdaExpressions {
    public static void main(String[] args) {
        // Lambda with two parameters
        Calculator addition = (a, b) -> a + b;
        Calculator multiplication = (a, b) -> a * b;
        Calculator subtraction = (a, b) -> a - b;

        System.out.println("10 + 5 = " + addition.calculate(10, 5));
        System.out.println("10 * 5 = " + multiplication.calculate(10, 5));
        System.out.println("10 - 5 = " + subtraction.calculate(10, 5));

        // Lambda with one parameter
        Greeting greeting = name -> System.out.println("Hello, " + name + "!");
        greeting.greet("Alice");
        greeting.greet("Bob");

        // Lambda with block body
        StringProcessor upperCase = str -> {
            System.out.println("Processing: " + str);
            return str.toUpperCase();
        };

        System.out.println("Result: " + upperCase.process("hello"));

        // Using lambda with collections
        java.util.ArrayList<Integer> numbers = new java.util.ArrayList<>();
        numbers.add(5);
        numbers.add(10);
        numbers.add(15);
        numbers.add(20);

        System.out.println("\nOriginal list: " + numbers);

        // forEach with lambda
        System.out.print("Elements: ");
        numbers.forEach(n -> System.out.print(n + " "));
        System.out.println();

        // removeIf with lambda
        numbers.removeIf(n -> n > 10);
        System.out.println("After removing > 10: " + numbers);
    }
}
```

### 8.4 Stream API (Java 8+)

**Example 53: StreamAPI.java**

```java
import java.util.*;
import java.util.stream.*;

public class StreamAPI {
    public static void main(String[] args) {
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

        // Filter: get even numbers
        System.out.println("Even numbers:");
        numbers.stream()
               .filter(n -> n % 2 == 0)
               .forEach(n -> System.out.print(n + " "));
        System.out.println();

        // Map: square each number
        System.out.println("\nSquared numbers:");
        numbers.stream()
               .map(n -> n * n)
               .forEach(n -> System.out.print(n + " "));
        System.out.println();

        // Reduce: sum all numbers
        int sum = numbers.stream()
                        .reduce(0, (a, b) -> a + b);
        System.out.println("\nSum: " + sum);

        // Count elements
        long count = numbers.stream()
                           .filter(n -> n > 5)
                           .count();
        System.out.println("Count of numbers > 5: " + count);

        // Collect to list
        List<Integer> doubled = numbers.stream()
                                      .map(n -> n * 2)
                                      .collect(Collectors.toList());
        System.out.println("Doubled numbers: " + doubled);

        // Sorted stream
        List<String> names = Arrays.asList("Charlie", "Alice", "Bob", "David");
        System.out.println("\nSorted names:");
        names.stream()
             .sorted()
             .forEach(System.out::println);

        // Complex example: filter, map, and collect
        List<Integer> result = numbers.stream()
                                     .filter(n -> n % 2 == 0)
                                     .map(n -> n * 3)
                                     .collect(Collectors.toList());
        System.out.println("\nEven numbers * 3: " + result);

        // Finding min and max
        Optional<Integer> max = numbers.stream().max(Integer::compare);
        Optional<Integer> min = numbers.stream().min(Integer::compare);
        System.out.println("Max: " + max.orElse(0));
        System.out.println("Min: " + min.orElse(0));

        // anyMatch, allMatch, noneMatch
        boolean hasEven = numbers.stream().anyMatch(n -> n % 2 == 0);
        boolean allPositive = numbers.stream().allMatch(n -> n > 0);
        boolean noneNegative = numbers.stream().noneMatch(n -> n < 0);

        System.out.println("\nHas even numbers: " + hasEven);
        System.out.println("All positive: " + allPositive);
        System.out.println("None negative: " + noneNegative);
    }
}
```

### 8.5 Final Project: Banking System

**Example 54: BankingSystem.java**

```java
import java.util.*;
import java.util.stream.*;

class Transaction {
    private String type;
    private double amount;
    private Date date;

    public Transaction(String type, double amount) {
        this.type = type;
        this.amount = amount;
        this.date = new Date();
    }

    public String getType() { return type; }
    public double getAmount() { return amount; }
    public Date getDate() { return date; }

    @Override
    public String toString() {
        return String.format("%s: $%.2f on %s", type, amount, date);
    }
}

class Account {
    private String accountNumber;
    private String ownerName;
    private double balance;
    private List<Transaction> transactions;

    public Account(String accountNumber, String ownerName, double initialBalance) {
        this.accountNumber = accountNumber;
        this.ownerName = ownerName;
        this.balance = initialBalance;
        this.transactions = new ArrayList<>();
        transactions.add(new Transaction("INITIAL", initialBalance));
    }

    public synchronized void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
            transactions.add(new Transaction("DEPOSIT", amount));
            System.out.printf("Deposited $%.2f to %s%n", amount, accountNumber);
        }
    }

    public synchronized boolean withdraw(double amount) {
        if (amount > 0 && balance >= amount) {
            balance -= amount;
            transactions.add(new Transaction("WITHDRAWAL", amount));
            System.out.printf("Withdrew $%.2f from %s%n", amount, accountNumber);
            return true;
        }
        return false;
    }

    public String getAccountNumber() { return accountNumber; }
    public String getOwnerName() { return ownerName; }
    public double getBalance() { return balance; }
    public List<Transaction> getTransactions() { return transactions; }

    public void displayTransactionHistory() {
        System.out.println("\n=== Transaction History for " + accountNumber + " ===");
        transactions.forEach(System.out::println);
    }

    public void displayInfo() {
        System.out.printf("Account: %s | Owner: %s | Balance: $%.2f%n",
                         accountNumber, ownerName, balance);
    }
}

public class BankingSystem {
    private Map<String, Account> accounts;

    public BankingSystem() {
        accounts = new HashMap<>();
    }

    public void createAccount(String accountNumber, String ownerName, double initialBalance) {
        if (!accounts.containsKey(accountNumber)) {
            Account account = new Account(accountNumber, ownerName, initialBalance);
            accounts.put(accountNumber, account);
            System.out.println("Account created successfully");
        } else {
            System.out.println("Account already exists");
        }
    }

    public Account getAccount(String accountNumber) {
        return accounts.get(accountNumber);
    }

    public void displayAllAccounts() {
        System.out.println("\n=== All Accounts ===");
        accounts.values().forEach(Account::displayInfo);
    }

    public void displayAccountsAboveBalance(double threshold) {
        System.out.println("\n=== Accounts with balance > $" + threshold + " ===");
        accounts.values().stream()
                .filter(acc -> acc.getBalance() > threshold)
                .forEach(Account::displayInfo);
    }

    public double getTotalBankBalance() {
        return accounts.values().stream()
                       .mapToDouble(Account::getBalance)
                       .sum();
    }

    public static void main(String[] args) {
        BankingSystem bank = new BankingSystem();

        // Create accounts
        bank.createAccount("ACC001", "Alice Johnson", 1000.0);
        bank.createAccount("ACC002", "Bob Smith", 1500.0);
        bank.createAccount("ACC003", "Charlie Brown", 750.0);

        // Display all accounts
        bank.displayAllAccounts();

        // Perform transactions
        Account acc1 = bank.getAccount("ACC001");
        if (acc1 != null) {
            acc1.deposit(500);
            acc1.withdraw(200);
            acc1.displayTransactionHistory();
        }

        Account acc2 = bank.getAccount("ACC002");
        if (acc2 != null) {
            acc2.withdraw(300);
            acc2.deposit(1000);
        }

        // Display accounts above threshold
        bank.displayAccountsAboveBalance(1000);

        // Total bank balance
        System.out.printf("\nTotal bank balance: $%.2f%n", bank.getTotalBankBalance());

        // Using streams to find richest account
        Optional<Account> richest = bank.accounts.values().stream()
                                        .max(Comparator.comparing(Account::getBalance));
        richest.ifPresent(acc -> {
            System.out.println("\nRichest account:");
            acc.displayInfo();
        });
    }
}
```

**How to Run:**
```bash
javac BankingSystem.java
java BankingSystem
```

### Section 8 Quiz

**Question 1:** What is a Generic in Java?
- A) A special type of class
- B) Parameterized types
- C) A collection type
- D) An interface

**Question 2:** Which method starts a thread's execution?
- A) run()
- B) start()
- C) execute()
- D) begin()

**Question 3:** What is a lambda expression?
- A) A loop structure
- B) Anonymous function
- C) Class definition
- D) Exception type

**Question 4:** What interface is required for lambda expressions?
- A) Lambda
- B) Function
- C) Functional interface (with single abstract method)
- D) Any interface

**Question 5:** Which Stream operation is terminal?
- A) filter()
- B) map()
- C) collect()
- D) sorted()

**Question 6:** What does synchronized keyword do?
- A) Makes code faster
- B) Prevents concurrent access
- C) Creates new thread
- D) Optimizes memory

**Question 7:** What is the difference between run() and start()?
- A) No difference
- B) start() creates new thread, run() doesn't
- C) run() is faster
- D) start() is deprecated

**Question 8:** Which is an intermediate Stream operation?
- A) forEach()
- B) collect()
- C) filter()
- D) count()

**Question 9:** What symbol is used in lambda expressions?
- A) ->
- B) =>
- C) ::
- D) ==

**Question 10:** Can generic type be a primitive?
- A) Yes
- B) No, must use wrapper classes
- C) Only int
- D) Only with special syntax

### Quiz Answers
1. B, 2. B, 3. B, 4. C, 5. C, 6. B, 7. B, 8. C, 9. A, 10. B

### Section 8 Homework Assignments

1. Create a generic Stack class with push, pop, and peek methods
2. Build a multi-threaded file downloader simulation
3. Use Stream API to process and analyze a list of students
4. Implement a generic LinkedList with lambda expressions for filtering

---

## Conclusion and Next Steps

Congratulations on completing this comprehensive Java programming guide! You've covered:

- Java fundamentals and syntax
- Data types and variables
- Control flow and operators
- Object-oriented programming
- Advanced OOP concepts
- Collections and data structures
- Exception handling and file I/O
- Advanced topics (Generics, Multithreading, Lambda, Streams)

### Recommended Next Steps

1. **Build Projects**: Apply your knowledge by building real-world applications
2. **Learn Frameworks**: Explore Spring Boot, Hibernate, JavaFX
3. **Practice Algorithms**: Solve problems on LeetCode, HackerRank
4. **Contribute to Open Source**: Join Java projects on GitHub
5. **Stay Updated**: Follow Java release notes and new features
6. **Consider Certification**: Oracle Certified Professional Java Programmer

### Additional Resources

- Official Java Documentation: https://docs.oracle.com/javase/
- Java Tutorials: https://docs.oracle.com/javase/tutorial/
- Stack Overflow: For questions and community support
- GitHub: For code examples and open-source projects

### Practice Tips

- Code every day, even if just for 30 minutes
- Read other people's code to learn different approaches
- Refactor your old code as you learn new concepts
- Don't just copy-paste; type out examples to build muscle memory
- Explain concepts to others to solidify your understanding

**Good luck with your Java programming journey!**

---

**End of Guide** - Version 1.0
