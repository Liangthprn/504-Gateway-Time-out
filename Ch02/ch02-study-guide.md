# Unit 2: Programs, Algorithms and Decisions

| Field | Value |
| --- | --- |
| Guide | Rule Lab: Study Guide (Team 504 Gateway Time-out) |
| Unit | 2 of 7 |
| Version | V2 (revised after the Stage 2 feedback) |
| Status | Needs review |

> **Timeout's problem.** Timeout is the small robot who lives in Server Room 504. It now sells tickets at the Room 504 museum. The museum rule is: **visitors under 18 pay 5, everyone else pays 10.** Timeout tested its ticket machine with a visitor aged 15 (the machine charged 5, correct) and a visitor aged 30 (the machine charged 10, correct). Then a visitor who is exactly 18 came, and the machine charged 5. Timeout checked the rule again and again and cannot see why. By the end of this unit you will find the mistake for Timeout, and you will know how to avoid it next time.

## Before you start (prerequisites)

- **Knowledge:** none about programming. You should know what the signs `<` and `>` mean from school maths.
- **You need:** paper and a pencil. A computer is optional. If you want to run the code, use Python 3.6 or newer, or a C++ compiler such as `g++`. Every activity gives the expected output, so you can check yourself without a computer.
- **Helpful but not required:** Unit 1 (What Is Software?), which explains that a program is a list of instructions that run in order.

## The question for this unit

A ticket machine charges 5 for a visitor aged 15 and 10 for a visitor aged 30. What price does it charge at exactly 18, and why?

## Goal

After this unit you can:

- Explain what a variable is and what assignment does.
- Trace a simple if / else decision by hand, one line at a time.
- Explain how an algorithm differs from a program.
- Tell `=` (store a value) from `==` (compare two values), and choose the right sign at the boundary of a condition.
- Write and trace a decision with more than two paths.

## Key ideas

**1. An algorithm is the idea. A program is the idea written for a computer.**
An algorithm is a list of clear steps that solves a problem, for example: "Get the age. If the age is under 18, the price is 5. Otherwise the price is 10. Show the price." You can write it in ordinary words. A **program** is the same steps written in a programming language (Python or C++ in this module) with exact spelling and layout, so that a computer can run it. One algorithm can become many programs.

**2. A variable is a named box that keeps a value.**
In Python, `age = 15` puts the value 15 in a box named `age`. In C++ you also write the type of the value: `int age = 15;` (`int` means a whole number). If you store a new value, the old one is replaced. The line `score = score + 10` works out the right side first (using the current value of `score`) and then stores the answer back in `score`. A variable must have a value before you use it. In Python, using a name that has no value yet stops the program with an error (a `NameError`), so the order of the lines matters. In C++ a variable created without a value holds an unpredictable leftover value, so always store a value first.

**3. A decision tests a condition and picks one path.**
A condition is a test that is either true or false, such as `age < 18`. In an if / else, exactly one of the two paths runs, never both. The path that does not run is skipped, and its lines change nothing. Do not mix up the two equals signs: a single `=` **stores** a value, and a double `==` **compares** two values. Writing `=` where a comparison is needed is a common mistake. Python stops with a `SyntaxError`. In C++, `if (age = 18)` is allowed: it stores 18 in `age` and the condition counts as true, so the `if` path runs for every age. Write `if (age == 18)` to compare.

**4. The boundary is where mistakes hide.**
The boundary value is the exact number where the condition changes from true to false. For "under 18" it is 18. The signs `<` and `<=` give different results only at that number. To choose the sign, say the rule in words first: "under 18" means `< 18`; "18 or under" means `<= 18`; "over 18" means `> 18`; "18 or over" means `>= 18`.

**5. More than two results need more than one test.**
To choose between three results, check the tests from the top. The first true test wins, so the order matters. You can put a second decision inside the `else` path (a nested decision), or use `elif` (Python) or `else if` (C++), which means the same thing in a shorter form.

**6. Tracing is how you find bugs.**
To trace a program, follow it line by line and write down what each variable holds. A trace table shows which path ran and why. Tracing the boundary value, and the numbers on each side of it, finds the bugs that testing only "normal" numbers misses.

**7. Python and C++ say the same things in different spelling.**
Python uses a colon and indentation to show the paths. C++ puts the condition in round brackets, uses curly braces `{ }` and ends statements with a semicolon `;`. The idea (variable, condition, decision) is the same.

## Words to know

