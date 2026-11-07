# PPT Slide Plan & Storyboard: Chapter 2 (Stage 2)

| Field | Value |
| --- | --- |
| **Project Module** | Software & Symbolic AI |
| **Source Content** | `ch02-programs-algorithms-and-decisions.md` (V2.0) |
| **Question Banks** | `504_Gateway_Time-out_TestBank_Chapter2_Liang.docx` (Ch2-TF1 to Ch2-OE2). The three Markdown files it was made from are `ch02-true-false-questions.md`, `ch02-multiple-choice-questions.md` (the old file name has a typo) and `ch02-open-ended-questions.md` |
| **Deck File** | `504_Gateway_Time-out_Stage2_PPT_V1_Ch02.pptx` (all chapter decks go into one ZIP named `504_Gateway_Time-out_Stage2_PPT_V1.zip`, numbered in teaching order, as the teacher asks for several decks) |
| **Owner** | Content Lead / Visual Design Lead |
| **Target Audience** | Complete beginners; large classroom; no programming background assumed |
| **Format** | 20 × 11.25 in widescreen, dark neon learning theme |
| **Total Slides** | 18 |
| **Estimated Run Time** | ~33 minutes live (sum of the slide timings in the notes, including discussion) |
| **Status** | V1 for team review (final check before submission) |

## Purpose of this Document

This plan maps Chapter 2 into an 18-slide classroom deck. It is the shared reference for the teaching sequence, on-screen content, presenter notes, audience activities, and optional video recording.

The slides keep the main teaching points large and visual. The presenter notes carry the full explanation, answers, timing, misconceptions, and links to the Study Guide and question banks.

**Readability rule:** the slides are 20 × 11.25 in, about 1.5 times a standard 13.33 × 7.5 in slide, so type is sized for that canvas: headings 48–56 pt, main teaching text 24–28 pt, code and table text 24 pt, small labels, footers and slide numbers smaller. The Visual lead checks the real deck at projection size, slide by slide; if text does not fit, split the slide or move detail to the notes. Do not shrink it.

---

## Deck at a Glance

| Section | Slides | Purpose |
| --- | --- | --- |
| **Open** | 1–2 | Title, ticket-machine hook, roadmap |
| **Foundations** | 3–6 | Algorithm vs program, variables, assignment vs comparison, if / else |
| **Worked example** | 7–10 | Ticket program, trace age 15, trace age 30, Python vs C++ |
| **Practice** | 11–14 | Trace variables, trace a decision, boundary trap, write an algorithm |
| **Compare and close** | 15–18 | Algorithm vs program table, common mistakes, five checks, summary |

---

## Part 1: Open and Foundations

### Slide 1: Title Slide

**Content on Slide:**
- Chapter 02: **Programs, Algorithms & Decisions**
- Subtitle: “How a computer stores a value, chooses a path, and follows an algorithm.”
- Four outcomes: **TELL** algorithm from program, **STORE** a value, **DECIDE** with if / else, **TRACE** by hand (the same four steps as the route on slide 2).
- Visual: ticket machine with condition `age < 18?` and two prices.
- Team, stage and version information, written exactly as: **504 Gateway Time-out · Stage 2 · V1.0**.

**Visuals / Layout:**
- Large three-line title on the left.
- Ticket-machine card on the right: age = 15 → condition → price 5 / price 10.
- Bottom badges and team/version line.

**Presenter Notes:**
> Welcome to Chapter 2. No programming background is needed. This chapter gives you a variable, a decision, and the difference between an algorithm and a program.
>
> The ticket machine previews the running example. Age 15 goes to the cheap price; age 30 goes to the full price. Exactly one path runs.
>
> Timing: about 30 seconds.

---

### Slide 2: Hook and Roadmap — One Ticket, Two Prices

**Content on Slide:**
- **Age 15 → price 5**
- **Age 30 → price 10**
- Question: “What if age is exactly 18?”
- Roadmap: **TELL → STORE → DECIDE → TRACE**

**Visuals / Layout:**
- Two large price cards, age 15 and age 30.
- A route strip across the bottom.
- The boundary question is held open, not answered.

