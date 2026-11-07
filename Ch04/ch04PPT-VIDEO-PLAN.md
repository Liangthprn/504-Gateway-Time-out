# PPT Slide Plan & Storyboard: Chapter 4 (Stage 2)

| Field | Value |
| --- | --- |
| **Project Module** | Software & Symbolic AI |
| **Source Content** | `ch04-if-then-rules-and-reasoning.md` (V2.0) |
| **Deck File** | `504_Gateway_Time-out_Stage2_PPT_V1_Ch04.pptx` (inside the ZIP `504_Gateway_Time-out_Stage2_PPT_V1.zip`) |
| **Team** | 504 Gateway Time-out |
| **Chapter Owner** | Meiji (@MeijiKJ) |
| **Study Guide / Test Bank** | Unit 4 (Activities 4.1, 4.2); Ch4-TF1 to Ch4-OE2 |
| **Target Audience** | Complete beginners; large classroom; no programming background assumed |
| **Format** | 20 × 11.25 in widescreen, dark neon learning theme |
| **Total Slides** | 17 |
| **Estimated Run Time** | ~33 minutes live (sum of the slide timings in the notes) |
| **Status** | V1 for team review. This plan matches the 17-slide deck and replaces the earlier 14-slide plan. |

## Purpose of This Document

This plan maps the finished Chapter 4 deck, slide by slide: on-screen text and presenter notes as they appear in the file. The chapter has one job: teach the learner to **trace forward chaining round by round**. The penguin example runs through the whole deck.

**Readability rule:** the slides are 20 × 11.25 in, about 1.5 times a standard 13.33 × 7.5 in slide, so type is sized for that canvas: headings 48–56 pt, main teaching text 24–28 pt, code and table text 24 pt, small labels, footers and slide numbers smaller. The Visual lead checks the real deck at projection size, slide by slide; if text does not fit, split the slide or move detail to the notes. Do not shrink it.

---

## Deck at a Glance

| Section | Slides | Time | Purpose |
| --- | --- | --- | --- |
| **Open** | 1–2 | ~2.5 min | Title and the “it matches, it does not understand” idea (the penguin “?” is the hook) |
| **Core idea** | 3–5 | ~6 min | If-then rule, AND, knowledge base, forward chaining loop |
| **Worked example** | 6–9 | ~9.5 min | Penguin setup, round-by-round trace, why R2 waited |
| **Engine vs code** | 10 | ~2.5 min | Rule engine compared with ordinary if / else code |
| **Practice** | 11–14 | ~8 min | Umbrella trace, answer, the “remove one fact” trap, find the error |
| **Close** | 15–17 | ~4.5 min | Five quick checks, key terms, summary |

**Timing check:** the slide timings in the presenter notes add up to about 33 minutes.

---

## Scene Table

| # | On-screen title | Time |
| --- | --- | --- |
| 1 | CHAPTER 04  ·  BEGINNER TRACK | 0.5 min |
| 2 | It doesn't understand. It matches. | 2 min |
| 3 | A rule has two jobs. | 2 min |
| 4 | AND means every box must tick. | 2 min |
| 5 | Facts + rules = the knowledge base. | 2 min |
| 6 | Forward chaining, in one loop. | 2.5 min |
| 7 | The penguin example: load the rules. | 2 min |
| 8 | Round 1 unlocks round 2. | 2.5 min |
| 9 | Why R2 waits for round 2. | 2.5 min |
| 10 | Same idea. Different control. | 2.5 min |
| 11 | Your turn: will it rain? | 2 min |
| 12 | Answer: R1, then R2 and R3. | 1.5 min |
| 13 | Remove one fact. Nothing fires. | 2 min |
| 14 | Find the error. | 2.5 min |
| 15 | Five quick checks. | 2.5 min |
| 16 | Key terms, in plain language. | 1 min |
| 17 | Three things to take with you. | 1 min |

---

## Slide Details

### Slide 1: CHAPTER 04  ·  BEGINNER TRACK

**On-screen text:**

