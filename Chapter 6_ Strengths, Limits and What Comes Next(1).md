# Chapter 6: Strengths, Limits and What Comes Next

> **Module:** Software & Symbolic AI · **Team:** 504 Gateway Time-out · **Chapter owner:** Arna **Status:** Needs review (first draft, 6 Nov 2026) · **Reviewer:** Meiji

---

## Learning objectives

After this chapter you can:

1. **Name** three strengths of symbolic (rule-based) AI and show each one in a small example.
2. **Explain** four limits: brittleness, the knowledge acquisition bottleneck, combinatorial explosion and the lack of learning from data.
3. **Predict** what a small Prolog rule base answers, and **find the error** when it answers wrongly.
4. **Compare** symbolic AI with machine learning for a given task and choose a suitable approach.
5. **Describe** the idea of hybrid ("neurosymbolic") AI and design a simple hybrid system on paper.

**Prerequisites:** Chapter 3 (What is symbolic AI?), Chapter 4 (If-then rules and reasoning) and Chapter 5 (Expert systems and search).

**Suggested route:** read 6.1 → do Activity 1 → read 6.2 → do Activities 2 and 3 → read 6.3 → do Activity 4 → read 6.4 → do Activity 5 → check the summary.

---

## The big question

You built a rule-based system in the earlier chapters. It works. So why is not all of AI built this way?

Think of a very careful but very literal assistant. Give it a rule and it follows the rule perfectly, every time, and can tell you exactly which rule it used. But if something happens that no rule covers, it freezes. This chapter is about that trade-off.

---

## 6.1 Strengths of symbolic AI

### Key terms

| Term | Meaning |
| --- | --- |
| **Symbolic AI** | AI that stores knowledge as symbols and rules (for example `bird(tweety)` or "IF fever AND cough THEN suspect flu") and reasons by manipulating them. |
| **Transparency** | You can read the knowledge the system uses. |
| **Explainability** | The system can show the steps that led to its answer. |
| **Knowledge base** | The collection of facts and rules. |

### Strength 1: it can explain itself

Every conclusion comes from a chain of rules, so the chain can be shown.

**Worked example.** A small loan checker has two rules:

```
Rule 1: IF income >= 2000 AND debts < 500   THEN eligible
Rule 2: IF eligible AND age >= 18           THEN approve
```

Anna has income 2400, debts 300, age 25. The system answers "approve" and explains: *Rule 1 fired because 2400 ≥ 2000 and 300 \< 500, so Anna is eligible; Rule 2 fired because she is eligible and 25 ≥ 18.* A person can check each step, and a rejected applicant can be told exactly why.

### Strength 2: it needs no training data

Rules are written from human knowledge, so the system can work from day one, even in a field with very few examples (for example a rare machine fault).

### Strength 3: it is easy to correct and to check

If a rule is wrong, you find it and edit it. Nothing has to be retrained. In some systems you can also test rules against every case you care about, which matters when mistakes are costly (law, safety, finance).

> **Check yourself:** Why can a rejected loan applicant be given a clear reason by a rule-based system? *(Answer in 6.6.)*

### Activity 1: Trace the explanation

|  |  |
| --- | --- |
| **Goal** | Practise reading a rule chain and writing the explanation a system would give. |
| **Preparation** | Pen and paper. Use the two loan rules above. |
| **Task** | (a) Ben has income 1800, debts 100, age 30. What does the system answer? (b) Write the explanation in one or two sentences. (c) Carla has income 3000, debts 900, age 40. What happens, and which rule stops it? |
| **Observation** | Note which rule stops each case and which condition fails. |
| **Reflection** | Could a system that only outputs "rejected" tell Ben what to change? Why does the rule chain help? |
| **Feedback** | (a) Not approved. Rule 1 does not fire because 1800 \< 2000, so Ben is not eligible and Rule 2 cannot fire. (b) "Not approved: income 1800 is below the required 2000." (c) Rule 1 fails because debts 900 are not below 500, so Carla is not eligible and Rule 2 never fires. Reflection: the rule chain tells him *which condition* to change. |

---

## 6.2 Limits of symbolic AI

### Limit 1: Brittleness

A rule-based system is only as good as the rules it has. Outside them it either gives no answer or a confidently wrong one.

