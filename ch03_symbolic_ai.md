# Chapter 1: What is Symbolic AI?

| Field | Value |
| --- | --- |
| Module | Software & Symbolic AI |
| Owner | Odilbek |
| Status | Draft |
| Last reviewed by | _not yet reviewed_ |

## Who this chapter is for

A complete beginner who has never studied AI before. You do not need any programming experience. This chapter gives you the big picture before you dive into the details in later chapters.

## Learning objectives

After this chapter, a learner can:

1. Explain what Symbolic AI is in one or two sentences.
2. Give at least two real-world examples where Symbolic AI is used.
3. Distinguish Symbolic AI from Connectionist AI (neural networks) with a concrete example.
4. Explain one strength and one limitation of Symbolic AI.

## Key terms

| Term | Plain-language definition |
| --- | --- |
| Artificial Intelligence (AI) | Computer systems that can perform tasks that normally require human intelligence, such as reasoning, learning, and decision-making. |
| Symbolic AI | An approach to AI that represents knowledge as symbols (words, concepts) and rules, and uses logical reasoning to solve problems. Also called "Good Old-Fashioned AI" (GOFAI). |
| Connectionist AI | An approach to AI inspired by the human brain, using neural networks that learn patterns from data. Also called "deep learning" or "machine learning". |
| Knowledge representation | How knowledge is stored and organized in a computer system so it can be used for reasoning. |
| Reasoning | The process of drawing conclusions from known facts using logic or rules. |
| Expert system | A computer system that uses Symbolic AI to mimic the decision-making ability of a human expert (e.g., medical diagnosis). |
| Transparency | The ability to understand and explain how a system reached its conclusion. Symbolic AI is transparent; neural networks are often not. |

## Explanation

### What is AI, anyway?

Artificial Intelligence (AI) is a broad field with many different approaches. Think of it like transportation: you can travel by car, bicycle, train, or airplane. They all get you from A to B, but they work in different ways and are better for different situations.

Similarly, there are two main approaches to AI:

**1. Symbolic AI (the "thinking" approach)**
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

For example, consider this knowledge about animals:

```
IF an animal has feathers THEN it is a bird
IF an animal is a bird AND cannot fly THEN it might be a penguin
```

These are **if-then rules** that a computer can follow. The symbols ("feathers", "bird", "penguin") are just text that humans can read. The computer doesn't "understand" what a bird is—it just matches symbols according to the rules.

This approach has three key features:

**1. Transparency**
You can trace exactly how the system reached a conclusion. If it says "this is a penguin", you can follow the chain of rules: "has feathers → is a bird → cannot fly and swims → is a penguin".

**2. Explainability**
The system can explain its reasoning in human language: "I concluded it's a penguin because it has feathers (so it's a bird), it cannot fly, and it swims."

**3. No learning required**
Unlike neural networks, Symbolic AI doesn't need thousands of examples to learn. You just tell it the rules directly.

### Where is Symbolic AI used?

**Medical diagnosis systems**
Early expert systems like MYCIN (1970s) could diagnose bacterial infections as well as human doctors. The rules looked like:

```
IF the infection is meningitis AND the patient is immunocompromised 
THEN suggest treatment X
```

**Tax preparation software**
Programs like TurboTax use rules based on tax laws:

```
IF income < $12,000 AND age > 65 
THEN standard deduction = $14,000
```

**Configuration systems**
When you customize a car online (choose engine, color, features), a rule-based system checks:

```
IF engine = "electric" THEN battery = "required"
IF color = "metallic" THEN surcharge = "$500"
```

**Game AI**
Classic video game characters often use simple rules:

```
IF player is visible AND health > 50% THEN attack
IF health < 20% THEN retreat
```

### Symbolic AI vs Connectionist AI: A concrete example

Let's compare how the two approaches would handle the same task: **identifying spam emails**.

**Symbolic AI approach:**
You write explicit rules based on what you know about spam:

```
IF email contains "FREE MONEY" THEN mark as spam
IF sender is unknown AND has attachments THEN mark as suspicious
IF email has > 5 exclamation marks THEN mark as spam
```

