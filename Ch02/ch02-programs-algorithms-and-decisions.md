# Chapter 2: Programs, Algorithms and Decisions

| Field | Value |
| --- | --- |
| Module | Software & Symbolic AI |
| Owner | Liang (@Liangthprn) |
| Version | V3.0 |
| Status | Reviewed |
| Last reviewed by | Meiji (@MeijiKJ), 2026-11-28, on the V3.0 version |

## Who this chapter is for

A complete beginner. You do not need to know how to program or to have read any earlier chapter. Everything you need is explained here. This chapter gives you the three ideas that later chapters build on: a **variable** (a named place to keep a value), a **decision** (choosing between paths), and the difference between an **algorithm** and a **program**. Chapter 4 uses the "if this is true, then do that" idea from this chapter to build rules.

## Before you start (prerequisites)

- **Knowledge:** none about programming. You should be able to read numbers and compare them with the signs you know from school maths (`<` and `>`).
- **Tools:** paper and a pencil are enough for every activity. If you want to run the code, you can use Python 3 (3.6 or newer) or a C++ compiler such as g++. Both are optional. The expected outputs are always given, so you can check your answers without a computer.
- **Earlier chapters:** Chapter 1 (What Is Software?) helps because it explains that a program is a list of instructions, but you can start here.

## Learning objectives

After this chapter, a learner can:

1. Explain what a variable is, and what assignment does to its value.
2. Trace a simple if / else decision by hand, one line at a time.
3. Explain how an algorithm differs from a program.
4. Choose between `<` and `<=` (or `>` and `>=`) at a boundary, and write a decision with more than two paths.

## How this chapter is organised

First the ideas (algorithms and programs, variables, decisions). Then two worked examples with traces. Then five activities, each with a Goal, Preparation, Task, Observation, Reflection and Feedback, so you always know what to do and how to check yourself. Then the answers, questions to check your understanding, and common beginner questions.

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
| Input | Data that goes into a program, for example what you type or tap. |
| Output | Data that comes out of a program, for example text on the screen or a sound. |
| Condition | A test that is either true or false, such as `age < 18`. (In Chapter 4, a condition is a fact that must be true for a rule to apply.) |
| Decision | A point where the program picks one path, depending on a condition. |
| if / else | The way most programming languages write a decision: "if the condition is true, do this, otherwise do that". |
| Boundary value | The exact number where a condition changes from true to false. For `age < 18` the boundary value is 18. |
| Nested decision | A decision placed inside one of the paths of another decision. It is used when there are more than two possible results. |
| Trace | Following a program by hand, one line at a time, and writing down what each variable holds. |
| Bug | A mistake in a program that makes it give a wrong result or stop. |

## Explanation

### Algorithms and programs

Imagine you are standing at the door, wondering whether to take an umbrella. You might think: "If it is raining, take an umbrella. Otherwise, do not." That is an **algorithm**: a clear set of steps that leads from an input (the weather) to an output (take an umbrella or not). You can write it in English, draw it, or say it out loud.

A **program** is an algorithm written so that a computer can run it. A computer cannot read "take an umbrella if it is raining". It needs a strict language with exact spelling and layout. Python and C++ are two such languages. This chapter shows every program in both, so you can follow the one you are learning, or compare them.

One algorithm can become many programs. The same steps can be written in Python, in C++, in another language, or by hand on paper. The algorithm is the idea. The program is one way of writing it down.

**What makes a good algorithm?** A useful algorithm has these qualities:

- **The steps are clear.** Each step says exactly what to do. "Make the tea nicely" is not clear. "Pour hot water on the tea bag, wait three minutes, remove the bag" is clear.
- **The steps are in order.** Changing the order can change the result. (You will see the same for programs in Chapter 1 and in Activity 2.4 below.)
- **It ends.** After a limited number of steps the algorithm stops and gives a result.
- **It has an input and an output.** The umbrella algorithm takes the weather in and gives an action out.

A program has to follow the same rules, and it also has to follow the strict spelling and layout of the language.

### Variables

A **variable** is a name for a value the program keeps. Think of a labelled box. The label is the name and what is inside the box is the value.

```python
age = 15
```

This line (Python) stores the value `15` in a box labelled `age`. We say we **assign** 15 to `age`. In C++ the same idea needs the type of the value (`int` means a whole number) and ends with a semicolon:

