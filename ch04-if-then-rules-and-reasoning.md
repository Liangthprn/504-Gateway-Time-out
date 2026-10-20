# Chapter 4: If-Then Rules and Reasoning

| Field | Value |
| --- | --- |
| Module | Software & Symbolic AI |
| Owner | _Content lead_ |
| Status | Drafting (example chapter for the team) |
| Last reviewed by | _not yet reviewed_ |

## Learning objectives

After this chapter, a learner can:

1. Read and write simple if-then rules.
2. Trace forward chaining step by step on a small example.
3. Explain how a rule-based system differs from ordinary if / else code.

## Key terms

| Term | Plain-language definition |
| --- | --- |
| Fact | A statement we know is true, for example "it is cloudy" |
| Rule | A statement of the form IF conditions THEN conclusion |
| Condition | A fact that must be true for a rule to apply |
| Conclusion | The new fact a rule adds when it applies |
| Knowledge base | The collection of facts and rules the system holds |
| Inference | Working out new facts from known facts and rules |
| Forward chaining | Starting from known facts, applying rules to get new facts, and repeating until nothing new appears |
| To "fire" a rule | To apply a rule: all its conditions are true, so its conclusion is added |

## Explanation

Symbolic AI stores knowledge as symbols that people can read, such as "has feathers" or "is a bird". The simplest way to write knowledge is an **if-then rule**:

```
IF it has feathers THEN it is a bird
```

The part after IF is the **condition**. The part after THEN is the **conclusion**. A rule can have more than one condition joined by AND. All of them must be true for the rule to apply:

```
IF it is a bird AND it cannot fly AND it swims THEN it is a penguin
```

A system keeps a list of **facts** and a list of **rules**. To reason, it uses **forward chaining**:

1. Look at all the rules. Find every rule whose conditions are all in the known facts and whose conclusion is not yet known.
2. Fire those rules: add their conclusions to the facts.
3. Repeat from step 1.
4. Stop when no rule adds a new fact.

In this chapter, one round checks every rule against the facts known at the **start** of that round. New facts are used from the next round.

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

## Diagram

```mermaid
flowchart TD
    A[Start with known facts] --> B{Is there a rule whose conditions are all true<br/>and whose conclusion is new?}
    B -- Yes --> C[Fire the rule: add its conclusion to the facts]
    C --> B
    B -- No --> D[Stop: the facts now hold everything we can conclude]
```

_Caption: the forward chaining loop. Save a PNG copy of this diagram in `assets/ch04-forward-chaining.png` so it shows in the submitted ZIP._

## Try it yourself (activity)

**Exercise 1.** Rules:

- R1: IF cloudy AND humid THEN rain is likely
- R2: IF rain is likely THEN bring an umbrella
- R3: IF rain is likely AND windy THEN wear a raincoat

Facts: cloudy, humid, windy. Use forward chaining. Write the facts known and the rules that fire in each round.

**Exercise 2.** Use the same rules, but the facts are only: cloudy, windy. What does the system conclude? Why?

**Exercise 3.** Write three if-then rules for choosing a drink (for example using "is hot", "is tired", "wants sugar"). Give a small set of facts and trace forward chaining on them.

**Exercise 4 (run the code).** Run the Python program below. Then add a fourth rule: `({"is a bird", "can fly"}, "can migrate")`, and the fact `"can fly"` replacing `"cannot fly"`. Predict the output before you run it.

```python
# A tiny forward-chaining rule engine for beginners.

# Facts: things we already know. A set keeps each fact only once.
facts = {"has feathers", "cannot fly", "swims"}

# Rules: each rule is (set of conditions, conclusion).
rules = [
    ({"has feathers"}, "is a bird"),                          # R1
    ({"is a bird", "cannot fly", "swims"}, "is a penguin"),   # R2
    ({"is a bird"}, "lays eggs"),                             # R3
]

round_number = 0
while True:                                # repeat until we say stop
    round_number += 1                      # count the rounds
    new_facts = set()                      # facts found in this round
    for number, (conditions, conclusion) in enumerate(rules, start=1):
        # fire only if ALL conditions are known and the conclusion is new
        if conditions <= facts and conclusion not in facts:
            new_facts.add(conclusion)
            print(f"Round {round_number}: R{number} fires -> {conclusion}")
    if not new_facts:                      # nothing new, so stop
        print(f"Round {round_number}: no rule fires. Stop.")
        break
    facts = facts | new_facts              # add new facts for the next round

print("Final facts:", sorted(facts))
```

What each important line does:

- `facts = {...}`: a set of the facts we know at the start.
- `rules = [...]`: a list; each rule is a pair of (conditions, conclusion).
- `conditions <= facts`: true when every condition is inside the facts.
- `conclusion not in facts`: stops us adding something we already know.
- `facts = facts | new_facts`: joins the old facts with the new ones.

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

**Exercise 3.** Answers vary. A good answer has: rules where one conclusion can feed another rule, a clear starting fact set, and a trace table like the one above. Example: R1 IF is hot THEN wants a cold drink; R2 IF is tired AND wants a cold drink THEN choose iced coffee; R3 IF wants sugar AND wants a cold drink THEN choose iced tea. With facts "is hot, is tired": round 1 R1 fires (wants a cold drink); round 2 R2 fires (choose iced coffee); round 3 nothing new.

**Exercise 4.** With "can fly" instead of "cannot fly": round 1 R1 fires (is a bird). Round 2 R3 fires (lays eggs) and R4 fires (can migrate); R2 does not fire because "cannot fly" is not a fact. Round 3 nothing. Final facts: ['can fly', 'can migrate', 'has feathers', 'is a bird', 'lays eggs', 'swims'].

## Check your understanding

1. True or false: forward chaining starts from known facts and works toward conclusions. **True.**
2. True or false: a rule fires when its conclusion is already known. **False.** A rule fires when all its conditions are known and its conclusion is new.
3. In R2 (IF is a bird AND cannot fly AND swims THEN is a penguin), how many conditions are there? (a) 1 (b) 3 (c) 4. **(b) 3.**
4. Why does the example stop after round 3? (a) The rules ran out of time. (b) No rule can add a new fact. (c) Every rule has fired twice. **(b).**
5. In your own words: what is the difference between a fact and a rule? _Sample answer: a fact says something is true; a rule says that if some facts are true, another fact is true._

## Common beginner questions

**Is this the same as if / else in code?**
It looks similar, but the idea is different. In ordinary code, the programmer decides the order of the checks and writes them into the program. In a rule-based system, the rules are stored as knowledge, separate from the engine that applies them. The engine decides which rules to fire. You can add a rule without changing the engine.

**How is a rule different from a fact?**
A fact is something known to be true. A rule tells the system how to get new facts from known ones.

**What if two rules want to fire at once?**
In this simple engine, both fire in the same round. Real systems may have a conflict-resolution strategy to choose between them. That is beyond this chapter.

**Does the system understand what a "bird" is?**
No. It matches symbols (text) to rules. It knows nothing about birds beyond the rules we gave it. This is one reason symbolic AI is limited (see Chapter 6).

## Summary

- An if-then rule says: if all conditions are true, add the conclusion.
- Facts and rules together form a knowledge base.
- Forward chaining repeats: find rules that apply, fire them, add new facts, until nothing new appears.
- One conclusion can become the condition of another rule.
- The system can only conclude what its rules cover.
