# Chapter 6: Strengths, Limits and What Comes Next

| Field | Value |
| --- | --- |
| Module | Software & Symbolic AI |
| Owner | Arna (@arnabukenova) |
| Version | V3.0 |
| Status | Reviewed |
| Last reviewed by | Meiji (@MeijiKJ), 2026-11-28, on the V3.0 version |

## Who this chapter is for

A complete beginner. It helps to have read Chapters 3, 4 and 5 first, but the main ideas are recalled below. You do not need to know how to program. The short Python programs are optional to run: you need Python 3.6 or newer (a terminal, or any free online Python 3 editor), and every part of the code is explained in plain words.

The question this chapter answers is: **if rule-based AI works and can explain itself, why is not all of AI built this way?**

Think of a very careful but very literal assistant. Give it a rule and it follows the rule perfectly, every time, and it can tell you exactly which rule it used. But if something happens that no rule covers, it does not know what to do. This chapter is about that trade-off.

## Learning objectives

After this chapter, a learner can:

1. Name three strengths of Symbolic AI (it can explain itself, it needs no training data, it is easy to correct) and show each one in a small example.
2. Explain four limits: brittleness, the knowledge acquisition bottleneck, combinatorial explosion, and the lack of learning and understanding.
3. Predict what a small rule program answers, and find the missing exception when it answers wrongly.
4. Compare Symbolic AI with machine learning for a given task and choose a suitable approach.
5. Describe the idea of a hybrid (neurosymbolic) system and design a simple one on paper.

**Suggested route:** read the Explanation, then do Exercises 1 to 5 as you meet each section (Exercise 1 after "Strengths", 2 and 3 after "Limits", 4 after "Side by side", 5 after "Combining both"), then check the Answers.

## Key terms

| Term | Plain-language definition |
| --- | --- |
| Symbolic AI | AI that stores knowledge as symbols and rules, and reasons by following the rules. |
| Knowledge base | The collection of facts and rules the system holds. |
| Transparency | The ability to see and explain how a system reached its conclusion. Symbolic AI is usually transparent; neural networks are often hard to explain. |
| Explanation | A record of which rules fired and which facts they used, so a person can see why the system gave its answer. |
| Brittle | Works well on the cases its rules cover, but fails badly, or in surprising ways, outside them. |
| Knowledge acquisition bottleneck | The slow and costly job of getting knowledge out of human experts and writing it as rules. |
| Combinatorial explosion | The number of cases grows extremely fast as you add questions. With n yes/no questions there are 2ⁿ cases. |
| Closed-world assumption | Treating anything the system has not been told as false (or as "not the case"). |
| Machine learning | AI that finds patterns in many examples instead of following rules written by people. |
| Neural network | A computer model, inspired by the brain, that learns patterns from many examples (Chapter 3). |
| Hybrid (neurosymbolic) AI | A system that combines a learning part (such as a neural network) with a symbolic part (rules). |

## Explanation

### Recap from earlier chapters

Chapter 3 introduced Symbolic AI: knowledge stored as symbols, facts and rules. Chapter 4 showed how rules are applied round by round (forward chaining). Chapter 5 showed how an expert system keeps its rules in a knowledge base and how an inference engine uses them, forward or backward. In this chapter we step back and ask what this approach does well, where it breaks, and how it can be combined with learning.

### Strengths of Symbolic AI

**Strength 1: it can explain itself.** Every conclusion comes from a chain of rules, so the chain can be shown. That is what we called an explanation in Chapter 5.

**Strength 2: it needs no training data.** The rules are written from human knowledge, so the system can work from day one, even in a field with very few examples (for example a rare machine fault).

**Strength 3: it is easy to correct and to check.** If a rule is wrong, you find it and edit it. Nothing has to be retrained. You can also test the rules against every case you care about, which matters when mistakes are costly (law, safety, finance).

#### Worked example 1: a ticket checker that explains itself

A cinema has two rules:

