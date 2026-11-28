# Chapter 5: Expert Systems and Search

| Field | Value |
| --- | --- |
| Module | Software & Symbolic AI |
| Owner | Sultanmurat (@sabdrakhmanov) |
| Version | V3.0 |
| Status | Reviewed |
| Last reviewed by | Meiji (@MeijiKJ), 2026-11-28, on the V3.0 version |

## Who this chapter is for

A complete beginner. You do not need to know how to program. You should know what a fact and an if-then rule are (Chapter 3), and it helps a lot if you have traced forward chaining in Chapter 4, because this chapter uses the same penguin rules. The main ideas are recalled briefly below.

The question this chapter answers is: **how does a rule engine become a useful program that answers a person's question, and how does it search for that answer?**

## Learning objectives

After this chapter, a learner can:

1. Name the parts of an expert system (knowledge base, inference engine, user interface, explanation) and say what each part does.
2. Explain how searching for an answer works, with a small example: trace backward chaining step by step, including a dead end and backtracking.
3. Give one real use of an expert system (MYCIN) and say how it searched for an answer.

## Key terms

| Term | Plain-language definition |
| --- | --- |
| Fact | A statement we know is true, for example "it is cloudy". |
| Rule | A statement of the form IF conditions THEN conclusion. |
| Condition | A fact that must be true for a rule to apply. |
| Conclusion | The new fact a rule adds when it applies. |
| Knowledge base | The collection of facts and rules the system holds. |
| Inference | Working out new facts from known facts and rules. |
| Forward chaining | Starting from known facts, applying rules to get new facts, and repeating until nothing new appears. |
| To "fire" a rule | To apply a rule: all its conditions are true, so its conclusion is added. |
| Expert system | A program that uses a knowledge base of rules to give advice or make decisions in one narrow area, a bit like a human expert would. |
| Domain expert | A person who knows an area very well (for example a doctor or a loan officer). The rules in an expert system usually come from people like this. |
| Knowledge engineer | A person who talks with domain experts and writes their knowledge down as rules for the knowledge base. |
| Inference engine | The part of an expert system that applies the rules to the facts. It can work forward (Chapter 4) or backward (this chapter). Also called a rule engine. |
| User interface | The part of an expert system that talks with the user: it asks questions and shows answers. |
| Explanation | A record of which rules fired and which facts they used, so a person can see why the system gave its answer. |
| Goal | The fact the system is trying to prove, for example "is a penguin". |
| Sub-goal | A condition the system must prove first, on the way to a goal. |
| Backward chaining | Starting from a goal, finding a rule whose conclusion is that goal, and trying to prove the rule's conditions one by one. Facts that no rule can give are asked from the user. |
| Search | Trying possible paths one by one until one of them leads to an answer. |
| Search tree | A drawing of the paths a search can try, with the question at the top and the possible answers below it. |
| Dead end | A path that cannot lead to the goal, because one of its conditions is false. |
| Backtracking | Going back from a dead end and trying the next possible path. |

The terms from Fact to To "fire" a rule are the same as in Chapter 4. Expert system, Domain expert and Explanation are the same as in Chapter 7. Inference engine is the same as in Chapter 7, except that it says "this chapter" where Chapter 7 says "Chapter 5". The other terms are new in this chapter.

## Explanation

### Recap: from a rule engine to an expert system

In Chapter 4 we built a small rule engine. It started from the facts we gave it and fired rules round by round until nothing new appeared. That is **forward chaining**.

A rule engine on its own is not yet a program that a doctor, a bank clerk or a student can use. Someone has to collect the rules, someone has to type in the facts, and the user wants to know *why* the answer is what it is. When we add these parts around the rule engine, we get an **expert system**.

### The parts of an expert system

| Part | What it does | In our animal example |
| --- | --- | --- |
| Knowledge base | Holds the rules and the facts known so far. | Rules R1 to R4 below, and answers like "has feathers". |
| Inference engine | Applies the rules to the facts. It decides which rule to try next. | Tries to prove "is a penguin", then "is an eagle". |
| User interface | Asks the user questions and shows the answer. | "Has feathers? (yes/no)" |
| Explanation | Shows which rules and facts led to the answer, and why a question was asked. | "Eagle, because of R4: is a bird (R1), can fly, hunts other animals." |

Two kinds of people build an expert system. The **domain expert** knows the subject, for example a biologist. The **knowledge engineer** interviews the expert and writes the knowledge down as rules. The rules are kept separate from the inference engine, exactly as in Chapter 4, so a new rule can be added without changing the engine.

