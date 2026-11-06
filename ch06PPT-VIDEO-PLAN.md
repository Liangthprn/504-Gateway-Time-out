# PPT Slide Plan & Storyboard: Chapter 6 (Stage 2)

| Field | Value |
| --- | --- |
| **Project Module** | Software & Symbolic AI |
| **Source Content** | `Chapter 6_ Strengths, Limits and What Comes Next(1).md` |
| **Deck File** | `504GatewayTimeout_Stage2_PPT_V1_Ch06.pptx` |
| **Team** | 504 Gateway Time-out |
| **Chapter Owner** | Arna |
| **Reviewer** | Meiji |
| **Target Audience** | Complete beginners; large classroom; no programming background assumed |
| **Format** | 20 × 11.25 in widescreen, dark neon learning theme |
| **Total Slides** | 12 |
| **Estimated Run Time** | ~18 minutes |
| **Status** | Draft for team review |

## Purpose of This Document

This plan maps Chapter 6 into a 12-slide classroom deck. It is the shared reference for the teaching sequence, on-screen content, presenter notes, activities, and optional video recording.

The chapter has two jobs: celebrate what rules do well, then show exactly where they break. The last third introduces hybrid AI as the constructive answer.

**Readability rule:** headings 48–56 pt, main statements 24–28 pt, table text 18–22 pt.

---

## Deck at a Glance

| Section | Slides | Purpose |
| --- | --- | --- |
| **Open** | 1–2 | Title, “perfect assistant freezes” hook, roadmap |
| **Strengths and limits** | 3–5 | Loan explanation, Prolog brittleness, bottleneck/explosion/no learning |
| **Compare and choose** | 6–7 | Symbolic vs machine learning, task-sorting activity |
| **Hybrid** | 8–10 | Hybrid diagram, real examples, design activity |
| **Close** | 11–12 | Quick checks, summary and next step |

---

## Part 1: Open

### Slide 1: Title Slide

**Content on Slide:**
- Chapter 06: **Strengths, Limits & What Comes Next**
- Subtitle: why rule-based AI is powerful, where it breaks, and how hybrid systems combine rules with learning.
- Three outcomes: **NAME** three strengths, **EXPLAIN** four limits, **DESIGN** a hybrid.
- Trade-off card: rules give explainability, no training data, easy corrections; rules cost brittleness, hand-written knowledge, rule explosion, no learning; next idea: hybrid AI.
- Team 504 Gateway Time-out, Stage 2, V1.0.

**Visuals / Layout:**
- Large title on the left.
- Trade-off card on the right, split into green “gives” and red “costs.”
- Bottom badges, team line, slide count.

**Presenter Notes:**
> Welcome to Chapter 6. The chapter asks: if the rule-based system you built works, why is not all AI built this way?
>
> The trade-off card previews the answer. Rules give explanation, no training data and easy fixes. They cost brittleness, hand-written knowledge, rule explosion and no learning. The next idea is hybrid AI.
>
> Timing: about 30 seconds. The team name comes from the chapter source.

---

### Slide 2: Hook and Roadmap — The Perfect Assistant Freezes

**Content on Slide:**
- The rule robot follows every rule perfectly and can show which rule it used.
- Then a new situation arrives: self-employed applicant, bird with oil on its wings, plant with an unknown symptom.
- No rule covers it. The assistant stops.
- Roadmap: **STRENGTHS → LIMITS → CHOOSE → HYBRID**.

**Visuals / Layout:**
- Two contrast cards: perfect rule robot vs new situation.
- Route strip across the bottom.

**Presenter Notes:**
> Give the class the careful, literal assistant. It follows every rule perfectly and can explain itself. Then give it something outside the rules.
>
> Ask what the assistant should do. Do not answer yet. The chapter is about the trade-off: rules are excellent when the world matches the rules, and fragile when it does not.
>
> Timing: about 2 minutes. Take two answers.

---

## Part 2: Strengths and Limits

### Slide 3: What Rules Do Better