```
Rule 1: IF age is at most 25 AND the student card is valid  THEN eligible for the student price
Rule 2: IF eligible for the student price AND it is a weekday  THEN the ticket is half price
```

Here is the same policy as a short Python program. It is a plain function, not the rule engine from Chapter 7, but it follows the two rules and writes down its reasons.

```python
# A ticket checker that explains its answer.
# Rule 1: IF age is at most 25 AND the student card is valid THEN eligible for the student price
# Rule 2: IF eligible for the student price AND it is a weekday THEN the ticket is half price

def check_ticket(age, card_is_valid, is_weekday):
    explanation = []          # a list that collects the reasons, one sentence each
    eligible = False          # we do not know yet that the person is eligible

    # Rule 1
    if age <= 25 and card_is_valid:
        eligible = True
        explanation.append("Rule 1 fired: age " + str(age) + " is at most 25 and the card is valid, so the person is eligible.")
    else:
        explanation.append("Rule 1 did not fire: age is " + str(age) + " and the card is valid: " + str(card_is_valid) + ".")

    # Rule 2 (it can only fire if Rule 1 has made the person eligible)
    half_price = False
    if eligible and is_weekday:
        half_price = True
        explanation.append("Rule 2 fired: the person is eligible and it is a weekday, so the ticket is half price.")
    else:
        explanation.append("Rule 2 did not fire: it needs 'eligible' and 'weekday' to be both true.")

    return half_price, explanation

# Try three people
people = [("Mei", 20, True, True), ("Ben", 30, True, True), ("Carla", 22, True, False)]
for name, age, card, weekday in people:
    result, why = check_ticket(age, card, weekday)
    print(name + ": half price = " + str(result))
    for sentence in why:
        print("  " + sentence)
```

**How to run it.** Save the code in a file called `ticket.py` and run `python ticket.py` in a terminal, or paste it into any online Python 3 editor.

**What the code does, in plain words.**

- `def check_ticket(...)` makes a function: a named block of code that takes the person's age, whether the card is valid, and whether it is a weekday.
- `explanation = []` makes an empty list. Each time a rule fires or does not fire, one sentence is added with `append`. This list is the explanation.
- `if age <= 25 and card_is_valid:` is Rule 1. Both conditions must be true, just like AND in a rule.
- Rule 2 uses `eligible`, the new fact that Rule 1 may have made. This is a chain: one rule's conclusion is the next rule's condition.
- The last `for` loop tries three people and prints the answer and the reasons.

**Expected output**

```
Mei: half price = True
  Rule 1 fired: age 20 is at most 25 and the card is valid, so the person is eligible.
  Rule 2 fired: the person is eligible and it is a weekday, so the ticket is half price.
Ben: half price = False
  Rule 1 did not fire: age is 30 and the card is valid: True.
  Rule 2 did not fire: it needs 'eligible' and 'weekday' to be both true.
Carla: half price = False
  Rule 1 fired: age 22 is at most 25 and the card is valid, so the person is eligible.
  Rule 2 did not fire: it needs 'eligible' and 'weekday' to be both true.
```

All three strengths are visible here:

- **Explains itself.** Ben can be told exactly why he did not get the discount: Rule 1 did not fire because he is older than 25.
- **No training data.** The program uses no past tickets. It worked the moment the two rules were written.
- **Easy to correct.** If the cinema raises the age limit to 30, one number changes (`25` to `30`, in the rule and in the explanation text). Nothing is retrained, and Ben is eligible straight away.

**Try it yourself.** Exercise 1.

### Limits of Symbolic AI

A rule-based system is only as good as its rules. There are four main limits.

**Limit 1: it is brittle.** Inside the cases its rules cover, a rule-based system is excellent. Outside them it either gives no answer or a confidently wrong one. This is what Chapter 7 called brittle. It happens because the system only matches symbols. It has no idea what "bird" or "flies" mean.

#### Worked example 2: birds and flying

The rule is: **a bird flies, unless it is on the list of exceptions.** We tell the system four birds and one exception. First **predict** what each line will print, then run it.

