# PPT Slide Plan & Storyboard: Chapter 3 (Stage 2)

| Field | Value |
| --- | --- |
| **Project Module** | Software & Symbolic AI |
| **Source Content** | `ch03_symbolic_ai.md` |
| **Deck File** | `504_Gateway_Time-out_Stage2_PPT_V1_Ch03.pptx` (inside the ZIP `504_Gateway_Time-out_Stage2_PPT_V1.zip`) |
| **Team** | 504 Gateway Time-out |
| **Chapter Owner** | Odilbek (@Odil000) |
| **Study Guide / Test Bank** | Unit 3 (Activities 3.1, 3.2); Ch3-TF1 to Ch3-OE2 |
| **Target Audience** | Complete beginners; large classroom; no AI or programming background assumed |
| **Format** | 20 × 11.25 in widescreen, dark neon learning theme |
| **Total Slides** | 14 |
| **Estimated Run Time** | ~27 minutes live (sum of the slide timings in the notes, including discussion) |
| **Status** | V1 for team review (final check before submission) |

## Purpose of this Document

This plan maps Chapter 3 into a 14-slide classroom deck. It is the shared reference for the teaching sequence, on-screen content, presenter notes, activities, and optional video recording.

The slides keep the main teaching points large and visual. Presenter notes carry the explanation, answers, timing, misconceptions, and links to the Study Guide and video storyboard.

**Readability rule:** the slides are 20 × 11.25 in, about 1.5 times a standard 13.33 × 7.5 in slide, so type is sized for that canvas: headings 48–56 pt, main teaching text 24–28 pt, code and table text 24 pt, small labels, footers and slide numbers smaller. The Visual lead checks the real deck at projection size, slide by slide; if text does not fit, split the slide or move detail to the notes. Do not shrink it.

---

## Deck at a Glance

| Section | Slides | Purpose |
| --- | --- | --- |
| **Open** | 1–2 | Title, spam hook, roadmap |
| **Core idea** | 3–5 | Symbol/fact/rule/KB, reasoning chain, transparency |
| **Two approaches** | 6–7 | Symbolic vs connectionist diagram, spam trade-offs |
| **Expert system** | 8–9 | Weather rules, round-by-round trace |
| **Practice and close** | 10–14 | Sunny-day trace, approach comparison, book rules, checks, summary |

**Timing check:** the slide timings in the presenter notes add up to about 27 minutes.

---

## Part 1: Open and Core Idea

### Slide 1: Title Slide

**Content on Slide:**
- Chapter 03: **What Is Symbolic AI?**
- Subtitle: “Knowledge written as symbols. Reasoning by rules.”
- Three outcomes: **DEFINE** symbol/fact/rule/KB, **TRACE** a reasoning chain, **COMPARE** symbolic vs connectionist.
- Visual: knowledge base with facts, rules and two conclusions.
- Team, stage and version information.

**Visuals / Layout:**
- Large title on the left.
- Knowledge-base console on the right: facts → rules → new facts.
- Bottom badges and team/version line.

**Presenter Notes:**
> Welcome to Chapter 3. No programming or AI background is needed.
>
> The knowledge base on the right is the whole idea: facts we know, rules we can apply, and new facts produced by reasoning. The computer matches symbols; it does not understand what a bird is.
>
> Timing: about 30 seconds.

---

### Slide 2: Hook and Roadmap — Why Is This Email Spam?

**Content on Slide:**
- Email A: “FREE MONEY!!!” → SPAM, caught by a rule.
- Email B: “FR33 M0NEY!!!” → SPAM? Will a rule catch it?
- Roadmap: **SYMBOLS → RULES → REASON → COMPARE**.
- Question: one approach follows rules, another learns patterns. Which would you choose?

**Visuals / Layout:**
- Two large email cards side by side.
- Email A flagged; email B left uncertain.
- Route strip across the bottom.

**Presenter Notes:**
> Start with the spam question. Email A is easy: FREE MONEY is a rule trigger. Email B dresses the same message up as FR33 M0NEY. Ask whether a simple rule would catch it.
>
> Do not answer yet. The point is that two AI approaches handle this differently: rule-based and pattern-learning. The spam examples return on slide 7.
>
> Timing: about 2 minutes. Take two or three predictions.

