# Chapter 3: What Is Symbolic AI?

| Field | Value |
| --- | --- |
| Module | Software & Symbolic AI |
| Owner | Odilbek (@Odil000) |
| Version | V2.0 |
| Status | Needs review |
| Last reviewed by | _not yet reviewed_ |

## Who this chapter is for

A complete beginner who has never studied AI before. You do not need any programming experience. This chapter gives you the big picture before you dive into the details in later chapters. It comes after Chapter 2 (Programs, Algorithms and Decisions) and prepares you for Chapter 4 (If-Then Rules and Reasoning).

## Learning objectives

After this chapter, a learner can:

1. Define **symbol**, **fact**, **rule** and **knowledge base** in plain words.
2. Explain how Symbolic AI represents knowledge and reasons with it.
3. Say how a Symbolic AI system differs from a normal program.
4. Distinguish Symbolic AI from Connectionist AI (neural networks) with a concrete example.
5. Name one strength and one limitation of Symbolic AI.

## Key terms

| Term | Plain-language definition |
| --- | --- |
| Symbol | A piece of text that stands for an idea, such as "has feathers". People can read it. The computer only matches it, it does not understand it. |
| Fact | A statement we know is true, for example "it is cloudy". |
| Rule | A statement of the form IF conditions THEN conclusion. |
| Knowledge base | The collection of facts and rules the system holds. |
| Symbolic AI | AI that stores knowledge as symbols and rules, and reasons by following the rules. Also called "Good Old-Fashioned AI" (GOFAI). |
| Reasoning | Drawing new conclusions from known facts by applying rules. |
| Connectionist AI | An approach to AI inspired by the human brain, using neural networks that learn patterns from data. Machine learning and deep learning belong to this family. |
| Expert system | A Symbolic AI system that mimics the decision-making of a human expert (for example, medical diagnosis). Chapter 5 covers these in detail. |
| Transparency | The ability to see and explain how a system reached its conclusion. Symbolic AI is usually transparent; neural networks are often hard to explain. |

## Explanation

### What is AI, anyway?

Artificial Intelligence (AI) is a broad field with many different approaches. Think of it like transportation: you can travel by car, bicycle, train, or airplane. They all get you from A to B, but they work in different ways and are better for different situations.

There are two main approaches to AI:

**1. Symbolic AI (the "rules" approach)**
- Represents knowledge as **symbols** (words, concepts) that humans can read
- Uses **rules** and **logic** to reason and make decisions
- Like a very organized librarian who follows strict rules to find books

**2. Connectionist AI (the "pattern-matching" approach)**
- Uses **neural networks** inspired by the human brain
- **Learns patterns** from large amounts of data
- Like recognizing a friend's face without being able to explain exactly how you did it

This module focuses on **Symbolic AI**.

### What makes Symbolic AI special?

Symbolic AI is built on a simple idea: **human knowledge can be written down as symbols and rules**.

For example, consider this knowledge about animals (the same rules you will use in Chapter 4):

```
R1: IF it has feathers THEN it is a bird
R2: IF it is a bird AND it cannot fly AND it swims THEN it is a penguin
```

Suppose we are told two **facts**: "it has feathers" and "it cannot fly", and also "it swims". The **knowledge base** is the facts plus the rules. The computer applies R1 (so "it is a bird" becomes a new fact), then R2 (so "it is a penguin" becomes a new fact). This step-by-step process is **reasoning**.

The symbols ("feathers", "bird", "penguin") are just text that humans can read. The computer does not "understand" what a bird is. It only matches symbols according to the rules.

This approach has three key features:

**1. Transparency**
You can trace exactly how the system reached a conclusion. If it says "this is a penguin", you can follow the chain of rules: "has feathers → is a bird; is a bird + cannot fly + swims → is a penguin".

**2. Explainability**
Because the chain of rules is stored, the system can explain its reasoning in human language: "I concluded it is a penguin because it has feathers (so it is a bird), it cannot fly, and it swims."

**3. No learning from data required**
Unlike neural networks, Symbolic AI does not need thousands of examples to learn. People write the rules directly.

### How is this different from a normal program?

In Chapter 2 you saw programs that follow steps written by a programmer. A normal program often hides its knowledge inside code, for example a long chain of `if / else` lines. In Symbolic AI the knowledge is kept **separate** as a list of facts and rules (the knowledge base), and a general **reasoning engine** applies them. Two practical differences:

- **Changing the knowledge is easy.** To teach the system something new you add a rule. You do not rewrite the program.
- **Chaining happens automatically.** A conclusion from one rule can become a condition for another rule. A plain `if / else` program only does that if the programmer wrote that link in by hand.

Chapter 4 explains rules and chaining in detail, with a small Python engine you can run.

### Where is Symbolic AI used?

> The rules below are **simplified illustrations written for this chapter**. The numbers are made up. They are not real MYCIN rules, real tax rules or real game code.

**Medical diagnosis systems.** Early expert systems such as MYCIN (1970s) helped doctors choose treatments for bacterial infections. A rule in this style might look like:

```
IF the infection is meningitis AND the patient is immunocompromised
THEN suggest treatment X
```

**Tax preparation software.** Tax programs use rules based on tax laws:

```
IF income is below the limit AND age is over 65
THEN use the higher standard deduction
```

**Configuration systems.** When you customize a car online (choose engine, colour, features), a rule-based system checks your choices:

```
IF engine = "electric" THEN battery = "required"
IF colour = "metallic" THEN add a surcharge
```

**Game AI.** Classic video game characters often use simple rules:

```
IF player is visible AND health > 50% THEN attack
IF health < 20% THEN retreat
```

Chapters 5 and 7 look at expert systems and real-life uses in more detail.

### Symbolic AI vs Connectionist AI: a concrete example

Figure 3.1 shows the two approaches side by side. Let's compare how they handle the same task: **identifying spam emails**.

![Figure 3.1: Symbolic AI starts from rules that people write; Connectionist AI starts from many labelled examples and learns patterns.](../assets/ch03-symbolic-vs-connectionist.png)

*Figure 3.1: Symbolic AI starts from facts and rules written by people, and can show the chain of rules behind its answer. Connectionist AI starts from many labelled examples and learns patterns, and its answer is often hard to explain.*

**Symbolic AI approach.** You write explicit rules based on what you know about spam:

```
IF email contains "FREE MONEY" THEN mark as spam
IF sender is unknown AND has attachments THEN mark as suspicious
IF email has more than 5 exclamation marks THEN mark as spam
```

- **Advantage:** You can explain why an email was marked as spam ("it contained 'FREE MONEY'").
- **Limitation:** Spammers can bypass your rules by writing "FR33 M0NEY" instead.

**Connectionist AI approach.** You give a neural network many emails labelled "spam" or "not spam". The network learns patterns you might not even notice, such as certain word combinations or writing styles.

- **Advantage:** It can catch new types of spam you never thought of.
- **Limitation:** It is often hard to explain why it marked an email as spam. The knowledge is stored as numbers, not as readable rules.

### Why study Symbolic AI in 2026?

You might wonder: "Neural networks are everywhere now (chatbots, image generators). Why learn this older approach?"

**Answer 1: Hybrid systems exist.** Some systems combine both approaches. For example, one part might use a neural network to recognise patterns in images, and another part might use rules to check a decision.

**Answer 2: Some problems need clear rules.** For tasks such as tax calculation or safety-critical checks, people want to know why the system gave an answer. Rules make that possible. Chapter 6 discusses strengths and limits in more depth.

**Answer 3: It teaches you to think clearly.** Writing rules forces you to be precise about your knowledge.

## Worked example: A simple expert system

Let's build a tiny system that recommends what to wear based on weather conditions. We use the same **rounds** method as Chapter 4: in each round we check every rule against the facts known at the **start** of that round. Any new facts are added at the end of the round.

**Rules:**

| Rule | IF | THEN |
| --- | --- | --- |
| R1 | temperature is below 10°C | wear a coat |
| R2 | it is raining | take an umbrella |
| R3 | temperature is above 25°C AND it is sunny | wear sunglasses |
| R4 | wear a coat AND it is raining | wear a waterproof coat |

**Scenario.** Today's starting facts: "temperature is below 10°C" (it is 8°C), "it is raining".

**Reasoning process:**

| Round | Facts known at the start | Rules that fire | New facts |
| --- | --- | --- | --- |
| 1 | temperature is below 10°C, it is raining | R1, R2 | wear a coat, take an umbrella |
| 2 | temperature is below 10°C, it is raining, wear a coat, take an umbrella | R4 | wear a waterproof coat |
| 3 | all of the above plus wear a waterproof coat | none | none, so we stop |

**Final recommendation:** wear a waterproof coat, take an umbrella (and the coat from R1 is covered by the waterproof one).

Notice that R4 could not fire in Round 1, because "wear a coat" was not yet a fact. It fired in Round 2, after R1 added that fact. This is called **chaining**: one rule's conclusion becomes another rule's condition. You will practise it more in Chapter 4.

## Try it yourself (activity)

**Exercise 1 (think first).** You are building a Symbolic AI system to recommend books. Write three if-then rules using these facts: "likes mystery", "likes short books", "has read author before", "prefers happy endings".
*Hint: each rule has the form IF (one or more facts, joined with AND) THEN (a recommendation).*

**Exercise 2 (compare).** For the spam detection example above, give one situation where Symbolic AI would be better than Connectionist AI, and one situation where Connectionist AI would be better.
*Hint: think about who needs an explanation, and about spammers who invent new tricks.*

**Exercise 3 (trace).** Using the weather system above, what would the system recommend if the starting facts are "temperature is above 25°C" (it is 28°C) and "it is sunny"? Show which rules fire in which round.
*Hint: in each round, check R1 to R4 one by one against the facts known at the start of the round.*