```python
# Birds and flying.
# The rule: a bird flies unless it is on the list of exceptions.

birds = {"tweety", "pingu", "olly", "sam"}   # every animal we have told the system is a bird
exceptions = {"pingu"}                       # the birds we have told the system cannot fly

def flies(animal):
    return animal in birds and animal not in exceptions

for name in ["tweety", "pingu", "olly", "sam", "robin"]:
    print(name + " flies:", flies(name))
```

**What the code does, in plain words.**

- A **set** (`{...}`) is a collection that keeps each item once. `birds` is the list of animals we told the system are birds. `exceptions` is the list of birds we told it cannot fly (Pingu is a penguin).
- `animal in birds and animal not in exceptions` is the rule written as code: "is a bird AND is not an exception".
- The loop asks the question for five animals.

**Expected output**

```
tweety flies: True
pingu flies: False
olly flies: True
sam flies: True
robin flies: False
```

Compare with the real world:

| Animal | Program says | Real world | Why |
| --- | --- | --- | --- |
| tweety | True | True | A normal bird. Correct. |
| pingu | False | False | We listed the exception. Correct. |
| olly (an ostrich) | True | False | Wrong: we never told the system ostriches cannot fly. |
| sam (a sparrow with a broken wing) | True | False | Wrong: the system does not know about the injury. |
| robin | False | True | Wrong: robin is not in `birds` at all, so the system treats it as "not a bird". |

Two ideas are hidden in this table.

- The system treated everything it was **not told** as "not the case". That is the **closed-world assumption**. For `robin` it means "not in my facts", not "false in the real world". The program says `False` when it should really say "I do not know".
- Every new exception needs a new line in the program. The list of exceptions never ends (a bird with oil on its wings, a bird in a very small cage, and so on). This is why brittleness is hard to cure.

The fix for olly and sam is easy: add them to `exceptions`. But the fix for the *next* surprise is again a new human edit.

**Try it yourself.** Exercise 2.

**Limit 2: the knowledge acquisition bottleneck.** Rules must come from human experts, and experts are busy, sometimes disagree, and often cannot say exactly why they know something. Turning expertise into rules is slow and expensive. Chapter 7 gives two real cases: MYCIN needed its rules written by hand with doctors, and XCON's large rule set became hard to keep correct as products changed. Adding more rules is not always the cure: more rules can also **conflict** with each other and are harder to check (Chapter 7, Exercise 3).

**Limit 3: combinatorial explosion.** If a decision depends on n yes/no questions, there are 2ⁿ possible situations. Writing a separate rule for every situation quickly becomes impossible. Search problems (Chapter 5) have the same issue: the number of possible paths grows much faster than a computer can check.

#### Worked example 3: how fast does 2ⁿ grow?

```python
# How fast does the number of situations grow?
for n in [5, 10, 20, 30]:
    print(n, "yes/no questions ->", 2 ** n, "situations")
```

`2 ** n` means "2 multiplied by itself n times". The loop does this for four values of n.

**Expected output**

```
5 yes/no questions -> 32 situations
10 yes/no questions -> 1024 situations
20 yes/no questions -> 1048576 situations
30 yes/no questions -> 1073741824 situations
```

Going from 5 questions to 30 does not make the problem 6 times bigger, it makes it over 33 million times bigger. Good designers use general rules that ignore irrelevant questions instead of one rule per situation, but real problems still grow very large.

**Try it yourself.** Exercise 3.

**Limit 4: no learning, no understanding, and little common sense.**

- **No learning.** A rule-based system does not improve from experience. Someone has to rewrite it. It also cannot recognise a face or a spoken word from raw pixels or sound, because nobody can write down the rules for that.
- **No understanding.** It matches symbols. It does not know what the symbols mean (Chapter 7, rule-based chatbots).
- **Common sense is huge.** People know thousands of everyday facts ("water is wet", "you cannot walk through a closed door"). The Cyc project has spent many years trying to write such knowledge as rules by hand (Lenat, 1995), which shows how large the task is.
- **Vague situations** ("a bit tall", "probably flu") are awkward for strict true/false rules.