---

### Slide 3: The Symbolic Approach in Four Words

**Content on Slide:**
- **Symbol:** readable text that stands for an idea — “has feathers”.
- **Fact:** a statement we know is true — “it is cloudy”.
- **Rule:** IF conditions THEN conclusion.
- **Knowledge base:** facts plus rules.
- The computer matches symbols; it does not understand them.
- Symbolic AI is also called GOFAI.

**Visuals / Layout:**
- Four large definition cards.
- Icons: symbol, fact, rule, knowledge base.
- Bottom callout about matching, not understanding.

**Presenter Notes:**
> Symbolic AI has four building blocks. A symbol is readable text. A fact is a symbol we know is true. A rule is an IF–THEN statement. The knowledge base is the facts and rules together.
>
> The computer does not understand what feathers are. It matches the text against the rules. That is the key mechanism and the key limitation.
>
> Symbolic AI is also called Good Old-Fashioned AI, or GOFAI.
>
> Timing: about 2 minutes.

---

### Slide 4: One Rule Feeds the Next

**Content on Slide:**
- Facts: has feathers, cannot fly, swims.
- R1: IF has feathers → is a bird.
- R2: IF is a bird AND cannot fly AND swims → is a penguin.
- Round 1: R1 adds “is a bird.”
- Round 2: R2 adds “is a penguin.”
- Round 3: no new facts, stop.

**Visuals / Layout:**
- Left: facts and two rules.
- Right: three rounds with new facts.
- Bottom callout defines reasoning.

**Presenter Notes:**
> In round 1, R1 matches “has feathers” and adds “is a bird”. R2 cannot fire yet because “is a bird” is not known at the start of round 1.
>
> In round 2, the new fact is available, so R2 fires and adds “is a penguin”. Round 3 adds nothing and the system stops.
>
> Reasoning means applying rules to known facts to derive new facts.
>
> Timing: about 2 minutes. Ask which rule fires first before revealing.

---

### Slide 5: It Can Show Its Work

**Content on Slide:**
- Explanation chain:
  - has feathers → R1 → is a bird
  - is a bird + cannot fly + swims → R2 → is a penguin
- Normal program: knowledge inside code; adding a rule means editing code; chaining is hand-wired.
- Symbolic AI: knowledge in a separate KB; add a rule; engine applies it; chaining is automatic.
- Transparency is the superpower.

**Visuals / Layout:**
- Left: chain-of-rules explanation.
- Right: normal program vs symbolic AI.
- Bottom callout on transparency.

**Presenter Notes:**
> Because the chain of rules is stored, the system can explain its conclusion in human language.
>
> A normal program often hides its knowledge inside code. In Symbolic AI, facts and rules are separate data, and a general engine applies them. Adding knowledge means adding a rule, not rewriting the engine.
>
> Transparency and explainability are the main strengths of this approach.
>
> Timing: about 2 minutes. Ask learners to repeat the explanation chain.

---

## Part 2: Two Approaches

### Slide 6: Two Ways to Build AI

**Content on Slide:**
- Symbolic AI: knowledge written by people → knowledge base → reasoning → conclusion with the rule chain.
- Connectionist AI: labelled examples → training → neural network → prediction, often hard to explain.

**Visuals / Layout:**
- Full-width Figure 3.1 on a white board.
- The image itself carries the two pipelines.
- No extra paragraph; let the diagram do the work.

**Presenter Notes:**
> This figure shows the two main approaches. Symbolic AI starts with facts and rules written by people, stores them in a knowledge base, applies them, and can show the chain of rules.
>
> Connectionist AI starts with many labelled examples. Training adjusts a neural network, and the network produces a prediction. Patterns are stored in numbers, so the answer is often hard to explain.
>
> Timing: about 2 minutes. Give the class time to read both columns.

---

### Slide 7: Same Task, Different Strengths

**Content on Slide:**
- Symbolic spam rules:
  - contains “FREE MONEY” → spam
  - unknown sender + attachment → suspicious
  - more than five “!” → spam
- Strength: you can explain the flag.
- Limit: FR33 M0NEY bypasses the rule.
- Connectionist: labelled emails → training → neural network.
- Strength: can catch new tricks.
- Limit: often hard to explain.
- Neither approach is universally better.