**Presenter Notes:**
> Start with the ticket machine. Ask the class to predict the price for age 15 and age 30, then ask what happens at exactly 18. Do not answer the boundary question yet.
>
> The contrast is the lesson: the same program produces different results because the input changes the path. Set the route: tell (algorithm vs program), store, decide, trace.
>
> Timing: about 2 minutes. Take two or three predictions before advancing.

---

### Slide 3: The Idea vs the Implementation

**Content on Slide:**
- **Algorithm:** clear steps in ordinary words.
- **Program:** the same steps in a programming language.
- One algorithm can become many programs: Python, C++.
- Example steps: get age → if under 18 price 5 → otherwise 10 → show price.

**Visuals / Layout:**
- Left: numbered algorithm in plain words.
- Right: short Python and C++ versions of the same decision.
- Bottom callout: “The algorithm is the idea. The program is one way to write it down.”

**Presenter Notes:**
> An algorithm is a clear list of steps. It can be written in ordinary words or drawn as a flowchart.
>
> A program is the same algorithm written in a language a computer can run. Python and C++ are two examples. The programs look different, but the steps are the same.
>
> Timing: about 2 minutes. Transition: a program must keep values somewhere — that is a variable.

---

### Slide 4: A Variable Is a Labelled Box

**Content on Slide:**
- `age = 15` stores 15 under the name `age`.
- The label is the name; the value is what is inside.
- `score = 40`, then `score = score + 10` → score becomes 50.
- The old value is replaced.

**Visuals / Layout:**
- Left: large `age = 15`, a box labelled age holding 15.
- Right: 40 → 50 boxes with the update sequence.
- Callout: “A variable is a name for a value — not the value itself.”

**Presenter Notes:**
> A variable is a name that points to a value, like a labelled box. The label is the name; what is inside is the value.
>
> `score = score + 10` is not a maths equation. Work out the right side first: 40 + 10 = 50. Then store 50. The old 40 is gone.
>
> Timing: about 2 minutes. Common misconception: learners confuse the variable with its value.

---

### Slide 5: One = Stores, Two == Asks

**Content on Slide:**
- `age = 15`: assignment, stores 15.
- `age == 15`: comparison, asks true or false.
- Comparison signs: `<`, `>`, `<=`, `>=`, `==`.
- Boundary examples: `18 <= 18` true; `18 < 18` false.

**Visuals / Layout:**
- Two contrasting cards: ASSIGNMENT and COMPARISON.
- Large comparison table with sign, meaning, example.
- Small note: one `=` changes, two `==` asks.

**Presenter Notes:**
> A single `=` is assignment: it stores the value on the right under the name on the left. A double `==` is comparison: it asks whether two values are equal.
>
> The comparison table matters for conditions. Watch the boundary: `18 <= 18` is true because `<=` includes equality. `18 < 18` is false.
>
> Timing: about 2 minutes. Common mistake: writing `=` inside a condition when `==` is needed.

---

### Slide 6: A Decision Chooses Exactly One Path

**Content on Slide:**
- Condition: `age < 18`.
- TRUE path: `price = 5`.
- FALSE path: `price = 10`.
- At exactly 18: `18 < 18` is false, so price 10.
- Exactly one path runs, never both.

**Visuals / Layout:**
- Large Figure 2.1 flowchart on the left.
- Right: condition, true path, false path.
- Bottom callout resolves the opening boundary question.

**Presenter Notes:**
> This is the flowchart for the ticket decision. Read it from the top: store the age, ask the condition, follow the true or false arrow.
>
> Exactly one path runs. The other is skipped. At exactly 18, the condition `18 < 18` is false, so the price is 10. Only `<=` would include 18.
>
> Timing: about 2 minutes. This answers the hook question from slide 2.

---

## Part 2: Worked Example

### Slide 7: The Same Algorithm in Python

**Content on Slide:**
- Algorithm: get age, if under 18 price 5, otherwise 10, show price.
- Python code with `if`, `else`, and indentation.
- Input `age = 15`; output will be `Ticket price: 5`.

**Visuals / Layout:**
- Left: algorithm in words.
- Right: Python code block.
- Callout: indentation marks the paths.