### Symbolic AI and machine learning, side by side

Machine learning (ML) finds patterns in many examples instead of using hand-written rules. Neural networks are the best-known kind (Chapter 3).

| | Symbolic AI (rules) | Machine learning |
| --- | --- | --- |
| Where does the knowledge come from? | Written by people | Learned from data |
| Needs lots of data? | No | Usually yes |
| Can it explain a decision? | Yes, by the rule chain | Often hard |
| Handles images, speech, noisy input? | Poorly | Well |
| Behaviour outside its knowledge | Fails or says nothing | Guesses from similar examples, and may be wrong |
| Fixing an error | Edit the rule | Retrain, or collect better data |

Neither is "better" overall. They are good at different things.

**Try it yourself.** Exercise 4.

### What comes next: combining both

Researchers and engineers increasingly combine the two ideas. This is called hybrid or neurosymbolic AI (Garcez and Lamb, 2023; Kautz, 2022). A common pattern has two parts:

1. A **neural network** handles perception: it turns an image or a sound into symbols such as "leaf is yellow".
2. A **symbolic part** handles reasoning: it applies rules to those symbols and produces an explanation that a person can check.

![Diagram of a hybrid plant-care system. A photo of a leaf goes into a neural network (perception, learned from examples), which outputs symbols: leaf is yellow and leaf has spots. These symbols and the fact from the owner that the soil is dry go into the rules (reasoning, written by people), which output advice and an explanation: water the plant and remove the spotted leaves, because rules R1 and R2 fired.](../assets/ch06-hybrid-plant-care.png)

_Figure 6.1. A hybrid plant-care system. Blue boxes are inputs, yellow ovals are the two parts of the system, green boxes are outputs. The neural network needs examples to learn; the rules need expert knowledge._

**A real example.** AlphaGeometry (Trinh et al., 2024) combines a language model that suggests ideas with a symbolic engine that checks every logical step, to solve olympiad-level geometry problems. The symbolic part keeps each step of the proof checkable.

#### Worked example 4: the plant-care system as code

In a real system the neural network would be trained on thousands of leaf photos. Here we **pretend** it has already run, and we write its output by hand, so that you can see how its symbols feed the rules.

```python
# A tiny hybrid system. Step 1 is pretend perception, step 2 is real rules.

# Step 1: pretend that a neural network has already looked at the photo.
# A real one would be trained on thousands of leaf photos. Here we simply write its output.
from_photo = {"leaf is yellow", "leaf has spots"}

# Step 2: the facts from the photo plus a fact from the plant's owner
facts = from_photo | {"soil is dry"}

# Rules written by people: (name, condition, advice)
rules = [
    ("R1", "soil is dry", "water the plant"),
    ("R2", "leaf has spots", "remove the spotted leaves"),
]

for name, condition, advice in rules:
    if condition in facts:
        print(name + " fired because '" + condition + "' is a fact -> " + advice)
```

**What the code does, in plain words.**

- `from_photo` stands in for the neural network's output: two symbols.
- `facts = from_photo | {"soil is dry"}` joins two sets. The `|` means "all items of both".
- `rules` is a list of three-part rules: a name, a condition and the advice.
- The loop checks each rule against the facts and prints which rules fired and why. This printed line is the explanation.

**Expected output**

```
R1 fired because 'soil is dry' is a fact -> water the plant
R2 fired because 'leaf has spots' is a fact -> remove the spotted leaves
```

The split of jobs is the point. The learning part is good at the thing rules cannot do (see a leaf in a photo). The rule part is good at what learning does badly (give a clear, checkable reason).

**Try it yourself.** Exercise 5.

## Level-up: hand-made rules versus learning from data

The other big family of AI does not use hand-written rules. A **neural network** (a kind of machine learning) learns patterns from many examples. The section "Symbolic AI and machine learning, side by side" compared the two. Here is the same comparison as one table, followed by an experiment you can run yourself.