```cpp
int age = 15;
```

A variable can be changed later. The old value is replaced:

```python
score = 40
score = score + 10
```

In C++ the same two lines are `int score = 40;` and then `score = score + 10;`. (You only write `int` the first time, when the variable is created.)

Read the second line from right to left. First work out `score + 10`, using the current value of `score` (40), so the answer is 50. Then store 50 in `score`. Now `score` holds 50. The 40 is gone. A trace table shows this clearly:

| Step | Line that runs | `score` |
| --- | --- | --- |
| 1 | `score = 40` | 40 |
| 2 | `score = score + 10` | 50 |

**Values have types.** A variable can hold a whole number (`15`), a number with a decimal point (`2.5`) or text (`"tea"`). Python works out the type from the value. C++ asks you to write the type. In this chapter the C++ examples use `int` (whole numbers) only, so that you can focus on the ideas.

**Choosing names.** A good name says what the value means: `age` and `price` are better than `a` and `p`. In both languages a name can contain letters, digits and underscores, it cannot start with a digit, and capital letters matter (`Age` and `age` are different names).

**A variable needs a value before you use it.** In Python, using a name that has no value yet stops the program with an error (a `NameError`). In C++, a variable that is created without a value holds an unpredictable leftover value, so always store a value before you use it.

### Decisions: if / else

A **decision** lets the program choose. It tests a **condition**, which is something that is either true or false. In Python:

```python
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

### Boundary values: which sign do I choose?

Many mistakes happen at the **boundary value**, the exact number where the answer changes. Suppose the rule is "visitors under 18 pay 5, everyone else pays 10". The boundary is 18. Is a visitor who is exactly 18 "under 18"? No. So the condition must be `age < 18`, not `age <= 18`. The two signs only give different results at 18:

| age | `age < 18` | price with `<` | `age <= 18` | price with `<=` |
| --- | --- | --- | --- | --- |
| 17 | true | 5 | true | 5 |
| 18 | false | 10 | true | 5 |
| 19 | false | 10 | false | 10 |

To choose the sign, translate the rule into words first:

- "under 18", "fewer than 18" → `< 18`
- "18 or under", "at most 18" → `<= 18`
- "over 18", "more than 18" → `> 18`
- "18 or over", "at least 18" → `>= 18`

### More than two paths

An if / else gives two results. Sometimes you need three or more. For example, a café chooses a drink by temperature: 25 or above gives iced tea, 15 to 24 gives hot tea, and below 15 gives hot chocolate. You can put a second decision inside the `else` path of the first one. This is a **nested decision**:

```python
if temperature >= 25:
    drink = "iced tea"
else:
    if temperature >= 15:
        drink = "hot tea"
    else:
        drink = "hot chocolate"
```

The program checks the first condition. Only if it is false does it check the second one. Exactly one of the three results is chosen. In C++ the same nested decision is:

```cpp
if (temperature >= 25) {
    printf("Drink: iced tea\n");
} else {
    if (temperature >= 15) {
        printf("Drink: hot tea\n");
    } else {
        printf("Drink: hot chocolate\n");
    }
}
```

Both languages also have a shorter way to write the same thing. Python writes `elif` (short for "else if"). C++ writes `else if`:

```python
if temperature >= 25:
    drink = "iced tea"
elif temperature >= 15:
    drink = "hot tea"
else:
    drink = "hot chocolate"
```

```cpp
if (temperature >= 25) {
    printf("Drink: iced tea\n");
} else if (temperature >= 15) {
    printf("Drink: hot tea\n");
} else {
    printf("Drink: hot chocolate\n");
}
```

The order of the tests matters. The checks run from the top, and the first true condition wins. At `temperature = 28`, the first test is already true, so the other two are never checked.

## Worked example 1: a ticket price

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

## Worked example 2: the visitor who is exactly 18

Timeout, the robot in the Study Guide, sells tickets and keeps charging the wrong price to a visitor who is exactly 18. Here is the rule and a first program for it:

> Rule: visitors **under 18** pay 5. Everyone else pays 10.

```python
age = 18
if age <= 18:
    price = 5
else:
    price = 10
print("Ticket price:", price)
```

```cpp
#include <stdio.h>

