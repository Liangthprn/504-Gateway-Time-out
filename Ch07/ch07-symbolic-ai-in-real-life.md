# Chapter 7: Symbolic AI in Real Life

| Field | Value |
| --- | --- |
| Module | Software & Symbolic AI |
| Owner | Elvina (@bnelvina-ai) |
| Version | V3.0 |
| Status | Reviewed |
| Last reviewed by | Meiji (@MeijiKJ), 2026-11-28, on the V3.0 version |

## Who this chapter is for

A complete beginner. You do not need to know how to program, and it helps to have read Chapters 3 and 4 first, but the main ideas are recalled briefly below.

The programs in this chapter are optional to run. If you want to run them, you need Python 3.6 or newer (a terminal, or any free online Python 3 editor). Every line of code is explained in plain words.

The question this chapter answers is: **where do rule-based systems actually get used in real life, and why do people choose them?**

## Learning objectives

After this chapter, a learner can:

1. Describe, with examples, four real uses of Symbolic AI: medical advice, business decisions, computer configuration, and rule-based chatbots.
2. Apply forward chaining (Chapter 4) to new domains and trace it round by round.
3. Use the explanation printed by a rule engine to say why it reached a decision.
4. Find and fix common problems in a rule set: a gap, a conflict, and a keyword that matches too much.
5. Say how adding a new policy differs in a rule engine and in ordinary if / else code, and when each is a good choice.
6. Decide whether a rule-based approach or a learning-based approach fits a problem, and justify the choice.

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
| Expert system | A program that uses a knowledge base of rules to give advice or make decisions in one narrow area, a bit like a human expert would. |
| Domain expert | A person who knows an area very well (for example a doctor or a loan officer). The rules in an expert system usually come from people like this. |
| Inference engine | The part of an expert system that applies the rules to the facts. It can work forward (Chapter 4) or backward (Chapter 5). Also called a rule engine. |
| Explanation | A record of which rules fired and which facts they used, so a person can see why the system gave its answer. |
| Business rule | A rule that states a company or legal policy, for example "orders over 100 euros get free delivery". |
| Rule-based chatbot | A chatbot that picks its reply by matching words in the message against rules written by people. |
| Keyword matching | Checking whether certain words appear in a piece of text. |
| Gap | A situation that no rule covers, so the system gives no answer. |
| Conflict | Two rules that lead to answers that cannot both be right. |
| Brittle | Works well on the cases its rules cover, but fails badly, or in surprising ways, outside them. |
| Machine learning | AI that finds patterns in many examples instead of following rules written by people. |

The terms from Symbol to Round are the same as in Chapter 4. The terms after them are new in this chapter.

## Explanation

### Recap from earlier chapters

Chapter 3 introduced Symbolic AI: knowledge stored as symbols, facts and rules. Chapter 4 showed how forward chaining applies the rules round by round, and how a rule engine keeps its rules separate from the program. This chapter uses the same method. A **round** checks every rule against the facts known at the **start** of that round, and new facts are used from the next round. If any of this is unfamiliar, read Chapter 4 first.

In real systems every rule has the same form, for example:

```
IF income is stable AND no missed payments THEN low risk
```

### Parts of an expert system

A real rule-based program is usually organised into parts: a knowledge base, an inference engine, a user interface and an explanation. A system built this way is called an **expert system**. Chapter 5 explains each part (see its Figure 5.1) and shows how an inference engine can search backward from a goal. In the cases below, look for the explanation: it is what sets these systems apart from many modern AI tools, because they can show which rules led to the answer.

### Other places you will find rules

| Where | What the rules look like | Why rules fit |
| --- | --- | --- |
| Tax and benefits calculators | "IF income is below this amount AND the person has two children THEN this allowance applies" | The rules come from a law or policy, so they must be followed exactly, and the same inputs must always give the same answer. |
| Spam filters | Many filters give points for signs such as "subject is all capital letters" or "message contains a suspicious phrase" and mark a message as spam when the points add up. The open-source SpamAssassin works this way. Modern filters often combine this with machine learning. | Each rule is easy to read, test, and adjust when spammers change tricks. |
| Form and compliance checks | "IF age is under 18 THEN a guardian's signature is required" | Policies are already written as if-then statements, and checking can be done automatically. |
| Games | A non-player character might follow rules such as "IF health is low AND an enemy is near THEN retreat". Many games use rules, or closely related structures such as state machines, for this. | Designers can read and tune the behaviour directly. |
| Customer service menus and FAQ bots | Keyword rules, as in Case 4 | Cheap to build, predictable, and can hand over to a person. |

All of these have things in common: the knowledge can be written down as clear statements, the rules rarely surprise anyone, and a person can inspect them.

### Why rules are still used, and where they are weak

People sometimes assume that Symbolic AI is old and has been replaced. That is not accurate. Rule-based methods are still widely used, often quietly inside larger software, because they have real strengths. They also have real weaknesses. Chapter 3 compared rules with neural networks using a spam example, and Chapter 6 covers strengths and limits in depth. Here is the short version.

**Practical rule of thumb.** Rules fit well when the knowledge is clear, stable, and written down, and when you must be able to explain or audit decisions. Learning fits better when the input is messy (images, sound, natural language) and nobody can write the rules by hand.

