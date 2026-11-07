# PPT Slide Plan & Storyboard: Chapter 6 (Stage 2)

| Field | Value |
| --- | --- |
| **Project Module** | Software & Symbolic AI |
| **Source Content** | `ch06-strengths-limits-and-what-comes-next.md` (V2.0, Python version) |
| **Deck File** | `504_Gateway_Time-out_Stage2_PPT_V1_Ch06.pptx` (inside the ZIP `504_Gateway_Time-out_Stage2_PPT_V1.zip`) |
| **Team** | 504 Gateway Time-out |
| **Chapter Owner** | Arna |
| **Reviewer** | Meiji |
| **Target Audience** | Complete beginners; large classroom; no programming background assumed |
| **Format** | 20 × 11.25 in widescreen, dark neon learning theme |
| **Total Slides** | 12 |
| **Study Guide / Test Bank** | Unit 6 (Activities 6.1, 6.2); Ch6-TF1 to Ch6-MC3 |
| **Estimated Run Time** | ~25 minutes live (sum of the slide timings in the notes, including discussion) |
| **Status** | V1 for team review (final check before submission) |

## Purpose of This Document

This plan maps Chapter 6 into a 12-slide classroom deck. It is the shared reference for the teaching sequence, on-screen content, presenter notes, activities, and optional video recording.

The chapter has two jobs: celebrate what rules do well, then show exactly where they break. The last third introduces hybrid AI as the constructive answer.

**Readability rule:** the slides are 20 × 11.25 in, about 1.5 times a standard 13.33 × 7.5 in slide, so type is sized for that canvas: headings 48–56 pt, main teaching text 24–28 pt, code and table text 24 pt, small labels, footers and slide numbers smaller. The Visual lead checks the real deck at projection size, slide by slide; if text does not fit, split the slide or move detail to the notes. Do not shrink it.

---

## Deck at a Glance

| Section | Slides | Purpose |
| --- | --- | --- |
| **Open** | 1–2 | Title, “perfect assistant freezes” hook, roadmap |
| **Strengths and limits** | 3–5 | Ticket-checker explanation, Python bird brittleness, bottleneck/explosion/no learning |
| **Compare and choose** | 6–7 | Symbolic vs machine learning, task-sorting activity |
| **Hybrid** | 8–10 | Hybrid diagram, real examples, design activity |
| **Close** | 11–12 | Quick checks, summary and next step |

**Timing check:** the slide timings in the presenter notes add up to about 25 minutes.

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
- Ticket checker (Worked example 1):
  - Rule 1: age ≤ 25 AND student card valid → eligible for the student price.
  - Rule 2: eligible AND weekday → half price.
  - Mei: age 20, valid card, weekday → half price.
- Strength 1: explains itself through the rule chain.
- Strength 2: needs no training data.
- Strength 3: easy to correct — edit the rule.

**Visuals / Layout:**
- Left: ticket chain, facts, result, explanation.
- Right: three strength cards.
- Bottom callout: transparency is the superpower.

**Presenter Notes:**
> Mei is eligible because Rule 1 fires (age 20, valid card), then Rule 2 fires (eligible and weekday), so she gets half price.
>
> Three strengths: it explains itself; it needs no training data; it is easy to correct. If the cinema raises the age limit to 30, one number changes; nothing is retrained, and Ben becomes eligible.
>
> Timing: about 2.5 minutes. Ben is 30 with a valid card: Rule 1 did not fire, so he is told exactly why. Carla is 22 with a valid card but it is not a weekday: Rule 1 fires, Rule 2 does not.
>
> Study Guide link: Unit 6, Activity 6.1; chapter “Strengths of Symbolic AI,” Worked example 1 and Exercise 1.

---

### Slide 4: Perfect Rules, Wrong World

**Content on Slide:**
- Python program (Worked example 2):
  ```python
  birds = {"tweety", "pingu", "olly", "sam"}
  exceptions = {"pingu"}

  def flies(animal):
      return (animal in birds
              and animal not in exceptions)
  ```
- Predict for tweety, pingu, olly, sam and robin: True or False?
- What does `False` mean for robin?
- Fix the program so olly and sam are False.

**Visuals / Layout:**
- Left: code block labelled PYTHON.
- Right: prediction prompts.
- Bottom callout: a missing exception is invisible to the system.

**Presenter Notes:**
> Predict before running: tweety True; pingu False; olly True (wrong, an ostrich); sam True (wrong, a sparrow with a broken wing); robin False because robin is not in the set of birds at all.
>
> Fix: add "olly" and "sam" to `exceptions`. Then both print False.
>
> Key misconception: `False` here means “I cannot show it from my facts,” not “false in the real world.” This is the closed-world assumption: what the system was not told is treated as not the case.
>
> Timing: about 3 minutes. Give 30 seconds to predict, then reveal and ask why.
>
> Study Guide link: Unit 6, Activity 6.2 (the same idea with mammals); chapter “Limits of Symbolic AI,” Worked example 2. Offline fallback: the expected output block in the chapter.

