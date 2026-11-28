# Chapter 4: If-Then Rules and Reasoning

| Field | Value |
| --- | --- |
| Module | Software & Symbolic AI |
| Owner | Meiji (@MeijiKJ) |
| Version | V3.0 |
| Status | Reviewed |
| Last reviewed by | Elvina (bnelvina-ai) , 2026-11-28, on the V3.0 version |

## Who this chapter is for

A complete beginner. You do not need to know how to program. It helps if you have seen the idea of "if this is true, then do that" (Chapter 2), but everything you need is explained here. Chapter 3 introduces symbols, facts, rules and a first example of the rounds method. A short version of the main ideas is in the key terms below.

## Learning objectives

After this chapter, a learner can:

1. Read and write simple if-then rules.
2. Trace forward chaining step by step on a small example.
3. Explain how a rule-based system differs from ordinary if / else code.

## Key terms

| Term | Plain-language definition |
| --- | --- |
| Symbol | A piece of text that stands for an idea, such as "has feathers". People can read it. The computer only matches it, it does not understand it. |
| Symbolic AI | AI that stores knowledge as symbols and rules, and reasons by following the rules. |
| Fact | A statement we know is true, for example "it is cloudy". |
| Rule | A statement of the form IF conditions THEN conclusion. |
| Condition | A fact that must be true for a rule to apply. |
| Conclusion | The new fact a rule adds when it applies. |
| Knowledge base | The collection of facts and rules the system holds. |
| Inference | Working out new facts from known facts and rules. |
| Forward chaining | Starting from known facts, applying rules to get new facts, and repeating until nothing new appears. |
| To "fire" a rule | To apply a rule: all its conditions are true, so its conclusion is added. |
| Round | One pass in which we check every rule once, using the facts known at the start of that pass. |

## Explanation

Symbolic AI stores knowledge as symbols that people can read, such as "has feathers" or "is a bird". The simplest way to write knowledge is an **if-then rule**:

```
IF it has feathers THEN it is a bird
```

The part after IF is the **condition**. The part after THEN is the **conclusion**. A rule can have more than one condition joined by AND. All of them must be true for the rule to apply:

```
IF it is a bird AND it cannot fly AND it swims THEN it is a penguin
```

A system keeps a list of **facts** and a list of **rules**. Together they are its **knowledge base**. To work out new facts, it uses **forward chaining**. "Forward" means we start from what we know and move forward to what follows:

1. Look at all the rules. Find every rule whose conditions are all in the known facts and whose conclusion is not yet known.
2. **Fire** those rules: add their conclusions to the facts.
3. Repeat from step 1. This is the next round.
4. Stop when no rule can add a new fact.

![Flowchart of the forward chaining loop: start with facts, check for a rule that can fire, fire it and repeat, or stop when none can.](../assets/ch04-forward-chaining.png)

_Figure 4.1. The forward chaining loop. Read it from the top. The loop on the left is what "repeat" means._

In this chapter, one round checks every rule against the facts known at the **start** of that round. New facts are used from the next round.

> **A simplification.** Counting in rounds makes a trace easy to follow, because there is only one right answer for each round. Many textbooks and real rule engines work differently: they add a new fact the moment a rule fires and use it straight away. The final facts are the same in our examples, but the round numbers can differ. Always check which method a book or tool uses before you compare traces.

## Worked example: identifying an animal

Rules:

| Rule | If | Then |
| --- | --- | --- |
| R1 | it has feathers | it is a bird |
| R2 | it is a bird AND it cannot fly AND it swims | it is a penguin |
| R3 | it is a bird | it lays eggs |

Facts at the start: **has feathers**, **cannot fly**, **swims**.

| Round | Facts known at the start | Rules that fire | New facts |
| --- | --- | --- | --- |
| 1 | has feathers, cannot fly, swims | R1 (has feathers is true) | is a bird |
| 2 | has feathers, cannot fly, swims, is a bird | R2 (all 3 conditions true), R3 (is a bird is true) | is a penguin, lays eggs |
| 3 | all six facts | none (R1, R2, R3 would add nothing new) | none, so we stop |

Final facts: has feathers, cannot fly, swims, is a bird, is a penguin, lays eggs.

Why R2 did not fire in round 1: "is a bird" was not yet known at the start of round 1. It became known only after R1 fired. This is the "chain" in forward chaining: one conclusion becomes the condition of the next rule.