**Many real systems use both.** For example, a fraud-checking system might use a learned model to give a suspicion score and then use clear rules to decide what to do with the score, such as "IF the score is high AND the amount is large THEN send to a human reviewer". Rules provide control and explanation; learning provides pattern recognition.

**Remember.** The system can only conclude what its rules and facts allow. In real life that means: if the world changes and nobody updates the rules, the system keeps giving yesterday's answers.

## Worked examples

The next four cases look at real uses of rules. Each has an example you can trace or run. The rules in them are simplified and invented for teaching.

### Case 1: Medical advice (MYCIN)

**What it was.** MYCIN was a research program developed at Stanford University in the 1970s. Its job was to help doctors choose antibiotics for serious bacterial infections. A doctor answered questions about the patient, and the program applied several hundred rules written with the help of medical experts. It searched backward from a goal, as explained in Chapter 5.

**What a rule looked like.** MYCIN's rules were similar in spirit to this invented example written in plain English (this is **not real medical advice**, and not an actual MYCIN rule):

```
IF the infection is bacterial AND the patient is allergic to penicillin
THEN do not recommend penicillin
```

**Two ideas worth remembering.**

1. **Explanation.** A doctor could ask the program why it asked a question or how it reached a recommendation, and it answered by showing the rules it had used. That mattered, because a doctor will not trust advice that cannot be checked.
2. **Uncertainty.** Medicine is rarely "true or false". MYCIN attached a number to many of its conclusions to show how sure it was. The simple engine in this chapter has no numbers: a fact is either known or not.

**What happened to it.** MYCIN was tested and performed well in studies, but it was a research system. It was not used routinely with patients. Reasons usually given include questions about who is responsible if the advice is wrong, and the difficulty of fitting such a program into a hospital's daily work. Its main legacy is the design: a knowledge base of rules, an inference engine, and an explanation facility, which later systems copied.

**Misunderstanding to avoid.** "Expert systems replaced doctors." They did not. They were designed as advisers that a trained person checks.

### Case 2: Business decisions (loan checking)

**The idea.** Many organisations have written policies: who qualifies for a loan, a discount, an insurance payment, a benefit. A policy is already a set of if-then statements, so it can be stored as rules in a **business rules engine**. Rule engines like this are common in banking, insurance, and government software. When the policy changes, the company changes the rules, not the whole program.

Below is a deliberately small, invented loan policy. Real policies have many more rules.

| Rule | If | Then |
| --- | --- | --- |
| R1 | income is stable AND no missed payments | low risk |
| R2 | has missed payments | high risk |
| R3 | low risk AND amount is small | approve loan |
| R4 | high risk | send to human officer |

Notice two design choices. First, our engine can only check whether a fact is known. It cannot check that a fact is **not** known, so we write "no missed payments" and "has missed payments" as two separate facts. Second, a rule can send the case to a person (R4). Good rule-based systems are usually designed to hand over what they cannot decide.

**Applicant A** has these facts: income is stable, no missed payments, amount is small.

| Round | Facts known at the start | Rules that fire | New facts |
| --- | --- | --- | --- |
| 1 | income is stable, no missed payments, amount is small | R1 | low risk |
| 2 | the three starting facts and low risk | R3 | approve loan |
| 3 | all five facts | none | none, so we stop |

![Diagram of applicant A as a chain: the starting facts income is stable and no missed payments feed rule R1, which adds low risk in round 1; low risk and amount is small feed rule R3, which adds approve loan in round 2.](../assets/ch07-loan-chain.png)

_Figure 7.1. Applicant A as a chain. Blue boxes are starting facts, yellow circles are rules, green boxes are new facts. Only the rules that fire for applicant A are shown; R2 and R4 do not fire for A (they appear in the trace for applicant B). "Low risk" is a new fact first and then becomes a condition of R3._

**Applicant B** has: income is stable, has missed payments, amount is small.

| Round | Facts known at the start | Rules that fire | New facts |
| --- | --- | --- | --- |
| 1 | income is stable, has missed payments, amount is small | R2 | high risk |
| 2 | the three starting facts and high risk | R4 | send to human officer |
| 3 | all five facts | none | none, so we stop |

R1 does not fire for B because "no missed payments" is not a known fact. R3 does not fire because "low risk" is never added.

#### The program, with an explanation

This is a small rule engine that follows the forward chaining steps from Chapter 4 and also **remembers** which rule produced each new fact, so that it can print an explanation at the end.