✅ **Advantage:** You can explain why an email was marked as spam ("it contained 'FREE MONEY'").

❌ **Limitation:** Spammers can bypass your rules by writing "FR33 M0NEY" instead.

**Connectionist AI approach:**
You feed a neural network 100,000 emails labeled "spam" or "not spam". The network learns patterns you might not even notice:

- Certain word combinations
- Writing styles
- Time of day sent
- Network patterns

✅ **Advantage:** Can catch new types of spam you never thought of.

❌ **Limitation:** Cannot explain why it marked an email as spam. It just "feels" like spam based on patterns.

### Why study Symbolic AI in 2026?

You might wonder: "Neural networks are everywhere now (ChatGPT, image generators). Why learn this old approach?"

**Answer 1: Hybrid systems are the future**
Modern AI often combines both approaches. For example, a medical AI might:
- Use neural networks to analyze X-ray images (pattern recognition)
- Use Symbolic AI to check drug interactions (rule-based reasoning)

**Answer 2: Some problems need rules**
For tasks like tax calculation, legal reasoning, or safety-critical systems, you **need** transparency and explainability. You cannot accept "the neural network said so" as an explanation.

**Answer 3: It teaches you to think clearly**
Writing rules forces you to be precise about your knowledge. This skill is valuable even if you later work with neural networks.

## Worked example: A simple expert system

Let's build a tiny system that recommends what to wear based on weather conditions.

**Rules:**

| Rule | If | Then |
| --- | --- | --- |
| R1 | temperature < 10°C | wear a coat |
| R2 | raining = true | take an umbrella |
| R3 | temperature > 25°C AND sunny = true | wear sunglasses |
| R4 | wear a coat AND raining = true | wear waterproof coat |

**Scenario:** Today's conditions: temperature = 8°C, raining = true, sunny = false

**Reasoning process:**

| Step | Facts known | Rule that fires | New fact |
| --- | --- | --- | --- |
| Start | temperature = 8°C, raining = true, sunny = false | — | — |
| 1 | temperature < 10°C is true | R1 | wear a coat |
| 2 | raining = true | R2 | take an umbrella |
| 3 | wear a coat AND raining = true | R4 | wear waterproof coat |

**Final recommendation:** wear waterproof coat, take an umbrella

Notice how R4 could only fire **after** R1 added "wear a coat" to the facts. This is called **chaining**: one rule's conclusion becomes another rule's condition.

## Try it yourself (activity)

**Exercise 1 (think first).** You are building a Symbolic AI system to recommend books. Write three if-then rules using these facts: "likes mystery", "likes short books", "has read author before", "prefers happy endings".

**Exercise 2 (compare).** For the spam detection example above, list one situation where Symbolic AI would be better than Connectionist AI, and one situation where Connectionist AI would be better.

**Exercise 3 (trace).** Using the weather recommendation system above, what would the system recommend if: temperature = 28°C, raining = false, sunny = true? Show which rules fire in which order.

**Exercise 4 (reflect).** Think of a decision you made today (what to eat, what to wear, which route to take). Write down two or three rules that could describe your reasoning.

## Answers

**Exercise 1.** Sample answer:
- R1: IF likes mystery AND has read author before THEN recommend new book by that author
- R2: IF likes short books AND prefers happy endings THEN recommend short comedy novel
- R3: IF likes mystery AND NOT likes short books THEN recommend long detective novel

**Exercise 2.** 
- **Symbolic AI better:** When you need to explain to a user why their email was marked as spam (legal requirement, or user complains).
- **Connectionist AI better:** When spammers constantly invent new tricks that your rules don't cover yet. The neural network might catch patterns you haven't thought of.

