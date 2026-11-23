# Chapter 2: Open-Ended Questions

| Field | Value |
| --- | --- |
| Module | Software & Symbolic AI |
| Chapter | 2: Programs, Algorithms and Decisions (Version V3.0) |
| Question type | Open-ended (3 questions) |
| Status | Needs review (sample answers must be verified by a second team member) |
| Study Guide | Unit 2 |

**How to use these questions.** Write your answer in about 100 words or more, together with your code and a short trace or test where the question asks for one. Python or C++ is accepted. Compare with the sample answer and the marking guide only after you try.

## Question 1 (Ch2-OE1)

**Topic:** Variables · **Type:** Explain and apply · **Chapter 2 section:** Explanation: Variables · **Study Guide:** Activity 2.2

In your own words, explain what a variable is. Then give your own example (not the ones in the chapter) in which a variable gets a value and is later changed. Write your example in Python or in C++, and show what the variable holds after each line in a small trace table.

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

| Step | Line that runs | `apples` |
| --- | --- | --- |
| 1 | `apples = 5` | 5 |
| 2 | `apples = apples + 3` | 8 |

After the first line, `apples` holds 5. In the second line, the program first works out `apples + 3` using the current value (5), which gives 8. Then it stores 8 in `apples`. After the second line, `apples` holds 8. The 5 is gone.

**Marking guide (what a good answer includes):**
- States that a variable is a name that holds a value (a labelled box, or similar). A correct everyday comparison is acceptable.
- Gives an original example with a clear starting value and a clear changed value.
- Shows the value after each line (a trace table or clear sentences), including the value before and after the change.
- Shows that the new value replaces the old one. (A weaker answer says the value is "added" without saying the old one is gone.)
- Bonus: mentions that the right side is worked out first, or that `=` means "store" and not "is equal to".

## Question 2 (Ch2-OE2)

**Topic:** Decisions; algorithm vs program; testing the boundary · **Type:** Create and test · **Chapter 2 section:** Decisions; Boundary values; Algorithm vs program · **Study Guide:** Activity 2.5 (and Activity 2.1 for the boundary tests)

Choose an everyday decision that has a number in it (for example, whether a shopper gets a discount, or whether a visitor pays the child price). (a) Write the algorithm in plain words. (b) Write it as a program in Python or C++ using `if` and `else`. (c) Test it with three inputs: one below the boundary, one exactly at the boundary, and one above it. Give the result for each. (d) Explain in two or three sentences how the algorithm and the program are different, using your own example.

**Sample answer:**
(a) Algorithm: a shop gives a discount on big orders. 1. Get the total price of the order. 2. If the total is 50 or more, the discount is 10. 3. Otherwise, the discount is 0. 4. Show the discount.

(b) Program:

Python:

```python
total = 50
if total >= 50:
    discount = 10
else:
    discount = 0
print("Discount:", discount)
```

C++:

```cpp
#include <stdio.h>

int main() {
    int total = 50;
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

(c) Tests (the rule says "50 or more", so the boundary value is 50 and the sign is `>=`):

| `total` | Condition `total >= 50` | Result |
| --- | --- | --- |
| 49 (below the boundary) | false | Discount: 0 |
| 50 (at the boundary) | true | Discount: 10 |
| 60 (above the boundary) | true | Discount: 10 |

(d) The algorithm is the idea: a list of clear steps that a person can read in ordinary words. The program is the same steps written in a programming language, with exact spelling and layout (a colon and indentation in Python, round brackets, braces and semicolons in C++), so that a computer can run it. The algorithm does not change if I move from Python to C++, but the program does.

**Marking guide (what a good answer includes):**
- The algorithm has clear, ordered steps, an input, one condition and two outcomes, and is written in ordinary words.
- The program (in Python or in C++, either is accepted) matches the algorithm and uses `if` and `else` correctly. In Python it has correct indentation and colons. In C++ it has correct round brackets, curly braces and semicolons.
- The condition is correct for the situation, and the sign matches the words of the rule at the boundary.
- Three tests are given: below, at and above the boundary, and each result is correct for the program written.
- The explanation says that the algorithm is the idea and the program is the idea written in a programming language that a computer can run.
- Bonus: shows a trace table for one of the tests.

## Question 3 (Ch2-OE3)

**Topic:** Boundary bug; three paths · **Type:** Find the error and fix · **Chapter 2 section:** Boundary values; More than two paths · **Study Guide:** Activity 2.4

A school gives grades by this rule: a mark of 90 or above is A, a mark from 70 to 89 is B, and a mark below 70 is C. A student wrote the program below (Python or C++, the same idea).

Python:

```python
mark = 90
if mark > 90:
    print("Grade A")
elif mark >= 70:
    print("Grade B")
else:
    print("Grade C")
```

C++:

```cpp
#include <stdio.h>

int main() {
    int mark = 90;
    if (mark > 90) {
        printf("Grade A\n");
    } else if (mark >= 70) {
        printf("Grade B\n");
    } else {
        printf("Grade C\n");
    }
    return 0;
}
```

(a) Trace the program for `mark = 90` and say what it prints. What should it print? (b) Correct the program. (c) List four test marks that check the boundaries, and give the grade each one should get. (d) Explain in one or two sentences why a program can be right for most inputs and still wrong at one input.

**Sample answer:**
(a) `mark = 90`. The first condition `90 > 90` is false (90 is not larger than 90). The second condition `90 >= 70` is true, so the program prints `Grade B`. It should print `Grade A`, because 90 or above is an A.
(b) Change the first test to `>=`: `if mark >= 90:` (C++: `if (mark >= 90)`). Now `90 >= 90` is true and the program prints `Grade A`.
(c) Four boundary tests: 90 gives A, 89 gives B, 70 gives B, 69 gives C. (Extra tests such as 100 and 0 are welcome.)
(d) The program was correct for every mark except exactly 90, where the sign gave the wrong result. Signs like `>` and `>=` differ only at the boundary value, so a mistake there stays hidden unless you test the boundary and the numbers on each side.

Check with the real programs: with the faulty sign, marks 95 and 69 are graded correctly, but 90 gives B instead of A. With `>= 90`, all four test marks give the grades above.

**Marking guide (what a good answer includes):**
- Traces `mark = 90` correctly (first condition false, second true) and says that B is printed but A is expected.
- Corrects the sign to `>= 90` and keeps the rest of the program correct (colons and indentation in Python, braces and semicolons in C++).
- Chooses boundary test marks at and next to the boundaries (for example 90, 89, 70, 69) and gives the right grade for each.
- Explains that the error appears only at the boundary value because the signs differ only there.
- Bonus: notices that the order of the tests matters, or shows a trace table.
