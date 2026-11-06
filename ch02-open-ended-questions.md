# Chapter 2: Open-Ended Questions

| Field | Value |
| --- | --- |
| Module | Software & Symbolic AI |
| Chapter | 2: Programs, Algorithms and Decisions |
| Question type | Open-ended (2 questions) |
| Status | Needs review |

## Question 1

In your own words, explain what a variable is. Then give your own example (not the ones in the chapter) in which a variable gets a value and is later changed. Show what the variable holds before and after the change. Write your example in Python or in C++.

**Sample answer:**
A variable is a name that points to a value the program is keeping, like a labelled box. The label is the name and what is inside is the value. Assigning a value puts it in the box. If we assign again, the new value replaces the old one.

Example: a program keeps track of how many apples are in a basket.

Python:

```python
apples = 5
apples = apples + 3
```

C++:

```cpp
int apples = 5;
apples = apples + 3;
```

After the first line, `apples` holds 5. In the second line, the program first works out `apples + 3` using the current value (5), which gives 8. Then it stores 8 in `apples`. After the second line, `apples` holds 8. The 5 is gone.

**Marking guide (what a good answer includes):**
- States that a variable is a name that holds a value (a labelled box, or similar). A correct everyday comparison is acceptable.
- Gives an original example with a clear starting value and a clear changed value.
- Shows or states the value before and after the change.
- Shows that the new value replaces the old one. (A weaker answer says the value is "added" without saying the old one is gone.)
- Bonus: mentions that the right side is worked out first, or that `=` means "store" and not "is equal to".

## Question 2

Choose an everyday decision (for example, whether to take a coat, or whether a shopper gets a discount). (a) Write the algorithm in plain words. (b) Write it as a program in Python or C++ using `if` and `else`. (c) Explain in two or three sentences how your algorithm and your program are different from each other.

**Sample answer:**

(a) Algorithm: a shop gives a discount on big orders.
1. Get the total price of the order.
2. If the total is 50 or more, the discount is 10.
3. Otherwise, the discount is 0.
4. Show the discount.

(b) Program (Python, and then C++):

```python
total = 60
if total >= 50:
    discount = 10
else:
    discount = 0
print("Discount:", discount)
```

Program (C++):

```cpp
#include <stdio.h>

int main() {
    int total = 60;
    int discount;
    if (total >= 50) {
        discount = 10;
    } else {
        discount = 0;
    }
    printf("Discount: %d\n", discount);
    return 0;
}
```

With `total = 60`, the condition `60 >= 50` is true, so the program prints `Discount: 10`. With `total = 30`, the condition is false, so it prints `Discount: 0`.

(c) The algorithm is the idea: a list of clear steps that a person can read in ordinary words. The program is the same steps written in a programming language with exact spelling and layout (colons and indentation in Python, curly braces and semicolons in C++), so that a computer can run it. A person could follow the algorithm without a computer, but a computer cannot run it until it is written as a program. The same algorithm can be written as a program in more than one language, such as Python and C++.

**Marking guide (what a good answer includes):**
- The algorithm has clear, ordered steps, an input, one condition and two outcomes, and is written in ordinary words.
- The program (in Python or in C++, either is accepted) matches the algorithm and uses `if` and `else` correctly. In Python it has correct indentation and colons. In C++ it has correct round brackets, curly braces and semicolons.
- The condition is correct for the situation, and the learner picks sensible values for the two paths.
- The explanation says that the algorithm is the idea and the program is the idea written in a programming language that a computer can run.
- Bonus: shows a trace or a test with two different inputs, one for each path.
