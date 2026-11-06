# Chapter 2: Programs, Algorithms and Decisions

| Field | Value |
| --- | --- |
| Module | Software & Symbolic AI |
| Owner | Liang (@Liangthprn) |
| Version | V2.0 |
| Status | Needs review (V2.0 edits are waiting for a new review) |
| Last reviewed by | Elvina (@bnelvina-ai), 2026-11-04, on the previous version |

## Who this chapter is for

A complete beginner. You do not need to know how to program or to have read any earlier chapter. Everything you need is explained here. This chapter gives you the three ideas that later chapters build on: a **variable** (a named place to keep a value), a **decision** (choosing between two paths), and the difference between an **algorithm** and a **program**. Chapter 4 uses the "if this is true, then do that" idea from this chapter to build rules.

## Learning objectives

After this chapter, a learner can:

1. Explain what a variable is.
2. Trace a simple if / else decision by hand.
3. Explain how an algorithm differs from a program.

## Key terms

| Term | Plain-language definition |
| --- | --- |
| Algorithm | A list of clear steps for solving a problem. It can be written in ordinary words. It does not depend on any programming language. |
| Program | A list of instructions, written in a particular order, to do one job. Here it is written in a programming language so that a computer can run it. It is an algorithm in a form a computer can follow. |
| Programming language | A strict, formal language for writing programs. Python and C++ are two examples. This chapter shows both. |
| Variable | A name that points to a value the program is keeping, like a labelled box. |
| Value | The thing stored in a variable, such as the number `15` or the text `"tea"`. |
| Assignment | Giving a variable a value. In Python we write `age = 15`. In C++ we write `int age = 15;`. The `=` sign here means "store this value in this name". It does not mean "is equal to". |
| Type | The kind of value a variable holds, such as a whole number (`int`). C++ needs you to state the type when you create a variable. Python works it out for you. |
| Input | Data that goes into a program, such as the age of a visitor. |
| Output | Data that comes out of a program, such as a ticket price. |
| Condition | A test that is either true or false, such as `age < 18`. (In Chapter 4, a condition is a fact that must be true for a rule to apply.) |
| Decision | A point where the program picks one of two paths, depending on a condition. |
| if / else | The way most programming languages write a decision: "if the condition is true, do this, otherwise do that". |
| Trace | Following a program by hand, one line at a time, and writing down what each variable holds. |

## Explanation

### Algorithms and programs

Imagine you are standing at the door, wondering whether to take an umbrella. You might think: "If it is raining, take an umbrella. Otherwise, do not." That is an **algorithm**: a clear set of steps that leads from an input (the weather) to an output (take an umbrella or not). You can write it in English, draw it, or say it out loud.

A **program** is an algorithm written so that a computer can run it. A computer cannot read "take an umbrella if it is raining". It needs a strict language with exact spelling and layout. Python and C++ are two such languages. This chapter shows every program in both, so you can follow the one you are learning, or compare them.

One algorithm can become many programs. The same steps can be written in Python, in C++, in another language, or by hand on paper. The algorithm is the idea. The program is one way of writing it down.

### Variables

A **variable** is a name for a value the program keeps. Think of a labelled box. The label is the name and what is inside the box is the value.

```
age = 15
```

This line (Python) stores the value `15` in a box labelled `age`. We say we **assign** 15 to `age`. In C++ the same idea needs the type of the value (`int` means a whole number) and ends with a semicolon:

```cpp
int age = 15;
```

A variable can be changed later. The old value is replaced:

```
score = 40
score = score + 10
```

In C++ the same two lines are `int score = 40;` and then `score = score + 10;`. (You only write `int` the first time, when the variable is created.)

Read the second line from right to left. First work out `score + 10`, using the current value of `score` (40), so the answer is 50. Then store 50 in `score`. Now `score` holds 50. The 40 is gone.

### Decisions: if / else

A **decision** lets the program choose. It tests a **condition**, which is something that is either true or false. In Python:

```
if age < 18:
    price = 5
else:
    price = 10
```

Read it as: "If `age` is less than 18, set `price` to 5. Otherwise, set `price` to 10." Exactly one of the two paths runs. Never both.

In C++ the idea is the same, but the layout is different. The condition goes in round brackets, and each path goes inside curly braces `{ }`:

```cpp
if (age < 18) {
    price = 5;
} else {
    price = 10;
}
```

Python uses a colon and indentation to mark the paths. C++ uses curly braces and ends each statement with a semicolon `;`. (C++ programmers also indent, to make the code readable, but the computer relies on the braces.)

![Flowchart of the ticket price decision: start, store age = 15, ask whether age is less than 18, follow the true path to price = 5 or the false path to price = 10, then show the price.](../assets/ch02-if-else.png)

*Figure 2.1. An if / else decision as a flowchart. Read it from the top. The yellow diamond is the condition. The program follows the TRUE arrow or the FALSE arrow, never both. Then the two paths meet again and the program carries on.*

Python and C++ compare values with the same signs:

| Sign | Meaning | Example (true or false?) |
| --- | --- | --- |
| `<` | less than | `15 < 18` is true |
| `>` | greater than | `15 > 18` is false |
| `<=` | less than or equal to | `18 <= 18` is true |
| `>=` | greater than or equal to | `17 >= 18` is false |
| `==` | is equal to | `18 == 18` is true |

Notice the difference: a single `=` stores a value, and a double `==` asks "are these equal?".

## Worked example: a ticket price

Algorithm in words:

1. Get the visitor's age.
2. If the age is less than 18, the price is 5.
3. Otherwise, the price is 10.
4. Show the price.

The same algorithm as a Python program:

```python
age = 15
if age < 18:
    price = 5
else:
    price = 10
print("Ticket price:", price)
```

And as a C++ program:

```cpp
#include <stdio.h>

int main() {
    int age = 15;
    int price;
    if (age < 18) {
        price = 5;
    } else {
        price = 10;
    }
    printf("Ticket price: %d\n", price);
    return 0;
}
```

Both print `Ticket price: 5`. The two programs look different, but they follow the same algorithm. The C++ version has extra lines around the edges (`#include`, `int main()`, `return 0;`). These are the setup that every C++ program needs. The line with `printf` shows text on the screen. The `%d` is a placeholder that is replaced by the value of `price`, and `\n` starts a new line. For now, put your lines inside the braces of `main`. The tables below trace the Python version, and the C++ version gives the same table.

**Trace with `age = 15`.** We follow the program one line at a time and write down what is stored.

| Step | Line that runs | Condition `age < 18` | `age` | `price` | Output |
| --- | --- | --- | --- | --- | --- |
| 1 | `age = 15` | | 15 | not set yet | |
| 2 | `if age < 18:` | 15 < 18 is **true** | 15 | not set yet | |
| 3 | `price = 5` (the `else` part is skipped) | | 15 | 5 | |
| 4 | `print("Ticket price:", price)` | | 15 | 5 | Ticket price: 5 |

**Trace with `age = 30`.** The condition is different, so the other path runs.

| Step | Line that runs | Condition `age < 18` | `age` | `price` | Output |
| --- | --- | --- | --- | --- | --- |
| 1 | `age = 30` | | 30 | not set yet | |
| 2 | `if age < 18:` | 30 < 18 is **false** | 30 | not set yet | |
| 3 | `price = 10` (the first path is skipped) | | 30 | 10 | |
| 4 | `print("Ticket price:", price)` | | 30 | 10 | Ticket price: 10 |

Why the `price = 5` line did not run the second time: the condition was false, so the program skipped the `if` path and ran the `else` path. The same program gave a different result because the **input** was different.

## Algorithm vs program

| | Algorithm | Program |
| --- | --- | --- |
| What is it? | The steps, as an idea | The steps, written in a programming language |
| Written in | Ordinary words, a list, or a diagram | Python, C++ or another language |
| Who or what reads it? | A person | A computer (and people who can read the language) |
| Does spelling and layout matter? | No, as long as the steps are clear | Yes. One wrong symbol can stop it from running |
| Can it run on a computer? | Not by itself | Yes |
| Example | "If the age is under 18, the price is 5, otherwise 10." | The Python code or the C++ code above |

## Try it yourself (activity)

**Exercise 1 (trace variables).** Trace this program by hand. Write a table showing `x` and `y` after each line, then say what is printed. Choose the Python or the C++ version. They do the same thing.