**Visuals / Layout:**
- Two contrasting cards: symbolic rules vs connectionist learning.
- Strength and limit in each card.
- Bottom callout: the task decides.

**Presenter Notes:**
> The symbolic approach writes explicit rules. It is transparent: you can say why an email was flagged. But spammers can evade the rule with FR33 M0NEY.
>
> The connectionist approach learns from many labelled emails. It can catch patterns you never thought of, but it is often hard to explain why it flagged an email.
>
> Neither is universally better. This resolves the opening spam question.
>
> Timing: about 2 minutes.

---

## Part 3: Expert System

### Slide 8: A Tiny Expert System

**Content on Slide:**
- Facts: temperature below 10°C; it is raining.
- R1: below 10°C → wear a coat.
- R2: raining → take an umbrella.
- R3: above 25°C AND sunny → wear sunglasses.
- R4: wear a coat AND raining → wear a waterproof coat.
- An expert system advises in one narrow area.
- Question: which rules can fire in Round 1?

**Visuals / Layout:**
- Left: today's facts and the expert-system definition.
- Right: four-rule table.
- Callout: which rules fire first?

**Presenter Notes:**
> This is a tiny expert system for one narrow job: what to wear. It is not a general assistant.
>
> The knowledge base has four rules. Today's facts are below 10°C and raining. Ask learners which rules can fire in round 1 before moving to the trace.
>
> Timing: about 2 minutes. Define expert system: rule-based advice in one narrow area.

---

### Slide 9: Round by Round

**Content on Slide:**
- Round 1: R1 and R2 fire → wear a coat, take an umbrella.
- Round 2: R4 fires → wear a waterproof coat.
- Round 3: no new facts → stop.
- Final: waterproof coat and umbrella.
- R4 waited because “wear a coat” did not exist in Round 1.

**Visuals / Layout:**
- Four-column trace table.
- Large final recommendation.
- Callout explains the chaining delay.

**Presenter Notes:**
> In round 1, R1 adds “wear a coat” and R2 adds “take an umbrella”. R3 does not fire because it is not sunny and above 25. R4 cannot fire because “wear a coat” is not known at the start.
>
> In round 2, R4 sees “wear a coat” and “raining”, so it adds “wear a waterproof coat”. Round 3 stops.
>
> Timing: about 2 minutes. Emphasise why R4 waited.

---

## Part 4: Practice and Close

### Slide 10: Trace a Sunny Day

**Content on Slide:**
- Facts: temperature above 25°C; it is sunny.
- Which rules fire in each round?
- What is the final recommendation?
- Answers in presenter notes.

**Visuals / Layout:**
- Left: facts and question.
- Right: 60-second challenge with blank rounds.
- Bottom rule: a rule can only use facts at the start of the round.

**Presenter Notes:**
> R3 matches both conditions and adds “wear sunglasses”. R1 fails because it is not below 10. R2 fails because it is not raining. R4 fails because there is no coat.
>
> Round 2 adds nothing. Round 3 stops. Final recommendation: wear sunglasses.
>
> Timing: about 2 minutes. Give 60 seconds, then take the trace.
>
> Study Guide link: Unit 3, Activity 3.1 (weather trace); chapter “Try it yourself,” Exercise 3.

---

### Slide 11: Which Approach Fits?

**Content on Slide:**
- A: a bank must explain exactly why a loan was rejected.
- B: a spam filter must catch tricks it has never seen.
- Which is Symbolic AI? Which is Connectionist AI? Why?

**Visuals / Layout:**
- Two scenario cards.
- One-minute neighbour discussion.
- Answers in presenter notes.

**Presenter Notes:**
> A fits Symbolic AI: the bank must explain the rule behind the rejection. Transparency is the priority.
>
> B fits Connectionist AI: the filter must learn from examples and catch new patterns. Explainability may be less important than coverage.
>
> Timing: about 2 minutes. Take one answer per scenario.
>
> Study Guide link: Unit 3, Activity 3.2, step 4; chapter “Try it yourself,” Exercise 2.

---

### Slide 12: Write Three Book Rules