- CHAPTER 04  ·  BEGINNER TRACK
- CHAPTER 04
- If-Then Rules / and Reasoning
- How a computer turns what it knows into something new — one rule at a time.
- YOU WILL BE ABLE TO
- 01
- READ
- an if-then rule
- 02
- TRACE
- forward chaining
- 03
- EXPLAIN
- engine vs. code
- NO CODING EXPERIENCE
- A complete beginner's walkthrough
- 16 SLIDES  ·  ~30 MINUTES  ·  WITH PRESENTER NOTES
- TEAM 504 GATEWAY TIME-OUT  ·  STAGE 2  ·  V1.0
- RULE CONSOLE
- 2 RULES LOADED
- ONE RULE = TWO PARTS
- 1  CONDITION
- IF
- it has feathers
- ↓
- 2  CONCLUSION
- THEN
- it is a bird
- NEW FACT
- NOW THE CHAIN
- The new fact can become a condition for the next rule.
- is a bird
- +
- cannot fly
- +
- swims
- THEN  →  is a penguin
- Round 1 adds a fact. Round 2 uses it.
- That is the whole idea behind forward chaining.
- THE LOOP   ·   CHECK  →  FIRE  →  ADD  →  REPEAT

**Presenter Notes:**

> Welcome to Chapter 4. No programming background is needed: everything here is about following a simple idea step by step.
> By the end, you should be able to read an IF-THEN rule, trace a few rounds of forward chaining, and explain why a rule engine is different from ordinary if/else code.
> The console on the right is our running example: one rule creates "is a bird", and a later rule uses that new fact. Keep that chain in mind.
> Timing: about 30 seconds.

---

### Slide 2: It doesn't understand. It matches.

**On-screen text:**

- 01  ·  THE CORE IDEA
- It doesn't understand. It matches.
- Symbolic AI works with readable text symbols — not with real-world meaning.
- SOFTWARE & SYMBOLIC AI  ·  CHAPTER 04
- A symbol is just text that stands for an idea.
- A symbol is readable.
- For example: "has feathers" or "is a bird".
- A fact is a symbol we know is true.
- The system treats "has feathers" as a known fact.
- The engine matches symbols to rules.
- It never asks what a bird really is.
- No understanding. Just precise matching.
- SAME INPUT  ·  DIFFERENT VIEW
- YOU SEE
- a living bird
- THE SYSTEM SEES
- FACT 01   "has feathers"
- FACT 02   "cannot fly"
- FACT 03   "swims"
- ?         "bird"
- No concept of “bird” — only symbols to match.

**Presenter Notes:**

> Computers do not understand what a bird is. They store readable symbols such as "has feathers" and "is a bird".
> A fact is a symbol we treat as true. The engine compares those symbols with the conditions in its rules.
> This is what "symbolic" means: knowledge is written as symbols, and reasoning is matching and rewriting them. It is precise, but it is not understanding.
> Timing: about 2 minutes. These are the same definitions as in Chapter 3.

---

### Slide 3: A rule has two jobs.

**On-screen text:**

- 02  ·  THE RULE
- A rule has two jobs.
- IF checks the conditions. THEN adds the conclusion.
- SOFTWARE & SYMBOLIC AI  ·  CHAPTER 04
- THE CONDITION
- IF
- it has feathers
- What must be true.
- CONDITION
- THE CONCLUSION
- THEN
- it is a bird
- The new fact we add.
- CONCLUSION
- ALL TRUE
- →
- VOCABULARY
- CONDITION
- the IF part
- CONCLUSION
- the THEN part
- FIRE
- apply the rule
- A rule fires only when every condition is already a known fact.

**Presenter Notes:**

> Every rule has two parts. The IF part lists the conditions; the THEN part gives the conclusion.
> For "IF it has feathers THEN it is a bird", the condition is "it has feathers" and the conclusion is "it is a bird".
> When all the conditions are true, we say the rule fires: its conclusion is added as a new fact.
> Timing: about 2 minutes. Ask how many conditions the penguin rule will have.

---

### Slide 4: AND means every box must tick.

**On-screen text:**

- 03  ·  MULTIPLE CONDITIONS
- AND means every box must tick.
- One missing condition and the rule stays silent.
- SOFTWARE & SYMBOLIC AI  ·  CHAPTER 04
- RULE R2
- 3 CONDITIONS  ·  ALL REQUIRED
- IF
- is a bird
- 01
- cannot fly
- 02
- swims
- 03
- Every row is true  →  the rule can fire.
- MISS ONE  →  no new fact.
- →
- THEN
- is a penguin
- new fact
- MISS ONE
- No penguin. / No new fact.
- Every condition must already be a known fact — AND is strict.