*Hint:* Go line by line. After each line, write down what `x` and `y` hold. The right side of `=` is worked out first.

```python
x = 3
y = x + 2
x = y * 2
print(x, y)
```

```cpp
int x = 3;
int y = x + 2;
x = y * 2;
printf("%d %d\n", x, y);
```

**Exercise 2 (trace a decision).** Trace this program by hand.

```python
mark = 55
if mark >= 60:
    result = "pass"
else:
    result = "fail"
print(result)
```

```cpp
int mark = 55;
if (mark >= 60) {
    printf("pass\n");
} else {
    printf("fail\n");
}
```

What is printed? What would be printed if `mark` were 60?

*Hint:* Work out whether `55 >= 60` is true or false first. Then decide which path runs.

**Exercise 3 (write an algorithm).** Write an algorithm in plain words for deciding whether to take an umbrella. It needs one input (is it raining?) and one decision. Then write it as a program using `if` and `else`, in Python or C++ (or both).

*Hint:* Copy the shape of the ticket price example: one input, one condition, two paths.

**Exercise 4 (run the code).** Run the Python program below, or the C++ version (see "How to run it"). Then change `temperature = 28` to `temperature = 18` (in C++: `int temperature = 18;`). Predict the output before you run it.

**Exercise 5 (think, then run).** In the program, change the condition from `temperature >= 25` to `temperature > 25`, and set `temperature = 25`. Predict: which drink is chosen? Then run it to check. What does this tell you about the difference between `>=` and `>`?

### The program (Python)

```python
# A tiny program that makes one decision.

# A variable: the name "temperature" holds the value 28.
temperature = 28

# A decision: the program picks one of two paths.
if temperature >= 25:
    drink = "iced tea"
else:
    drink = "hot tea"

print("Temperature:", temperature)
print("Drink:", drink)
```

### The program (C++)

```cpp
#include <stdio.h>

int main() {
    // A variable: the name "temperature" holds the value 28.
    int temperature = 28;

    printf("Temperature: %d\n", temperature);

    // A decision: the program picks one of two paths.
    if (temperature >= 25) {
        printf("Drink: iced tea\n");
    } else {
        printf("Drink: hot tea\n");
    }
    return 0;
}
```

The C++ version prints the drink directly inside each path, instead of storing it in a `drink` variable first. This keeps the C++ code simple for a beginner, and the output is the same.

### How to run it

**Python.** Save the code in a file called `drink.py`, then run `python drink.py` in a terminal. Or paste it into any online Python 3 editor.

**C++.** Save the code in a file called `drink.cpp`. C++ must be **compiled** (translated into a program the computer can run) before it runs. With the GCC compiler, type these two commands in a terminal:

```
g++ drink.cpp -o drink
./drink
```

(On Windows, run `drink.exe` instead of `./drink`.) Or paste the code into any online C++ editor.

### What every line does (Python)

Python uses **indentation** (spaces at the start of a line) to show which lines belong inside an `if` or `else`. Keep the spaces exactly as shown. The lines that start with `#` are comments. They are notes for people, and Python ignores them.

| Line of code | What it does, in plain words |
| --- | --- |
| `temperature = 28` | Creates a variable called `temperature` and stores the number 28 in it. |
| `if temperature >= 25:` | Asks: is the temperature greater than or equal to 25? The colon `:` at the end starts the path that runs if the answer is yes. |
| `drink = "iced tea"` | Runs only if the condition was true. It stores the text `"iced tea"` in a variable called `drink`. The text is inside quotation marks. |
| `else:` | Starts the path that runs if the condition was false. |
| `drink = "hot tea"` | Runs only if the condition was false. It stores the text `"hot tea"` in `drink`. |
| `print("Temperature:", temperature)` | Shows the text `Temperature:` followed by the value stored in `temperature`. |
| `print("Drink:", drink)` | Shows the text `Drink:` followed by the value stored in `drink`. |

### What every line does (C++)

C++ uses curly braces `{ }` to show which lines belong inside the `main` part, the `if` or the `else`. Every statement ends with a semicolon `;`. Lines that start with `//` are comments. C++ ignores them.