| Question | Symbolic AI (rules) | Machine learning (networks) |
| --- | --- | --- |
| Where does the knowledge come from? | A person writes it as facts and rules | The system finds patterns in lots of example data |
| Can it explain a decision? | Yes: it can show which rules fired | Usually hard to explain |
| What if there is no data? | Still works: experts can write rules | Struggles: needs many examples |
| What if the input is messy (photos, speech)? | Brittle: exact symbols needed | Often much better |
| Typical weakness | Gaps and the knowledge-acquisition bottleneck | Mistakes with no clear reason; needs data and computing power |

**Hybrid (neurosymbolic) AI** joins them: a network perceives (reads the scan, hears the words) and rules reason and explain. The plant-care example above shows this pattern.

### The experiment: a circle inside a ring

The TensorFlow Playground (`playground.tensorflow.org`, free, runs in the browser, from Google) lets you train a tiny neural network and watch it learn. Use the dataset with a circle of one colour inside a ring of the other. A straight line cannot separate the two colours, because a circle needs a curved boundary. Two ways to solve the problem:

1. **A person adds a helpful feature (like a hand-written rule).** Switch on the extra features X₁² and X₂². Their sum is the squared distance from the middle, which is exactly what "inside the circle" depends on. The loss falls close to 0 quickly because a person supplied the key idea.
2. **The network learns it by itself.** Switch the squares off and add one hidden layer with 4 neurons. The network usually finds the circle, but it needs some training steps, and the result can differ from run to run because training starts with random numbers.

The first way is easy to explain but needs the right idea. The second needs less human effort but needs training and is harder to explain. A hybrid keeps the best of both.

### Activity 6.4: Hand-made rules versus learning (level-up)

| Part | What to do |
| --- | --- |
| Goal | See one problem solved two ways: by a human adding a helpful feature, and by a network learning on its own. |
| Preparation | Read this section. Open the Playground (no account). Without internet, read the Feedback and compare the two approaches. |
| Task | 1. Choose the circle dataset with features X₁ and X₂ only and no hidden layers. Predict: can one straight line separate the two colours? 2. Press Play for about a minute and watch the test loss. 3. Switch on X₁² and X₂² and press Play again. 4. Switch them off, add one hidden layer with 4 neurons and press Play. 5. Compare in two sentences which approach needed a person's idea and which needed training time. |
| Observation | A table: setting (features / hidden layers), test loss after about a minute, did it separate the circle? |
| Reflection | Which setting is closest to Symbolic AI? Which is closest to machine learning? What did each cost (human effort, or training time)? |
| Feedback | No: a straight line cannot enclose a circle. With only X₁ and X₂ and no hidden layer the loss stays high. With X₁² and X₂² added it falls close to 0 quickly. With a hidden layer of 4 neurons the network usually learns the circle but needs training steps. Exact loss numbers vary, so compare trends, not numbers. |

## Try it yourself (activity)

**Exercise 1 (trace the explanation).** Use the two ticket rules from Worked example 1. Goal: practise reading a rule chain and writing the explanation a system would give. Preparation: pen and paper.

- (a) Dan is 25, has a valid card, and it is a weekday. What does the system answer?
- (b) Eve is 19, her card has expired, and it is a weekday. What does it answer? Write the explanation in one or two sentences.
- (c) Gus is 40, has a valid card, and it is Sunday. Which rules fire?
- (d) The cinema changes Rule 1 to "age is at most 30". Who in Worked example 1 (Mei, Ben, Carla) now gets half price on a weekday?
- Observation: for each case, note which rule stops it and which condition fails.
- Reflection: could a system that only prints "no discount" tell Eve what to change? Why does the rule chain help?

**Exercise 2 (predict and find the error).** Goal: predict what a rule base says and discover where its rules fail the real world. Preparation: save the program below as `land.py`. It says that a mammal lives on land unless it is on the exception list.