```python
# A rule engine that also explains its answer.

# Facts: what we know about the applicant. A set keeps each fact only once.
facts = {"income is stable", "no missed payments", "amount is small"}

# Rules: each rule is a triple: (name, set of conditions, conclusion).
rules = [
    ("R1", {"income is stable", "no missed payments"}, "low risk"),
    ("R2", {"has missed payments"}, "high risk"),
    ("R3", {"low risk", "amount is small"}, "approve loan"),
    ("R4", {"high risk"}, "send to human officer"),
]

why = {}                  # for each new fact: which rule made it, and from what
round_number = 0
while True:
    round_number += 1
    new_facts = {}        # facts found in this round
    for name, conditions, conclusion in rules:
        if conditions <= facts and conclusion not in facts and conclusion not in new_facts:
            new_facts[conclusion] = (name, conditions)
            print(f"Round {round_number}: {name} fires -> {conclusion}")
    if not new_facts:
        print(f"Round {round_number}: no rule fires. Stop.")
        break
    facts = facts | set(new_facts)
    why.update(new_facts)

print("Final facts:", sorted(facts))
print("Explanation:")
for conclusion, (name, conditions) in why.items():
    print(f"- {conclusion}: rule {name} fired because {', '.join(sorted(conditions))}")
```

**How to run it.** Save the code in a file called `loan_rules.py` and run `python loan_rules.py` in a terminal, or paste it into any online Python 3 editor.

**What every line does.** Python uses **indentation** (spaces at the start of a line) to show which lines belong inside a `while`, `for` or `if`. Keep the spaces exactly as shown. Anything after a `#` is a comment for people; Python ignores it.

| Line of code | What it does, in plain words |
| --- | --- |
| `facts = {"income is stable", ...}` | Creates a **set** (curly braces) holding the starting facts. A set never keeps the same item twice. |
| `rules = [ ... ]` | Creates a **list** (square brackets) of rules. |
| `("R1", {"income is stable", "no missed payments"}, "low risk")` | One rule, written as a triple in round brackets: its name, the set of conditions, and the conclusion. |
| `why = {}` | Creates an empty **dictionary** (curly braces holding `key: value` pairs). We use it like a notebook: for each new fact we write down which rule made it. |
| `round_number = 0` | A counter. We start at 0 and add 1 each round. |
| `while True:` | Repeat the indented lines below again and again. They only stop when the program reaches `break`. |
| `round_number += 1` | Add 1 to the counter. |
| `new_facts = {}` | An empty dictionary for this round's new facts. Each entry is a pair: the new fact, and the (rule name, conditions) behind it. |
| `for name, conditions, conclusion in rules:` | Go through the rules one at a time. On each turn the three parts of the triple are unpacked into these three names. |
| `if conditions <= facts and ...` | `conditions <= facts` means "every condition is inside the facts". |
| `... and conclusion not in facts` | "We do not know the conclusion yet." A rule only fires if it would add something new. |
| `... and conclusion not in new_facts` | Do not record the same conclusion twice in one round, even if two rules give it. The first rule to give it is the one remembered. |
| `new_facts[conclusion] = (name, conditions)` | Write the pair into the dictionary: the key is the new fact, the value is the rule name and its conditions. We do not add it to `facts` yet, so this round still uses the facts from the start of the round. |
| `print(f"Round {round_number}: {name} fires -> {conclusion}")` | Show a message. In an `f"..."` string, the parts in `{ }` are replaced by the values of those names. |
| `if not new_facts:` | True when `new_facts` is empty, so no rule could add anything. |
| `break` | Leave the `while True` loop. |
| `facts = facts \| set(new_facts)` | `set(new_facts)` keeps only the keys (the new facts). The `\|` sign means "union": join the old facts and the new facts, so the next round can use them. |
| `why.update(new_facts)` | Copy this round's notes into the long-term notebook. |
| `', '.join(sorted(conditions))` | Put the conditions in alphabetical order and join them into one piece of text, separated by commas. |

Expected output for applicant A (the facts above):

```
Round 1: R1 fires -> low risk
Round 2: R3 fires -> approve loan
Round 3: no rule fires. Stop.
Final facts: ['amount is small', 'approve loan', 'income is stable', 'low risk', 'no missed payments']
Explanation:
- low risk: rule R1 fired because income is stable, no missed payments
- approve loan: rule R3 fired because amount is small, low risk
```

If you change the starting facts to applicant B's (`"income is stable", "has missed payments", "amount is small"`), the output is:

```
Round 1: R2 fires -> high risk
Round 2: R4 fires -> send to human officer
Round 3: no rule fires. Stop.
Final facts: ['amount is small', 'has missed payments', 'high risk', 'income is stable', 'send to human officer']
Explanation:
- high risk: rule R2 fired because has missed payments
- send to human officer: rule R4 fired because high risk
```

**Why the explanation matters.** If a customer asks "why was my loan not approved automatically?", the system can answer: "because rule R2 fired, since you have missed payments". In many areas (banking, insurance, public services) organisations need to explain and check their decisions, which is one reason rules are still popular there.

**Where rule sets go wrong.** Rule sets for real policies can contain a **gap** (a case no rule covers) or a **conflict** (two rules that disagree). You will practise finding both in the activities.

#### Adding a new policy: rule engine vs ordinary if / else code

Chapter 4 compared a rule engine with ordinary if / else code. Here is the same difference in a realistic change. The bank adds the policy "large loans must go to a person". In the rule engine you add one line to the `rules` list: `("R5", {"amount is large"}, "send to human officer")`. The engine does not change. In ordinary if / else code you must edit the logic of the function and add a new input, so the change reaches into the program itself.