**Presenter Notes:**

> Rules can have more than one condition. This penguin rule needs three: is a bird, cannot fly, and swims.
> All three must be known before the rule can fire. If even one is missing, the rule does nothing.
> AND is strict. That strictness is what lets a rule engine give reliable, traceable answers.
> Timing: about 2 minutes. Ask what happens if one box is not ticked.

---

### Slide 5: Facts + rules = the knowledge base.

**On-screen text:**

- 04  ·  THE KNOWLEDGE BASE
- Facts + rules = the knowledge base.
- The two lists the engine works from.
- SOFTWARE & SYMBOLIC AI  ·  CHAPTER 04
- FACTS
- what we know
- has feathers
- cannot fly
- swims
- 3 facts at the start
- RULES
- what we can derive
- R1
- feathers → bird
- R2
- bird + can't fly / + swims → penguin
- R3
- bird → lays eggs
- 3 rules to apply
- +
- =
- KNOWLEDGE
- BASE
- Everything the
- engine can use.
- EVERY FACT + EVERY RULE
- Facts say what is true. / Rules say what follows.
- Inference = using the knowledge base to work out a fact you did not start with.

**Presenter Notes:**

> A system keeps two lists: facts it knows and rules it can apply. Together they are the knowledge base.
> Facts are the starting point. Rules describe how to get new facts from the ones you already have.
> Using the knowledge base to derive something new is called inference. In this chapter, the method we use is forward chaining.
> Timing: about 2 minutes.

---

### Slide 6: Forward chaining, in one loop.

**On-screen text:**

- 05  ·  THE ENGINE
- Forward chaining, in one loop.
- Keep firing rules until a whole round adds nothing new.
- SOFTWARE & SYMBOLIC AI  ·  CHAPTER 04
- FIGURE 4.1  ·  THE FORWARD CHAINING LOOP
- HOW A ROUND RUNS
- CHECK EVERY RULE
- Check each rule once, in any order.
- FREEZE THE FACTS
- Use only the facts known at the start of the round.
- STOP AT ZERO
- If a whole round adds nothing, stop.
- A new fact waits for the next round.
- One round = every rule checked once, using a frozen snapshot of the facts.

**Presenter Notes:**

> This is the engine. Start with the facts, find every rule whose conditions are all known and whose conclusion is new, then fire those rules and add the conclusions.
> Then do it again. Each pass is a round. The loop stops when a whole round adds no new fact.
> Our version freezes the facts at the start of each round; new facts are used from the next round. That makes the trace easy to follow.
> Timing: about 2.5 minutes. Walk the loop: that is what “repeat” means.

---

### Slide 7: The penguin example: load the rules.

**On-screen text:**

- 06  ·  WORKED EXAMPLE
- The penguin example: load the rules.
- Three rules. Three facts. Which rule can fire first?
- SOFTWARE & SYMBOLIC AI  ·  CHAPTER 04
- R1
- IF
- has feathers
- →
- THEN
- is a bird
- R2
- IF
- is a bird
- AND
- cannot fly
- AND
- swims
- →
- THEN
- is a penguin
- R3
- IF
- is a bird
- →
- THEN
- lays eggs
- FACTS AT START
- has feathers
- cannot fly
- swims
- Which rule fires
- first?
- Hint: a rule can only use facts you already have.
- Check every rule once. New facts arrive in the next round.

**Presenter Notes:**

> Here are the rules and the starting facts. R1 is the simple one: feathers mean bird. R2 needs three conditions. R3 needs a bird.
> Take a moment to predict which rule fires first. Remember that R2 and R3 both need "is a bird", and that fact is not on the table yet.
> The hint is the key: a rule can only use facts that are already known at the start of the round.
> Timing: about 2 minutes. Take two predictions before moving on.

---

### Slide 8: Round 1 unlocks round 2.

**On-screen text:**