**Presenter Notes:**
> `age = 15` stores the input. The `if` line tests `age < 18`. Because it is true, `price = 5` runs and the else path is skipped. The print line shows the result.
>
> Python uses a colon and indentation to mark the paths. Keep the spaces exactly as shown.
>
> Study Guide link: Study Guide Unit 2, Activity 2.1 (Trace the ticket machine at the boundary). Chapter 2: “Worked example: a ticket price.”
>
> Timing: about 2 minutes.

---

### Slide 8: Trace Age 15 — The True Path

**Content on Slide:**
- Step-by-step trace table: line, condition, `age`, `price`.
- Condition `15 < 18` is true.
- `price` becomes 5.
- Output: `Ticket price: 5`.

**Visuals / Layout:**
- Wide trace table.
- Large output line in mint.
- Callout: the else path is skipped.

**Presenter Notes:**
> Trace one line at a time. Line 1 stores 15. Line 2 tests 15 < 18; true. Line 3 stores 5 in price. The else line is skipped, and line 4 prints the result.
>
> The trace table is the key habit: write down every variable value, do not jump to the answer.
>
> Timing: about 2 minutes. Ask learners to cover the last column and predict.

---

### Slide 9: Trace Age 30 — The False Path

**Content on Slide:**
- Same program, `age = 30`.
- Condition `30 < 18` is false.
- `price` becomes 10.
- Output: `Ticket price: 10`.
- The program did not change; the input did.

**Visuals / Layout:**
- Matching trace table, with false condition and else path highlighted.
- Large output line in coral.
- Callout: same program, new input, new result.

**Presenter Notes:**
> With age 30, the condition is false. The if path is skipped and the else path runs, so price becomes 10.
>
> Compare the two tables: only the input, the truth value, the path and the price change. The program itself is identical.
>
> Timing: about 1.5 minutes. Ask learners to name the differences before revealing the callout.

---

### Slide 10: Same Decision, Different Punctuation

**Content on Slide:**
- Python: colon after `if` / `else`; indentation marks the path.
- C++: condition in `( )`; paths in `{ }`; every statement ends with `;`.
- The algorithm and the output are identical.

**Visuals / Layout:**
- Side-by-side Python and C++ code blocks.
- Two lower cards summarise the punctuation differences.
- Bottom line: “The algorithm is identical. Only the spelling and layout change.”

**Presenter Notes:**
> Python uses a colon and indentation. C++ uses round brackets, curly braces and semicolons. The idea — condition, true path, false path — does not change.
>
> Do not let punctuation hide the algorithm. The algorithm is language-independent; the program is language-specific.
>
> Study Guide link: Chapter 2, “What every line does (Python)” and “What every line does (C++).” Study Guide Unit 2, Activity 2.2 (Hot or iced?).
>
> Timing: about 1.5 minutes.

---

## Part 3: Practice

### Slide 11: Trace the Variables

**Content on Slide:**
```python
x = 3
y = x + 2
x = y * 2
print(x, y)
```
- What does `x` hold after line 2?
- What does `x` hold after line 3?
- What is printed?
- Answers in presenter notes.

**Visuals / Layout:**
- Large code block on the left.
- Three questions on the right.
- Bottom strip: 60 seconds, work top-down.

**Presenter Notes:**
> Answers: after line 1, x is 3. After line 2, y is 5. After line 3, x is 10 while y stays 5. The program prints `10 5`.
>
> Only the variable named on the left is updated. y does not automatically follow x.
>
> Timing: about 2 minutes. Give 60 seconds, then ask for the value table.
>
> Study Guide link: Chapter 2, “Try it yourself,” Exercise 1. Test Bank: Ch2-MC1 asks the same idea in a new form.

---

### Slide 12: Which Path Runs?

**Content on Slide:**
```python
mark = 55
if mark >= 60:
    result = "pass"
else:
    result = "fail"
print(result)
```
- What is printed for `mark = 55`?
- What if `mark = 60`?
- Answers in presenter notes.

**Visuals / Layout:**
- Large code block.
- Two prediction questions.
- No answers on screen.