With two or three rules the difference is small. With hundreds of rules that experts need to read and update, keeping the knowledge as a list separate from the engine is much easier to manage. That is the main reason business rules engines exist. For a tiny policy that will never change, plain if / else code is perfectly fine.

### Case 3: Configuring a computer order (XCON)

**What it was.** In the early 1980s the computer company Digital Equipment Corporation (DEC) used a rule-based program called R1, later known as XCON, to check customers' orders for its VAX computers. A computer order contains many parts, and some parts only work with others. The program decided what was missing and how to arrange the parts. It was developed together with a researcher at Carnegie Mellon University and grew to thousands of rules. It is often described as one of the most successful early commercial expert systems, and was reported to save the company a large amount of money.

**Why rules fit.** Configuration problems are made of "if you have this part, you also need that part" statements, which are easy to write as rules. They also **chain**: adding one part can create the need for another.

**A small invented example.** Rules for checking a computer order:

| Rule | If | Then |
| --- | --- | --- |
| R1 | has GPU | needs strong power supply |
| R2 | needs strong power supply AND has small power supply | replace power supply |
| R3 | has GPU AND has small case | needs extra cooling |

Facts: has GPU, has small power supply, has small case.

| Round | Facts known at the start | Rules that fire | New facts |
| --- | --- | --- | --- |
| 1 | has GPU, has small power supply, has small case | R1, R3 | needs strong power supply, needs extra cooling |
| 2 | the three starting facts and the two new ones | R2 | replace power supply |
| 3 | all six facts | none | none, so we stop |

R2 could not fire in round 1 because "needs strong power supply" was not yet known. It is a conclusion of R1. This is the chain again.

**What went wrong in the long run.** XCON's rule set kept growing as new products appeared, and keeping thousands of rules correct and consistent took a lot of effort. This difficulty, often called the **knowledge acquisition** and maintenance problem, is one of the known weak points of rule-based systems (Chapter 6 discusses this limit).

### Case 4: Rule-based chatbots (ELIZA and customer service)

**ELIZA.** In 1966 Joseph Weizenbaum at MIT wrote ELIZA, a program that chatted with people by looking for keywords in their sentences and filling in ready-made replies. Its best-known script imitated a counsellor who mostly turns the user's words back into questions. Some users felt it understood them. Weizenbaum was surprised by this, and the tendency to credit a simple program with understanding is sometimes called the "ELIZA effect".

**Today.** Many "press 1 for..." phone menus and website FAQ bots still work in a similar way: they look for keywords and give a prepared answer, then hand over to a person if nothing matches.

**A small chatbot.** Each rule has a list of keywords and an answer. The bot goes through the rules in order and uses the **first** rule whose keyword appears in the message. If no rule matches, it hands over to a person.

```python
# A tiny rule-based chatbot using keyword matching.

rules = [
    (["refund", "money back"], "Refunds are processed within 5 working days."),
    (["opening hours", "open"], "We are open 9:00-17:00, Monday to Friday."),
    (["password", "log in", "login"], "Use the 'Forgot password' link on the login page."),
]
fallback = "Sorry, I do not understand. Connecting you to a person."

def reply(message):
    text = message.lower()                 # ignore capital letters
    for keywords, answer in rules:         # go through the rules in order
        for word in keywords:
            if word in text:               # does the keyword appear in the message?
                return answer              # first match wins
    return fallback                        # no rule matched

messages = [
    "I want my money back",
    "What are your opening hours?",
    "I forgot my password",
    "How do I open an account?",
    "Tell me a joke",
    "I cannot log in to get my refund",
]
for m in messages:
    print("You:", m)
    print("Bot:", reply(m))
```

**How to run it.** Save it as `chatbot.py` and run `python chatbot.py`, or paste it into an online Python 3 editor.

| Line of code | What it does, in plain words |
| --- | --- |
| `rules = [ (["refund", "money back"], "..."), ... ]` | A list of rules. Each rule is a pair: a list of keywords, then the answer to give. |
| `def reply(message):` | Defines a reusable piece of code called `reply` that takes a message and gives back an answer. Everything indented below belongs to it. |
| `text = message.lower()` | Turns the message into lower-case letters, so "Refund" and "refund" match. |
| `for keywords, answer in rules:` | Go through the rules in order. |
| `for word in keywords:` | Go through the keywords of the current rule. |
| `if word in text:` | True if the keyword appears anywhere inside the message text, even inside a longer word. |
| `return answer` | Stop and give this answer back. Because of this line, the **first** matching rule wins. |
| `return fallback` | Only reached if no rule matched. |
| `for m in messages:` | Try each test message in turn. |
| `print("You:", m)` | Show the message, then the bot's reply on the next line. |

Expected output:

```
You: I want my money back
Bot: Refunds are processed within 5 working days.
You: What are your opening hours?
Bot: We are open 9:00-17:00, Monday to Friday.
You: I forgot my password
Bot: Use the 'Forgot password' link on the login page.
You: How do I open an account?
Bot: We are open 9:00-17:00, Monday to Friday.
You: Tell me a joke
Bot: Sorry, I do not understand. Connecting you to a person.
You: I cannot log in to get my refund
Bot: Refunds are processed within 5 working days.
```

**Look carefully at two of these conversations.**