**Content on Slide:**
- Loan example:
  - R1: income ≥ 2000 AND debts < 500 → eligible.
  - R2: eligible AND age ≥ 18 → approve.
  - Anna: income 2400, debts 300, age 25 → approve.
- Strength 1: explains itself through the rule chain.
- Strength 2: needs no training data.
- Strength 3: easy to correct — edit the rule.

**Visuals / Layout:**
- Left: loan chain, facts, result, explanation.
- Right: three strength cards.
- Bottom callout: transparency is the superpower.

**Presenter Notes:**
> Anna is approved because Rule 1 fires on income and debts, then Rule 2 fires on eligibility and age.
>
> Three strengths: it explains itself; it needs no training data; it is easy to correct. If a rule is wrong, edit it; nothing is retrained.
>
> Timing: about 2.5 minutes. Activity 1 from the Study Guide: Ben has income 1800, debts 100, age 30 — Rule 1 fails, so he is not eligible. Carla has income 3000, debts 900, age 40 — Rule 1 fails on debts, so Rule 2 never runs.
>
> Study Guide link: Chapter 6, section 6.1 and Activity 1.

---

### Slide 4: Perfect Rules, Wrong World

**Content on Slide:**
- Prolog program:
  ```prolog
  bird(tweety).
  bird(pingu).      % penguin
  bird(olly).       % ostrich
  bird(sam).        % sparrow, broken wing

  flies(X) :- bird(X), \+ abnormal(X).
  abnormal(pingu).
  ```
- Predict:
  - `?- flies(olly).` true / false / error?
  - `?- flies(robin).` What does false mean here?
- Fix the program so olly and sam are false.

**Visuals / Layout:**
- Left: code block labelled SWI-PROLOG, run in SWISH.
- Right: prediction prompts.
- Bottom callout: a missing exception is invisible to the system.

**Presenter Notes:**
> Predict before running: `flies(tweety)` true; `flies(pingu)` false; `flies(olly)` true (wrong); `flies(sam)` true (wrong); `flies(robin)` false because robin is not in the knowledge base.
>
> Fix: add `abnormal(olly).` and `abnormal(sam).` Then both answer false.
>
> Key misconception: false in Prolog means “I cannot prove it from these facts,” not “false in the real world.” Prolog uses the closed-world assumption.
>
> Timing: about 3 minutes. Give 30 seconds to predict, then reveal and ask why.
>
> Study Guide link: Chapter 6, section 6.2 and Activity 2. Offline fallback: the sample output block in the Study Guide.

---

### Slide 5: Three More Walls

**Content on Slide:**
- **Knowledge bottleneck:** experts are busy, disagree, and cannot always explain what they know. MYCIN needed about 600 rules, extracted by hand.
- **Combinatorial explosion:** n yes/no questions → 2ⁿ situations.
  - 5 → 32
  - 10 → 1,024
  - 20 → 1,048,576
  - 30 → 1,073,741,824
- **No common sense or learning:** rules do not improve from experience; vague cases are awkward. Cyc spent decades writing everyday knowledge by hand.
- More rules is not a cure. Four limits stack up.

**Visuals / Layout:**
- Three warning cards across the slide.
- Middle card contains the 2ⁿ table.
- Bottom callout: four limits stack up.

**Presenter Notes:**
> The other three limits. The knowledge acquisition bottleneck: experts are busy, disagree, and cannot always explain their knowledge. MYCIN needed about 600 rules extracted by hand.
>
> Combinatorial explosion: n yes/no questions produce 2ⁿ situations. Five is only 32, but 20 is over a million. Writing one rule per situation is impossible.
>
> No common sense or learning: people know thousands of everyday facts. Cyc spent decades writing them by hand. Rules also do not improve from experience, and they cannot recognise a face or speech from raw pixels.
>
> Timing: about 2.5 minutes. Ask the class to guess 2²⁰ before revealing.
>
> Study Guide link: Chapter 6, section 6.2 and Activity 3.

---