| Word | Meaning |
| --- | --- |
| algorithm | A list of clear steps for solving a problem. It does not depend on a language. |
| program | An algorithm written in a programming language so that a computer can run it. |
| programming language | A strict, formal language for writing programs, such as Python or C++. |
| variable | A name that points to a value the program is keeping. |
| value | The thing stored in a variable, such as `15` or `"tea"`. |
| assignment | Giving a variable a value. `=` means "store", not "is equal to". |
| type | The kind of value, such as a whole number (`int`). C++ needs it written. Python works it out. |
| condition | A test that is true or false, such as `age < 18`. |
| decision | A point where the program picks one path, depending on a condition. |
| if / else | The way most languages write a decision. |
| boundary value | The exact number where a condition changes from true to false. |
| nested decision | A decision placed inside a path of another decision. |
| trace | Following a program by hand, one line at a time, writing down what each variable holds. |
| bug | A mistake that makes a program give a wrong result or stop. |

## Worked example: Timeout's ticket machine

Here is Timeout's program (Python on the left, C++ below). It follows the algorithm above, but with one sign changed:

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

Trace it for `age = 18`:

| Step | Line that runs | Condition `age <= 18` | `age` | `price` | Output |
| --- | --- | --- | --- | --- | --- |
| 1 | `age = 18` | | 18 | not set yet | |
| 2 | `if age <= 18:` | 18 <= 18 is **true** | 18 | not set yet | |
| 3 | `price = 5` (the `else` part is skipped) | | 18 | 5 | |
| 4 | `print("Ticket price:", price)` | | 18 | 5 | Ticket price: 5 |

The program prints `Ticket price: 5`, but the rule says a visitor aged 18 pays 10. Keep this trace in mind: you will find out why in the activities.

## Activity 2.1: Trace the ticket machine at the boundary

| Part | What to do |
| --- | --- |
| Goal | Trace an if / else decision by hand for three visitors, and discover what happens exactly at the boundary (age 18). |
| Preparation | Read "Key ideas" 3 and 4 and the worked example above. You need paper and a pencil. No computer is needed. |
| Task | Use the **correct** ticket program below (it uses `<`, not `<=`). 1. Draw a table with the columns Step, Line that runs, Condition, `age`, `price`, Output. 2. Trace the program for `age = 17`, then `age = 18`, then `age = 19`. One table for each age. 3. Change the condition to `age <= 18` and trace `age = 18` again. |
| Observation | Write down for each age: is the condition true or false, which path ran, and what price was shown. Mark the age where the result changes. |
| Reflection | Why does a visitor aged exactly 18 pay 10 with `age < 18` but 5 with `age <= 18`? Which sign would you choose if the rule said "children under 18 pay 5"? |
| Feedback | Compare with the sample answer below. If your `age = 18` row is different, reread Key idea 4 and trace that row again. |

Starter program (Python):

```python
age = 17
if age < 18:
    price = 5
else:
    price = 10
print("Ticket price:", price)
```

Starter program (C++):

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

**Sample answer for Activity 2.1**

| age | Condition | Path that runs | `price` | Output |
| --- | --- | --- | --- | --- |
| 17 | `17 < 18` is true | if path | 5 | Ticket price: 5 |
| 18 | `18 < 18` is false | else path | 10 | Ticket price: 10 |
| 19 | `19 < 18` is false | else path | 10 | Ticket price: 10 |
| 18 (with `age <= 18`) | `18 <= 18` is true | if path | 5 | Ticket price: 5 |

*Observation:* the result changes between 17 and 18 with `age < 18`, and between 18 and 19 with `age <= 18`. *Reflection:* the sign `<` does not include the number itself, and `<=` does. They only give different answers at the boundary value. For "children under 18 pay 5" the right sign is `<`. Each trace follows only one path. The other path is skipped.

## Activity 2.2: Trace the variables

| Part | What to do |
| --- | --- |
| Goal | Follow how variables change, line by line, and say what the program prints. |
| Preparation | Read Key idea 2. Paper and a pencil. |
| Task | Trace the program below (choose Python or C++). 1. Make a table with the columns Step, Line that runs, `x`, `y`. 2. Fill in one row for each line. 3. Write down what is printed. |
| Observation | Write the values of `x` and `y` after each line. Underline the line where `x` changes. |
| Reflection | After `x = y * 2` runs, `y` is still the same. Why? |
| Feedback | Compare with the sample answer. The right side of `=` is worked out first, and then the answer is stored. |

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

**Sample answer for Activity 2.2**

| Step | Line that runs | `x` | `y` |
| --- | --- | --- | --- |
| 1 | `x = 3` | 3 | not set yet |
| 2 | `y = x + 2` | 3 | 5 |
| 3 | `x = y * 2` | 10 | 5 |
| 4 | `print(x, y)` | 10 | 5 |