int main() {
    int age = 18;
    int price;
    if (age <= 18) {
        price = 5;
    } else {
        price = 10;
    }
    printf("Ticket price: %d\n", price);
    return 0;
}
```

Both programs print `Ticket price: 5`, but the rule says an 18-year-old pays 10. Trace it:

| Step | Line that runs | Condition `age <= 18` | `age` | `price` | Output |
| --- | --- | --- | --- | --- | --- |
| 1 | `age = 18` | | 18 | not set yet | |
| 2 | `if age <= 18:` | 18 <= 18 is **true** | 18 | not set yet | |
| 3 | `price = 5` | | 18 | 5 | |
| 4 | `print("Ticket price:", price)` | | 18 | 5 | Ticket price: 5 |

The bug is the sign. "Under 18" does not include 18, so the condition must be `age < 18`. With the correct sign, `18 < 18` is false, the `else` path runs, and the price is 10. The program was not broken everywhere: it gave the right answer for 17 and for 30. It was wrong only at the boundary. This is why we always test the boundary value and the numbers just below and above it.

## Algorithm vs program

| | Algorithm | Program |
| --- | --- | --- |
| What is it? | The steps, as an idea | The steps, written in a programming language |
| Written in | Ordinary words, a list, or a diagram | Python, C++ or another language |
| Who or what reads it? | A person | A computer (and people who can read the language) |
| Does spelling and layout matter? | No, as long as the steps are clear | Yes. One wrong symbol can stop it from running |
| Can it run on a computer? | Not by itself | Yes |
| Example | "If the age is under 18, the price is 5, otherwise 10." | The Python code or the C++ code above |

## Common mistakes

| Mistake | What happens | How to fix it |
| --- | --- | --- |
| Writing `=` in a condition: `if age = 18:` | Python stops with a `SyntaxError`. In C++ `if (age = 18)` is allowed: it stores 18 in `age` and the condition counts as true, so the wrong path may run. The compiler may show a warning (for example with `g++ -Wall`). | Use `==` to compare: `if age == 18:` and `if (age == 18)`. |
| Choosing the wrong sign at the boundary (`<=` instead of `<`) | The program is right for most numbers and wrong only at the boundary value. | Translate the rule into words first, then trace the boundary value and its neighbours. |
| Forgetting the colon (Python) | `SyntaxError: expected ':'` | End the `if`, `elif` and `else` lines with `:`. |
| Wrong or missing indentation (Python) | An `IndentationError`, or the lines belong to the wrong path. | Indent the lines inside each path by the same number of spaces. |
| Using a variable before it has a value | In Python, a `NameError`. In C++, an unpredictable value. | Store a value first. Check the order of your lines. |
| Forgetting `;` or a brace `}` (C++) | The compiler shows an error and no program is made. | End every statement with `;` and give every `{` a matching `}`. |

(The exact wording of an error message depends on your Python or compiler version.)

## Level-up: planning with flowcharts and pseudocode

Before writing code, programmers often plan. Two popular plans are the **flowchart** (a picture of the steps and decisions) and **pseudocode** (steps written in plain English with code-like layout). Both describe an **algorithm**, a step-by-step way to solve a problem. The same algorithm can then be written as a program in any language, such as Python or C++.

In a flowchart a rectangle is a step, a diamond is a yes/no decision, and an arrow shows the order. The flowchart of the drink program:

```
START: read temperature
        |
        v
  temperature >= 25 ?
   NO /          \ YES
     v            v
drink = hot tea   drink = iced tea
        \          /
         v        v
        PRINT the drink
              |
             END