```python
mammals = {"dog", "cat", "cow", "whale", "dolphin"}   # animals we told the system are mammals
exceptions = {"whale"}                                # mammals we told the system do not live on land

def lives_on_land(animal):
    return animal in mammals and animal not in exceptions

for name in ["dog", "cat", "cow", "whale", "dolphin", "horse"]:
    print(name + " lives on land:", lives_on_land(name))
```

- (a) **Before running it**, write the six answers you expect. Then run it.
- (b) Which answers are wrong in the real world?
- (c) Change the program so that all six answers are correct. What did you have to change?
- Observation: mark which answers were right, which were wrong, and which were right only by luck.
- Reflection: (1) Why did the system say `True` for dolphin? (2) Why `False` for horse? (3) What would you have to do if a new animal (an otter, a bat) appeared?

**Exercise 3 (count the rules).** Goal: feel why "just write more rules" does not scale. Preparation: pen, paper, calculator.

A plant-care advisor asks six yes/no questions: Is the soil dry? Is the leaf yellow? Are there spots? Is it in direct sun? Is it indoors? Did you fertilise this month?

- (a) How many different situations are there?
- (b) If you wrote one rule per situation and each rule took 2 minutes, how long would it take?
- (c) Add 4 more yes/no questions. How many situations now, and how many times more is that?
- Observation: watch how the number changes when you add questions.
- Reflection: how could a designer reduce the number of rules? (Hint: do all situations really need their own rule?)

**Exercise 4 (choose the approach).** Goal: match a task to the approach that suits it and justify the choice. Preparation: pen and paper; work with a neighbour if possible.

For each task, choose **Symbolic**, **Machine learning** or **Both**, and give one reason.

- (a) Checking a tax form against fixed legal rules.
- (b) Recognising handwritten digits on envelopes.
- (c) Explaining to a customer why a visa application was refused.
- (d) Reading a photo of a leaf to decide which disease it shows, and then recommending a treatment.
- Observation: mark which tasks need an explanation, which need perception, and which need both.
- Reflection: did you and your neighbour disagree on any task? What decided it?

**Exercise 5 (design a hybrid, on paper).** Goal: split a problem into a "perception" part and a "reasoning" part. Preparation: paper and pen.

A school library robot must (1) recognise a book from a photo of its cover and (2) decide which shelf it goes to, and say why.

- Task: draw two boxes, **Neural part** and **Rule part**. Write what goes in and what comes out of each. Write two rules for the rule part.
- Observation: mark which box needs examples and which needs expert knowledge.
- Reflection: if the robot puts a book on the wrong shelf, which box would you check first, and why?

## Answers

**Exercise 1.**

- (a) Rule 1 fires (25 is at most 25 and the card is valid), so Dan is eligible. Rule 2 fires (eligible and weekday). Dan gets half price.
- (b) Rule 1 does not fire because the card is not valid, so Eve is not eligible and Rule 2 cannot fire. Explanation: "No discount: the student card is not valid."
- (c) Neither rule fires. Rule 1 fails because 40 is more than 25, so Rule 2 cannot fire. The fact that it is Sunday makes no difference.
- (d) Mei and Ben get half price on a weekday (20 and 30 are at most 30). Carla is eligible too, but it is the weekend in her case, so she does not get it.
- Reflection: no. The rule chain tells Eve exactly which condition to change (renew her card).

**Exercise 2.**

- (a) and (b) The program prints: dog `True`, cat `True`, cow `True`, whale `False`, dolphin `True`, horse `False`. The wrong ones are **dolphin** (`True`, but a dolphin does not live on land) and **horse** (`False`, but a horse does live on land). Dog, cat and cow are right, and whale is right only because we listed it.
- (c) Add `"dolphin"` to `exceptions` and add `"horse"` to `mammals`. The program then prints dog, cat, cow `True`, whale and dolphin `False`, horse `True`.
- Reflection: (1) We never told the system that a dolphin does not live on land, and it cannot guess. (2) `False` for horse means "I cannot show it from my facts", because horse is not in the knowledge base (closed-world assumption). It does not mean "false in the real world". (3) Every new animal needs a human to add a fact or an exception. That is why brittleness is hard to cure.

