# Chapter 2: Multiple Choice Questions

| Field | Value |
| --- | --- |
| Module | Software & Symbolic AI |
| Chapter | 2: Programs, Algorithms and Decisions |
| Question type | Multiple choice (3 questions) |
| Status | Needs review |

## Question 1

What are the values of `x` and `y` after these lines run? (The Python and the C++ code do the same thing. Answer for the one you use.)

Python:

```python
x = 4
y = x * 3
x = 1
```

C++:

```cpp
int x = 4;
int y = x * 3;
x = 1;
```

- (a) `x` is 1 and `y` is 3
- (b) `x` is 1 and `y` is 12
- (c) `x` is 4 and `y` is 12
- (d) `x` is 1 and `y` is 1

**Answer: (b).**

**Explanation:** Each line runs once, from top to bottom. After line 1, `x` is 4. In line 2, `x * 3` is worked out as 12 and stored in `y`. In line 3, `x` is replaced by 1. The value of `y` is not worked out again, so it stays 12. Option (a) wrongly uses `x` as if it were still 1 in line 2. Option (c) forgets that line 3 changes `x`. Option (d) wrongly thinks `y` follows `x` automatically.

## Question 2

What does this program print? (The Python and the C++ programs do the same thing. Answer for the one you use.)

Python:

```python
age = 18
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
    int age = 18;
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

- (a) `Ticket price: 5`
- (b) `Ticket price: 10`
- (c) `Ticket price: 18`
- (d) Nothing. The program gives an error.

**Answer: (b).**

**Explanation:** The condition is `age < 18`, which is `18 < 18`. This is false, because 18 is not less than 18. So the `if` path is skipped and the `else` path runs, which sets `price` to 10. Option (a) is the common mistake of thinking `<` includes the number itself. Only `<=` includes it. Option (c) confuses `price` with `age`. Option (d) is wrong because the program is written correctly.

## Question 3

Which statement best describes the difference between an algorithm and a program?

- (a) An algorithm is always longer than a program.
- (b) An algorithm is the steps as an idea. A program is those steps written in a programming language so a computer can run them.
- (c) An algorithm can only be run by a computer. A program can only be run by a person.
- (d) An algorithm and a program are two names for exactly the same thing.

**Answer: (b).**

**Explanation:** An algorithm is a list of clear steps for solving a problem. It can be written in ordinary words and does not depend on any language. A program is an algorithm written in a language such as Python or C++, with exact spelling and layout, so that a computer can run it. Option (a) is wrong because length does not decide which is which. Option (c) reverses the idea. Option (d) ignores the difference that the chapter explains.