![Diagram of an expert system. On the left, a domain expert and a knowledge engineer build the knowledge base. In the middle, the inference engine reads the rules and facts in the knowledge base. On the right, the user talks to the user interface, which passes questions and answers to and from the inference engine. The explanation part takes the rules that fired and shows them to the user.](../assets/ch05-expert-system-parts.png)

_Figure 5.1. The parts of an expert system. Arrows show how information moves. People on the left build the knowledge; the user on the right only answers questions and reads the result._

### Two ways to search: forward and backward

An expert system has to **search** for an answer: there are many rules, and it must find a path from what it knows to what it wants to know. It can search in two directions.

| | Forward chaining (Chapter 4) | Backward chaining (this chapter) |
| --- | --- | --- |
| Where does it start? | From the facts | From a goal (a possible answer) |
| What does it ask? | Nothing. All facts are given at the start | Only the facts it needs, one question at a time |
| Which rules does it use? | Every rule whose conditions are true | Only rules that help prove the goal |
| Good when... | We have the data and want to see everything that follows | We have a question and the facts must be asked from a person |

Imagine a doctor. A doctor does not ask a patient every possible question. The doctor has an idea ("maybe it is the flu") and asks only the questions that can confirm or rule out that idea. Backward chaining works the same way.

### How backward chaining searches for an answer

The system has a list of goals: the possible answers, in a fixed order. For each goal it does this:

1. **Find a rule** whose THEN part is the goal.
2. **Check the rule's conditions one by one, in order.** For each condition:
   - If it is already known, use it. The system never asks the same question twice.
   - If another rule can conclude it, make it a **sub-goal** and go back to step 1 for it.
   - If no rule can conclude it, **ask the user**.
3. If **all** conditions are true, the rule **fires** and the goal is proven. Stop: we have the answer.
4. If **one** condition is false, this path is a **dead end**. The system stops checking this rule and **backtracks**: it goes back and tries the next possible path (another rule for the same goal, or the next goal).
5. If every goal leads to a dead end, the answer is "I cannot find an answer".

![Search tree for the eagle example. At the top is the question "Which animal is it?". The left branch tries "is a penguin" with rule R2: "is a bird" is proven through rule R1 after the user says yes to "has feathers", but "cannot fly" gets the answer no, so this branch is a dead end and "swims" is never asked. The right branch tries "is an eagle" with rule R4: "is a bird" is already known, "can fly" gets yes and "hunts other animals" gets yes, so R4 fires and the answer is eagle. Numbers show the order of the steps.](../assets/ch05-search-tree.png)

_Figure 5.2. Backward chaining as a search tree, for the worked example below. Read it from the top, following the step numbers. Blue boxes are questions the user answered, yellow circles are rules, green means proven, red means a dead end, and grey means the system never needed to look there._

> **A simplification.** Our engine tries goals in a fixed order, checks conditions from left to right, and stops a rule at its first false condition. This is a common way to do it, and it is called a **depth-first** search: the system follows one path all the way down before it tries the next one. Real systems can choose the order in cleverer ways, but the idea of trying a path, hitting a dead end and backtracking is the same.

### One real use: MYCIN

MYCIN was a research program developed at Stanford University in the early 1970s. It helped doctors identify the bacteria causing a serious infection and choose antibiotics. It had several hundred rules written with medical experts.

MYCIN searched **backward**. It started from a goal, such as which bacteria might be causing the infection, and asked the doctor a series of questions, mostly yes/no, but only the ones it needed for the rules it was trying. The doctor could also ask MYCIN **why** it asked a question, and **how** it reached a conclusion. MYCIN answered by showing the rules it was using. This is the explanation part from Figure 5.1, and it is easy to give in backward chaining, because the system always knows which goal it is working on.

MYCIN stayed a research system and was not used routinely with patients. Chapter 7 tells more of its story, together with other real uses such as XCON.

## Worked example: which bird is it?

We use the penguin rules from Chapter 4 and add one rule for an eagle:

| Rule | If | Then |
| --- | --- | --- |
| R1 | it has feathers | it is a bird |
| R2 | it is a bird AND it cannot fly AND it swims | it is a penguin |
| R3 | it is a bird | it lays eggs |
| R4 | it is a bird AND it can fly AND it hunts other animals | it is an eagle |