**Exercise 3.**

- (a) 2⁶ = 64 situations.
- (b) 64 × 2 = 128 minutes, about 2 hours 8 minutes.
- (c) 2¹⁰ = 1,024 situations, which is 16 times more. At 2 minutes each that is 2,048 minutes, about 34 hours.
- Reflection: use general rules that ignore irrelevant questions (for example "if the soil is dry, water", whatever the other answers are), and group similar cases.

**Exercise 4.** Other reasoned answers are acceptable if the reason matches what the task needs.

- (a) Symbolic: the rules are fixed and can be checked.
- (b) Machine learning: raw pixels, thousands of examples, and no simple rules.
- (c) Symbolic: a clear reason must be given, and the rule chain provides it.
- (d) Both: machine learning recognises the disease from the photo, and rules choose the treatment.

**Exercise 5.** Sample answer.

- Neural part: input = photo of the cover, output = the book's subject (for example "Biology") or "unknown". It needs examples (many cover photos).
- Rule part: input = subject and reading level, output = shelf and reason. It needs expert knowledge from the librarian. Sample rules: `IF subject is Biology AND level is beginner THEN shelf is A3` and `IF subject is unknown THEN shelf is "Ask the librarian"`.
- Reflection: first check what the neural part output. If it was correct, the rule that chose the shelf is wrong, and the explanation shows which rule fired. This is where the explanation helps.

## Check your understanding

1. True or false: a rule-based system can show which rules led to its conclusion. **True.** Every conclusion comes from a chain of rules, so the chain can be shown as an explanation.
2. True or false: if the bird program prints `robin flies: False`, it has proved that robins cannot fly. **False.** It only means "robin is not in my facts". The program treats anything it was not told as not the case (closed-world assumption), so a true real-world fact can still come out as `False`.
3. True or false: adding more rules always makes a rule-based system more reliable. **False.** More rules can conflict with each other and are harder to maintain and check, and they still do not cover situations nobody thought of.
4. Which is a typical strength of Symbolic AI? (a) It learns patterns from millions of photos. (b) It can explain a decision by showing the rule chain. (c) It works well on noisy sound recordings. (d) It improves by itself the more it is used. **(b).** (a), (c) and (d) describe machine learning.
5. A decision depends on 15 yes/no questions. How many situations are there? **2¹⁵ = 32,768.**
6. In a hybrid plant-care system, what is the most sensible job for the neural network? (a) Storing the shop's legal rules. (b) Turning a leaf photo into symbols such as "leaf is yellow". (c) Writing the explanation of a treatment rule. **(b).** Neural networks are good at perception. The rules and the explanation belong to the symbolic part.
7. In your own words: what is the "knowledge acquisition bottleneck"? _Sample answer: the rules have to come from human experts, who are busy and often cannot say exactly what they know, so turning expert knowledge into rules is slow and costly._
8. In your own words: why does a rule-based system "not understand" the symbols it uses? _Sample answer: it only matches symbols against rules. It does not know what "bird" or "flies" mean, so it cannot notice that an answer is silly unless a rule says so._

## Common beginner questions

**The program says `False` for robin. Does that mean a robin cannot fly?**
No. It means robin is not in the program's facts. The program cannot tell "false" from "not told". This is the closed-world assumption.

**Why not just write more rules?**
Each new rule helps with one more case, but real situations are almost endless (Limit 3), rules can conflict (Chapter 7), and someone has to keep checking them (Limit 2).

**Is machine learning better than rules?**
Not overall. Learning is better for images, speech and messy input. Rules are better when you need a clear, checkable reason or when you have no data. Many real systems use both.

**Is Symbolic AI outdated?**
No. Rules are still widely used inside business software and games (Chapter 7), and hybrid systems use them for reasoning.

