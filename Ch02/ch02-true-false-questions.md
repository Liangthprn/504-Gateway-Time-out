# Chapter 2: True / False Questions

| Field | Value |
| --- | --- |
| Module | Software & Symbolic AI |
| Chapter | 2: Programs, Algorithms and Decisions |
| Question type | True / False (3 questions) |
| Status | Needs review |

## Question 1

**True or false:** In both Python and C++, a single `=` sign stores a value in a variable, and a double `==` sign compares two values.

**Answer: True.**

**Explanation:** The two signs look alike but do different jobs, and this is the same in both languages. A single `=` is **assignment**: it stores the value on the right in the variable on the left. A double `==` is a **comparison**: it asks whether two values are equal, and the answer is true or false. The comparison is what you usually put in a condition.

Python:

```python
age = 18           # stores 18 in age
if age == 18:      # asks: is age equal to 18?
    price = 10
```

C++:

```cpp
int age = 18;      // stores 18 in age
if (age == 18) {   // asks: is age equal to 18?
    price = 10;
}
```

A common mistake is to write `=` where `==` is needed. In C++ this can compile (often with only a warning) but give the wrong result, so be careful. Python shows an error in an `if` condition.

## Question 2

**True or false:** In an if / else decision, when the condition is true, the program runs both the `if` path and the `else` path.

**Answer: False.**

**Explanation:** Exactly one of the two paths runs each time. If the condition is true, the `if` path runs and the `else` path is skipped. If the condition is false, the `else` path runs and the `if` path is skipped. The program never runs both. This is the same in Python and in C++. Only the way it is written is different (Python uses a colon and indentation, and C++ uses curly braces).

## Question 3

**True or false:** The same algorithm can be written as a Python program and as a C++ program.

**Answer: True.**

**Explanation:** An algorithm is the list of steps as an idea. A program is one way of writing those steps in a particular programming language. The ticket-price algorithm ("if the age is under 18, the price is 5, otherwise 10") can be written in Python, in C++, or in plain words. The programs look different, but they follow the same steps and give the same result.