**Goals, in order:** is a penguin, is an eagle.

**The user is thinking of an eagle.** The system knows nothing at the start. The user will answer: has feathers: **yes**; cannot fly: **no**; can fly: **yes**; hunts other animals: **yes**.

| Step | Trying to prove | What the system does | Result |
| --- | --- | --- | --- |
| 1 | is a penguin (goal) | Finds R2. It needs: is a bird, cannot fly, swims. | Start with "is a bird". |
| 2 | is a bird (sub-goal) | Not known. Finds R1. It needs: has feathers. | Start with "has feathers". |
| 3 | has feathers | Not known, and no rule concludes it. **Asks:** "has feathers?" | User: yes. |
| 4 | is a bird | All conditions of R1 are true. **R1 fires.** | is a bird is proven. |
| 5 | cannot fly | No rule concludes it. **Asks:** "cannot fly?" | User: no. |
| 6 | is a penguin | A condition of R2 is false. **Dead end.** "swims" is not asked. | **Backtrack** to the next goal. |
| 7 | is an eagle (goal) | Finds R4. It needs: is a bird, can fly, hunts other animals. | Start with "is a bird". |
| 8 | is a bird | Already proven in step 4. No question. | true |
| 9 | can fly | No rule concludes it. **Asks:** "can fly?" | User: yes. |
| 10 | hunts other animals | No rule concludes it. **Asks:** "hunts other animals?" | User: yes. |
| 11 | is an eagle | All conditions of R4 are true. **R4 fires.** | **Answer: it is an eagle.** Stop. |

The system asked **4 questions**. Three things are worth noticing:

1. **It did not ask everything.** "swims" was never asked, because the penguin path was already a dead end.
2. **It remembered.** "is a bird" was proven once (step 4) and reused (step 8).
3. **It ignored rules that do not help.** R3 ("lays eggs") was never used, because it does not lead to any goal. A forward-chaining engine would have fired R3 anyway.

**The explanation.** At the end, the explanation part can show how the answer was reached:

```
It is an eagle, because of R4:
  is a bird            <- R1, because you said: has feathers = yes
  can fly              <- you said yes
  hunts other animals  <- you said yes
```

And if the user had asked **"Why?"** at step 3, when the system asked "has feathers?", the answer would be: *"I am trying to prove 'is a bird' (R1), because I need it to prove 'is a penguin' (R2)."*

## Level-up: search and planning (the river-crossing puzzle)

Backward chaining searches for a fix. A computer can also search for a **plan**. The idea: describe every possible **state** (a snapshot of the problem), list the **moves** that change one state into another, and try paths until you reach the goal state. All the states and the moves between them are called the **state space**.

**The puzzle.** A farmer must take a wolf, a goat and a cabbage across a river. The boat carries the farmer and one item. Never leave the wolf with the goat, or the goat with the cabbage, when the farmer is on the other bank. A state can be written as four numbers (farmer, wolf, goat, cabbage), with 0 for the left bank and 1 for the right bank. The start is (0, 0, 0, 0) and the goal is (1, 1, 1, 1).

```
START (all on the left)
  take wolf    -> goat eats cabbage  X  (dead end: a rule of the puzzle is broken)
  take cabbage -> wolf eats goat     X  (dead end)
  take goat    -> safe -> farmer returns alone -> ... 7 crossings in all
```

The computer drops the moves that break a rule and keeps the safe ones. **Breadth-first search (BFS)** tries all one-move paths, then all two-move paths, and so on, so the first solution it finds is a shortest one. **Depth-first search** follows one path as far as it goes, then backtracks. BFS is simple and finds shortest answers but may keep many paths in memory; depth-first search saves memory but may find a longer answer first.

Search is not only for puzzles. In 1997 IBM's chess computer Deep Blue beat the world chess champion by searching through huge numbers of possible chess moves, far more than a person could ever look at. Try everything, then pick the best path: the same idea as the river puzzle, only much bigger.