```

The same algorithm as pseudocode and as a program, line by line:

| Plan (pseudocode) | Program (Python) |
| --- | --- |
| `READ temperature` | `temperature = 28` |
| `IF temperature is 25 or more` / `drink is iced tea` | `if temperature >= 25:` / `drink = "iced tea"` |
| `OTHERWISE drink is hot tea` | `else:` / `drink = "hot tea"` |
| `SHOW the drink` | `print("Drink:", drink)` |

**Common mix-up.** A flowchart is not a program: a computer cannot run it. It is a plan for people. The program is what the computer runs. Both describe the same algorithm.

**Why plan first?** A chart lets you test the boundary before any code exists. Follow the arrows with the values on either side of the edge (for 25: 24 and 25). If a value reaches the wrong box, the plan has a bug, and a plan is cheaper to fix than a program.

### Activity 2.6: Plan before you code (level-up)

| Part | What to do |
| --- | --- |
| Goal | Show the same algorithm as a flowchart, as pseudocode and as a program, and use the chart to test boundary values. |
| Preparation | Paper and pencil. Read this section and "More than two paths". No computer needed. |
| Task | The ticket machine charges 5 for visitors under 18 and 10 for everyone else. 1. Draw the flowchart: a START, one diamond, two result boxes, an END. 2. Write the pseudocode in five lines and match each line with a line of the ticket program. 3. Follow the arrows with the ages 17, 18 and 5. Which result box does each age reach? 4. Add a second diamond so that visitors aged 65 or more pay 3. Where do you put it so that a 70-year-old reaches it? |
| Observation | Your flowchart (photo or sketch) and a table: age, route you followed, price for 17, 18 and 5. |
| Reflection | Which age was the easiest to get wrong, and why? What does that tell you about testing at the boundary? |
| Feedback | 17 → `age < 18` is YES → 5. 18 → NO → 10 (18 is not smaller than 18). 5 → YES → 5. One correct design: first diamond `age < 18` (YES → 5); on the NO branch a second diamond `age >= 65` (YES → 3, NO → 10). A 70-year-old fails the first diamond and reaches the second, so pays 3. Putting the 65+ test first also works, as long as every age reaches exactly one price. |

## Try it yourself (activities)

Each activity has the same parts: **Goal** (what you will be able to do), **Preparation** (what to read and bring), **Task** (what to do), **Observation** (what to write down), **Reflection** (what to think about) and **Feedback** (how to check yourself). Unit 2 of the Study Guide (Final V2.0) has three missions. Mission 2.1 traces the ticket machine and Mission 2.2 is the hot-or-iced drink program; they match Activities 2.1 and 2.3 here. Mission 2.3 plans the ticket program as a flowchart (guide Section 2.6, Level-up: flowcharts and pseudocode). Activities 2.2, 2.4 and 2.5 are extra practice that appear only in this chapter. Do them with paper first. Running the code is optional.

### Activity 2.1: Trace the ticket machine at the boundary

| Part | What to do |
| --- | --- |
| Goal | Trace an if / else decision by hand for three visitors, and discover what happens exactly at the boundary (age 18). |
| Preparation | Read "Decisions: if / else", "Boundary values" and Worked example 1. You need paper and a pencil. |
| Task | Use the ticket program below. 1. Draw a table with the columns Step, Line that runs, Condition, `age`, `price`, Output. 2. Trace the program for `age = 17`, then `age = 18`, then `age = 19`. One table for each age. 3. Change the condition to `age <= 18` and trace `age = 18` again. |
| Observation | For each age write: is the condition true or false, which path ran, and what price was shown. Mark the age where the result changes. |
| Reflection | Why does a visitor aged exactly 18 pay 10 with `age < 18` but 5 with `age <= 18`? Which sign would you choose if the rule said "children under 18 pay 5"? |
| Feedback | Compare with the Answers section. If your `age = 18` row is different, reread the table in "Boundary values" and trace that row again. |

```python
age = 17
if age < 18:
    price = 5
else:
    price = 10
print("Ticket price:", price)
```

```cpp
#include <stdio.h>