**Presenter Notes:**
> With mark 55, `55 >= 60` is false, so the else path runs and the program prints `fail`.
>
> With mark 60, `60 >= 60` is true because `>=` includes equality. The if path runs and the program prints `pass`.
>
> Timing: about 2 minutes. Ask for a show of hands for each answer.
>
> Study Guide link: Chapter 2, “Try it yourself,” Exercise 2.

---

### Slide 13: The Boundary Changes the Answer

**Content on Slide:**
```python
temperature = 25
if temperature > 25:
    drink = "iced tea"
else:
    drink = "hot tea"
print("Drink:", drink)
```
- Is `25 > 25` true or false?
- Is `25 >= 25` true or false?
- Answers in presenter notes.

**Visuals / Layout:**
- Large code block.
- Two comparison cards: `>` and `>=`.
- Bottom callout: the signs differ only at the boundary.

**Presenter Notes:**
> With `>`, `25 > 25` is false, so the drink is hot tea. With `>=`, `25 >= 25` is true, so the drink is iced tea.
>
> The signs differ only when the value is exactly on the boundary. That is why tracing the boundary matters.
>
> Timing: about 2 minutes. Take two votes, then explain both.
>
> Study Guide link: Chapter 2, “Try it yourself,” Exercise 5, and Study Guide Unit 2, Activity 2.2, step 3. Test Bank: Ch2-MC2 (age 18) is the same boundary idea.

---

### Slide 14: Write the Umbrella Algorithm

**Content on Slide:**
- One input: is it raining?
- One condition: IF raining, THEN ...
- One else path: OTHERWISE ...
- One output: show the action.
- Work with a neighbour for two minutes.

**Visuals / Layout:**
- Four-step skeleton on the left.
- Checklist on the right: one input, one condition, two outcomes, clear output.
- Sample answer in presenter notes.

**Presenter Notes:**
> Ask learners to write four steps: find out whether it is raining; if it is raining, take an umbrella; otherwise, do not; show the decision.
>
> A good answer has one input, one condition with two outcomes, and an output. It does not need code yet.
>
> Sample answer: 1. Find out whether it is raining. 2. If it is raining, take an umbrella. 3. Otherwise, do not take an umbrella. 4. Show the decision.
>
> Timing: 3 minutes — 2 minutes writing, 1 minute sharing.
>
> Study Guide link: Chapter 2, “Try it yourself,” Exercise 3. Test Bank: Ch2-OE2 asks learners to write an algorithm and a program.

---

## Part 4: Compare and Close

### Slide 15: Algorithm vs Program

**Content on Slide:**
| | Algorithm | Program |
| --- | --- | --- |
| What is it? | The steps, as an idea | The steps, written in a language |
| Written in | Words, a list, or a diagram | Python, C++, or another language |
| Who reads it? | A person | A computer, and people who know the language |
| Spelling / layout? | Does not matter if clear | Matters — one wrong symbol can stop it |
| Can it run? | Not by itself | Yes |

- Callout: “The algorithm is the idea. The program is one way to make it runnable.”

**Visuals / Layout:**
- Large comparison table.
- Mint algorithm column, yellow program column.
- One closing callout.

**Presenter Notes:**
> An algorithm is clear steps a person can read; it can be words, a list or a diagram. A program is those steps in a programming language, with exact spelling and layout.
>
> One algorithm can become many programs. The final row matters: an algorithm does not run by itself; a program can.
>
> Timing: about 1.5 minutes.

---

### Slide 16: Watch These Four

**Content on Slide:**
- `=` stores; `==` compares.
- Python needs a colon and consistent indentation.
- C++ needs round brackets, curly braces and semicolons.
- `x = x + 1` works out the right side first and replaces the old value.

**Visuals / Layout:**
- Four mistake cards in a 2 × 2 grid.
- Mistake symbol large in the corner.
- Callout: check the small symbols.

**Presenter Notes:**
> These four mistakes cause most beginner errors. Check `=` versus `==`, Python punctuation, C++ punctuation, and update order.
>
> If a program will not run, check these four before changing the logic.
>
> Timing: about 1.5 minutes. Ask which mistake learners are most likely to make.

---

### Slide 17: Five Quick Checks