```python
# search.py - solve the river-crossing puzzle by trying paths (breadth-first search).
# A STATE is (farmer, wolf, goat, cabbage). 0 = left bank, 1 = right bank.

NAMES = ["farmer", "wolf", "goat", "cabbage"]

def safe(state):
    farmer, wolf, goat, cabbage = state
    if wolf == goat and farmer != goat:       # wolf eats goat
        return False
    if goat == cabbage and farmer != goat:    # goat eats cabbage
        return False
    return True

def next_states(state):
    farmer = state[0]
    result = []
    for item in [0, 1, 2, 3]:                 # 0 = cross alone, 1 = wolf, 2 = goat, 3 = cabbage
        if item != 0 and state[item] != farmer:
            continue                          # that item is on the other bank
        new = list(state)
        new[0] = 1 - farmer                   # the farmer crosses
        if item != 0:
            new[item] = 1 - farmer            # the item crosses with him
        new = tuple(new)
        if safe(new):
            result.append((item, new))
    return result
```

The rest of the program keeps a list of paths (`queue`), always extends the shortest path first, and keeps a list `seen` of visited states so that the search never goes round in circles. The full file is `search.py` in the Supporting Files of the Study Guide. Its output:

```
Solved in 7 crossings after trying 10 paths:
  1 : farmer crosses to the right bank with goat
  2 : farmer crosses to the left bank with nothing
  3 : farmer crosses to the right bank with wolf
  4 : farmer crosses to the left bank with goat
  5 : farmer crosses to the right bank with cabbage
  6 : farmer crosses to the left bank with nothing
  7 : farmer crosses to the right bank with goat
```

### Activity 5.4: River crossing, let the computer search (level-up)

| Part | What to do |
| --- | --- |
| Goal | Describe a puzzle as states and moves, and see that a search finds a plan and drops dead ends. |
| Preparation | Read this section. Python is optional: follow the printed output. |
| Task | 1. Without running anything: why can the farmer not start by taking the wolf or the cabbage? 2. Is it possible to solve the puzzle in fewer than 7 crossings? Say yes or no and why. 3. Trace the printed solution on paper: after each crossing write what is on the left bank and what is on the right bank, and check that no step breaks a rule. |
| Observation | Your two predictions and your left/right table for the 7 crossings. |
| Reflection | Which move is the "surprising" one that most people miss? (Look at crossing 4.) |
| Feedback | Taking the wolf leaves goat and cabbage alone: the goat eats the cabbage. Taking the cabbage leaves wolf and goat: the wolf eats the goat. No: 7 crossings is the shortest, which is what breadth-first search reports. Bringing the goat back on crossing 4 is the surprising move. After crossing 1: left wolf, cabbage; right farmer, goat. After 2: left farmer, wolf, cabbage; right goat. After 3: left cabbage; right farmer, wolf, goat. After 4: left farmer, goat, cabbage; right wolf. After 5: left goat; right farmer, wolf, cabbage. After 6: left farmer, goat; right wolf, cabbage. After 7: left nothing; right everyone. |

## Try it yourself (activity)

Use rules R1 to R4 and the goals in the order **is a penguin, is an eagle**, as in the worked example.

**Exercise 1.** The user is thinking of a penguin. The answers are: has feathers: yes; cannot fly: yes; swims: yes. Write the questions the system asks, in order. What is the answer, and how many questions were asked?

*Hint:* Start with the first goal. Check the conditions of R2 from left to right.

**Exercise 2 (pause and predict).** The user is thinking of a cat. The answer to "has feathers?" is no. Before you trace it, predict: how many questions will the system ask, and what will it answer? Then trace it.

*Hint:* When the system tries "is an eagle", it again needs "is a bird". Can it prove it?

**Exercise 3.** Add a new rule and a new goal at the end of the list:

- R5: IF it is a bird AND it can fly AND it swims THEN it is a duck
- Goals, in order: is a penguin, is an eagle, is a duck

The user is thinking of a duck. The answers are: has feathers: yes; cannot fly: no; can fly: yes; hunts other animals: no; swims: yes. Trace the search. Which goals are dead ends? Which question is reused instead of asked again?

*Hint:* Draw a small search tree like Figure 5.2 with three branches.

**Exercise 4 (find the error).** A student traced the eagle example (the worked example) and wrote:

```
Ask: has feathers?   yes  -> R1 fires: is a bird
Ask: cannot fly?     no   -> R2 is a dead end
Ask: swims?          no
Ask: has feathers?   yes  -> R1 fires: is a bird
Ask: can fly?        yes
Ask: hunts other animals? yes -> R4 fires: is an eagle
```

The final answer is correct, but the system would not ask two of these questions. Find them and explain why.

*Hint:* Look at what happens after a dead end, and at what the system already knows.

**Exercise 5 (forward or backward?).** For each situation, say whether forward or backward chaining fits better, and why.