## Part 3: Compare and Choose

### Slide 6: Rules or Learning?

**Content on Slide:**
| | Symbolic | Machine learning |
| --- | --- | --- |
| Knowledge from | People write it | Learned from data |
| Needs lots of data? | No | Usually yes |
| Explains a decision? | Yes, by the rule chain | Often hard |
| Images / speech / noise? | Poorly | Well |
| Outside its knowledge? | Fails or says nothing | Guesses from similar examples |
| Fixing an error | Edit the rule | Retrain or get better data |

- They are good at different things. The task decides.

**Visuals / Layout:**
- Large comparison table.
- Bottom callout.

**Presenter Notes:**
> This table compares the two families. Symbolic AI gets knowledge from people, needs no large dataset, and explains through rules. Machine learning learns from data, often needs many examples, and is good at images, speech and noisy input but often hard to explain.
>
> The final row matters: fixing a rule is direct, while fixing a model usually means retraining or getting better data.
>
> Timing: about 2 minutes. Ask which row surprised them.
>
> Study Guide link: Chapter 6, section 6.3.

---

### Slide 7: Choose the Approach

**Content on Slide:**
- A: check a tax form against fixed legal rules.
- B: recognise handwritten digits on envelopes.
- C: explain to a customer why a visa was refused.
- D: read a leaf photo, then recommend a treatment.
- Symbolic, machine learning, or both? Give one reason.

**Visuals / Layout:**
- Four scenario cards in a 2 × 2 grid.
- Hint under each card.
- One-minute pair discussion.
- Answers in presenter notes.

**Presenter Notes:**
> Answers: A Symbolic — fixed rules, checkable. B Machine learning — raw pixels and thousands of examples, no simple rule. C Symbolic — a clear reason is required. D Both — machine learning reads the photo, rules choose the treatment.
>
> Accept other answers if the reason matches the task's needs.
>
> Timing: about 2 minutes. Take one answer per task.
>
> Study Guide link: Chapter 6, section 6.3 and Activity 4.

---

## Part 4: Hybrid

### Slide 8: Perception + Reasoning

**Content on Slide:**
- Photo / sound → neural network → symbols such as “yellow, spotted” → rule engine → answer + why.
- Learned perception handles images, sound and messy input.
- Symbolic reasoning handles knowledge, decisions and explanation.
- This is hybrid — or neurosymbolic — AI.

**Visuals / Layout:**
- Five-stage process diagram built from editable shapes.
- Magenta stages for learned perception; yellow/mint for symbolic reasoning.
- Bottom callout.

**Presenter Notes:**
> Hybrid AI combines the two. A neural network handles perception: it turns a photo or sound into symbols such as “yellow, spotted.” The symbolic part handles reasoning: it applies rules to those symbols and produces an answer.
>
> The neural part is learned from examples. The symbolic part is written from expert knowledge. The answer stays checkable because the rules produce the explanation.
>
> Timing: about 2 minutes. Ask which stage needs examples and which needs expert knowledge.

---

### Slide 9: Hybrid in the Wild

**Content on Slide:**
- **AlphaGeometry:** a language model suggests ideas; a symbolic geometry engine checks each logical step. The symbolic part keeps the proof verifiable. It solved olympiad-level geometry problems in research tests.
- **Plant care:** leaf photo → network → “yellow, spotted”; plus “soil dry” → rules → water, fungus warning, remove affected leaves.
- The network sees. The rules know. The explanation shows the reasoning.

**Visuals / Layout:**
- Two example cards.
- Bottom callout.

**Presenter Notes:**
> AlphaGeometry combines a language model that suggests ideas with a symbolic geometry engine that checks each logical step. It solved olympiad-level geometry problems in research tests, and the symbolic part keeps the proof verifiable.
>
> The plant-care example is everyday: a network turns a leaf photo into symbols such as “yellow, spotted”; rules combine that with “soil dry” and produce advice.
>
> Timing: about 2 minutes. Ask which part is learned and which is written.

---