**Worked example.** Run this in [SWISH](https://swish.swi-prolog.org/) (online SWI-Prolog), or in SWI-Prolog on your computer.

```prolog
bird(tweety).
bird(pingu).      % pingu is a penguin
bird(olly).       % olly is an ostrich
bird(sam).        % sam is a sparrow with a broken wing

flies(X) :- bird(X), \+ abnormal(X).   % a bird flies unless it is abnormal
abnormal(pingu).                       % penguins cannot fly
```

Read the rule `flies(X) :- bird(X), \+ abnormal(X).` as: "X flies **if** X is a bird **and it cannot be shown** that X is abnormal." (`\+` means "cannot be proved": this is called *negation as failure*.)

### Activity 2: Predict and find the error (Prolog)

|  |  |
| --- | --- |
| **Goal** | Predict what a rule base says and discover where its rules fail the real world. |
| **Preparation** | Open SWISH, paste the program above, press **Run**. If SWISH is unavailable, use the fallback output below. |
| **Task** | **First predict** the answer to each query, then run it: `?- flies(tweety).` `?- flies(pingu).` `?- flies(olly).` `?- flies(sam).` `?- flies(robin).` Then **fix** the program so that `flies(olly)` and `flies(sam)` are also `false`. |
| **Observation** | Which answers were wrong compared with the real world? Which were right only by luck? |
| **Reflection** | (1) Why did the system say `true` for `olly`? (2) Why `false` for `robin`, even though robins fly? (3) What happens if we also meet a bird with oil on its wings? |
| **Feedback** | See below. |

**Fallback (sample output if SWISH is down):**

```
?- flies(tweety).   true.
?- flies(pingu).    false.
?- flies(olly).     true.     % wrong: ostriches cannot fly
?- flies(sam).      true.     % wrong: sam has a broken wing
?- flies(robin).    false.    % robin is not in the knowledge base
```

**Feedback.**

- `tweety` → true (correct), `pingu` → false (correct), `olly` → true (**wrong**), `sam` → true (**wrong**), `robin` → false (it is not in the knowledge base at all).
- **Fix:** add the missing exceptions: `abnormal(olly).` and `abnormal(sam).` Then both queries answer `false`.
- (1) We never told the system that ostriches are abnormal, and it cannot guess. (2) `false` here means "I cannot prove it from my facts", not "it is false". Prolog assumes that anything not in the knowledge base is false (the *closed-world assumption*). (3) Every new exception needs a new rule or fact. The list of exceptions never ends. This is why brittleness is hard to cure.

### Limit 2: The knowledge acquisition bottleneck

Rules must come from human experts, and experts are busy, disagree, and often cannot say *why* they know something. Turning expertise into rules is slow and expensive. This is called the **knowledge acquisition bottleneck**.

**Worked example.** MYCIN, a 1970s expert system from Stanford University, used roughly 600 rules to suggest treatments for blood infections. It performed well in tests, but every rule had to be extracted from doctors by hand, and it was not adopted in routine clinical use.

### Limit 3: Combinatorial explosion

If a decision depends on *n* yes/no questions, there are 2ⁿ possible situations. Writing a rule for every one quickly becomes impossible. Search problems have the same issue: the number of possible paths grows far faster than computers can check.

**Worked example.**

| Yes/no questions (n) | Possible situations (2ⁿ) |
| --- | --- |
| 5 | 32 |
| 10 | 1,024 |
| 20 | 1,048,576 |
| 30 | 1,073,741,824 |

### Activity 3: Count the rules

|  |  |
| --- | --- |
| **Goal** | Feel why "just write more rules" does not scale. |
| **Preparation** | Pen, paper, calculator. |
| **Task** | A plant-care advisor asks: *Is the soil dry? Is the leaf yellow? Are there spots? Is it in direct sun? Is it indoors? Did you fertilise this month?* (a) How many different situations are there for these 6 questions? (b) If you wrote one rule per situation and each rule took 2 minutes, how long would it take? (c) Add 4 more yes/no questions. How many situations now? |
| **Observation** | Watch how the number changes when you add questions. |
| **Reflection** | How could a designer reduce the number of rules (hint: do all situations really need their own rule)? |
| **Feedback** | (a) 2⁶ = 64. (b) 64 × 2 = 128 minutes (about 2 hours 8 minutes). (c) 2¹⁰ = 1,024, which is 16 times more (1,024 × 2 min ≈ 34 hours). Reflection: use general rules that ignore irrelevant questions (for example "if the soil is dry, water", whatever the other answers), and group cases. |

### Limit 4: Common sense, vagueness and no learning from data

- **Common sense is huge.** People know thousands of everyday facts ("water is wet", "you cannot walk through a closed door"). The Cyc project spent decades trying to write such knowledge as rules by hand (Lenat, 1995) and shows how large the task is.
- **Vague or uncertain situations** ("a bit tall", "probably flu") are awkward for strict true/false rules.
- **No learning.** A rule-based system does not improve from experience. Someone has to rewrite it. It also cannot recognise a face or a spoken word from raw pixels or sound, because nobody can write the rules for that.

---

## 6.3 Symbolic AI and machine learning side by side

**Machine learning (ML)** finds patterns from many examples instead of using hand-written rules. Neural networks are the best known kind.

|  | Symbolic (rules) | Machine learning |
| --- | --- | --- |
| Where knowledge comes from | Written by people | Learned from data |
| Needs lots of data? | No | Usually yes |
| Can explain a decision? | Yes, by the rule chain | Often hard |
| Handles images, speech, noisy input? | Poorly | Well |
| Behaviour outside its knowledge | Fails or says nothing | Guesses from similar examples, may be wrong |
| Fixing an error | Edit the rule | Retrain or collect better data |

Neither is "better" overall. They are good at different things.

### Activity 4: Choose the approach

|  |  |
| --- | --- |
| **Goal** | Match a task to the approach that suits it and justify the choice. |
| **Preparation** | Pen and paper. Work with a neighbour if possible. |
| **Task** | For each task, choose **Symbolic**, **Machine learning** or **Both**, and give one reason. (a) Checking a tax form against fixed legal rules. (b) Recognising handwritten digits on envelopes. (c) Explaining to a customer why a visa application is refused. (d) Reading a photo of a leaf to decide which disease it shows and then recommending a treatment. |
| **Observation** | Mark which tasks need explanation, which need perception, and which need both. |
| **Reflection** | Did you and your neighbour disagree on any task? What decided it? |
| **Feedback** | (a) Symbolic: the rules are fixed and checkable. (b) Machine learning: raw pixels, thousands of examples, no simple rules. (c) Symbolic (or rule-based explanation): a clear reason is needed. (d) Both: ML recognises the disease from the photo, rules choose the treatment. Other reasoned answers are acceptable if the reason matches the task's needs. |

---

## 6.4 What comes next: combining both

Researchers increasingly combine the two ideas. This is called **hybrid** or **neurosymbolic AI** (Garcez & Lamb, 2023; Kautz, 2022). A common pattern:

1. A **neural network** handles *perception* (turn an image or sound into symbols such as "leaf: yellow spots").
2. A **symbolic part** handles *reasoning* (apply rules to those symbols and produce a checkable explanation).

**Worked example.** AlphaGeometry (Trinh et al., 2024) combines a language model that suggests ideas with a symbolic geometry engine that checks logical steps, and solved a large share of olympiad-level geometry problems. The symbolic part keeps the proof verifiable.

**Our plant-care example in two steps:**

```
Photo of leaf  --[neural network]-->  "yellow, spotted"
"yellow, spotted" + "soil dry"  --[rules]-->  "Water the plant; spots suggest fungus: remove affected leaves."
```

### Activity 5: Design a hybrid (paper)

|  |  |
| --- | --- |
| **Goal** | Split a problem into a "perception" part and a "reasoning" part. |
| **Preparation** | Paper, pen. Scenario: a *school library robot* must (1) recognise a book from a photo of its cover and (2) decide which shelf it goes to, and say why. |
| **Task** | Draw two boxes: **Neural part** and **Rule part**. Write what goes in and what comes out of each. Write two rules for the rule part. |
| **Observation** | Mark which box needs examples and which needs expert knowledge. |
| **Reflection** | If the robot puts a book on the wrong shelf, which box would you check first, and why? |
| **Feedback** | Neural part: input = photo, output = book title or subject (e.g. "Biology"). Rule part: input = subject and age level, output = shelf and reason. Sample rules: `IF subject = Biology AND level = beginner THEN shelf = A3`; `IF title unknown THEN shelf = "Ask librarian"`. Reflection: first check what the neural part output; if it is correct, the rule that chose the shelf is wrong, and the rule chain shows which one. This is where the explanation helps. |

---

## 6.5 Summary

- **Strengths:** explainable, needs no data, easy to correct and check.
- **Limits:** brittle outside its rules, knowledge must be written by hand, rules explode in number, no common sense or learning from data.
- **ML vs symbolic:** different strengths. ML is good at perception, rules at checkable reasoning.
- **Next:** hybrid systems combine a learned perception part with a symbolic reasoning part.

---

## 6.6 Answers to "Check yourself"

The system can show which conditions of which rule were true or false, so it can point to the exact condition (for example "income below 2000") that caused the rejection.

---

## Test Bank questions for Chapter 6 (written by Arna)

**Guide section labels:** 6.1 Strengths · 6.2 Limits · 6.3 Comparison · 6.4 Hybrid AI

### True / False

**T/F 1 (6.1).** A rule-based system can show which rules led to its conclusion. **Answer: True.** Each conclusion follows from a chain of rules, so the chain can be displayed as an explanation.

**T/F 2 (6.2, Activity 2).** If a Prolog query returns `false`, the program has proved that the statement is false in the real world. **Answer: False.** `false` means the statement cannot be proved from the facts and rules given. Prolog treats anything not in its knowledge base as false (closed-world assumption), so a true real-world fact can still return `false` if it is missing.

**T/F 3 (6.2).** Adding more rules to a rule-based system always makes it more reliable. **Answer: False.** More rules can conflict with each other and are harder to maintain and check. Rules also do not remove the problem of situations nobody thought of.

### Multiple choice

**MC 1 (6.1, one correct answer).** Which is a typical strength of symbolic AI? A. It learns patterns automatically from millions of photos. B. It can explain a decision by showing the rule chain. C. It works well on noisy sound recordings. D. It improves by itself the more it is used. **Answer: B.** A, C and D describe machine learning. Rule-based systems must be edited by people and are weak with noisy raw input.

**MC 2 (6.2, select ALL correct answers).** Which are limits of rule-based systems? A. They can fail on situations the rules do not cover. B. Knowledge must usually be written by people, which is slow. C. They can never show how they reached a result. D. The number of rules needed can grow very quickly. **Answer: A, B and D.** C is false: explanation is a strength of rule-based systems.

**MC 3 (6.4, one correct answer).** In a hybrid (neurosymbolic) plant-care system, what is the most sensible job for the neural network? A. Storing the legal rules of the plant shop. B. Turning a leaf photo into symbols such as "yellow, spotted". C. Writing the explanation of the treatment rule. D. Checking that rule conditions are logically consistent. **Answer: B.** Neural networks are good at perception from images. Rules (C, D) and stored knowledge (A) belong to the symbolic part.

*Open-ended questions for the Test Bank are written by Odilbek, Liang and Meiji (see briefing section 3).*

---

## PPT support: presenter notes and audience activities (draft for Jun)

Suggested block: 6 slides, about 8 to 10 minutes. One purpose per slide, text 28 pt or larger.

| # | Slide (one purpose) | Presenter notes (short) | Time |
| --- | --- | --- | --- |
| 1 | **"Why not only rules?"** Hook: a robot that follows rules perfectly and freezes. | Ask: "Have you ever met a rule that did not fit your situation?" Take 2 answers. Transition: "Rules are great, until they are not." | 1 min |
| 2 | **Three strengths** (explain, no data, easy to fix), with the loan chain as a diagram. | Walk Anna's example. Misconception: "AI always works like a black box." Rule-based AI is the opposite. | 1.5 min |
| 3 | **Audience activity: Predict.** Show the bird program and `?- flies(olly).` | Vote: true / false / error. Give 30 seconds' thinking and a neighbour chat. Reveal: **true (wrong!)**. Ask: "Why?" | 2 min |
| 4 | **Four limits** (brittle, bottleneck, explosion, no learning), with the 2ⁿ table. | Ask for a guess: "How many situations for 20 yes/no questions?" Reveal 1,048,576. | 2 min |
| 5 | **Rules vs learning** (6-row table, large font) | Misconception: "ML is better than rules." Say: different strengths. Ask a neighbour pair to pick for the tax-form and handwritten-digit tasks. | 1.5 min |
| 6 | **Hybrid and takeaway.** Diagram: photo → neural net → symbols → rules → explanation. | Takeaway: "Rules explain, learning perceives, hybrids use both." Point to Study Guide section 6.4, Activity 5 and Test Bank MC 3. | 1 min |

**Common misconceptions to address:** (1) "`false` in Prolog means false in the real world." (2) "More rules always means a better system." (3) "Symbolic AI is outdated and no longer used."

**Offline fallback for the demo:** show the sample output block from Activity 2 as a screenshot.

**Video script support:** to avoid repeating the slides, the video should *run* the bird program live, make the learner predict before each query, and then fix it by adding `abnormal(olly).`

---

## References

1. Brachman, R. J. & Levesque, H. J. (2004). *Knowledge Representation and Reasoning*. Morgan Kaufmann.
2. Buchanan, B. G. & Shortliffe, E. H. (1984). *Rule-Based Expert Systems: The MYCIN Experiments of the Stanford Heuristic Programming Project*. Addison-Wesley.
3. Garcez, A. d'A. & Lamb, L. C. (2023). Neurosymbolic AI: The 3rd Wave. *Artificial Intelligence Review*, 56.
4. Kautz, H. (2022). The Third AI Summer: AAAI Robert S. Engelmore Memorial Lecture. *AI Magazine*, 43(1).
5. Lenat, D. B. (1995). CYC: A Large-Scale Investment in Knowledge Infrastructure. *Communications of the ACM*, 38(11).
6. Russell, S. & Norvig, P. (2020). *Artificial Intelligence: A Modern Approach* (4th ed.). Pearson.
7. Trinh, T. H., Wu, Y., Le, Q. V., He, H. & Luong, T. (2024). Solving olympiad geometry without human demonstrations. *Nature*, 625.
8. SWISH, online SWI-Prolog: [https://swish.swi-prolog.org/](https://swish.swi-prolog.org/)

> **Reviewer note:** references were written from memory. Before Meiji's review, open each one and confirm it exists and supports the claim it is attached to (MYCIN rule count, Cyc, AlphaGeometry result).