![Diagram of the penguin example: the facts on the left feed rules R1, R2 and R3, which produce is a bird in round 1, then is a penguin and lays eggs in round 2.](../assets/ch04-penguin-chain.png)

_Figure 4.2. The same example as a chain. Blue boxes are the starting facts, yellow circles are rules, green boxes are new facts. Notice that "is a bird" is a new fact first, and then becomes an input to R2 and R3._

## Rule engine vs ordinary if / else code

Both look like "if this, then that". The difference is who is in charge of the order.

**Ordinary if / else code.** The programmer writes the checks in a fixed order inside the program:

```python
# Ordinary if / else code. The programmer decides the order of the checks.
def identify(has_feathers, cannot_fly, swims):
    if has_feathers:                      # check 1
        if cannot_fly and swims:          # check 2, only reached if check 1 is true
            return "penguin"
        return "bird"
    return "unknown"

print(identify(True, True, True))         # prints: penguin
print(identify(True, False, False))       # prints: bird
print(identify(False, False, False))      # prints: unknown
```

Notice that this program can say "penguin", but it cannot also say "lays eggs" unless the programmer writes another check. In the rule engine below, we would just add one rule.

**Rule engine.** The rules are stored as data (the `rules` list in the program below). A small, general engine decides which rules to fire. To add knowledge such as "birds lay eggs", you add one line to the list. You do not change the engine.

| | Ordinary if / else code | Rule engine |
| --- | --- | --- |
| Where is the knowledge? | Inside the program logic | In a separate list of rules |
| Who decides the order of checks? | The programmer | The engine, by repeating rounds |
| Adding new knowledge | Edit the program logic | Add a rule to the list |
| Can one conclusion feed another rule? | Only if the programmer writes that link in | Yes, automatically (chaining) |

## Level-up (optional): the same rules in Prolog

This section is an optional challenge. You can skip it and still understand the rest of the chapter.

**Prolog** is a programming language built for Symbolic AI. You write facts and rules; you do not write the steps. Then you ask a question and Prolog finds the answer by itself. It is the rule engine you read above, already included.

| In this chapter | In Prolog |
| --- | --- |
| Fact: tweety has feathers | `has_feathers(tweety).` |
| Rule: IF has feathers AND lays eggs THEN bird | `bird(X) :- has_feathers(X), lays_eggs(X).` |
| "AND" | a comma `,` |
| "IF" (read right to left) | `:-` |
| Question: can tweety fly? | `?- can_fly(tweety).` |

```prolog
% birds.pl - the same kind of rules as this chapter, written in Prolog.
% A fact ends with a full stop. A rule is conclusion :- condition1, condition2.
% (read ":-" as "IF" and "," as "AND").

has_feathers(tweety).
has_feathers(pingu).

lays_eggs(tweety).
lays_eggs(pingu).
lays_eggs(rex).        % rex lays eggs but has no feathers and no wings

has_wings(tweety).
has_wings(pingu).
has_wings(batty).      % batty has wings but has no feathers

bird(X) :- has_feathers(X), lays_eggs(X).
can_fly(X) :- bird(X), has_wings(X).
```

A word starting with a capital letter, like `X`, is a **variable**: a blank that Prolog fills in with every thing that makes the rule true. So `can_fly(X)` means "who can fly?". When you ask about something that is not in the facts, Prolog answers `false`, which really means "I cannot prove it": the closed-world assumption of Chapter 6.

### Activity 4.7: Ask Prolog the same rules (optional challenge)

| Part | What to do |
| --- | --- |
| Goal | Write facts and rules in Prolog, ask questions, and connect each Prolog line to the if-then rules you already know. |
| Preparation | Open `swish.swi-prolog.org` in a browser (no account for short programs). Without internet, trace the Prolog rules by hand with the table of Exercise 1. |
| Task | 1. Paste the program above into a new file in SWISH. 2. Predict, then ask: `can_fly(tweety).` `can_fly(rex).` `can_fly(batty).` `can_fly(X).` 3. Explain why `can_fly(batty)` fails although batty has wings. 4. Add the fact `has_feathers(rex).` and ask `bird(rex).` and `can_fly(rex).` again. |
| Observation | A four-row table: question, your prediction, the real answer. |
| Reflection | Which answer surprised you? Which lines are the "engine" and which are the "knowledge"? |
| Feedback | `can_fly(tweety)` is true. `can_fly(rex)` is false (rex has no feathers, so `bird(rex)` cannot be proved). `can_fly(batty)` is false (batty has wings but no feathers, so it is not a bird). `can_fly(X)` gives X = tweety, then (press Next) X = pingu. After adding `has_feathers(rex).`, `bird(rex)` is true but `can_fly(rex)` is still false, because no fact says rex has wings. Prolog never guesses missing facts. The answer X = pingu is a penguin that "can fly": the rule is too simple and the writer forgot an exception, which Chapter 6 discusses. |