**Do hybrid systems really exist?**
Yes. AlphaGeometry (Trinh et al., 2024) is a published example. Our plant-care program only imitates the idea: it writes the neural network's output by hand.

**Can a rule-based system learn from its mistakes?**
No. It changes only when a person edits its rules.

## Where this chapter is used

| Resource | Where |
| --- | --- |
| Study Guide | Unit 6 (Missions 6.1 and 6.2 find gaps and closed-world errors; Mission 6.3 is the TensorFlow Playground level-up, Activity 6.4 here) |
| Test Bank | Ch6-TF1 to Ch6-TF7, Ch6-MC1 to Ch6-MC6 and Ch6-OE1 to Ch6-OE2 (Test Bank Final V2.0) |
| Slides | The Chapter 6 deck |
| Video | No video of its own yet |

## Summary

- Strengths of Symbolic AI: it can explain itself, it needs no training data, and it is easy to correct and to check.
- Limits: it is brittle outside its rules, knowledge must be written by hand (the knowledge acquisition bottleneck), the number of rules can explode (2ⁿ), and it cannot learn from data or understand what its symbols mean.
- A rule base treats what it has not been told as not the case (closed-world assumption), so `False` can mean "not in my facts".
- Machine learning and Symbolic AI have different strengths: learning is good at perception, rules are good at checkable reasoning.
- Hybrid (neurosymbolic) AI combines a learned perception part with a symbolic reasoning part.
- Rules are written by people and can explain; networks learn from data and are hard to explain. A person can add a helpful feature by hand (X₁², X₂²) or a network can learn it, at the cost of training time.

## What next

Chapter 7 (Symbolic AI in Real Life) is the last chapter. It shows where rule-based systems are used today (MYCIN, loan rules, XCON, chatbots) and lets you see the strengths and limits from this chapter in real cases. To practise first, change the exceptions in the bird program, or invent a new rule for the ticket checker, and predict the output before you run it.

## References

1. Russell, S. and Norvig, P. *Artificial Intelligence: A Modern Approach*, 4th edition, Pearson. Companion website: <https://aima.cs.berkeley.edu/>. Used for: the general background on knowledge-based systems, their strengths and limits, and the contrast with learning.
2. Lenat, D. B. "CYC: A Large-Scale Investment in Knowledge Infrastructure", *Communications of the ACM*, 38(11), 1995. Used for: the Cyc project as an attempt to write common-sense knowledge by hand.
3. Garcez, A. d'A. and Lamb, L. C. "Neurosymbolic AI: The 3rd Wave", *Artificial Intelligence Review*, 56, 2023. Used for: the idea of combining neural networks with symbolic reasoning.
4. Kautz, H. "The Third AI Summer: AAAI Robert S. Engelmore Memorial Lecture", *AI Magazine*, 43(1), 2022. Used for: the history of symbolic and neural approaches and why they are being combined.
5. Trinh, T. H., Wu, Y., Le, Q. V., He, H. and Luong, T. "Solving olympiad geometry without human demonstrations", *Nature*, 625, 2024. Used for: AlphaGeometry as an example of a neural part together with a symbolic checking engine.
6. "Closed-world assumption", Wikipedia. <https://en.wikipedia.org/wiki/Closed-world_assumption>. Used to cross-check the definition (what is not known to be true is taken to be false). Our wording is our own.
7. Python Software Foundation. *The Python Tutorial*, sections "Sets" and "Defining Functions". <https://docs.python.org/3/tutorial/datastructures.html#sets> and <https://docs.python.org/3/tutorial/controlflow.html#defining-functions>. Used for: the set operations `in`, `not in` and `|`, and how functions work.

The ticket, bird, land-animal, plant-care and library-robot examples, the exercises and the code were written for this chapter, and the output shown was produced by running the code. The rules are simplified and invented for teaching. Historical details and the research examples are summarised from the sources above and are approximate. MYCIN and XCON are described in Chapter 7.