**Content on Slide:**
1. An algorithm must be written in a programming language. True or false?
2. After `score = 40` and `score = score + 10`, what does `score` hold?
3. In an if / else decision, how many paths run?
4. What is the difference between `=` and `==`?
5. How is an algorithm different from a program?

- Answers in presenter notes.

**Visuals / Layout:**
- Five wide question rows.
- No answers visible.
- Bottom instruction: answer silently or on paper.

**Presenter Notes:**
> Answers: 1 false, an algorithm can be in ordinary words. 2 score holds 50. 3 exactly one path. 4 `=` stores, `==` compares. 5 algorithm = steps as an idea; program = steps in a language a computer can run.
>
> Take answers by show of hands, then explain each one.
>
> Timing: 2–3 minutes.
>
> These five questions are the “Check your understanding” questions of Chapter 2. For new practice, point to the Test Bank: Ch2-TF1 to Ch2-TF3, Ch2-MC1 to Ch2-MC3, Ch2-OE1 and Ch2-OE2 (file 504_Gateway_Time-out_TestBank_Chapter2_Liang.docx).

---

### Slide 18: Summary and Next Steps

**Content on Slide:**
- An algorithm is clear steps as an idea.
- A program is those steps in a language a computer can run.
- A variable is a name for a value; it can be replaced.
- A condition is true or false.
- if / else runs exactly one path.
- A trace follows one line at a time and records every value.
- One-line version: **An algorithm is the idea. A program makes it run.**
- Next: Chapter 3 — What Is Symbolic AI? (Chapter 4 then turns if / else into if-then rules.)
- Footer lines, exactly: **Study Guide: Unit 2 (Activities 2.1, 2.2) · Test Bank: Ch2-TF1 to Ch2-OE2, then “Video: see the Tutorial Guide (Chapter 2 tutorials)” on a second line**

**Visuals / Layout:**
- Six summary cards.
- Bottom one-line version and next-chapter card.
- Small footer with Study Guide, Test Bank, and video references.

**Presenter Notes:**
> The chapter in six points. An algorithm is clear steps as an idea. A program is the same steps in a programming language. A variable is a name for a value that can change. A condition is true or false. if / else runs exactly one path. A trace follows one line at a time.
>
> One-line version: an algorithm is the idea; a program makes it run.
>
> Next, Chapter 3 explains what Symbolic AI is: knowledge stored as symbols, facts and rules. Chapter 4 then turns if / else into if-then rules stored as data and applied by a rule engine. The Study Guide Unit 2 has two activities (trace the ticket machine at the boundary, and hot or iced). The Test Bank has eight questions for practice.
>
> Timing: about 1 minute.
>
> Media credits: Figure 2.1 is from the Chapter 2 asset pack (assets/ch02-if-else.png); the wording follows `ch02-programs-algorithms-and-decisions.md` V2.0.

---

## Video Plan: Chapter 2 — Programs, Algorithms and Decisions

| Field | Value |
| --- | --- |
| **Module** | Software & Symbolic AI |
| **Based on** | This slide plan and the 18-slide deck |
| **Format** | Slide recording with captions; optional voiceover from presenter notes |
| **Language** | English |
| **Target Duration** | ~17 minutes (a cut of the deck: the slide timings in class add up to about 33 minutes) |
| **Status** | Draft. Open point for Sultanmurat and Jun: the team plan is 1 to 3 videos for the whole module, and the teacher wants a hook, a demo, a "pause and predict" moment and a conclusion. A plain recording of these slides repeats the deck. Decide whether this is a real video or only a practice recording. |

### Structure and Timing

| Section | Slides | Est. Duration | Purpose |
| --- | --- | --- | --- |
| **Open** | 1–2 | ~2.5 min | Title, ticket hook, roadmap |
| **Foundations** | 3–6 | ~8 min | Algorithm, variable, `=` vs `==`, if / else |
| **Worked example** | 7–10 | ~7 min | Ticket code, two traces, Python vs C++ |
| **Practice** | 11–14 | ~9 min | Variables, decision, boundary, umbrella |
| **Compare and close** | 15–18 | ~6.5 min | Comparison, mistakes, checks, summary |
| | **Total** | **~33 min live** | |