**Content on Slide:**
- Facts: likes mystery, likes short books, has read author before, prefers happy endings.
- Write three if-then rules for recommending a book.
- Use only the given facts.
- At least one rule should use AND.
- Sample answer in presenter notes.

**Visuals / Layout:**
- Left: fact chips and prompt.
- Right: checklist.
- Three-minute pair task.

**Presenter Notes:**
> Sample answer: R1 IF likes mystery AND has read author before THEN recommend a new book by that author. R2 IF likes short books AND prefers happy endings THEN recommend a short comedy novel. R3 IF likes mystery AND likes short books THEN recommend a short detective novel.
>
> Other answers are fine if they use the given facts and have an IF and a THEN.
>
> Timing: 3 minutes — 2 minutes writing, 1 minute sharing.
>
> Study Guide link: chapter “Try it yourself,” Exercise 1 (Unit 3, Activity 3.2 uses spam rules for the same skill).

---

### Slide 13: Five Quick Checks

**Content on Slide:**
1. Symbolic AI learns automatically from large datasets. True or false?
2. Can it show the chain of rules behind its answer?
3. Which is NOT a characteristic: if-then rules, large datasets, readable knowledge, reasoning?
4. Main difference between Symbolic and Connectionist AI?
5. One real-world use where Symbolic AI is preferred.

**Visuals / Layout:**
- Five wide question rows.
- No answers visible.
- Bottom instruction: answer silently or on paper.

**Presenter Notes:**
> Answers: 1 false, it uses rules people provide. 2 true, that is transparency. 3 large datasets — that is a connectionist feature. 4 Symbolic AI uses readable facts and rules; connectionist AI learns patterns in a neural network and is often hard to explain. 5 sample: tax or loan rule checking, where the user must see the rule behind the result.
>
> Timing: 2–3 minutes. Take answers by show of hands.
>
> Test Bank link: checks 1–3 are Ch3-TF1, Ch3-TF3 and Ch3-MC1; checks 4–5 are covered by Ch3-OE1. More: Ch3-TF2, Ch3-MC2, Ch3-MC3, Ch3-OE2. Chapter “Check your understanding,” Q1–Q5.

---

### Slide 14: Summary and Next Steps

**Content on Slide:**
- Symbols are readable text.
- Knowledge base = facts + rules.
- Reasoning applies rules to known facts.
- Transparency explains the conclusion.
- Limit: people write the rules; no automatic learning from data.
- Connectionist AI learns patterns from data.
- One-line version: **Readable rules, traceable reasoning.**
- Next: Chapter 4 — If-Then Rules & Reasoning.

**Visuals / Layout:**
- Six summary cards.
- Bottom one-line version and next-chapter card.
- Small resource line: Study Guide, video storyboard, where used.

**Presenter Notes:**
> The chapter in six points. Symbols are readable text. The knowledge base is facts plus rules. Reasoning applies rules to known facts. The chain makes the system transparent. The limit is that people must write the rules. Connectionist AI learns patterns from data but is often hard to explain.
>
> One-line version: readable rules, traceable reasoning.
>
> Next, Chapter 4 builds a small engine that applies if-then rules in detail.
>
> Timing: about 1 minute.
>
> Resources: Study Guide Unit 3; Test Bank Ch3-TF1 to Ch3-OE2; video storyboard in this file.
>
> Media credits: Figure 3.1 is from the Chapter 3 asset pack; wording follows `ch03_symbolic_ai.md` V2.0.

---

## Video Plan: Chapter 3 — What Is Symbolic AI?

| Field | Value |
| --- | --- |
| **Module** | Software & Symbolic AI |
| **Based on** | This slide plan and the 14-slide deck |
| **Format** | Slide recording with captions; optional voiceover from presenter notes |
| **Language** | English |
| **Target Duration** | Not fixed (see open point). Live class time is ~27 minutes. |
| **Status** | Draft |

### Structure and Timing

| Section | Slides | Est. Duration | Purpose |
| --- | --- | --- | --- |
| **Open** | 1–2 | ~2.5 min | Title, spam hook, roadmap |
| **Core idea** | 3–5 | ~6 min | Symbols, facts, rules, KB, reasoning, transparency |
| **Two approaches** | 6–7 | ~4 min | Symbolic vs connectionist, spam trade-offs |
| **Expert system** | 8–9 | ~4 min | Weather rules and trace |
| **Practice and close** | 10–14 | ~10.5 min | Sunny trace, approach choice, book rules, checks, summary |
| | **Total** | **~27 min live** | |