- 07  ·  THE CHAIN
- Round 1 unlocks round 2.
- The conclusion of one rule becomes the condition of the next.
- SOFTWARE & SYMBOLIC AI  ·  CHAPTER 04
- FIGURE 4.2  ·  THE PENGUIN CHAIN
- STARTING FACTS
- RULES
- NEW FACTS
- Round 1: R1 adds "is a bird"  →  Round 2: R2 and R3 can now fire.

**Presenter Notes:**

> Follow the arrows. In round 1, only R1 can fire: we have feathers, so we add "is a bird".
> That new fact changes what is possible. At the start of round 2, "is a bird" is now known, so R2 and R3 can both fire.
> R2 adds "is a penguin" and R3 adds "lays eggs". This is the chain in forward chaining: one conclusion becomes the next rule's condition.
> Timing: about 2.5 minutes. Read one round at a time.
> Test Bank link: Ch4-MC2 and Ch4-TF2 use these rules.

---

### Slide 9: Why R2 waits for round 2.

**On-screen text:**

- 08  ·  THE TRACE
- Why R2 waits for round 2.
- A round uses only the facts known at its start.
- SOFTWARE & SYMBOLIC AI  ·  CHAPTER 04
- START  ·  has feathers  ·  cannot fly  ·  swims
- THE CHAIN EFFECT
- ROUND 1
- R1 adds “is a bird”
- ↓
- now known at the start of round 2
- ROUND 2
- R2 + R3 can fire
- WHY NOT ROUND 1?
- Because “is a bird” was not known at the start of round 1. R2 and R3 had nothing to use.
- R2 and R3 were not slow. Their condition did not exist yet.

**Presenter Notes:**

> Here is the same story as a table. Round 1 has only the three starting facts, so only R1 fires. It adds "is a bird".
> At the start of round 2, "is a bird" is now in the facts. R2 has all three conditions, and R3 has its one condition, so both fire.
> Round 3 adds nothing, so the engine stops. The common mistake is to fire R2 and R3 in round 1; that would use a fact before it existed.
> Timing: about 2.5 minutes. Ask why R2 did not fire in round 1 even though two of its three conditions were known.
> Test Bank link: Ch4-OE1 and Ch4-TF1.

---

### Slide 10: Same idea. Different control.

**On-screen text:**

- 09  ·  RULE ENGINE VS CODE
- Same idea. Different control.
- Both say “if this, then that”. The difference is who decides what to check next.
- SOFTWARE & SYMBOLIC AI  ·  CHAPTER 04
- Same visible result — but the rule engine keeps knowledge separate from control.
- Rules are data. The engine is the machine that applies them.

**Presenter Notes:**

> Both approaches can output "penguin". The difference is where the knowledge lives and who controls the order.
> In ordinary code, the programmer writes the checks in a fixed sequence. Adding "birds lay eggs" means editing the program.
> In a rule engine, facts and rules are data. A general engine scans the rules each round and decides what can fire. You add knowledge by adding a rule, not by rewriting the engine.
> Timing: about 2.5 minutes. Do not read the code line by line; show where the order is fixed.
> Study Guide link: Chapter 4, “How to run it” and “What every line does.” Test Bank link: Ch4-TF3 and Ch4-MC3.

---

### Slide 11: Your turn: will it rain?

**On-screen text:**

- 10  ·  PRACTICE
- Your turn: will it rain?
- Rules loaded. Facts loaded. Pause and trace the rounds.
- SOFTWARE & SYMBOLIC AI  ·  CHAPTER 04
- R1
- IF
- cloudy
- AND
- humid
- →
- THEN
- rain is likely
- R2
- IF
- rain is likely
- →
- THEN
- bring an umbrella
- R3
- IF
- rain is likely
- AND
- windy
- →
- THEN
- wear a raincoat
- No code. Just follow the loop, one rule at a time.
- FACTS AT START
- cloudy
- humid
- windy
- What fires in
- each round?
- Ⅱ
- PAUSE & THINK
- Round 1?  Round 2?  Round 3?
- Trace it before the answer appears.

**Presenter Notes:**