| Line of code | What it does, in plain words |
| --- | --- |
| `#include <stdio.h>` | Lets the program use `printf`, which shows text on the screen. |
| `int main() {` | Marks the start of the program. A C++ program starts running at `main`. |
| `int temperature = 28;` | Creates a variable called `temperature`, of type `int` (a whole number), and stores 28 in it. |
| `printf("Temperature: %d\n", temperature);` | Shows the text `Temperature: ` and puts the value of `temperature` where the `%d` is. The `\n` at the end starts a new line. |
| `if (temperature >= 25) {` | Asks: is the temperature greater than or equal to 25? The condition goes in round brackets. The `{` starts the path that runs if the answer is yes. |
| `printf("Drink: iced tea\n");` | Runs only if the condition was true. It shows `Drink: iced tea` and starts a new line. |
| `} else {` | Ends the first path and starts the path that runs if the condition was false. |
| `printf("Drink: hot tea\n");` | Runs only if the condition was false. It shows `Drink: hot tea`. |
| `}` | Ends the `else` path. |
| `return 0;` | Ends the program. By convention, 0 means "finished with no problem". |
| `}` | The last brace closes `main`. |

Expected output (the same for both languages):

```
Temperature: 28
Drink: iced tea
```

## Answers

**Exercise 1.** Each line runs once, from top to bottom.

| Step | Line that runs | `x` | `y` |
| --- | --- | --- | --- |
| 1 | `x = 3` | 3 | not set yet |
| 2 | `y = x + 2` | 3 | 5 |
| 3 | `x = y * 2` | 10 | 5 |
| 4 | `print(x, y)` | 10 | 5 |

The program prints `10 5`. Note that `x` changed in step 3, but `y` did not change, because `y` was only worked out once, in step 2.

**Exercise 2.** The condition `55 >= 60` is false, so the `else` path runs and `result` becomes `"fail"`. The program prints `fail`. If `mark` were 60, the condition `60 >= 60` is true (`>=` includes "equal to"), so the program would print `pass`.

**Exercise 3.** Answers vary. A good answer has one input, one condition, two outcomes, and uses `if` and `else` with correct indentation. Example algorithm: 1. Find out whether it is raining. 2. If it is raining, take an umbrella. 3. Otherwise, do not take an umbrella. Example program:

```python
raining = True
if raining:
    action = "take an umbrella"
else:
    action = "no umbrella needed"
print(action)
```

This prints `take an umbrella`. (In Python, the condition can be just the variable `raining`, because `raining` is already true or false.) A C++ version:

```cpp
#include <stdio.h>

int main() {
    int raining = 1;
    if (raining == 1) {
        printf("take an umbrella\n");
    } else {
        printf("no umbrella needed\n");
    }
    return 0;
}
```

Here the whole number 1 stands for "it is raining" and 0 would stand for "it is not raining". The condition `raining == 1` is true or false, so it works with `if` like any other condition.

**Exercise 4.** With `temperature = 18`, the condition `18 >= 25` is false, so the `else` path runs. Output:

```
Temperature: 18
Drink: hot tea
```

**Exercise 5.** (The answer is the same in Python and C++.) With `temperature = 25` and the condition `temperature > 25`, the condition `25 > 25` is false (25 is not larger than 25), so the `else` path runs and the drink is `hot tea`. With `>=`, the same temperature gives `iced tea`. So `>=` includes the number itself, while `>` does not. The two signs only give different answers on the boundary value. Output:

```
Temperature: 25
Drink: hot tea
```

## Check your understanding

1. True or false: an algorithm must be written in a programming language. **False.** An algorithm can be written in ordinary words. A program is an algorithm written in a programming language.
2. After these two lines run, what does `score` hold? `score = 40` then `score = score + 10`. (a) 40 (b) 10 (c) 50. **(c) 50.**
3. In an if / else decision, how many of the two paths run each time? (a) both (b) exactly one (c) neither. **(b) exactly one.**
4. What is the difference between `=` and `==`? **`=` stores a value in a variable. `==` asks whether two values are equal.**
5. In your own words: what is the difference between an algorithm and a program? _Sample answer: an algorithm is the list of steps as an idea. A program is those steps written in a programming language so that a computer can run them._

## Common beginner questions