> To shorten the recording, trim the book-rule sharing first; keep the two comparison slides and the weather trace.
> **Open point (video):** this video is a recording of the slides, so it repeats the deck. The team plan is 1–3 videos for the whole module. Sultanmurat and Jun decide whether to keep one recording per chapter, or to make one longer video from selected slides. Until then, the timings above are live class time; a recorded cut with shortened pauses will be shorter.


### Scene-by-Scene Breakdown

| Scene | Slide | On-Screen Beat | Caption / Narration Cue |
| --- | --- | --- | --- |
| 1 | 1 | Title and knowledge-base console | “What is Symbolic AI?” |
| 2 | 2 | Two spam emails, one uncertain | “A rule catches the first. What about the second?” |
| 3 | 3 | Four building-block cards | “Symbols, facts, rules, knowledge base.” |
| 4 | 4 | Penguin facts and reasoning rounds | “One rule feeds the next.” |
| 5 | 5 | Explanation chain and program comparison | “It can show its work.” |
| 6 | 6 | Symbolic vs connectionist diagram | “Two ways to build AI.” |
| 7 | 7 | Spam strengths and limits | “Same task, different strengths.” |
| 8 | 8 | Weather rules table | “A tiny expert system.” |
| 9 | 9 | Weather trace table | “Round by round.” |
| 10 | 10 | Sunny-day practice | “Trace the rounds before the recommendation.” |
| 11 | 11 | Two scenario cards | “Which approach fits? Why?” |
| 12 | 12 | Book rules prompt | “Write three clear rules.” |
| 13 | 13 | Five questions | “Answer silently, then check the notes.” |
| 14 | 14 | Summary cards and next step | “Readable rules, traceable reasoning.” |

### Recording and Caption Notes

| Item | Guidance |
| --- | --- |
| **Pace** | Pause 3–5 seconds on slides 2, 10, 11, and 13. |
| **Answers** | Do not show answer boxes; reveal answers from presenter notes after the pause. |
| **Captions** | Keep captions to 1–2 lines; use the opening sentence of each note. |
| **Diagram slides** | Hold slide 6 longer; viewers need time to compare both columns. |
| **Trace slides** | Hold slide 9; read one round at a time. |
| **Transitions** | Simple fades or cuts; no entrance animations are required. |

### Production Notes

| Item | Detail |
| --- | --- |
| **Recording method** | PowerPoint slideshow recording, OBS, or a screen recorder |
| **Resolution** | 1080p or higher |
| **Audio** | Optional voiceover; if no voice, captions must carry the explanation |
| **Font** | Arial for body, Consolas for symbols and rules |
| **Colour consistency** | Dark background; blue facts, yellow rules, mint conclusions, coral limits |
| **Export format** | MP4 |
| **Length check** | Trim the book-rule sharing, not the reasoning trace |

### Review Checklist

- [ ] Confirm all 14 slides open and the deck file is the submitted copy.
- [ ] Team name on the title slide is **504 Gateway Time-out**, and the file name matches.
- [ ] Check the font sizes against the readability rule (main text 24–28 pt, tables and code 24 pt) and that the comparison diagram is readable from the back.
- [ ] Verify slides 10–13 show no answers before the presenter reveals them.
- [ ] Check the weather trace: R1, R2 → coats/umbrella; R4 → waterproof coat; stop.
- [ ] Check the sunny-day answer: only R3 fires; final recommendation is sunglasses.
- [ ] Rehearse the spam hook and the symbolic/connectionist comparison.
- [ ] Check the Study Guide (Unit 3) and Test Bank (Ch3-…) references on slides 10–14.
- [ ] Record a 3-slide test and check caption readability.

### Next Steps

- **Content lead:** confirm the definitions and the two worked examples.
- **Visual lead:** check Figure 3.1 at projection size and the four building-block cards.
- **Video lead:** choose voiceover or caption mode and record slides 2–6 as a test.
- **Reviewer:** rehearse the penguin chain and the weather trace; flag any point where the story loses a beginner.