### Slide 10: Design a Hybrid

**Content on Slide:**
- School library robot: recognise a book, then choose a shelf and say why.
- Neural part: input = photo of the book cover; output = title or subject.
- Rule part: input = subject and age level; output = shelf and reason.
- Write two if-then rules.
- Which box needs examples? Which needs expert knowledge?

**Visuals / Layout:**
- Two large boxes: neural part and rule part.
- Three-minute pair task.
- Sample rules in presenter notes.
- Bottom callout: divide the job.

**Presenter Notes:**
> The library robot has two jobs: recognise a book from a photo, and choose a shelf with a reason.
>
> Neural part: input is the photo; output is the title or subject, such as “Biology.” It needs labelled examples.
>
> Rule part: input is subject and age level; output is shelf and reason. Sample rules: IF subject = Biology AND level = beginner THEN shelf = A3. IF title unknown THEN shelf = “Ask librarian.”
>
> Timing: 3 minutes — 2 minutes designing, 1 minute sharing.
>
> If the robot shelves a book wrongly, check the neural output first; if it is correct, the rule is wrong.
>
> Study Guide link: Chapter 6, section 6.4 and Activity 5.

---

## Part 5: Close

### Slide 11: Five Quick Checks

**Content on Slide:**
1. A rule-based system can show which rules led to its conclusion. True or false?
2. If a Prolog query returns false, the statement is false in the real world. True or false?
3. Adding more rules always makes a rule-based system more reliable. True or false?
4. Which task suits machine learning best: tax rules, or handwritten digits?
5. In a hybrid plant-care system, what is the neural network's job?

**Visuals / Layout:**
- Five wide question rows.
- No answers visible.
- Answers in presenter notes.

**Presenter Notes:**
> Answers: 1 true, that is the rule chain. 2 false, Prolog says “cannot prove from these facts”; the closed-world assumption treats missing facts as false. 3 false, more rules can conflict and are harder to maintain. 4 handwritten digits — raw perception with many examples. 5 turn the leaf photo into symbols such as “yellow, spotted.”
>
> Timing: 2–3 minutes. Take answers by show of hands.
>
> Test Bank links: T/F 1–3 and MC 1–3 in Chapter 6.

---

### Slide 12: Summary and Next Steps

**Content on Slide:**
- Explain: a rule chain shows why.
- No data: rules work from day one.
- Brittle: outside the rules, it fails or says nothing.
- Bottleneck: experts hand-write the knowledge.
- Explosion: n yes/no questions → 2ⁿ situations.
- Hybrid: learning perceives; rules reason and explain.
- One-line version: **Rules explain. Learning perceives. Hybrids use both.**
- Next: module project — design a hybrid.

**Visuals / Layout:**
- Six summary cards.
- Bottom one-line version and next-step card.
- Resource line: Study Guide, Test Bank, video storyboard, further reading.

**Presenter Notes:**
> The chapter in six points. Rules explain. They need no training data. They are brittle outside their knowledge. Knowledge must be hand-written, so there is a bottleneck. The number of rules can explode. Hybrid AI combines learned perception with symbolic reasoning.
>
> The one-line version: rules explain, learning perceives, hybrids use both.
>
> Next, apply the checklist to the module project: choose an approach and design a simple hybrid where it helps.
>
> Media credits: examples follow Chapter 6 V2.0; MYCIN, Cyc and AlphaGeometry references are in the chapter.

---

## Video Plan: Chapter 6 — Strengths, Limits and What Comes Next

| Field | Value |
| --- | --- |
| **Module** | Software & Symbolic AI |
| **Based on** | This slide plan and the 12-slide deck |
| **Format** | Slide recording with captions; optional voiceover from presenter notes |
| **Language** | English |
| **Target Duration** | ~18 minutes |
| **Status** | Draft |

### Structure and Timing

