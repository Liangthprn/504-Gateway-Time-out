# Chapter 2: Multiple Choice Questions

| Field | Value |
| --- | --- |
| Module | Software & Symbolic AI |
| Chapter | 2: Programs, Algorithms and Decisions (Version V3.0) |
| Question type | Multiple choice, one best answer (6 questions) |
| Status | Needs review (answers must be verified by a second team member) |
| Study Guide | Unit 2 |

**How to use these questions.** Choose the one best answer. Every question that shows code has a Python version and a C++ version, so you can answer for the language you use. Read the explanation after you try, including why each wrong option fails.

## Question 1 (Ch2-MC1)

**Topic:** Variables and values · **Type:** Trace · **Chapter 2 section:** Explanation: Variables · **Study Guide:** Activity 2.2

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
- (b) `x` is 4 and `y` is 12
- (c) `x` is 1 and `y` is 12
- (d) `x` is 1 and `y` is 1

**Answer: (c).**

**Explanation:** Each line runs once, from top to bottom. After line 1, `x` is 4. In line 2, `x * 3` is worked out as 12 and stored in `y`. In line 3, `x` is replaced by 1. The value of `y` is not worked out again, so it stays 12. Option (a) wrongly uses `x` as if it were already 1 in line 2. Option (b) forgets that line 3 changes `x`. Option (d) wrongly thinks `y` follows `x` automatically.

## Question 2 (Ch2-MC2)

**Topic:** Condition at the boundary · **Type:** Trace · **Chapter 2 section:** Boundary values; Worked example 2 · **Study Guide:** Activity 2.1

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

- (a) `Ticket price: 10`
- (b) `Ticket price: 5`
- (c) `Ticket price: 18`
- (d) Nothing. The program gives an error.

**Answer: (a).**

**Explanation:** The condition is `age < 18`, which is `18 < 18`. This is false, because 18 is not less than 18. So the `if` path is skipped and the `else` path runs, which sets `price` to 10. Option (b) is the common mistake of thinking `<` includes the number itself. Only `<=` includes it. Option (c) confuses `price` with `age`. Option (d) is wrong because the program is written correctly.

## Question 3 (Ch2-MC3)

**Topic:** Algorithm and program · **Type:** Apply · **Chapter 2 section:** Explanation: Algorithms and programs; Algorithm vs program · **Study Guide:** Key ideas 1 and 7

Which of these is an algorithm but **not** a program?

- (a) The file `ticket.py`, which a computer can run.
- (b) The list "1. Get the age. 2. If the age is under 18, the price is 5. 3. Otherwise, the price is 10. 4. Show the price." written in English.
- (c) The file `ticket.cpp`, which a compiler turns into a program that runs.
- (d) The text `Ticket price: 5` shown on the screen.

**Answer: (b).**

**Explanation:** An algorithm is a list of clear steps for solving a problem. It can be written in ordinary words and does not depend on a language, so the English list in (b) is an algorithm, but a computer cannot run it. Options (a) and (c) are programs: the same steps written in Python and in C++ so that a computer can run them. Option (d) is the output of a program, not the steps.

## Question 4 (Ch2-MC4)

**Topic:** More than two paths · **Type:** Trace · **Chapter 2 section:** More than two paths · **Study Guide:** Activity 2.3

What does this program print? (The Python and the C++ programs do the same thing. Answer for the one you use.)

Python:

```python
weight = 5
if weight > 10:
    fee = 20
elif weight > 5:
    fee = 10
else:
    fee = 5
print("Fee:", fee)
```

C++:

```cpp
#include <stdio.h>

int main() {
    int weight = 5;
    int fee;
    if (weight > 10) {
        fee = 20;
    } else if (weight > 5) {
        fee = 10;
    } else {
        fee = 5;
    }
    printf("Fee: %d\n", fee);
    return 0;
}
```

- (a) `Fee: 20`
- (b) `Fee: 10`
- (c) `Fee: 5`
- (d) Nothing. The program gives an error.

**Answer: (c).**

**Explanation:** The program checks from the top. `5 > 10` is false. `5 > 5` is false, because 5 is not larger than 5 (`>` does not include the number itself). So both tests fail and the `else` path runs: `fee = 5`. The program prints `Fee: 5`. Option (a) thinks the first path runs. Option (b) thinks `>` includes 5. Option (d) is wrong because the program is written correctly.

## Question 5 (Ch2-MC5)

**Topic:** Choosing the sign · **Type:** Apply · **Chapter 2 section:** Boundary values: which sign do I choose? · **Study Guide:** Activity 2.1

A library card is free for people aged 65 or over. Which condition decides who gets the free card? (The condition is written the same way in Python and in C++, except that C++ puts it in round brackets.)

- (a) `age > 65`
- (b) `age >= 65`
- (c) `age < 65`
- (d) `age == 65`

**Answer: (b).**

**Explanation:** "65 or over" includes 65, so the condition needs `>=`: `age >= 65`. Option (a) leaves out 65, so a 65-year-old would not get the free card. Option (c) selects the younger people instead. Option (d) selects only people aged exactly 65.

## Question 6 (Ch2-MC6)

**Topic:** Order of the tests · **Type:** Find the error · **Chapter 2 section:** More than two paths · **Study Guide:** Activity 2.3

A café wants: 25 or above gives iced tea, 15 to 24 gives hot tea, below 15 gives hot chocolate. A learner wrote the program below with the first two tests in the wrong order. What does it print when `temperature` is 30? (Answer for the Python or the C++ program.)

Python:

```python
temperature = 30
if temperature >= 15:
    print("hot tea")
elif temperature >= 25:
    print("iced tea")
else:
    print("hot chocolate")
```

C++:

```cpp
#include <stdio.h>

int main() {
    int temperature = 30;
    if (temperature >= 15) {
        printf("hot tea\n");
    } else if (temperature >= 25) {
        printf("iced tea\n");
    } else {
        printf("hot chocolate\n");
    }
    return 0;
}
```

- (a) iced tea
- (b) hot tea
- (c) hot chocolate
- (d) both hot tea and iced tea

**Answer: (b).**

**Explanation:** The tests run from the top and the first true condition wins. At 30, `30 >= 15` is true, so the program prints `hot tea` and skips the other paths. The test for 25 is never reached, so nobody ever gets iced tea. The fix is to test the highest range first: `temperature >= 25`, then `temperature >= 15`. Option (a) would be right only if the 25 test came first. Option (c) needs both tests to be false. Option (d) is wrong because only one path runs.
