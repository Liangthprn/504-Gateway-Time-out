# Chapter 2: True / False Questions

| Field | Value |
| --- | --- |
| Module | Software & Symbolic AI |
| Chapter | 2: Programs, Algorithms and Decisions (Version V3.0) |
| Question type | True / False (6 questions) |
| Status | Needs review (answers must be verified by a second team member) |
| Study Guide | Unit 2 |

**How to use these questions.** Decide whether each statement is true or false, then read the answer and the correction. Every question that shows code has a Python version and a C++ version, so you can answer for the language you use. Each question says which chapter section to review and which Study Guide activity it goes with.

## Question 1 (Ch2-TF1)

**Topic:** Variables and assignment · **Type:** Apply · **Chapter 2 section:** Explanation: Variables · **Study Guide:** Activity 2.2

**True or false:** After these two lines run, `score` holds 50, and the value 40 is no longer stored in `score`.

Python:

```python
score = 40
score = score + 10
```

C++:

```cpp
int score = 40;
score = score + 10;
```

**Answer: True.**

**Explanation:** The right side of `=` is worked out first. At that moment `score` holds 40, so `score + 10` is 50. Then 50 is stored in `score`, which replaces the old value. A trace table shows it:

| Step | Line that runs | `score` |
| --- | --- | --- |
| 1 | `score = 40` | 40 |
| 2 | `score = score + 10` | 50 |

This is the same in Python and in C++.

## Question 2 (Ch2-TF2)

**Topic:** if / else: which path runs · **Type:** Trace · **Chapter 2 section:** Explanation: Decisions: if / else; Worked example 1 · **Study Guide:** Activity 2.1

**True or false:** When this program runs with `age = 30`, the line `price = 5` runs first and is then replaced by `price = 10`, so the program prints `Ticket price: 10`.

Python:

```python
age = 30
if age < 18:
    price = 5
else:
    price = 10
print("Ticket price:", price)
```

C++:

```cpp
#include <stdio.h>

int main() {
    int age = 30;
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

**Answer: False.**

**Explanation:** The program does print `Ticket price: 10`, but not for the reason in the statement. `30 < 18` is false, so the `if` path is skipped completely and the line `price = 5` never runs. Only the `else` path runs. Exactly one of the two paths runs each time, never both.

| Step | Line that runs | Condition `age < 18` | `price` |
| --- | --- | --- | --- |
| 1 | `age = 30` | | not set yet |
| 2 | `if age < 18:` | 30 < 18 is **false** | not set yet |
| 3 | `price = 10` (the `if` path is skipped) | | 10 |
| 4 | `print(...)` | | 10 |

The output is right, but the statement describes a wrong trace. Always check which lines really run, not only the final output.

## Question 3 (Ch2-TF3)

**Topic:** Algorithm and program · **Type:** Apply · **Chapter 2 section:** Explanation: Algorithms and programs; Algorithm vs program · **Study Guide:** Key ideas 1 and 7

**True or false:** A Python ticket program and a C++ ticket program both print `Ticket price: 5` for age 15. Because the two programs look different, they must follow two different algorithms.

**Answer: False.**

**Explanation:** An algorithm is the list of steps as an idea: "get the age; if it is under 18, the price is 5; otherwise 10; show the price". A program is one way of writing those steps in a particular language. The Python and the C++ programs look different (colon and indentation against round brackets, braces and semicolons, plus the extra setup lines in C++), but they follow the same steps and give the same results. One algorithm can become many programs.

## Question 4 (Ch2-TF4)

**Topic:** `=` inside a condition · **Type:** Find the error · **Chapter 2 section:** Common mistakes · **Study Guide:** Key idea 3

**True or false:** In C++, the line `if (age = 18)` compares `age` with 18, so it is true only when `age` is 18.

**Answer: False.**

**Explanation:** In C++ a single `=` stores a value. The line `if (age = 18)` stores 18 in `age`, and the stored value 18 is not zero, so the condition counts as true. The `if` path therefore runs for every age, and `age` now holds 18. Python stops the same mistake with a `SyntaxError`. To compare, write `==`: `if (age == 18)`. Some compilers show a warning for this line (for example `g++` with `-Wall`).

C++ (the mistake):

```cpp
#include <stdio.h>

int main() {
    int age = 15;
    if (age = 18) {
        printf("adult\n");
    } else {
        printf("child\n");
    }
    printf("%d\n", age);
    return 0;
}
```

It prints `adult` and then `18`, even though `age` started as 15.

## Question 5 (Ch2-TF5)

**Topic:** Boundary value · **Type:** Apply · **Chapter 2 section:** Boundary values: which sign do I choose? · **Study Guide:** Activity 2.1

**True or false:** The rule is "children aged 12 or under travel free". The condition `age < 12` follows this rule.

**Answer: False.**

**Explanation:** "12 or under" includes 12, so a 12-year-old should travel free. But `12 < 12` is false, so `age < 12` would charge the 12-year-old. The correct condition is `age <= 12`. This is a boundary mistake: `<` and `<=` give different results only at the boundary value (12). This is the same in Python and in C++.

## Question 6 (Ch2-TF6)

**Topic:** A variable needs a value before it is used · **Type:** Trace · **Chapter 2 section:** Explanation: Variables · **Study Guide:** Key idea 2

**True or false:** In Python, this program stops with an error at its second line, because `tip` has no value yet when that line runs.

```python
price = 20
total = price + tip
tip = 2
print(total)
```

**Answer: True.**

**Explanation:** Python runs the lines in order. At the second line, `tip` has not been given a value, because the line that creates it (`tip = 2`) comes later. Python stops with an error such as `NameError: name 'tip' is not defined`. Moving `tip = 2` above `total = price + tip` fixes it. In C++ the same order gives a compile error, because `tip` has not been declared yet when it is used:

```cpp
int price = 20;
int total = price + tip;   // error: 'tip' was not declared in this scope
int tip = 2;
```

The order of lines is part of what a program means. (The exact wording of an error message depends on your Python or compiler version.)