| Section | Slides | Est. Duration | Purpose |
| --- | --- | --- | --- |
| **Open** | 1–2 | ~2.5 min | Title, freezing-assistant hook, roadmap |
| **Strengths and limits** | 3–5 | ~7 min | Loan explanation, Prolog brittleness, other limits |
| **Compare and choose** | 6–7 | ~3 min | Symbolic vs ML, task-sorting activity |
| **Hybrid** | 8–10 | ~4.5 min | Diagram, real examples, design activity |
| **Close** | 11–12 | ~1 min | Quick checks, summary |
| | **Total** | **~18 min** | |

> The target is 18 minutes. If the cut runs long, shorten the AlphaGeometry example before cutting the Prolog demo.

### Scene-by-Scene Breakdown

| Scene | Slide | On-Screen Beat | Caption / Narration Cue |
| --- | --- | --- | --- |
| 1 | 1 | Title and trade-off card | “What rules give, and what they cost.” |
| 2 | 2 | Rule robot vs new situation | “The perfect assistant freezes.” |
| 3 | 3 | Loan chain and three strengths | “What rules do better.” |
| 4 | 4 | Prolog code and predictions | “Perfect rules, wrong world.” |
| 5 | 5 | Three limit cards and 2ⁿ table | “Three more walls.” |
| 6 | 6 | Symbolic vs ML table | “Rules or learning?” |
| 7 | 7 | Four task cards | “Choose the approach.” |
| 8 | 8 | Hybrid process diagram | “Perception plus reasoning.” |
| 9 | 9 | AlphaGeometry and plant care | “Hybrid in the wild.” |
| 10 | 10 | Library robot design task | “Design a hybrid.” |
| 11 | 11 | Five questions | “Check your understanding.” |
| 12 | 12 | Summary and next step | “Rules explain; hybrids use both.” |

### Recording and Caption Notes

| Item | Guidance |
| --- | --- |
| **Pace** | Pause 3–5 seconds on slides 2, 4, 7, and 10. |
| **Answers** | Do not show answer boxes; reveal answers from presenter notes after the pause. |
| **Captions** | Keep captions to 1–2 lines; use the opening sentence of each note. |
| **Prolog** | Hold slide 4; read one query at a time. |
| **Diagram** | Hold slide 8; point to the neural stage, then the rule stage. |
| **Transitions** | Simple fades or cuts; no entrance animations are required. |

### Production Notes

| Item | Detail |
| --- | --- |
| **Recording method** | PowerPoint slideshow recording, OBS, or a screen recorder |
| **Resolution** | 1080p or higher |
| **Audio** | Optional voiceover; if no voice, captions must carry the explanation |
| **Font** | Arial for body, Consolas for code and labels |
| **Colour consistency** | Green strengths, red limits, magenta learning, yellow rules, mint hybrid |
| **Export format** | MP4 |
| **Length check** | If the cut passes 20 minutes, shorten the AlphaGeometry example, not the Prolog demo |

### Review Checklist

- [ ] Confirm all 12 slides open and the deck file is the submitted copy.
- [ ] Confirm the team name is **504 Gateway Time-out** and the filename matches.
- [ ] Check that body text and the 2ⁿ table are readable from the back.
- [ ] Verify slides 4, 7, 10, and 11 show no answers before the presenter reveals them.
- [ ] Check the Prolog fix: `abnormal(olly).` and `abnormal(sam).`
- [ ] Check the loan cases: Ben fails Rule 1; Carla fails Rule 1 on debts.
- [ ] Rehearse the hybrid diagram and the library-robot example.
- [ ] Confirm the summary resources point to the Study Guide and Test Bank.
- [ ] Record a 3-slide test and check caption readability.

### Next Steps

- **Content lead:** confirm the MYCIN rule count, Cyc wording, and AlphaGeometry claim.
- **Visual lead:** check the hybrid diagram and the 2ⁿ table at projection size.
- **Video lead:** choose voiceover or caption mode and record slides 2–4 as a test.
- **Reviewer:** rehearse the Prolog misconception and the task-sorting activity; flag any point where beginners may confuse “false” with “wrong.”