- (a) A help-desk program asks a customer questions to find out why their printer does not work.
- (b) A smart home system receives readings from its sensors every minute and must notice anything important, such as "smoke detected".
- (c) A program checks whether a student meets the conditions for a scholarship.

**Exercise 6 (name the part).** Which part of an expert system does each job: knowledge base, inference engine, user interface or explanation?

- (a) Stores "IF it has feathers THEN it is a bird".
- (b) Shows the question "can fly? (yes/no)" on the screen.
- (c) Decides to try "is an eagle" after "is a penguin" was a dead end.
- (d) Tells the user "R4 fired, because is a bird, can fly and hunts other animals were true".

## Answers

**Exercise 1.**

| Step | Question | Answer | What happens |
| --- | --- | --- | --- |
| 1 | has feathers? | yes | R1 fires: is a bird. |
| 2 | cannot fly? | yes | Second condition of R2 is true. |
| 3 | swims? | yes | Third condition of R2 is true. R2 fires: **it is a penguin.** |

3 questions. The goal "is an eagle" is never tried, because the first goal was already proven.

**Exercise 2.** 1 question. The system asks "has feathers?" and the user says no. R1 cannot fire, so "is a bird" cannot be proven, and the penguin path is a dead end. For "is an eagle", R4 also needs "is a bird". The system already knows that "has feathers" is not true, so it does not ask again, and the eagle path is a dead end too. No goal is left, so the answer is **"I cannot identify this animal."** The system can only find answers that its rules cover. A cat is not in its knowledge base (Chapter 6 looks at this limit).

**Exercise 3.**

| Goal | Questions asked | Result |
| --- | --- | --- |
| is a penguin (R2) | has feathers? yes (R1 fires: is a bird), cannot fly? no | Dead end. Backtrack. |
| is an eagle (R4) | is a bird is already known; can fly? yes; hunts other animals? no | Dead end. Backtrack. |
| is a duck (R5) | is a bird is known; can fly is known (yes, no new question); swims? yes | **R5 fires: it is a duck.** |

5 questions in total. "is a penguin" and "is an eagle" are dead ends. The answer to "can fly?" from the eagle branch is reused in the duck branch, so it is not asked again ("is a bird" is reused too).

**Exercise 4.** Line 3 ("swims?") and line 4 ("has feathers?" again) are wrong.

- "swims?" is not asked, because R2 was already a dead end when "cannot fly" was false. The system stops checking a rule at its first false condition and backtracks.
- "has feathers?" is not asked again, because the answer is already known. "is a bird" was proven earlier, so the system reuses it.

The correct trace has 4 questions: has feathers, cannot fly, can fly, hunts other animals.

**Exercise 5.**

- (a) **Backward.** There is a question to answer ("what is the fault?") and the facts have to be asked from a person, so it is better to ask only the questions that matter.
- (b) **Forward.** The data arrives all the time without anyone asking, and the system should find everything that follows from it.
- (c) **Backward** fits well: there is one goal ("meets the conditions"), and the system can stop as soon as one condition is false. Forward chaining can also work if all the student's data is already available. Either answer is fine with a good reason.

**Exercise 6.** (a) knowledge base, (b) user interface, (c) inference engine, (d) explanation.

## Check your understanding

1. True or false: backward chaining starts from the facts and finds everything that follows. **False.** That is forward chaining. Backward chaining starts from a goal.
2. True or false: in backward chaining, the system may ask the user for facts that no rule can conclude. **True.**
3. Which part of an expert system applies the rules to the facts? (a) user interface (b) inference engine (c) explanation. **(b) inference engine.**
4. What does the system do at a dead end? (a) It stops and gives no answer. (b) It asks the same question again. (c) It backtracks and tries the next possible path. **(c).**
5. In the worked example, why was "swims?" never asked? _Sample answer: because the penguin rule R2 was already a dead end when "cannot fly" was false, so the system backtracked before it reached "swims"._
6. Name one real expert system and say in which direction it searched. _Sample answer: MYCIN, which helped doctors with serious infections. It searched backward, from a goal, and asked the doctor questions._

## Common beginner questions

**Is "search" here the same as searching on Google?**
No. Here, search means trying possible paths through the rules, one by one, until one leads to an answer. A web search engine looks for pages that match some words. The word is the same, but the meaning is different.

**Is backward chaining better than forward chaining?**
Neither is always better. Backward chaining is good when there is a question and facts must be asked, because it asks only what it needs. Forward chaining is good when all the data is already there and you want everything that follows. Many real systems can do both.