**Is a variable the same as a value?**
No. The value is the data, such as `15`. The variable is the name that points to it, such as `age`. The value can change, but the name stays.

**Why does the program skip some lines?**
Because of the decision. Only one path of an if / else runs. The other path is skipped, and its lines do not change anything.

**Why does `x = x + 1` not look like maths?**
In maths, `x = x + 1` could never be true. In Python, `=` means "store". The right side is worked out first, and the answer is then stored back in `x`.

**What if I forget the indentation or the colon?**
Python will show an error and the program will not run. Check that the lines inside `if` and `else` start with the same number of spaces, and that the `if` and `else` lines end with `:`. (This is Python. See the C++ question below for C++.)

**Why does the C++ program have so many extra lines?**
C++ asks you to state more things yourself: which tools to load (`#include`), where the program starts (`main`), how to show text (`printf`), and what type each variable has. Python does these for you. The extra lines do not change the algorithm. Only the part inside `main` is the "thinking".

**Why does the C++ code not store the drink in a variable?**
Storing text in a variable needs extra C++ ideas that this chapter does not cover. To keep the C++ code simple, it prints the text directly. The algorithm and the output are the same as in Python.

**Which language should I use?**
Either one. This chapter gives both so you can follow the one your course uses. The ideas (variable, condition, decision) are the same in both.

**What if I forget a semicolon or a brace in C++?**
The compiler will show an error and no program will be made. Check that every statement ends with `;` and that every `{` has a matching `}`.

**Is this the same as the rules in Chapter 4?**
It is related. An if / else decision is the starting idea for the if-then rules in Chapter 4. The difference is that in Chapter 4 the rules are stored as data and a general engine decides which ones to use.

## Summary

- An algorithm is a list of clear steps. A program is an algorithm written in a programming language so that a computer can run it.
- A variable is a name that holds a value. Assignment gives it a value and can replace an old one.
- A decision tests a condition, which is true or false, and picks one path.
- In if / else, exactly one of the two paths runs.
- To trace a program, follow it line by line and write down what each variable holds.
- `=` stores a value. `==` compares two values.
- Python and C++ write the same ideas differently: Python uses a colon and indentation, C++ uses brackets, curly braces and semicolons, and it asks for the type of every variable.

## What next

Chapter 3 (What Is Symbolic AI?) explains how a computer can store knowledge as symbols, facts and rules. Chapter 4 then takes the "if this is true, then do that" idea from this chapter and turns it into rules that a general engine applies for you.

## References

1. Python Software Foundation. *The Python Tutorial*, section "An Informal Introduction to Python". <https://docs.python.org/3/tutorial/introduction.html>. Used for: assigning values to variables with `=`, and comments with `#`.
2. Python Software Foundation. *The Python Tutorial*, section "if Statements". <https://docs.python.org/3/tutorial/controlflow.html#if-statements>. Used for: the form of `if` and `else`, and indentation.
3. Python Software Foundation. *The Python Language Reference*, "Expressions", section "Comparisons". <https://docs.python.org/3/reference/expressions.html#comparisons>. Used for: the meaning of `<`, `>`, `<=`, `>=` and `==`.
4. cppreference.com. "if statement". <https://en.cppreference.com/w/cpp/language/if>. Used for: the form of `if` and `else` in C++.
5. cppreference.com. "Comparison operators". <https://en.cppreference.com/w/cpp/language/operator_comparison>. Used for: the meaning of `<`, `>`, `<=`, `>=` and `==` in C++.
6. Standard C++ Foundation. "Tour of C++" and "FAQ". <https://isocpp.org/>. Used for: general background on writing and compiling a C++ program.
7. "Algorithm", Wikipedia. <https://en.wikipedia.org/wiki/Algorithm>. Used to cross-check the definition (a finite sequence of well-defined steps for solving a problem). Our wording and examples are our own.
8. Russell, S. and Norvig, P. *Artificial Intelligence: A Modern Approach*, 4th edition, Pearson. Companion website: <https://aima.cs.berkeley.edu/>. Used for: the wider background of how algorithms and programs relate to AI.

The ticket, drink and umbrella examples, the exercises and the code were written for this chapter. The Python code was run with Python 3 and the C++ code was compiled with g++ (C++11) and run, and the outputs above are the real outputs.