---

### Slide 5: Three More Walls

**Content on Slide:**
- **Knowledge bottleneck:** experts are busy, disagree, and cannot always explain what they know. MYCIN’s rules were written by hand with doctors (XCON’s large rule set is in Chapter 7).
- **Combinatorial explosion:** n yes/no questions → 2ⁿ situations.
  - 5 → 32
  - 10 → 1,024
  - 20 → 1,048,576
  - 30 → 1,073,741,824
- **No common sense or learning:** rules do not improve from experience; vague cases are awkward. The Cyc project has spent many years writing everyday knowledge by hand.
- More rules is not a cure. Four limits stack up.

**Visuals / Layout:**
- Three warning cards across the slide.
- Middle card contains the 2ⁿ table.
- Bottom callout: four limits stack up.

**Presenter Notes:**
> The other three limits. The knowledge acquisition bottleneck: experts are busy, disagree, and cannot always explain their knowledge. MYCIN needed its rules written by hand with doctors, and XCON’s large rule set became hard to keep correct (Chapter 7).
>
> Combinatorial explosion: n yes/no questions produce 2ⁿ situations. Five is only 32, but 20 is over a million. Writing one rule per situation is impossible.
>
> No common sense or learning: people know thousands of everyday facts. The Cyc project has spent many years writing them by hand (Lenat, 1995). Rules also do not improve from experience, and they cannot recognise a face or speech from raw pixels.
>
> Timing: about 2.5 minutes. Ask the class to guess 2²⁰ before revealing.
>
> Study Guide link: chapter “Limits of Symbolic AI,” Worked example 3 and Exercise 3.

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
| Outside its knowledge? | Fails or says nothing | Guesses from similar examples, and may be wrong |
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
> Study Guide link: chapter “Symbolic AI and machine learning, side by side.”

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
> Study Guide link: chapter “Try it yourself,” Exercise 4.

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
- **Plant care:** leaf photo → network → “leaf is yellow, leaf has spots”; plus “soil is dry” → rules → water the plant, remove the spotted leaves (Worked example 4).
- The network sees. The rules know. The explanation shows the reasoning.

**Visuals / Layout:**
- Two example cards.
- Bottom callout.

**Presenter Notes:**
> AlphaGeometry combines a language model that suggests ideas with a symbolic geometry engine that checks each logical step. It was built to solve olympiad-level geometry problems, and the symbolic part keeps each step of the proof checkable (Trinh et al., 2024; Content lead to check the wording against the paper).
>
> The plant-care example is everyday: a network turns a leaf photo into symbols such as “leaf is yellow” and “leaf has spots”; rules combine that with “soil is dry” and produce advice and an explanation. In our code the network’s output is written by hand, to show the idea.
>
> Timing: about 2 minutes. Ask which part is learned and which is written.

---

### Slide 10: Design a Hybrid

**Content on Slide:**
- School library robot: recognise a book, then choose a shelf and say why.
- Neural part: input = photo of the book cover; output = the book’s subject, or “unknown”.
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
> Neural part: input is the photo; output is the subject, such as “Biology,” or “unknown.” It needs many example photos.
>
> Rule part: input is subject and age level; output is shelf and reason. Sample rules: IF subject = Biology AND level = beginner THEN shelf = A3. IF subject is unknown THEN shelf = “Ask the librarian.”
>
> Timing: 3 minutes — 2 minutes designing, 1 minute sharing.
>
> If the robot shelves a book wrongly, check the neural output first; if it is correct, the rule is wrong.
>
> Study Guide link: chapter “Try it yourself,” Exercise 5.

---

## Part 5: Close

### Slide 11: Five Quick Checks

**Content on Slide:**
1. A rule-based system can show which rules led to its conclusion. True or false?
2. If the bird program prints `robin flies: False`, robins cannot fly in the real world. True or false?
3. Adding more rules always makes a rule-based system more reliable. True or false?
4. Which task suits machine learning best: tax rules, or handwritten digits?
5. In a hybrid plant-care system, what is the neural network's job?

**Visuals / Layout:**
- Five wide question rows.
- No answers visible.
- Answers in presenter notes.