- "How do I open an account?" gets the **opening hours** answer. The keyword `open` matches the question even though the customer is not asking about hours. The bot has no idea what the message means. It only matches text. The keyword is too broad.
- "I cannot log in to get my refund" mentions two topics. The bot answers only the refund one, because the refund rule is earlier in the list. The **order of rules** changes the behaviour.

This is what **brittle** means: the bot works for messages its rules were designed for, and gives wrong answers (not just "I don't know") for others. You will fix the first problem in the activities.

**Misunderstanding to avoid.** "A chatbot that answers sensibly understands me." A rule-based bot understands nothing. It only matches symbols (text) and returns prepared text. Its apparent intelligence comes from the people who wrote the rules.

## Level-up: the ELIZA effect

The chatbot case above showed that a keyword bot matches text and does not understand. **ELIZA** (Joseph Weizenbaum, MIT, 1966) is one of the earliest chatbots and the clearest example. It acted like a therapist by finding keyword patterns in what you typed and turning your own words back into a question. It understands nothing, yet many users felt it did. People call this the **ELIZA effect**: we tend to read understanding into a program that only matches and rearranges text.

| ELIZA idea | In the small program `eliza_mini.py` |
| --- | --- |
| Find a keyword pattern | `(r"i am (.*)", ...)` |
| Reuse the user's words | `{0}` is filled in with what followed "I am" |
| Swap I ↔ you, my ↔ your | the `REFLECT` dictionary |
| Nothing matches → safe reply | `FALLBACK = "Please go on."` |

A run of the small program shows both the trick and the limit:

```
You:  I need a holiday
Bot:  Why do you need a holiday?
You:  I am worried about my exam
Bot:  How long have you been worried about your exam?
You:  My robot keeps freezing
Bot:  Tell me more about your robot keeps freezing.
You:  The weather is nice
Bot:  Please go on.
You:  I feel the same as my friend
Bot:  Why do you feel the same as your friend?
```

The third reply copies the words without understanding them ("your robot keeps freezing" is not a thing). The fourth is the stock fallback because no pattern matched. Both are the brittleness and the missing understanding that Chapter 6 describes. This is also why a bank or a hospital that uses a chatbot must hand over to a person when no rule fits (the safe default).

### Activity 7.5: Talk to ELIZA and break it (level-up)

| Part | What to do |
| --- | --- |
| Goal | See a historic rule-based chatbot work, and find where keyword matching stops understanding. |
| Preparation | Open `masswerk.at/elizabot` and follow the link to the ELIZA-Terminal (no account). Do not type private or sensitive information: it is a public web page. Without internet, run `eliza_mini.py` and change its rules. |
| Task | 1. Predict what a keyword bot says to "I am tired of exams" and to "The weather is nice". 2. Type five sentences: one starting with "I am", one with "I feel", one mentioning your mother, one about the weather, one nonsense sentence. 3. For each reply decide: a rearranged copy of your words, a stock phrase such as "Please go on", or something else. 4. Write one message that ELIZA answers in a way that makes no sense, and say which limit from Chapter 6 you found. |
| Observation | A table with five rows: what you typed, ELIZA's reply, type of reply, and your "break it" message. |
| Reflection | Did you ever feel for a moment that ELIZA understood you? What does that say about how easily we read meaning into text? |
| Feedback | An ELIZA-style rule turns "I am tired of exams" into a question such as "How long have you been tired of exams?". For "The weather is nice" no pattern matches, so you get a stock reply like "Please go on." Good "break it" messages use the word of a rule in another meaning, or are a very long unusual sentence that only matches the fallback. They show brittleness and the lack of understanding. Online versions differ, so judge by type of reply. |

## Try it yourself (activity)

**Exercise 1 (compare approaches).** For each task, decide whether a rule-based approach, a learning-based approach, or a mixture fits best, and give one reason.

- (a) Checking that a tax form's fields are consistent, according to written tax rules.
- (b) Reading handwritten digits on bank cheques.
- (c) Deciding which customers get a discount under a fixed company policy.
- (d) Suggesting songs a listener might like.
- (e) Flagging possible card fraud and then deciding what action to take.

*Hint:* Ask two questions: can the knowledge be written down as clear rules, and does someone need to explain the decision?

**Exercise 2 (trace and find a gap).** Use the loan rules R1 to R4 from Case 2 (loan checking). Applicant C has these facts: income is stable, no missed payments, **amount is large**.

- (a) Trace forward chaining. Write the facts known and the rules that fire in each round.
- (b) What does the system conclude about the loan? Is that a problem?
- (c) Write a new rule R5 so that large loans are sent to a human officer. Trace again.

*Hint:* In round 2, check R3 and R4 one by one. Does each have all its conditions?

**Exercise 3 (find the error: a conflict).** A colleague "simplifies" R1 to: `("R1", {"income is stable"}, "low risk")`. Applicant D has facts: income is stable, **has missed payments**, amount is small. Predict what the system concludes before you run or trace anything. What is wrong, and how would you fix it?

*Hint:* Check whether R1 and R2 can both fire for applicant D.