The program prints `10 5`. *Reflection:* `y` was worked out once, in step 2. Changing `x` later does not change `y`.

## Activity 2.3: Hot or iced? Predict, run, change

| Part | What to do |
| --- | --- |
| Goal | Predict what a decision program prints, run it, and see how the input and the sign change the result. Then extend it to three paths. |
| Preparation | Read Key ideas 4 and 5. Python 3.6 or newer, or a C++ compiler (optional). To run Python: save the code as `drink.py` and type `python drink.py`. To run C++: save it as `drink.cpp`, then type `g++ drink.cpp -o drink` and `./drink`. Or paste the code into any online editor. |
| Task | Use the starter program below. 1. Predict the output, then run it. 2. Change `temperature = 28` to `temperature = 18`. Predict, then run. 3. Set `temperature = 25`. Run it. Then change the condition from `>= 25` to `> 25` and run it again. Predict both before you run. 4. Change the program so that 25 or more gives "iced tea", 15 to 24 gives "hot tea" and below 15 gives "hot chocolate". (Hint: you need a second test. Use a nested decision or `elif` / `else if`.) |
| Observation | Write your prediction and the real output for each run. Mark where your prediction was different. |
| Reflection | In step 2, did you change the instructions or the data? Why does the answer at 25 change between `>=` and `>`? |
| Feedback | Compare with the expected outputs below. If step 3 surprised you, reread Key idea 4. |

Starter program (Python, `drink.py`):

```python
temperature = 28
if temperature >= 25:
    drink = "iced tea"
else:
    drink = "hot tea"
print("Temperature:", temperature)
print("Drink:", drink)
```

Starter program (C++, `drink.cpp`):

```cpp
#include <stdio.h>

int main() {
    int temperature = 28;
    printf("Temperature: %d\n", temperature);
    if (temperature >= 25) {
        printf("Drink: iced tea\n");
    } else {
        printf("Drink: hot tea\n");
    }
    return 0;
}
```

(The C++ version prints the drink directly in each path. Storing text in a variable needs extra C++ ideas that this unit does not cover. The output is the same.)

**Expected outputs**

| Step | What you changed | What the program prints |
| --- | --- | --- |
| 1 | Nothing (28, `>=`) | `Temperature: 28` and `Drink: iced tea` |
| 2 | `temperature = 18` | `Temperature: 18` and `Drink: hot tea` |
| 3a | `temperature = 25` with `>=` | `Temperature: 25` and `Drink: iced tea` |
| 3b | `temperature = 25` with `>` | `Temperature: 25` and `Drink: hot tea` |

**Step 4, one possible answer (Python):**

```python
temperature = 12
if temperature >= 25:
    drink = "iced tea"
elif temperature >= 15:
    drink = "hot tea"
else:
    drink = "hot chocolate"
print("Drink:", drink)
```

**Step 4, one possible answer (C++):**

```cpp
#include <stdio.h>

int main() {
    int temperature = 12;
    if (temperature >= 25) {
        printf("Drink: iced tea\n");
    } else if (temperature >= 15) {
        printf("Drink: hot tea\n");
    } else {
        printf("Drink: hot chocolate\n");
    }
    return 0;
}
```

Both print `Drink: hot chocolate` for 12, `hot tea` for 15 to 24, and `iced tea` for 25 or more. Other ways of writing it (for example a nested decision) are fine if the three ranges are right. *Reflection:* in step 2 you changed the data (one number), not the instructions. At 25 the two signs differ because `>=` includes the boundary value and `>` does not.

## Activity 2.4: Find the bug

| Part | What to do |
| --- | --- |
| Goal | Find a mistake in a program by tracing it, and fix it. |
| Preparation | Read Key ideas 4 and 6. Paper and a pencil. |
| Task | A museum has this rule: "Members get a discount if their points are **more than 100**." A teammate wrote the program below. 1. Trace it for `points = 100`. 2. Trace it for `points = 101`. 3. Decide whether the program follows the rule, and correct it if it does not. |
| Observation | Write down what is printed for 100 and for 101, and what the rule says should be printed. |
| Reflection | At which number does the program disagree with the rule? How could you have found the bug without reading the rule again? |
| Feedback | Compare with the sample answer below. |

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

**Sample answer for Activity 2.4.** For `points = 100` the program prints `Discount`, but the rule says "more than 100", so 100 should get `No discount`. For `points = 101` it prints `Discount`, which is correct. The program disagrees with the rule only at the boundary value 100. The fix is to change `>=` to `>`: `if points > 100:` (C++: `if (points > 100)`). Now 100 prints `No discount` and 101 prints `Discount`. You can find this kind of bug without rereading the rule by always tracing the boundary value and the numbers on each side of it.