int main() {
    int age = 17;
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

### Activity 2.2: Trace the variables

| Part | What to do |
| --- | --- |
| Goal | Follow how variables change, line by line, and say what the program prints. |
| Preparation | Read "Variables". Paper and a pencil. |
| Task | Trace the program below (choose Python or C++). 1. Make a table with the columns Step, Line that runs, `x`, `y`. 2. Fill in one row per line. 3. Write down what is printed. |
| Observation | Write the values of `x` and `y` after each line. Underline the line where `x` changes. |
| Reflection | After `x = y * 2` runs, `y` is still the same. Why? |
| Feedback | Compare with the Answers section. The right side of `=` is worked out first, and then the result is stored. |

```python
x = 3
y = x + 2
x = y * 2
print(x, y)
```

```cpp
#include <stdio.h>

int main() {
    int x = 3;
    int y = x + 2;
    x = y * 2;
    printf("%d %d\n", x, y);
    return 0;
}
```

### Activity 2.3: Hot or iced? Predict, run, change

| Part | What to do |
| --- | --- |
| Goal | Predict what a decision program prints, run it, and see how the input and the sign change the result. Then extend it to three paths. |
| Preparation | Read "More than two paths", "How to run it" and "What every line does". Python 3.6 or newer, or a C++ compiler (optional). |
| Task | Save the starter program below (as `drink.py` or `drink.cpp`). 1. Predict the output, then run it. 2. Change `temperature = 28` to `temperature = 18`. Predict, then run. 3. Set `temperature = 25`. Run it. Then change the condition from `>= 25` to `> 25` and run it again. Predict both before you run. 4. Change the program so that 25 or more gives "iced tea", 15 to 24 gives "hot tea" and below 15 gives "hot chocolate". |
| Observation | Write your prediction and the real output for each run. Mark where your prediction was different. |
| Reflection | In step 2, did you change the instructions or the data? Why does the answer at 25 change between `>=` and `>`? |
| Feedback | Compare with the Answers section. If step 3 surprised you, reread "Boundary values". |

### Activity 2.4: Find the bug

| Part | What to do |
| --- | --- |
| Goal | Find a mistake in a program by tracing it, and fix it. |
| Preparation | Read "Common mistakes". Paper and a pencil. |
| Task | A museum has this rule: "Members get a discount if their points are **more than 100**." A teammate wrote the program below. 1. Trace it for `points = 100`. 2. Trace it for `points = 101`. 3. Decide whether the program follows the rule, and correct it if not. |
| Observation | Write down what is printed for 100 and for 101, and what the rule says should be printed. |
| Reflection | At which number does the program disagree with the rule? How could you have found the bug without reading the rule again? |
| Feedback | Compare with the Answers section. |

```python
points = 100
if points >= 100:
    print("Discount")
else:
    print("No discount")
```

```cpp
#include <stdio.h>

int main() {
    int points = 100;
    if (points >= 100) {
        printf("Discount\n");
    } else {
        printf("No discount\n");
    }
    return 0;
}
```

### Activity 2.5: Write your own algorithm and program

| Part | What to do |
| --- | --- |
| Goal | Turn a plain-words algorithm into a program with one input and one decision. |
| Preparation | Read "Algorithms and programs" and Worked example 1. |
| Task | 1. Write an algorithm in plain words for deciding whether to take an umbrella. It needs one input (is it raining?) and one decision. 2. Write it as a program using `if` and `else`, in Python or C++ (or both). |
| Observation | Check your algorithm: are the steps clear, in order, and does it end? Check your program: does it have one input, one condition and two results? |
| Reflection | Which part of your program is the algorithm (the idea) and which part is only the spelling of the language? |
| Feedback | Compare with the Answers section. Many correct answers are possible. |

### The program for Activity 2.3 (Python)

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

### The program for Activity 2.3 (C++)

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

Expected output of the starter program (the same for both languages):

```
Temperature: 28
Drink: iced tea
```

## Answers

**Activity 2.1.** Each age gets its own table. The results in short:

| age | Condition | Path that runs | `price` | Output |
| --- | --- | --- | --- | --- |
| 17 | `17 < 18` is true | if path | 5 | Ticket price: 5 |
| 18 | `18 < 18` is false | else path | 10 | Ticket price: 10 |
| 19 | `19 < 18` is false | else path | 10 | Ticket price: 10 |
| 18 (with `age <= 18`) | `18 <= 18` is true | if path | 5 | Ticket price: 5 |

*Observation:* the result changes between 17 and 18 with `age < 18`, and between 18 and 19 with `age <= 18`. *Reflection:* the sign `<` does not include the number itself, and `<=` does. They only give different answers at the boundary value. For "children under 18 pay 5", the right sign is `<`.

**Activity 2.2.** Each line runs once, from top to bottom.

| Step | Line that runs | `x` | `y` |
| --- | --- | --- | --- |
| 1 | `x = 3` | 3 | not set yet |
| 2 | `y = x + 2` | 3 | 5 |
| 3 | `x = y * 2` | 10 | 5 |
| 4 | `print(x, y)` | 10 | 5 |

The program prints `10 5`. *Reflection:* `x` changed in step 3, but `y` did not, because `y` was only worked out once, in step 2. Changing `x` later does not change `y`.

**Activity 2.3.**

| Step | What you changed | What the program prints |
| --- | --- | --- |
| 1 | Nothing (28, `>=`) | `Temperature: 28` and `Drink: iced tea` |
| 2 | `temperature = 18` | `Temperature: 18` and `Drink: hot tea` |
| 3a | `temperature = 25` with `>=` | `Temperature: 25` and `Drink: iced tea` |
| 3b | `temperature = 25` with `>` | `Temperature: 25` and `Drink: hot tea` |

In step 2 you changed the data (one number), not the instructions. At 25 the two signs differ because `>=` includes the number itself and `>` does not: `25 > 25` is false, so the `else` path runs. For step 4, one possible answer is the `elif` version shown in "More than two paths". With it, 12 gives `hot chocolate`, 15 and 24 give `hot tea`, and 25 and 28 give `iced tea`. Other ways of writing it (such as the nested version) are fine if the three ranges are right.

**Activity 2.4.** For `points = 100` the program prints `Discount`, but the rule says "more than 100", so 100 should get `No discount`. For `points = 101` the program prints `Discount`, which is correct. The program disagrees with the rule only at the boundary value 100. The fix is to change `>=` to `>`: `if points > 100:` (C++: `if (points > 100)`). With the fix, 100 prints `No discount` and 101 prints `Discount`. You can find this kind of bug without rereading the rule by always tracing the boundary value and the numbers on each side of it.

**Activity 2.5.** Answers vary. A good answer has one input, one condition, two outcomes, and uses `if` and `else` with correct indentation. Example algorithm: 1. Find out whether it is raining. 2. If it is raining, take an umbrella. 3. Otherwise, do not take an umbrella. Example program:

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

Here the whole number 1 stands for "it is raining" and 0 would stand for "it is not raining". The condition `raining == 1` is true or false, so it works with `if` like any other condition. *Reflection:* the algorithm is the three steps in plain words. The colon, the indentation, the braces and the semicolons are the spelling of the language.

## Check your understanding

1. True or false: an algorithm must be written in a programming language. **False.** An algorithm can be written in ordinary words. A program is an algorithm written in a programming language.
2. After these two lines run, what does `score` hold? `score = 40` then `score = score + 10`. (a) 40 (b) 10 (c) 50. **(c) 50.**
3. In an if / else decision, how many of the two paths run each time? (a) both (b) exactly one (c) neither. **(b) exactly one.**
4. What is the difference between `=` and `==`? **`=` stores a value in a variable. `==` asks whether two values are equal.**
5. In your own words: what is the difference between an algorithm and a program? *Sample answer: an algorithm is the list of steps as an idea. A program is those steps written in a programming language so that a computer can run them.*
6. (Apply) The rule is "a library card is free for people aged 65 or over". Which condition is correct? (a) `age > 65` (b) `age >= 65` (c) `age < 65`. **(b) `age >= 65`.** "65 or over" includes 65, so we need `>=`. With `>`, a 65-year-old would be charged.
7. (Predict) What does this program print? **`hot tea`.** `temperature = 15`; `15 >= 25` is false, so the first path is skipped; `15 >= 15` is true, so the second path runs. (Python: `if temperature >= 25: ... elif temperature >= 15: ... else: ...`.)
8. (Find the error) A program has the line `if age = 18:` in Python. What happens, and how do you fix it? **Python stops with a `SyntaxError`, because `=` stores a value and a condition needs `==`. Fix: `if age == 18:`.**

## Common beginner questions

**Is a variable the same as a value?**
No. The value is the data, such as `15`. The variable is the name that points to it, such as `age`. The value can change, but the name stays.

**Why does the program skip some lines?**
Because of the decision. Only one path of an if / else runs. The other path is skipped, and its lines do not change anything.

**Why does `x = x + 1` not look like maths?**
In maths, `x = x + 1` could never be true. In Python, `=` means "store". The right side is worked out first, and the answer is then stored back in `x`.

**What if I forget the indentation or the colon?**
Python will show an error and the program will not run. Check that the lines inside `if` and `else` start with the same number of spaces, and that the `if` and `else` lines end with `:`. (This is Python. See the C++ questions below for C++.)

**Why does the C++ program have so many extra lines?**
C++ asks you to state more things yourself: which tools to load (`#include`), where the program starts (`main`), how to show text (`printf`), and what type each variable has. Python does these for you. The extra lines do not change the algorithm. Only the part inside `main` is the "thinking".

**Why does the C++ code not store the drink in a variable?**
Storing text in a variable needs extra C++ ideas that this chapter does not cover. To keep the C++ code simple, it prints the text directly. The algorithm and the output are the same as in Python.

**Which language should I use?**
Either one. This chapter gives both so you can follow the one your course uses. The ideas (variable, condition, decision) are the same in both.

**What if I forget a semicolon or a brace in C++?**
The compiler will show an error and no program will be made. Check that every statement ends with `;` and that every `{` has a matching `}`.

**When should I use `elif` / `else if` instead of a nested decision?**
Use it when you have several results in a row, as in the three drinks. It is shorter and easier to read. A nested decision means the same thing.

**Is this the same as the rules in Chapter 4?**
It is related. An if / else decision is the starting idea for the if-then rules in Chapter 4. The difference is that in Chapter 4 the rules are stored as data and a general engine decides which ones to use.

## Where this chapter is used

| Resource | Where |
| --- | --- |
| Study Guide | Unit 2, Final V2.0 (Missions 2.1 and 2.2 match Activities 2.1 and 2.3 here; Mission 2.3 is the flowchart level-up, Activity 2.6 here) |
| Test Bank | Ch2-TF1 to Ch2-TF7, Ch2-MC1 to Ch2-MC6 and Ch2-OE1 (Test Bank Final V2.0) |
| Slides | The Chapter 2 deck |
| Video | The Chapters 1 and 2 video |

## Summary

- An algorithm is a list of clear steps. A program is an algorithm written in a programming language so that a computer can run it.
- A good algorithm has clear steps, in order, that end with a result.
- A variable is a name that holds a value. Assignment gives it a value and can replace an old one.
- A decision tests a condition, which is true or false, and picks one path.
- In if / else, exactly one of the two paths runs. With `elif` / `else if` (or a nested decision), exactly one of several paths runs.
- At a boundary value, `<` and `<=` give different results. Translate the rule into words, then trace the boundary.
- To trace a program, follow it line by line and write down what each variable holds.
- `=` stores a value. `==` compares two values.
- Python and C++ write the same ideas differently: Python uses a colon and indentation, C++ uses brackets, curly braces and semicolons, and it asks for the type of every variable.
- A flowchart and pseudocode are plans for people. They describe the same algorithm as the program, and a chart lets you test boundary values before any code exists.

## What next

Chapter 3 (What Is Symbolic AI?) explains how a computer can store knowledge as symbols, facts and rules. Chapter 4 then takes the "if this is true, then do that" idea from this chapter and turns it into rules that a general engine applies for you.

## References

1. Python Software Foundation. *The Python Tutorial*, section "An Informal Introduction to Python". <https://docs.python.org/3/tutorial/introduction.html>. Used for: assigning values to variables with `=`, and comments with `#`.
2. Python Software Foundation. *The Python Tutorial*, section "if Statements". <https://docs.python.org/3/tutorial/controlflow.html#if-statements>. Used for: the form of `if`, `elif` and `else`, and indentation.
3. Python Software Foundation. *The Python Language Reference*, "Expressions", section "Comparisons". <https://docs.python.org/3/reference/expressions.html#comparisons>. Used for: the meaning of `<`, `>`, `<=`, `>=` and `==`.
4. cppreference.com. "if statement". <https://en.cppreference.com/w/cpp/language/if>. Used for: the form of `if`, `else if` and `else` in C++.
5. cppreference.com. "Comparison operators". <https://en.cppreference.com/w/cpp/language/operator_comparison>. Used for: the meaning of `<`, `>`, `<=`, `>=` and `==` in C++.
6. Standard C++ Foundation. "Tour of C++" and "FAQ". <https://isocpp.org/>. Used for: general background on writing and compiling a C++ program.
7. "Algorithm", Wikipedia. <https://en.wikipedia.org/wiki/Algorithm>. Used to cross-check the definition (a finite sequence of well-defined steps for solving a problem). Our wording and examples are our own.
8. Russell, S. and Norvig, P. *Artificial Intelligence: A Modern Approach*, 4th edition, Pearson. Companion website: <https://aima.cs.berkeley.edu/>. Used for: the wider background of how algorithms and programs relate to AI.

The ticket, drink, umbrella and points examples, the activities and the code were written for this chapter. The Python code was run with Python 3.13 and the C++ code was compiled with g++ 13.3 (C++11) and run, and the outputs above are the real outputs.