> Pause here and try it. Go rule by rule: are all conditions known at the start of the round, and is the conclusion new?
> Round 1 should give you R1, because cloudy and humid are both known. That adds "rain is likely".
> Round 2 should then give you R2 and R3. Round 3 adds nothing. The next slide checks the trace.
> Timing: about 2 minutes. Give 60 seconds, then take the trace.
> Study Guide link: Unit 4, Activity 4.1 (bicycle-tyre rules) is the same skill; Chapter 4, Exercise 1. Test Bank link: Ch4-MC1.

---

### Slide 12: Answer: R1, then R2 and R3.

**On-screen text:**

- 10  ·  PRACTICE / ANSWER
- Answer: R1, then R2 and R3.
- Round 3 adds nothing, so the engine stops.
- SOFTWARE & SYMBOLIC AI  ·  CHAPTER 04
- START  ·  cloudy  ·  humid  ·  windy
- ROUND 1
- R1
- USES
- cloudy + humid
- NEW FACTS
- rain is likely
- FIRED
- ROUND 2
- R2 + R3
- USES
- rain is likely
- NEW FACTS
- bring an umbrella
- wear a raincoat
- FIRED
- ROUND 3
- none
- USES
- all facts known
- NEW FACTS
- nothing new
- STOP
- →
- →
- R2 and R3 were waiting for “rain is likely”. It did not exist at the start of Round 1.
- Final facts: cloudy · humid · windy · rain is likely · bring an umbrella · wear a raincoat

**Presenter Notes:**

> The trace is: R1 fires in round 1 and adds "rain is likely". At the start of round 2 that fact is known, so R2 and R3 both fire.
> They add "bring an umbrella" and "wear a raincoat". Round 3 finds nothing new and stops.
> Notice the pattern: R2 and R3 did not fire in round 1 because their condition, "rain is likely", was not known yet.
> Timing: about 1.5 minutes.

---

### Slide 13: Remove one fact. Nothing fires.

**On-screen text:**

- 11  ·  PRACTICE / THE TRAP
- Remove one fact. Nothing fires.
- Same rules. This time the facts are only cloudy and windy.
- SOFTWARE & SYMBOLIC AI  ·  CHAPTER 04
- FACTS NOW
- cloudy
- windy
- MISSING
- humid
- R1  ·  cloudy + humid → rain is likely
- R1 cannot fire. 'humid' is not known.
- No R1 means no “rain is likely”. Without it, R2 and R3 have nothing to use.
- ANSWER
- NO NEW FACTS.
- The system does not guess.
- 01
- R1 is blocked
- R1 needs cloudy AND humid. Humid is missing.
- 02
- The chain never starts
- No “rain is likely” means R2 and R3 cannot fire.
- 03
- The facts do not change
- Nothing is added. The round ends with zero new facts.
- A rule engine can only conclude what its facts and rules allow.

**Presenter Notes:**

> Now remove "humid" and try again. R1 needs cloudy and humid, so it cannot fire.
> Without R1, "rain is likely" is never added. R2 and R3 both depend on that fact, so they cannot fire either.
> The system ends with exactly the facts it started with. It does not fill gaps with a guess. This is the limit and the strength of rule-based reasoning.
> Timing: about 2 minutes. Take predictions before revealing.
> Study Guide link: Chapter 4, Exercise 2.

---

### Slide 14: Find the error.

**On-screen text:**

- 12  ·  FIND THE ERROR
- Find the error.
- A student traced the penguin example. The final facts are correct. What is wrong?
- SOFTWARE & SYMBOLIC AI  ·  CHAPTER 04
- 1
- Round 1: R1 fires → “is a bird”
- 2
- Round 1: R2 fires → “is a penguin”
- 3
- Round 1: R3 fires → “lays eggs”
- 4
- Round 2: no rule fires. Stop.
- 5
- What is wrong with this trace? Hint: what is known at the start of round 1?
- Give the class 60 seconds. The answer is in the presenter notes.

**Presenter Notes:**

> Give learners 60 seconds, then take answers. R2 and R3 cannot fire in round 1: both need “is a bird”, which is not known at the start of round 1. It becomes known only after R1 fires. The final facts are right, but the rounds are wrong, and the rounds are the point of forward chaining.
> Correct trace: Round 1: R1. Round 2: R2 and R3. Round 3: no rule fires, stop.
> Timing: about 2.5 minutes.
> Study Guide link: Unit 4, Activity 4.1 (Trace the bicycle-tyre rules) uses the same round-by-round checking.