**How does the system know which goal to try first?**
In our engine, the person who builds the system writes the goals in an order. Real systems can be smarter, for example by trying the most likely answer first. That is beyond this chapter.

**Why doesn't it just ask all the questions at the start?**
Because real systems can have hundreds of possible questions. Backward chaining asks only the ones that matter for the goal it is trying, which saves the user time.

**Does an expert system understand what an eagle is?**
No. Like the engine in Chapter 4, it matches symbols (text) to rules. It does not know anything about eagles beyond the rules we gave it.

**Where do the rules come from?**
From domain experts, written down by knowledge engineers. This takes a long time, and experts often find it hard to put what they know into exact rules. Chapter 6 looks at this limit.

## Where this chapter is used

| Resource | Where |
| --- | --- |
| Study Guide | Unit 5 (Missions 5.1 and 5.2 trace backward chaining with the help desk; Mission 5.3 is the river-crossing search, Activity 5.4 here) |
| Test Bank | Ch5-TF1 to Ch5-TF7, Ch5-MC1 to Ch5-MC6 and Ch5-OE1 to Ch5-OE2 (Test Bank Final V2.0) |
| Slides | The Chapter 5 deck |
| Video | No video of its own yet |

## Summary

- An expert system puts a rule engine inside a larger program. Its parts are the knowledge base, the inference engine, the user interface and the explanation.
- Domain experts and knowledge engineers build the knowledge base. The rules are kept separate from the inference engine.
- To find an answer, the inference engine searches. It can search forward from the facts (Chapter 4) or backward from a goal (this chapter).
- Backward chaining picks a goal, finds a rule that concludes it, and proves the rule's conditions one by one. It asks the user only for facts that no rule can give.
- If a condition is false, the path is a dead end, and the system backtracks to the next path. A search tree shows all the paths.
- The system remembers what it already knows, so it never asks the same question twice.
- MYCIN was a real expert system that searched backward and could explain why it asked a question and how it reached a conclusion.
- The system can only find answers its rules cover.
- A search describes a problem as states and moves. Breadth-first search finds a shortest plan; depth-first search follows one path and backtracks. Dead ends are dropped, and a list of visited states stops endless loops.

## What next

Chapter 6 (Strengths, Limits and What Comes Next) looks at what expert systems cannot do well: for example, they cannot learn by themselves, and writing rules for everything is very hard. Chapter 7 (Symbolic AI in Real Life) shows more real uses, including more about MYCIN, XCON and rule engines in business. To practise first, invent a new goal and rule (for example for an ostrich) and predict which questions the system will ask before you trace it.

## References

1. Russell, S. and Norvig, P. *Artificial Intelligence: A Modern Approach*, 4th edition, Pearson. Companion website: <https://aima.cs.berkeley.edu/>. Used for: backward chaining as reasoning that starts from a goal, and the general idea of search as trying possible paths. Look for "backward chaining" in the index, and see the chapter "Solving Problems by Searching".
2. Buchanan, B. G. and Shortliffe, E. H. (eds.) *Rule-Based Expert Systems: The MYCIN Experiments of the Stanford Heuristic Programming Project*, Addison-Wesley, 1984. Used for: MYCIN as a rule-based adviser that asked the doctor questions and could explain its reasoning.
3. "Mycin", Wikipedia. <https://en.wikipedia.org/wiki/Mycin>. Used to cross-check: MYCIN was an early backward chaining expert system, developed at Stanford in the early 1970s, that asked the doctor yes/no or short text questions and could answer why it asked a question and how it reached a conclusion. Our wording is our own.
4. "Backward chaining", Wikipedia. <https://en.wikipedia.org/wiki/Backward_chaining>. Used to cross-check the definition (start from a goal, find a rule whose THEN part matches it, and make its conditions new goals) and that backward chaining systems usually use a depth-first search.
5. "Expert system", Wikipedia. <https://en.wikipedia.org/wiki/Expert_system>. Used to cross-check the parts of an expert system (knowledge base, inference engine, explanation facility, user interface) and that an inference engine can work by forward or backward chaining. Our diagrams and wording are our own.

The bird example extends the penguin rules from Chapter 4. The eagle and duck rules, the exercises and the diagrams were written for this chapter. The rules are simplified and invented for teaching; they are not a real way to identify animals. Historical details about MYCIN are summarised from the sources above and are approximate.