## Try it yourself (activity)

**Exercise 1.** Rules:

- R1: IF cloudy AND humid THEN rain is likely
- R2: IF rain is likely THEN bring an umbrella
- R3: IF rain is likely AND windy THEN wear a raincoat

Facts: cloudy, humid, windy. Use forward chaining. Write the facts known and the rules that fire in each round.

*Hint:* In each round, go through the rules one by one. For each rule ask two questions: are ALL its conditions in the facts known at the start of the round, and is its conclusion new?

**Exercise 2.** Use the same rules, but the facts are only: cloudy, windy. What does the system conclude? Why?

*Hint:* Look at the conditions of R1. Is every one of them in the facts?

**Exercise 3.** Write three if-then rules for choosing a drink (for example using "is hot", "is tired", "wants sugar"). Give a small set of facts and trace forward chaining on them.

*Hint:* Make the conclusion of one rule a condition of another rule, so that the chain has at least two rounds.

**Exercise 4 (run the code).** Run the Python program below (see "How to run it"). Then add a fourth rule: `({"is a bird", "can fly"}, "can migrate")`, and change the starting fact `"cannot fly"` to `"can fly"`. Predict the output before you run it.

*Hint:* With "can fly" in the facts, check again whether R2 still has all its conditions. Then check R4.

**Exercise 5 (think, then run).** In the program, put the three rules in the opposite order (R3 first, R1 last). Predict: will the final facts change? Will a fact appear in a different round? Then run it to check.

*Hint:* Remember that each round uses only the facts known at the **start** of that round.

**Exercise 6 (find the error).** A student traced the penguin example (rules R1, R2, R3 and the three starting facts from the worked example) and wrote this:

```
Round 1: R1 fires -> is a bird
Round 1: R2 fires -> is a penguin
Round 1: R3 fires -> lays eggs
Round 2: no rule fires. Stop.
```

The final facts are correct, but the trace has a mistake. Find it, say which rule or rules are wrong, and explain why. Then write the correct trace.

*Hint:* For each rule that fires in round 1, ask whether its conditions were known at the start of round 1.

### The program

```python
# A tiny forward-chaining rule engine for beginners.

# Facts: the things we already know. A set keeps each fact only once.
facts = {"has feathers", "cannot fly", "swims"}

# Rules: each rule is a pair: (set of conditions, conclusion).
rules = [
    ({"has feathers"}, "is a bird"),                          # R1
    ({"is a bird", "cannot fly", "swims"}, "is a penguin"),   # R2
    ({"is a bird"}, "lays eggs"),                             # R3
]

round_number = 0
while True:                                  # repeat until we say stop
    round_number += 1                        # count the rounds
    new_facts = set()                        # facts found in this round
    for number, (conditions, conclusion) in enumerate(rules, start=1):
        # fire only if ALL conditions are known and the conclusion is new
        if conditions <= facts and conclusion not in facts:
            new_facts.add(conclusion)
            print(f"Round {round_number}: R{number} fires -> {conclusion}")
    if not new_facts:                        # nothing new, so stop
        print(f"Round {round_number}: no rule fires. Stop.")
        break
    facts = facts | new_facts                # add the new facts for the next round

print("Final facts:", sorted(facts))
```

### How to run it

Save the code in a file called `engine.py`, then run `python engine.py` in a terminal. Or paste it into any online Python 3 editor. The code needs Python 3.6 or newer, because it uses `f"..."` strings.

### What every line does

Python uses **indentation** (spaces at the start of a line) to show which lines belong inside a `while`, `for` or `if`. Keep the spaces exactly as shown.