---

### Slide 15: Five quick checks.

**On-screen text:**

- 13  ·  CHECK YOUR UNDERSTANDING
- Five quick checks.
- Answer silently or on paper. Answers are in the presenter notes.
- SOFTWARE & SYMBOLIC AI  ·  CHAPTER 04
- 1
- Forward chaining starts from known facts. True or false?
- 2
- A rule fires when its conclusion is already known. True or false?
- 3
- R2 (IF is a bird AND cannot fly AND swims) has how many conditions?
- 4
- Why does the penguin example stop after round 3?
- 5
- In your own words: what is the difference between a fact and a rule?
- Answers and explanations are in the presenter notes.

**Presenter Notes:**

> Answers: 1 true. 2 false: a rule fires when all its conditions are known and its conclusion is new. 3 three. 4 no rule can add a new fact. 5 a fact says something is true; a rule says that if some facts are true, another fact is true.
> Ask learners to explain their answers in their own words. Take answers by show of hands, then explain before moving on.
> Timing: about 2.5 minutes.
> Test Bank link: Ch4-TF1, Ch4-MC1 and Ch4-OE2 are the same ideas in new forms. Chapter 4, “Check your understanding,” Q1–Q5.

---

### Slide 16: Key terms, in plain language.

**On-screen text:**

- 14  ·  KEY TERMS
- Key terms, in plain language.
- SOFTWARE & SYMBOLIC AI  ·  CHAPTER 04
- The same eleven terms are used throughout the chapter.

**Presenter Notes:**

> This is the chapter's glossary, all in one place. Use it as a reference rather than reading it aloud in one go.
> Point learners back to the three ideas that do the most work: a fact is known, a rule says what follows, and a round is one pass using the facts at the start.
> If you are recording, this slide can sit on screen while you summarise, or be skipped in the main video and offered as a revision page.
> Timing: about 1 minute. Use it as a reference page.
> Study Guide link: Unit 4, “Words to know.”

---

### Slide 17: Three things to take with you.

**On-screen text:**

- 15  ·  SUMMARY
- Three things to take with you.
- The whole chapter, in three moves.
- SOFTWARE & SYMBOLIC AI  ·  CHAPTER 04
- 01
- RULES
- IF all conditions are true, THEN add the conclusion.
- FOR EXAMPLE
- IF "has feathers" / THEN "is a bird"
- 02
- ROUNDS
- Forward chaining adds new facts one round at a time.
- FOR EXAMPLE
- Round 1: "is a bird" / Round 2: "is a penguin"
- 03
- LIMITS
- No new facts? Stop. The system never guesses.
- FOR EXAMPLE
- humid is missing / 0 new facts
- THE ONE-SENTENCE VERSION
- Facts + Rules   →   conclusions you can trace.
- NEXT
- Chapter 5 / Expert Systems & Search
- You can now read a rule, trace a round, and explain why a rule engine is different.

**Presenter Notes:**

> Recap. First, an if-then rule adds its conclusion only when every condition is true. Second, forward chaining repeats the check-and-add process in rounds. Third, the engine stops when nothing new appears, and it never guesses.
> The key sentence: facts plus rules produce conclusions you can trace.
> Next, Chapter 5 shows how a rule engine sits inside a larger expert system, with a knowledge base and an inference engine.
> Timing: about 1 minute.
> Resources: Study Guide Unit 4 (Activities 4.1 and 4.2); Test Bank Ch4-TF1 to Ch4-OE2; Tutorial Guide for the Chapter 4 videos.
> Media credits: Figures 4.1 and 4.2 are from the Chapter 4 asset pack; wording follows Chapter 4 V2.0.

---

## Final Checklist

- [ ] Title slide team line reads **504 Gateway Time-out · Stage 2 · V1.0**.
- [ ] Check the readability rule (main text 24–28 pt, tables and code 24 pt) on every teaching slide.
- [ ] Walk the penguin trace aloud once; every round must match slides 8 and 9 and the find-the-error answer on slide 14.
- [ ] Check the Study Guide (Unit 4), Test Bank (Ch4-TF1 to Ch4-OE2) and Tutorial Guide references in the notes.
- [ ] Open every reference link before submission.