**Exercise 4 (trace a new domain).** Use the computer order rules R1 to R3 from Case 3 (computer order), but the facts are: has GPU, has small case. What is the result? Then add the fact "has small power supply". What changes, and in which round?

*Hint:* Remember which facts are known at the start of each round.

**Exercise 5 (run the code and predict).** Use the chatbot in Case 4.

- (a) Predict the reply to "Are you open on Friday?" before you run it. Then run it with that message added to the `messages` list.
- (b) Fix the problem found in "How do I open an account?" by changing the second rule so that it no longer uses the single keyword `open`. Which keywords will you use instead? Check that "How do I open an account?" now gets the fallback reply, and that "What are your opening hours?" still gets the hours reply.
- (c) Is your fix perfect? Think of a message for which the hours rule still gives a wrong answer, or a message that should get the hours reply but does not.

*Hint:* A keyword matches anywhere inside the text, so think of messages that contain it for another reason.

**Exercise 6 (design your own).** Choose a small decision from everyday life (for example: whether a library book can be renewed, or what to wear for the weather). Write four if-then rules where at least one conclusion feeds another rule. Choose a set of starting facts and trace forward chaining in a table. Then name one case your rules do not cover (a gap).

*Hint:* Make one rule's conclusion a condition of another rule, so the trace needs at least two rounds.

**Exercise 7 (explain a decision).** A bank uses a rule-based system to decide which loan applications it will approve automatically. Give two reasons the bank might prefer rules to a system that cannot explain its decisions. Then give one reason the bank might also worry about relying on rules alone.

*Hint:* Think about who needs to check a decision, and what happens when the world changes.

## Answers

**Exercise 1.**

- (a) Rule-based. The rules are written down in law and must be applied exactly.
- (b) Learning-based. Nobody can write rules by hand for every way people write digits.
- (c) Rule-based. The policy is already a set of if-then statements, and the company may need to explain each decision.
- (d) Learning-based. Taste is a pattern found in data, not a written rule. (Simple rules such as "do not suggest songs the listener already owns" can still be added.)
- (e) A mixture. A learned model can give a suspicion score, and rules can decide the action.

Reasons may be worded differently; what matters is that the reason refers to clear written rules versus messy or pattern-based knowledge.

**Exercise 2.**

(a)

| Round | Facts known at the start | Rules that fire | New facts |
| --- | --- | --- | --- |
| 1 | income is stable, no missed payments, amount is large | R1 | low risk |
| 2 | the three starting facts and low risk | none (R3 needs "amount is small", R4 needs "high risk") | none, so we stop |

Program output for these facts:

```
Round 1: R1 fires -> low risk
Round 2: no rule fires. Stop.
```

(b) The system concludes only "low risk". It makes no decision about the loan: neither approve nor send to a person. That is a **gap**. In a real system, an applicant could be left with no answer.

(c) R5: IF amount is large THEN send to human officer. In the program: `("R5", {"amount is large"}, "send to human officer")`.

| Round | Facts known at the start | Rules that fire | New facts |
| --- | --- | --- | --- |
| 1 | income is stable, no missed payments, amount is large | R1, R5 | low risk, send to human officer |
| 2 | all five facts | none | none, so we stop |

```
Round 1: R1 fires -> low risk
Round 1: R5 fires -> send to human officer
Round 2: no rule fires. Stop.
Final facts: ['amount is large', 'income is stable', 'low risk', 'no missed payments', 'send to human officer']
```

**Exercise 3.** With the simplified R1, R1 fires for applicant D (income is stable is enough), and R2 fires too (has missed payments). So both "low risk" and "high risk" are added in round 1. In round 2 R3 fires ("low risk" and "amount is small") giving "approve loan", and R4 fires giving "send to human officer". Real output:

```
Round 1: R1 fires -> low risk
Round 1: R2 fires -> high risk
Round 2: R3 fires -> approve loan
Round 2: R4 fires -> send to human officer
Round 3: no rule fires. Stop.
```

This is a **conflict**: the system says both "approve loan" and "send to human officer" for an applicant who has missed payments. The engine does not notice a problem, because it only adds facts. The error is in R1: it is missing the condition "no missed payments". The fix is to put the condition back: `("R1", {"income is stable", "no missed payments"}, "low risk")`. The explanation output also helps find the error: it shows that "low risk" came from rule R1 "because income is stable" alone, which is suspicious. The bigger lesson: a rule engine does what the rules say, not what the author meant.

**Exercise 4.** Facts: has GPU, has small case.

| Round | Facts known at the start | Rules that fire | New facts |
| --- | --- | --- | --- |
| 1 | has GPU, has small case | R1, R3 | needs strong power supply, needs extra cooling |
| 2 | all four facts | none (R2 needs "has small power supply") | none, so we stop |

The system finds that a strong power supply and extra cooling are needed, but does not say to replace anything, because it does not know what power supply the order contains.

With "has small power supply" added, R2 fires in **round 2**, giving "replace power supply". It cannot fire in round 1, even though "has small power supply" is known from the start, because R2 also needs "needs strong power supply", and that only becomes known after R1 fires in round 1. Full output for the three starting facts:

```
Round 1: R1 fires -> needs strong power supply
Round 1: R3 fires -> needs extra cooling
Round 2: R2 fires -> replace power supply
Round 3: no rule fires. Stop.
Final facts: ['has GPU', 'has small case', 'has small power supply', 'needs extra cooling', 'needs strong power supply', 'replace power supply']
```

To run this, use the program in Case 2 and replace `facts` and `rules` with the computer order facts and rules. The explanation lines will then read, for example, "replace power supply: rule R2 fired because has small power supply, needs strong power supply".

**Exercise 5.**

(a) Because "open" is a keyword in the hours rule, the reply to "Are you open on Friday?" is the hours answer: "We are open 9:00-17:00, Monday to Friday." (That one happens to be right.)

(b) Change the second rule to use only phrases that really are about hours, for example:

```python
(["opening hours", "are you open"], "We are open 9:00-17:00, Monday to Friday."),
```

Results with this change: "How do I open an account?" gives the fallback reply ("Sorry, I do not understand. Connecting you to a person."); "Are you open on Friday?" gives the hours reply; "What are your opening hours?" gives the hours reply. Other correct answers are possible, as long as the keywords are phrases and not the bare word `open`.

(c) Not perfect. Examples: "What time do you open?" should get the hours reply but now gets the fallback, because neither phrase appears. And "I cannot log in to get my refund" still gets only the refund answer, because only the first matching rule is used. The honest conclusion: keyword rules need constant adjustment, and a good design hands over to a person when unsure.

**Exercise 6.** Answers vary. A good answer has: rules where one conclusion can feed another rule, a clear starting fact set, a trace table with one row per round, and an honest example of a gap. Example for renewing a library book:

- R1: IF book is overdue THEN has a fine
- R2: IF has a fine AND fine is unpaid THEN cannot renew
- R3: IF has no fine THEN can renew _(note: this needs a positive fact "has no fine", because our engine cannot test for "not known")_
- R4: IF book is reserved by another reader THEN cannot renew

Starting facts: book is overdue, fine is unpaid. Round 1: R1 fires (has a fine). Round 2: R2 fires (cannot renew). Round 3: nothing new. Gap example: the facts "book is overdue" and "fine is paid" produce only "has a fine", so no renewal decision is made.

**Exercise 7.** Possible reasons to prefer rules: (1) the bank can show a customer or a regulator exactly which rule led to a decision; (2) when policy changes, the bank can find and edit the specific rule; (3) the same applicant always gets the same answer. A reason to worry: rules may contain gaps or conflicts, as in Exercises 2 and 3, and the system cannot handle situations no one thought of. It is also costly to keep many rules correct as policies change. Any two reasons for and one against, clearly explained, make a good answer.

## Check your understanding

1. True or false: in an expert system, the inference engine is the part that stores the rules. **False.** The knowledge base stores the rules. The inference engine applies them.
2. Which of these is the main reason a bank might use rules for loan decisions? (a) Rules can learn from millions of photos. (b) Rules can show which policy led to a decision. (c) Rules never need updating. **(b).**
3. True or false: MYCIN replaced doctors in hospitals. **False.** It was a research system meant to advise, and it was not routinely used with patients.
4. A chatbot answers "How do I open an account?" with the opening hours. What is the most likely cause? (a) The bot has too few rules. (b) The keyword `open` is too broad. (c) The bot did not run. **(b).**
5. In your own words: what is the difference between a gap and a conflict in a rule set? _Sample answer: a gap is a case where no rule gives an answer; a conflict is a case where two rules give answers that cannot both be right._
6. Explain in one or two sentences why a rule-based chatbot does not "understand" the message. _Sample answer: it only checks whether certain words appear in the text and returns a prepared reply; it has no idea what the words mean._
7. True or false: a rule fires when its conclusion is already known. **False.** A rule fires when all its conditions are known and its conclusion is new.
8. A bank adds a new policy: "large loans must go to a person". In which approach is this change a one-line addition to a list, without touching the engine? (a) Ordinary if / else code (b) A rule engine (c) Both equally. **(b).**

## Common beginner questions

**Is Symbolic AI outdated?**
No. Parts of it are very much in use, often hidden inside business software, calculators, form checkers, and games. What has changed is that, for messy input like images and speech, learning-based methods are now usually preferred, and many systems combine both.

**Is a rule engine the same as ordinary if / else code?**
It looks similar, but the rules are stored as data and the engine decides the order. Chapter 4 explains the difference, and Case 2 shows it for a policy change.

**Why did the loan engine need both "no missed payments" and "has missed payments"?**
Because our simple engine can only ask "is this fact known?". It cannot ask "is this fact **not** known?". Real engines can handle this in several ways, but the idea of writing a clear positive fact for each situation is a good habit for beginners.

**Can the system tell when its own rules are wrong?**
No. In Exercise 3 the engine happily reached two different decisions. People must test and review the rules. The explanation output helps people find the problem, but the engine does not.

**Does a rule-based chatbot learn from the conversation?**
No. It only changes when a person edits its rules.

**What if two rules want to fire at once?**
In this simple engine both fire in the same round. That is fine when they give different facts, as R1 and R5 in Exercise 2. It becomes a problem when the conclusions conflict (Exercise 3). Real systems may have extra tools to choose between rules.