**Exercise 4 (reflect).** Think of a decision you made today (what to eat, what to wear, which route to take). Write down two or three rules that could describe your reasoning.
*Hint: start with one fact you knew, such as "I was late", and ask what you did because of it.*

## Answers

**Exercise 1.** Sample answer:
- R1: IF likes mystery AND has read author before THEN recommend a new book by that author
- R2: IF likes short books AND prefers happy endings THEN recommend a short comedy novel
- R3: IF likes mystery AND likes short books THEN recommend a short detective novel

Other correct answers are possible. Check that each rule uses only the given facts and has an IF part and a THEN part.

**Exercise 2.**
- **Symbolic AI better:** when you must explain to a user why their email was marked as spam (for example, the user complains or a rule requires an explanation).
- **Connectionist AI better:** when spammers keep inventing new tricks that your rules do not cover yet. The neural network might catch patterns you have not thought of.

**Exercise 3.**
- Round 1: facts at the start are "temperature is above 25°C" and "it is sunny". R3 fires, giving "wear sunglasses". R1 does not fire (28°C is not below 10°C). R2 does not fire ("it is raining" is not a fact). R4 does not fire ("wear a coat" is not a fact).
- Round 2: no rule has new matching conditions, so nothing fires and we stop.
- Final recommendation: wear sunglasses.

**Exercise 4.** Answers will vary. Example, "What to eat for breakfast":
- R1: IF I am very hungry AND I have time THEN eat a full breakfast
- R2: IF I am in a hurry THEN eat something quick (cereal, toast)
- R3: IF I ate a late dinner last night THEN skip breakfast

## Check your understanding

1. **True or false:** Symbolic AI learns from data like neural networks do. **False.** Symbolic AI uses rules that humans provide. It does not learn automatically from data.

2. **True or false:** A Symbolic AI system can show the chain of rules that led to a conclusion. **True.** That is why it is called transparent.

3. **Which is NOT a characteristic of Symbolic AI?** (a) Uses if-then rules (b) Requires large datasets to learn (c) Knowledge is readable by people (d) Can reason by following rules. **(b)**

4. **In your own words:** What is the main difference between Symbolic AI and Connectionist AI? _Sample answer: Symbolic AI uses facts and rules that people write and can read; Connectionist AI uses neural networks that learn patterns from data but are often hard to explain._

5. **Give one real-world use** where Symbolic AI would be preferred over Connectionist AI. _Sample answer: a system that checks tax rules, where the user needs to see which rule gave the result._

## Common beginner questions

**Is Symbolic AI "better" than Connectionist AI?**
Neither is universally better. They are different tools for different jobs. Symbolic AI works well when you need transparency and can write clear rules. Connectionist AI works well for pattern recognition tasks such as images or speech.

**Do I need to know programming to understand Symbolic AI?**
No. The concepts (symbols, facts, rules, reasoning) are about knowledge and logic, not code. Seeing code can help, and Chapter 4 includes a small example.

**Can Symbolic AI handle uncertainty?**
Basic Symbolic AI works with true or false facts. Real situations often involve uncertainty ("probably raining"). There are extensions for this, but they are beyond this module.

**Why is it called "Good Old-Fashioned AI" (GOFAI)?**
The term was introduced to separate the traditional Symbolic AI approach from newer approaches such as neural networks. Some people use it affectionately, others to suggest it is outdated. Both approaches are still used today.

**What if my rules contradict each other?**
For example:
- R1: IF it is sunny THEN go to the park
- R2: IF temperature is above 35°C THEN stay indoors

If it is sunny AND 38°C, both rules apply but give opposite advice. Real systems need a way to choose, called **conflict resolution**. Chapter 6 mentions this as a limit of rule-based systems.

## Summary

- Symbolic AI stores knowledge as **symbols** (readable text) in a **knowledge base** of **facts** and **rules**.
- It **reasons** by applying rules to known facts to derive new facts, round by round.
- Unlike a normal program, the knowledge is kept separate from the engine, so it is easy to change and to explain.
- Main strengths: **transparency** and **explainability**.
- Main limitation: people must write the rules, and the system does not learn from data by itself.
- Connectionist AI is the other main approach: it learns patterns from data but is often hard to explain.

## What next

Chapter 4 (If-Then Rules and Reasoning) takes the rules and the rounds method used here and shows them in more depth, with a small Python rule engine and a penguin example you can trace yourself.

## References

1. Russell, S. and Norvig, P. *Artificial Intelligence: A Modern Approach*, 4th edition, Pearson. Chapter 1 gives an overview of different AI approaches.

2. "Symbolic artificial intelligence", Wikipedia. <https://en.wikipedia.org/wiki/Symbolic_artificial_intelligence>. Used to check the definition of Symbolic AI and the term GOFAI.

3. "Expert system", Wikipedia. <https://en.wikipedia.org/wiki/Expert_system>. Used to check the background on MYCIN and expert systems.

The examples and explanations in this chapter were written for this module. The rule examples (medical, tax, configuration, game and spam) are simplified illustrations, not real rules from any system.