**Presenter Notes:**
> Answers: 1 true, that is the rule chain. 2 false, the program only means “robin is not in my facts”; the closed-world assumption treats what it was not told as not the case. 3 false, more rules can conflict and are harder to maintain. 4 handwritten digits — raw perception with many examples. 5 turn the leaf photo into symbols such as “leaf is yellow.”
>
> Timing: 2–3 minutes. Take answers by show of hands.
>
> Test Bank links: checks 1–3 are Ch6-TF1, Ch6-TF2 and Ch6-TF3; check 5 is Ch6-MC3; check 4 is chapter Exercise 4(b). More: Ch6-MC1 and Ch6-MC2.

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
- Next: Chapter 7 — Symbolic AI in Real Life.

**Visuals / Layout:**
- Six summary cards.
- Bottom one-line version and next-step card.
- Resource line: Study Guide, Test Bank, video storyboard, further reading.

**Presenter Notes:**
> The chapter in six points. Rules explain. They need no training data. They are brittle outside their knowledge. Knowledge must be hand-written, so there is a bottleneck. The number of rules can explode. Hybrid AI combines learned perception with symbolic reasoning.
>
> The one-line version: rules explain, learning perceives, hybrids use both.
>
> Next, Chapter 7 is the last chapter: it shows where rule-based systems are used today, with the strengths and limits from this chapter in real cases.
>
> Timing: about 1 minute.
>
> Resources: Study Guide Unit 6; Test Bank Ch6-TF1 to Ch6-MC3.
>
> Media credits: Figure 6.1 is from the Chapter 6 asset pack; examples follow Chapter 6 V2.0; Cyc and AlphaGeometry references are in the chapter.

---

## Video Plan: Chapter 6 — Strengths, Limits and What Comes Next

| Field | Value |
| --- | --- |
| **Module** | Software & Symbolic AI |
| **Based on** | This slide plan and the 12-slide deck |
| **Format** | Slide recording with captions; optional voiceover from presenter notes |
| **Language** | English |
| **Target Duration** | Not fixed (see open point). Live class time is ~25 minutes. |
| **Status** | Draft |

### Structure and Timing

| Section | Slides | Est. Duration | Purpose |
| --- | --- | --- | --- |
| **Open** | 1–2 | ~2.5 min | Title, freezing-assistant hook, roadmap |
| **Strengths and limits** | 3–5 | ~8 min | Ticket explanation, Python brittleness, other limits |
| **Compare and choose** | 6–7 | ~4 min | Symbolic vs ML, task-sorting activity |
| **Hybrid** | 8–10 | ~7 min | Diagram, real examples, design activity |
| **Close** | 11–12 | ~3.5 min | Quick checks, summary |
| | **Total** | **~25 min live** | |

> To shorten the recording, shorten the AlphaGeometry example before cutting the bird-program demo.
> **Open point (video):** this video is a recording of the slides, so it repeats the deck. The team plan is 1–3 videos for the whole module. Sultanmurat and Jun decide whether to keep one recording per chapter, or to make one longer video from selected slides. Until then, the timings above are live class time; a recorded cut with shortened pauses will be shorter.


### Scene-by-Scene Breakdown

| Scene | Slide | On-Screen Beat | Caption / Narration Cue |
| --- | --- | --- | --- |
| 1 | 1 | Title and trade-off card | “What rules give, and what they cost.” |
| 2 | 2 | Rule robot vs new situation | “The perfect assistant freezes.” |
| 3 | 3 | Ticket chain and three strengths | “What rules do better.” |
| 4 | 4 | Python bird program and predictions | “Perfect rules, wrong world.” |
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
| **Bird program** | Hold slide 4; read one animal at a time. |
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
| **Length check** | Shorten the AlphaGeometry example, not the bird-program demo |

### Review Checklist

- [ ] Confirm all 12 slides open and the deck file is the submitted copy.
- [ ] Confirm the team name is **504 Gateway Time-out** and the filename matches.
- [ ] Check the font sizes against the readability rule (main text 24–28 pt, tables and code 24 pt).
- [ ] Check that body text and the 2ⁿ table are readable from the back.
- [ ] Verify slides 4, 7, 10, and 11 show no answers before the presenter reveals them.
- [ ] Check the bird-program fix: add "olly" and "sam" to `exceptions`.
- [ ] Check the ticket cases: Mei gets half price; Ben fails Rule 1 (age 30); Carla passes Rule 1 but Rule 2 does not fire (not a weekday).
- [ ] Rehearse the hybrid diagram and the library-robot example.
- [ ] Confirm the summary resources point to the Study Guide and Test Bank.
- [ ] Record a 3-slide test and check caption readability.

### Next Steps

- **Content lead:** confirm the Cyc wording and the AlphaGeometry claim against the chapter references.
- **Visual lead:** check the hybrid diagram and the 2ⁿ table at projection size.
- **Video lead:** choose voiceover or caption mode and record slides 2–4 as a test.
- **Reviewer:** rehearse the closed-world misconception and the task-sorting activity; flag any point where beginners may confuse “False” with “wrong.”