## Where this chapter is used

| Resource | Where |
| --- | --- |
| Study Guide | Unit 7 (Mission 7.1 loan gap and conflict, Mission 7.2 chatbot fix; Mission 7.3 is the ELIZA level-up, Activity 7.5 here) |
| Test Bank | Ch7-TF1 to Ch7-TF7, Ch7-MC1 to Ch7-MC6 and Ch7-OE1 to Ch7-OE2 (Test Bank Final V2.0) |
| Slides | The Chapter 7 deck |
| Video | No video of its own yet |

## Summary

- Rule-based systems store knowledge as facts and rules and reason by forward chaining, round by round (Chapter 4).
- An expert system has a knowledge base, an inference engine, and often an explanation of why it answered as it did.
- MYCIN showed that rules and explanations could support medical advice, but it stayed a research system.
- Business rules engines apply written policies, such as loan rules, and can show which rule led to a decision.
- XCON checked computer orders with thousands of chained rules, but large rule sets were hard to maintain.
- Rule-based chatbots match keywords and return prepared answers. They do not understand the message, and keywords that are too broad cause wrong answers.
- Typical problems in rule sets are gaps (no rule applies), conflicts (rules disagree), and rules that are too broad.
- Rules fit clear, stable, written knowledge where decisions must be explained. Learning fits messy input. Many real systems use both.
- ELIZA only matches and rearranges text, yet people feel it understands: the ELIZA effect. Safe systems hand over to a person when no rule fits.

## What next

This is the last chapter of the module. To practise, change the rules or the starting facts in the loan and chatbot programs and predict the output before you run them. To see the ideas again from the beginning, go back to Chapter 3 (what Symbolic AI is) and Chapter 4 (rules and forward chaining).

## References

1. Russell, S. and Norvig, P. *Artificial Intelligence: A Modern Approach*, 4th edition, Pearson. Companion website: <https://aima.cs.berkeley.edu/>. Used for: the general idea of knowledge-based systems built from facts, rules and an inference procedure, forward chaining, and the contrast with learning-based methods. Look for "expert systems" and "forward chaining" in the index.
2. "Forward chaining", Wikipedia. <https://en.wikipedia.org/wiki/Forward_chaining>. Used to cross-check the definition of forward chaining (starting from known data and applying rules to derive new information). Our wording and examples are our own.
3. Buchanan, B. G. and Shortliffe, E. H. (eds.) *Rule-Based Expert Systems: The MYCIN Experiments of the Stanford Heuristic Programming Project*, Addison-Wesley, 1984. Used for: MYCIN as a rule-based research system for advising on antibiotic treatment, its use of explanation, and its use of certainty values.
4. "Mycin", Wikipedia. <https://en.wikipedia.org/wiki/Mycin>. Used to cross-check the background (Stanford, 1970s, antibiotic advice, not used in routine clinical practice). Our wording is our own.
5. McDermott, J. "R1: A rule-based configurer of computer systems", *Artificial Intelligence*, 19(1), 1982, pp. 39-88. Used for: R1/XCON as a rule-based program for configuring computer orders at Digital Equipment Corporation.
6. "Xcon", Wikipedia. <https://en.wikipedia.org/wiki/Xcon>. Used to cross-check the background (DEC, VAX orders, growth of the rule set, maintenance difficulty). Our wording is our own.
7. Weizenbaum, J. "ELIZA: a computer program for the study of natural language communication between man and machine", *Communications of the ACM*, 9(1), 1966, pp. 36-45. Used for: ELIZA as a program that responds by matching keywords in the user's text.
8. "Expert system", Wikipedia. <https://en.wikipedia.org/wiki/Expert_system>. Used to cross-check the parts of an expert system (knowledge base, inference engine, user interface, explanation). Our diagram and wording are our own.
9. "Business rules engine", Wikipedia. <https://en.wikipedia.org/wiki/Business_rules_engine>. Used to cross-check that rule engines are used to apply business policies in software.
10. Apache SpamAssassin project. <https://spamassassin.apache.org/>. Used for: an example of a spam filter that combines many scored rules.
11. Python Software Foundation. *The Python Tutorial*, sections "Sets", "Dictionaries" and "Defining Functions". <https://docs.python.org/3/tutorial/datastructures.html#sets>, <https://docs.python.org/3/tutorial/datastructures.html#dictionaries> and <https://docs.python.org/3/tutorial/controlflow.html#defining-functions>. Used for: sets keep no duplicates and `|` joins sets, dictionaries hold key-value pairs, and how `def` and `return` work.
12. Python Software Foundation. *The Python Standard Library*, "Built-in Types", section "Set Types". <https://docs.python.org/3/library/stdtypes.html#set-types-set-frozenset>. Used for: the `<=` test (every element of one set is in the other).

The weather, loan, computer order, library and chatbot examples, the exercises and the code were written for this chapter. The invented rules in Sections 3 to 5 are simplified and are not real medical, banking or configuration rules. Historical details about MYCIN, XCON and ELIZA are summarised from the sources above and are approximate. The code was run with Python 3 and the outputs above are the real outputs.