**Exercise 3.** 
- Start: temperature = 28°C, raining = false, sunny = true
- Step 1: temperature > 25°C AND sunny = true → R3 fires → wear sunglasses
- Final: wear sunglasses (R1 doesn't fire because 28°C is not < 10°C; R2 doesn't fire because raining = false; R4 doesn't fire because "wear a coat" is not a fact)

**Exercise 4.** Answers will vary. Example: "What to eat for breakfast"
- R1: IF hungry = very AND time < 10am THEN eat a full breakfast
- R2: IF in a hurry THEN eat something quick (cereal, toast)
- R3: IF ate late dinner last night THEN skip breakfast

## Check your understanding

1. **True or false:** Symbolic AI learns from data like neural networks do. **False.** Symbolic AI uses rules that humans provide; it doesn't learn automatically from data.

2. **True or false:** A Symbolic AI system can explain why it reached a conclusion. **True.** You can trace the chain of rules that led to the conclusion.

3. **Which is NOT a characteristic of Symbolic AI?** (a) Uses if-then rules (b) Requires large datasets to learn (c) Knowledge is transparent and readable (d) Can reason logically. **(b)**

4. **In your own words:** What is the main difference between Symbolic AI and Connectionist AI? _Sample answer: Symbolic AI uses explicit rules and symbols that humans can read and understand; Connectionist AI uses neural networks that learn patterns from data but often cannot explain their reasoning._

5. **Give one real-world example** where Symbolic AI would be preferred over Connectionist AI. _Sample answer: Medical diagnosis systems where doctors need to understand why the AI made a recommendation before treating a patient._

## Common beginner questions

**Is Symbolic AI "better" than Connectionist AI?**
Neither is universally better. They are different tools for different jobs. Symbolic AI excels when you need transparency and can write clear rules. Connectionist AI excels at pattern recognition tasks like image or speech recognition.

**Do I need to know programming to understand Symbolic AI?**
No. The concepts (symbols, rules, reasoning) are about knowledge and logic, not code. However, seeing the code can help you understand how it works in practice (see Chapter 4 for examples).

**Can Symbolic AI handle uncertainty?**
Basic Symbolic AI works with true/false facts. Real-world situations often involve uncertainty ("probably raining", "70% chance"). Advanced Symbolic AI systems use techniques like fuzzy logic or probabilistic reasoning, but that's beyond this module.

**Why is it called "Good Old-Fashioned AI" (GOFAI)?**
This term was coined in the 1980s to distinguish the traditional Symbolic AI approach (dominant from 1950s-1980s) from newer approaches like neural networks. Some people use it affectionately; others use it critically to suggest it's outdated. Both approaches are still used today.

**What if my rules contradict each other?**
Good question! For example:
- R1: IF sunny THEN go to the park
- R2: IF temperature > 35°C THEN stay indoors

If it's sunny AND 38°C, both rules apply but give opposite advice. Real systems need **conflict resolution** strategies (e.g., "more specific rules win", or "newer rules override older ones"). This is an advanced topic.

## Summary

- Symbolic AI represents knowledge as **symbols** (readable text) and **rules** (if-then statements).
- It **reasons** by applying rules to known facts to derive new conclusions.
- Main advantages: **transparency** (you can see how it works) and **explainability** (it can justify its conclusions).
- Main limitation: requires humans to write the rules; doesn't learn automatically from data.
- Best used for problems with clear, logical rules (expert systems, configuration, diagnosis).
- Often combined with Connectionist AI in modern hybrid systems.
- Understanding Symbolic AI teaches you to think clearly about knowledge and reasoning.

## References

1. Russell, S. and Norvig, P. *Artificial Intelligence: A Modern Approach*, 4th edition, Pearson. Chapter 1 gives an overview of different AI approaches, including Symbolic AI and neural networks. See pages 1-15 for the historical context.

2. "Symbolic AI", Wikipedia. <https://en.wikipedia.org/wiki/Symbolic_artificial_intelligence>. Used to verify the definition and historical timeline (1950s-1980s dominance). Our examples and explanations are original.

3. "Expert system", Wikipedia. <https://en.wikipedia.org/wiki/Expert_system>. Used for real-world examples like MYCIN and tax preparation systems.

4. Lecture slides from Week 1: "Introduction to AI Approaches". Used for the comparison table between Symbolic and Connectionist AI.

5. Team discussion notes from October 22, 2026 meeting, where we decided to structure the module starting with a big-picture overview before diving into technical details.