| Line of code | What it does, in plain words |
| --- | --- |
| `facts = {"has feathers", "cannot fly", "swims"}` | Creates a **set** (curly braces) holding the three starting facts. A set never keeps the same item twice. |
| `rules = [ ... ]` | Creates a **list** (square brackets) of rules. |
| `({"has feathers"}, "is a bird")` | One rule, written as a pair in round brackets: the set of conditions, then the conclusion. |
| `round_number = 0` | A counter. We start at 0 and add 1 each round. |
| `while True:` | Repeat the indented lines below again and again. They only stop when the program reaches `break`. |
| `round_number += 1` | Add 1 to the counter. This is the same as `round_number = round_number + 1`. |
| `new_facts = set()` | Makes an empty set to collect this round's new facts. (We write `set()` because `{}` would make something else.) |
| `for number, (conditions, conclusion) in enumerate(rules, start=1):` | Go through the rules one at a time. `enumerate` counts them for us, starting at 1. On each turn, `number` is the rule number, `conditions` is the set of conditions, and `conclusion` is the conclusion. |
| `if conditions <= facts and conclusion not in facts:` | Fire the rule only if both are true: `conditions <= facts` means "every condition is inside the facts", and `conclusion not in facts` means "we do not know the conclusion yet". |
| `new_facts.add(conclusion)` | Remember the conclusion as a new fact. We do not add it to `facts` yet, so this round still uses the facts from the start of the round. |
| `print(f"Round {round_number}: R{number} fires -> {conclusion}")` | Show a message. In an `f"..."` string, the parts in `{ }` are replaced by the values of those names. |
| `if not new_facts:` | True when `new_facts` is empty, so no rule could add anything. |
| `print(f"Round {round_number}: no rule fires. Stop.")` | Show that we are stopping. |
| `break` | Leave the `while True` loop. |
| `facts = facts \| new_facts` | Join the old facts and the new facts (the `\|` sign means "union"). Now the next round can use them. |
| `print("Final facts:", sorted(facts))` | After the loop ends, show all facts in alphabetical order. |

Expected output:

```
Round 1: R1 fires -> is a bird
Round 2: R2 fires -> is a penguin
Round 2: R3 fires -> lays eggs
Round 3: no rule fires. Stop.
Final facts: ['cannot fly', 'has feathers', 'is a bird', 'is a penguin', 'lays eggs', 'swims']
```

## Answers

**Exercise 1.**

| Round | Facts known at the start | Rules that fire | New facts |
| --- | --- | --- | --- |
| 1 | cloudy, humid, windy | R1 | rain is likely |
| 2 | cloudy, humid, windy, rain is likely | R2, R3 | bring an umbrella, wear a raincoat |
| 3 | all five facts | none | none, so we stop |

**Exercise 2.** The system concludes nothing new. R1 needs "humid", which is not known. R2 and R3 need "rain is likely", which is never added. A rule-based system can only conclude what its rules and facts allow. It does not guess.

**Exercise 3.** Answers vary. A good answer has: rules where one conclusion can feed another rule, a clear starting fact set, and a trace table like the one above. Example: R1 IF is hot THEN wants a cold drink; R2 IF is tired AND wants a cold drink THEN choose iced coffee; R3 IF wants sugar AND wants a cold drink THEN choose iced tea. With facts "is hot, is tired": round 1 R1 fires (wants a cold drink); round 2 R2 fires (choose iced coffee); round 3 nothing new. (R3 does not fire because "wants sugar" is not a fact.)

**Exercise 4.** With "can fly" instead of "cannot fly": round 1 R1 fires (is a bird). Round 2 R3 fires (lays eggs) and R4 fires (can migrate); R2 does not fire because "cannot fly" is not a fact. Round 3 nothing. Output:

```
Round 1: R1 fires -> is a bird
Round 2: R3 fires -> lays eggs
Round 2: R4 fires -> can migrate
Round 3: no rule fires. Stop.
Final facts: ['can fly', 'can migrate', 'has feathers', 'is a bird', 'lays eggs', 'swims']
```

**Exercise 5.** The final facts do not change, and each fact still appears in the same round ("is a bird" in round 1, "is a penguin" and "lays eggs" in round 2). The reason is that each round uses only the facts known at the start of that round, so the order of the rules inside a round does not matter here. What does change is the printout: the rule numbers follow the position in the list, so the line for "is a bird" now says `R3 fires`. Output with the reversed list:

```
Round 1: R3 fires -> is a bird
Round 2: R1 fires -> lays eggs
Round 2: R2 fires -> is a penguin
Round 3: no rule fires. Stop.
Final facts: ['cannot fly', 'has feathers', 'is a bird', 'is a penguin', 'lays eggs', 'swims']
```