## Activity 2.5: Challenge: write your own algorithm and program

| Part | What to do |
| --- | --- |
| Goal | Turn a plain-words algorithm into a program with one input and one decision. |
| Preparation | Read Key idea 1 and the worked example. |
| Task | 1. Write an algorithm in plain words for deciding whether to take an umbrella. It needs one input (is it raining?) and one decision. 2. Write it as a program using `if` and `else`, in Python or C++ (or both). |
| Observation | Check your algorithm: are the steps clear, in order, and does it end? Check your program: does it have one input, one condition and two results? |
| Reflection | Which part of your program is the algorithm (the idea), and which part is only the spelling of the language? |
| Feedback | Compare with the sample answer below. Many correct answers are possible. |

**Sample answer.** Algorithm: 1. Find out whether it is raining. 2. If it is raining, take an umbrella. 3. Otherwise, do not take an umbrella.

```python
raining = True
if raining:
    action = "take an umbrella"
else:
    action = "no umbrella needed"
print(action)
```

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

Both print `take an umbrella`. (In C++ the whole number 1 stands for "it is raining" and 0 for "it is not raining".) *Reflection:* the algorithm is the three steps in plain words. The colon, indentation, braces and semicolons are the spelling of the language.

## Check yourself

Try these Test Bank questions after the activity that matches them. Look at the answer key only after you try.

| After | Test Bank questions |
| --- | --- |
| Key ideas 1 and 7 | Ch2-TF3, Ch2-MC3 |
| Key idea 2 | Ch2-TF6 |
| Key idea 3 | Ch2-TF4 |
| Activity 2.2 | Ch2-MC1, Ch2-OE1, Ch2-TF1 |
| Activity 2.1 | Ch2-MC2, Ch2-TF2, Ch2-TF5, Ch2-MC5 |
| Activity 2.3 | Ch2-MC4, Ch2-MC6 |
| Activity 2.4 | Ch2-OE3 |
| Activity 2.5 | Ch2-OE2 |

## Resources for this unit

*Optional. The unit works without them.*

| | Python Tutorial: if Statements |
| --- | --- |
| Link | https://docs.python.org/3/tutorial/controlflow.html#if-statements |
| What it is | The official Python explanation of `if`, `elif` and `else`. |
| Why we picked it | Activities 2.1, 2.3 and 2.4 use if / else, and 2.3 uses `elif`. This is the same idea in the official words. |
| Which part to use | The first section, "if Statements". |
| What to do | Read the short example, then find the condition and the paths in it. |
| Watch out for | The page uses a longer example with more than two paths. Look only for the pattern. |
| If the link does not open | The starter programs and sample answers above show the full decision with its trace. |

| | cppreference: if statement (C++) |
| --- | --- |
| Link | https://en.cppreference.com/w/cpp/language/if |
| What it is | The reference page for `if`, `else if` and `else` in C++. |
| Why we picked it | The C++ versions of Activities 2.1, 2.3 and 2.4 use this form. |
| Which part to use | The first syntax example and the short explanation under it. |
| What to do | Compare it with the C++ starter program. It is a reference page, so you do not need to read all of it. |
| Watch out for | It is written for programmers and has many extra details. Stop when you have seen the `if` / `else` form. |
| If the link does not open | The C++ starter programs above show the same form. |

**Other resources in this project.** Chapter 2 in the Markdown chapters (the full explanation with worked examples), the Chapter 2 slides, and the Chapters 1 and 2 video. Check the Resources section at the end of the guide for where to find them.

## Timeout learned

> **Timeout's fix.** Timeout traced its program for the visitor aged 18 and found the mistake. The rule says "under 18", which means `age < 18`. Timeout's program used `age <= 18`, which includes 18. At 17 and 30 the two signs agree, which is why Timeout's first tests passed. At exactly 18 they differ, so the machine charged 5 instead of 10. Timeout changed the sign to `<`, and the visitor aged 18 now pays 10. From now on Timeout tests the boundary value and the numbers on each side of it, not only "normal" numbers.

- A variable keeps a value. Assigning again replaces the old value.
- A decision tests a condition and runs exactly one path. With `elif` / `else if` or a nested decision, exactly one of several paths runs.
- An algorithm is the idea. A program is one way of writing it.
- To find a bug, trace the program by hand, and trace the boundary value first.

**Next:** Unit 3 (What Is Symbolic AI?) uses the same "if this is true, then do that" idea to store knowledge as rules.