> The section totals are rehearsal estimates. Keep the two ticket traces; trim practice debriefs if needed.

### Scene-by-Scene Breakdown

| Scene | Slide | On-Screen Beat | Caption / Narration Cue |
| --- | --- | --- | --- |
| 1 | 1 | Title and ticket machine | “Programs, algorithms and decisions.” |
| 2 | 2 | Age 15 / age 30 price cards | “Same machine. What decides the price?” |
| 3 | 3 | Algorithm in words vs Python/C++ | “The algorithm is the idea; the program is one way to write it.” |
| 4 | 4 | Variable box; 40 → 50 | “A variable is a labelled box.” |
| 5 | 5 | `=` vs `==`; comparison table | “One equals stores. Two equals asks.” |
| 6 | 6 | If / else flowchart | “Exactly one path runs.” |
| 7 | 7 | Ticket code in Python | “One input, one condition, two paths.” |
| 8 | 8 | Trace for age 15 | “Follow the true path.” |
| 9 | 9 | Trace for age 30 | “The input changed, so the path changed.” |
| 10 | 10 | Python and C++ side by side | “Same decision, different punctuation.” |
| 11 | 11 | `x` / `y` trace question | “What does each variable hold?” |
| 12 | 12 | `mark` decision question | “Which path runs?” |
| 13 | 13 | `>` vs `>=` boundary | “The boundary changes the answer.” |
| 14 | 14 | Umbrella algorithm prompt | “One input, one condition, two outcomes.” |
| 15 | 15 | Algorithm vs program table | “Idea versus implementation.” |
| 16 | 16 | Four mistake cards | “Check the small symbols.” |
| 17 | 17 | Five question rows | “Answer silently, then check the notes.” |
| 18 | 18 | Summary cards and next step | “An algorithm is the idea; a program makes it run.” |

### Recording and Caption Notes

| Item | Guidance |
| --- | --- |
| **Pace** | Pause 3–5 seconds on slides 2, 11, 12, 13, and 17. |
| **Answers** | Do not show answer boxes; reveal answers verbally from presenter notes. |
| **Captions** | Keep captions to 1–2 lines; use the opening sentence of each note. |
| **Code slides** | Hold slides 7 and 10; point to the changed punctuation, do not scroll. |
| **Trace slides** | Hold slides 8 and 9; let viewers follow one row at a time. |
| **Transitions** | Simple fades or cuts; no entrance animations are required. |

### Production Notes

| Item | Detail |
| --- | --- |
| **Recording method** | PowerPoint slideshow recording, OBS, or a screen recorder |
| **Resolution** | 1080p or higher |
| **Audio** | Optional voiceover; if no voice, captions must carry the explanation |
| **Font** | Arial for body, Consolas for code and labels |
| **Colour consistency** | Dark background; blue variables, yellow conditions, mint true paths, coral false paths |
| **Export format** | MP4 |
| **Length check** | If the cut passes 19 minutes, trim practice debriefs, not the ticket traces |

### Review Checklist

- [ ] Confirm all 18 slides open and the deck file is the submitted copy.
- [ ] Title slide team line reads **504 Gateway Time-out · Stage 2 · V1.0**.
- [ ] Check that body text and code are readable from the back of a classroom.
- [ ] Confirm the flowchart is sharp and its labels are readable.
- [ ] Verify slides 11–13 and 17 show no answers before the presenter reveals them.
- [ ] Check the traces: age 15 → price 5; age 30 → price 10; age 18 → price 10.
- [ ] Check the boundary answers: `25 > 25` false; `25 >= 25` true.
- [ ] Rehearse the ticket example and the two trace slides with the notes.
- [ ] Check the Study Guide, Test Bank, and video references on slide 18.
- [ ] Record a 3-slide test and check caption readability.

### Next Steps

- **Content lead:** confirm the Python/C++ snippets and the boundary explanations.
- **Visual lead:** check the flowchart board and the two code columns at projection size.
- **Video lead:** choose voiceover or caption mode and record slides 2–6 as a test.
- **Reviewer:** rehearse the hook and the age 15 / age 30 traces; flag any point where the story loses a beginner.