**Exercise 6.** The mistake is that R2 and R3 are shown firing in round 1. Both need "is a bird" as a condition, and "is a bird" is not known at the start of round 1. It only becomes known after R1 fires. So R2 and R3 can fire only in round 2. The final facts are right, but the rounds are wrong, and the rounds are what the trace is meant to show. Correct trace:

```
Round 1: R1 fires -> is a bird
Round 2: R2 fires -> is a penguin
Round 2: R3 fires -> lays eggs
Round 3: no rule fires. Stop.
```

## Check your understanding

1. True or false: forward chaining starts from known facts and works toward conclusions. **True.**
2. True or false: a rule fires when its conclusion is already known. **False.** A rule fires when all its conditions are known and its conclusion is new.
3. In R2 (IF is a bird AND cannot fly AND swims THEN is a penguin), how many conditions are there? (a) 1 (b) 3 (c) 4. **(b) 3.**
4. Why does the example stop after round 3? (a) The rules ran out of time. (b) No rule can add a new fact. (c) Every rule has fired twice. **(b).**
5. In your own words: what is the difference between a fact and a rule? _Sample answer: a fact says something is true; a rule says that if some facts are true, another fact is true._

## Common beginner questions

**Is this the same as if / else in code?**
It looks similar, but the idea is different. See the section "Rule engine vs ordinary if / else code" above. In short: in a rule-based system the rules are stored as knowledge, separate from the engine that applies them, and you can add a rule without changing the engine.

**How is a rule different from a fact?**
A fact is something known to be true. A rule tells the system how to get new facts from known ones.

**What if two rules want to fire at once?**
In this simple engine, both fire in the same round. Real systems may have a conflict-resolution strategy to choose between them. That is beyond this chapter.

**Does the system understand what a "bird" is?**
No. It matches symbols (text) to rules. It knows nothing about birds beyond the rules we gave it. This is one reason Symbolic AI is limited (see Chapter 6).

## Where this chapter is used

| Resource | Where |
| --- | --- |
| Study Guide | Unit 4 (Missions 4.1 to 4.3 trace rules and the engine; Mission 4.4 is the optional Prolog challenge, Activity 4.7 here) |
| Test Bank | Ch4-TF1 to Ch4-TF7, Ch4-MC1 to Ch4-MC6 and Ch4-OE1 to Ch4-OE2 (Ch4-TF6, TF7 and MC6 go with the Prolog section) (Test Bank Final V2.0) |
| Slides | The Chapter 4 deck |
| Video | Video 3 |

## Summary

- An if-then rule says: if all conditions are true, add the conclusion.
- Facts and rules together form a knowledge base.
- Forward chaining repeats: find rules that apply, fire them, add new facts, until nothing new appears.
- One conclusion can become the condition of another rule.
- The system can only conclude what its rules cover.
- A rule engine keeps knowledge (the rules) separate from the program that uses it. Ordinary if / else code mixes them.
- Prolog writes the same facts and rules directly (`:-` means IF, a comma means AND) and finds the answers itself. It never guesses missing facts.

## What next

Chapter 5 (Expert Systems and Search) shows how a rule engine like this one sits inside a larger system, with a knowledge base and an inference engine. Chapter 6 explains what this approach cannot do well. If you want more practice first, change the rules or the starting facts in the program and predict the output before you run it.

## References

1. Russell, S. and Norvig, P. *Artificial Intelligence: A Modern Approach*, 4th edition, Pearson. Companion website: <https://aima.cs.berkeley.edu/>. Used for: the idea of facts and rules, and forward chaining as repeated rule application. Look for "forward chaining" in the book's index.
2. "Forward chaining", Wikipedia. <https://en.wikipedia.org/wiki/Forward_chaining>. Used to cross-check the definition (starting from known data and applying rules to derive new information). Our wording and examples are our own.
3. Python Software Foundation. *The Python Tutorial*, section "Sets". <https://docs.python.org/3/tutorial/datastructures.html#sets>. Used for: sets keep no duplicates, and `|` joins sets.
4. Python Software Foundation. *The Python Standard Library*, "Built-in Types", section "Set Types". <https://docs.python.org/3/library/stdtypes.html#set-types-set-frozenset>. Used for: the `<=` test (every element of one set is in the other).
5. Previous team's example project for this module (a few pages shown as screenshots). Used only to see how a chapter plan can be organised. No text or content was copied.

The animal, weather and drink examples, the exercises and the code were written for this chapter. The code was run with Python 3 and the outputs above are the real outputs.
