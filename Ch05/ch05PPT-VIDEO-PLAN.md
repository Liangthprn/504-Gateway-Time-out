# PPT Slide Plan & Storyboard: Chapter 5 (Stage 2)

| Field | Value |
| --- | --- |
| **Project Module** | Software & Symbolic AI |
| **Source Content** | `ch05-expert-systems-and-search.md` |
| **Deck File** | `TeamName_Stage2_PPT_V1_Ch05.pptx` |
| **Owner** | Content Lead / Visual Design Lead |
| **Target Audience** | Complete beginners; large classroom; no programming background assumed |
| **Format** | 20 × 11.25 in widescreen, dark neon learning theme |
| **Total Slides** | 15 |
| **Estimated Run Time** | ~16 minutes |
| **Status** | Draft for team review |

## Purpose of This Document

This plan maps Chapter 5 into a 15-slide classroom deck. It is the shared reference for the teaching sequence, on-screen content, presenter notes, activities, and optional video recording.

The slides keep the main teaching points visual. Presenter notes carry the explanation, answers, timing, misconceptions, and resource links.

**Readability rule:** headings 48–56 pt, main statements 24–28 pt, table text 18–22 pt.

---

## Deck at a Glance

| Section | Slides | Purpose |
| --- | --- | --- |
| **Open** | 1–2 | Title, twenty-questions hook, roadmap |
| **Parts** | 3–5 | Expert-system diagram, four roles, forward vs backward |
| **Search** | 6–9 | Rules and goals, backward-chaining loop, search tree, trace |
| **Explain and practise** | 10–13 | Explanation, penguin trace, cat prediction, forward/backward choice |
| **Real system and close** | 14–15 | MYCIN, summary and next steps |

---

## Part 1: Open and Parts

### Slide 1: Title Slide

**Content on Slide:**
- Chapter 05: **Expert Systems & Search**
- Subtitle: how a rule engine becomes a program that asks questions, searches, and explains.
- Three outcomes: **NAME** the parts, **TRACE** backward chaining, **USE** MYCIN.
- Visual: goal `is it an eagle?` → R4 → conditions → answer.
- Team, stage and version information.

**Visuals / Layout:**
- Large title on the left.
- Search preview on the right: goal, rule, questions, answer.
- Bottom badges and team/version line.

**Presenter Notes:**
> Welcome to Chapter 5. You do not need to program. You should know what a fact and an if-then rule are; the chapter briefly recalls the rest.
>
> The card on the right previews backward chaining: start from a goal, find a rule that concludes it, and prove its conditions. The system asks only the questions it needs.
>
> Timing: about 30 seconds. Replace the team placeholder before submission.

---

### Slide 2: Hook and Roadmap — Twenty Questions, But Smarter

**Content on Slide:**
- Ask everything: many irrelevant questions, user gets tired, no search.
- Search for a goal: “Maybe it is an eagle. What must be true to prove that?”
- Ask only what the goal needs.
- Roadmap: **PARTS → BACKWARD → TRACE → USE**.

**Visuals / Layout:**
- Two contrast cards: ask everything vs search for a goal.
- Route strip across the bottom.

**Presenter Notes:**
> Ask the class: if you are thinking of an animal, should the system ask every yes/no question, or start from a possible answer and test it?
>
> The right side is backward chaining: pick a possible answer, find a rule that concludes it, and ask only the questions needed. Set the route: parts, backward, trace, use.
>
> Timing: about 2 minutes. Take two predictions.

---

### Slide 3: An Expert System Has Four Parts

**Content on Slide:**
- Domain expert → knowledge engineer → knowledge base.
- Knowledge base: rules + facts.
- Inference engine: applies rules, decides what to try next.
- User interface: asks and shows answers.
- Explanation: which rules fired, why the question was asked.

**Visuals / Layout:**
- Full-width Figure 5.1 on a white board.
- The diagram carries the architecture and arrows.
- No long paragraph on screen; notes explain it.

**Presenter Notes:**
> This is the architecture. The domain expert knows the subject; the knowledge engineer writes that knowledge down as rules.
>
> The inference engine reads the rules and facts, and decides what to try next. The user interface asks questions and shows the answer. The explanation records which rules fired and why a question was asked.
>
> Timing: about 2 minutes. Follow the arrows left to right.

---

### Slide 4: Who Does What?

**Content on Slide:**
- Knowledge base: rules and facts known so far.
- Inference engine: applies rules, decides what to try next.
- User interface: asks questions, shows the answer.
- Explanation: shows the rules and facts behind the answer.
- Domain expert knows; knowledge engineer writes rules.

**Visuals / Layout:**
- Four cards with role, one-line definition, and a small example.
- Bottom strip for domain expert → knowledge engineer.
- Callout: rules stay separate from the engine.

**Presenter Notes:**
> Name the four parts. The knowledge base holds rules and facts. The inference engine applies rules and controls the search. The user interface asks and answers. The explanation shows the reasoning.
>
> The domain expert knows the subject; the knowledge engineer interviews the expert and writes the rules. The rules stay separate from the engine.
>
> Timing: about 2 minutes. Ask which part would show “Has feathers?” on screen.
>
> Study Guide link: `ch05-expert-systems-and-search.md`, “Key terms.”

---

### Slide 5: Forward or Backward?

**Content on Slide:**
| | Forward | Backward |
| --- | --- | --- |
| Start | From the facts | From a goal |
| Asks | Nothing; facts are given | Only the facts it needs |
| Rules used | Every rule whose conditions are true | Only rules that help the goal |
| Good when | All data is already there | Facts must be asked from a person |

- This chapter uses backward chaining.

**Visuals / Layout:**
- Large comparison table.
- Bottom callout: a doctor tests an idea instead of asking everything.

**Presenter Notes:**
> Forward chaining starts from facts and fires every rule that can fire. Backward chaining starts from a goal and uses only useful rules.
>
> Backward is useful when the facts must come from a person. Forward is useful when all the data is already available.
>
> Timing: about 2 minutes. Ask which one a doctor would use.

---

## Part 2: The Search

### Slide 6: Four Rules, Two Goals

**Content on Slide:**
- R1: feathers → bird.
- R2: bird + cannot fly + swims → penguin.
- R3: bird → lays eggs.
- R4: bird + can fly + hunts other animals → eagle.
- Goals in order: penguin, then eagle.
- The user is thinking of an eagle; the system does not know that.

**Visuals / Layout:**
- Left: rule table.
- Right: goals in order and the hidden user answer.
- Note: R3 does not lead to a goal, so it is never used.

**Presenter Notes:**
> These are the penguin rules plus R4 for an eagle. The goals are penguin first, then eagle.
>
> R3 is ignored because it does not lead to either goal. That is a key difference from forward chaining, which would have fired it.
>
> The system does not know the user is thinking of an eagle. It must prove a goal by asking.
>
> Timing: about 2 minutes. Ask which goal is tried first.
>
> Study Guide link: `ch05-expert-systems-and-search.md`, “The rules and goals.”

---

### Slide 7: Backward Chaining, Step by Step

**Content on Slide:**
1. Pick the first goal.
2. Find a rule whose conclusion is that goal.
3. Prove the conditions left to right: known? use it. Another rule? sub-goal. Otherwise? ask the user.
4. All true? Fire and stop.
5. False? Dead end. Backtrack to the next path or goal.
- Search means trying paths one by one.
- A sub-goal is a condition that needs its own proof.

**Visuals / Layout:**
- Five numbered full-width steps.
- Colour progression blue → yellow → mint → coral.
- Bottom callout defines sub-goal.

**Presenter Notes:**
> This is the backward-chaining loop. Pick a goal, find a rule whose THEN matches it, and prove its conditions.
>
> If a condition is known, use it. If another rule can conclude it, make it a sub-goal. Otherwise ask the user. If all conditions are true, fire. If one is false, backtrack.
>
> Our engine checks left to right and stops at the first false condition; that is a depth-first search.
>
> Timing: about 2 minutes.

---

### Slide 8: A Map of the Search

**Content on Slide:**
- Search tree for the eagle example.
- Left branch: penguin → R2 → bird → R1 → feathers yes → cannot fly no → dead end; swims never asked.
- Backtrack; right branch: eagle → R4 → bird known → can fly yes → hunts yes → R4 fires.
- Legend: question, rule, proven, dead end, never needed, step number.

**Visuals / Layout:**
- Full-width Figure 5.2 on a white board.
- The image carries the tree and legend.

**Presenter Notes:**
> Read the numbers. The left branch tries penguin. R2 needs bird, which R1 proves after “has feathers” yes. Then “cannot fly” gets no, so it is a dead end; “swims” is never asked.
>
> The system backtracks to eagle. R4 needs bird (already known), can fly (yes), and hunts (yes), so R4 fires.
>
> Timing: about 3 minutes. Walk the numbers, not every arrow.

---

### Slide 9: One Dead End, One Answer

**Content on Slide:**
- Penguin branch: five steps ending in dead end; “swims” never asked.
- Eagle branch: backtrack, bird reused, ask can fly, ask hunts, R4 fires.
- Four questions total: feathers, cannot fly, can fly, hunts.
- Bird was reused; swims was skipped.

**Visuals / Layout:**
- Two-column trace: red dead-end branch and green success branch.
- Bottom callout counts the questions.
- Small note: the system remembers answers.

**Presenter Notes:**
> The penguin attempt proves “is a bird” but stops at “cannot fly” no. “Swims” is never asked.
>
> The eagle attempt reuses “is a bird” and asks only “can fly” and “hunts”; both yes, so R4 fires.
>
> Four questions total. That is the efficiency of backward chaining.
>
> Timing: about 2 minutes. Ask learners to count the questions.

---

### Slide 10: Why This Answer?

**Content on Slide:**
- Explanation: eagle because of R4; bird came from R1 and feathers yes; can fly and hunts were user answers.
- “Why did you ask that?”: “I am proving bird for penguin.”
- Backward chaining knows the goal, so it can explain the question as well as the answer.
- MYCIN could answer why and how.

**Visuals / Layout:**
- Left: explanation block in code style.
- Right: why-question panel.
- Bottom callout: a conclusion with reasons is easier to trust.

**Presenter Notes:**
> The explanation shows the answer, the rule that fired, and the supporting facts.
>
> Backward chaining always knows the goal it is working on. So it can answer “why did you ask that?” with “because I am proving this sub-goal for that goal.”
>
> MYCIN could answer both why and how.
>
> Timing: about 2 minutes. Ask a learner to read the explanation aloud.

---

## Part 3: Practice and Real System

### Slide 11: Trace a Penguin

**Content on Slide:**
- User answers: has feathers yes, cannot fly yes, swims yes.
- What questions are asked, in order?
- What is the answer? How many questions?
- Answers in presenter notes.

**Visuals / Layout:**
- Left: user answers.
- Right: 60-second challenge.
- Bottom callout: stop when the first goal is proven.

**Presenter Notes:**
> Answers: yes to has feathers, cannot fly, swims. The system asks three questions.
>
> R1 proves bird, then R2 proves penguin. The eagle goal is never tried because the first goal was already proven.
>
> Timing: about 2 minutes. Give 60 seconds, then take the trace.
>
> Study Guide link: `ch05-expert-systems-and-search.md`, “Try it yourself,” Exercise 1.

---

### Slide 12: What If It Is a Cat?

**Content on Slide:**
- The only answer is “has feathers: no.”
- Can the system still find an answer?
- How many questions will it ask? What will it answer?
- Answers in presenter notes.

**Visuals / Layout:**
- Left: the single fact and the cat question.
- Right: prediction prompts.
- Bottom callout: no rules cover a cat; the system cannot invent an answer.

**Presenter Notes:**
> With “has feathers: no,” R1 cannot fire, so “is a bird” cannot be proven. The penguin path is a dead end. The eagle path also needs bird, so it is a dead end.
>
> The system asks one question and answers “I cannot identify this animal.” It can only find answers its rules cover. A cat is outside the knowledge base.
>
> Timing: about 2 minutes. Take predictions before revealing.
>
> Study Guide link: `ch05-expert-systems-and-search.md`, “Try it yourself,” Exercise 2.

---

### Slide 13: Forward or Backward?

**Content on Slide:**
- A: help-desk program asks the customer questions.
- B: smart-home system receives sensor readings every minute.
- C: program checks scholarship conditions.
- Which direction fits? Why?
- One minute with a neighbour.

**Visuals / Layout:**
- Three scenario cards.
- Right-hand “Justify” panel.
- Answers in presenter notes.

**Presenter Notes:**
> A fits backward: there is a question and the facts must be asked. B fits forward: data arrives and the system finds everything that follows. C can fit backward because there is one goal and early stopping helps; forward also works if all data is available. Accept either with a good reason.
>
> Timing: about 2 minutes. Take one answer per scenario.
>
> Study Guide link: `ch05-expert-systems-and-search.md`, “Try it yourself,” Exercise 5.

---

### Slide 14: MYCIN Searched Backward

**Content on Slide:**
- Developed at Stanford in the early 1970s.
- Helped doctors identify bacteria and choose antibiotics.
- Several hundred rules, written with medical experts.
- Searched backward from a goal, asking only needed questions.
- Could answer “why did you ask?” and “how did you conclude?”
- Research system, not routine patient care.

**Visuals / Layout:**
- Left: what it did.
- Right: why it matters.
- Bottom callout: narrow, explainable, only as good as its rules.

**Presenter Notes:**
> MYCIN was developed at Stanford in the early 1970s. It helped doctors identify bacteria causing serious infections and choose antibiotics. It had several hundred rules written with medical experts.
>
> It searched backward and could answer why and how. It stayed a research system and was not used routinely with patients.
>
> Timing: about 2 minutes. Emphasise the same search idea, real stakes.

---

### Slide 15: Summary and Next Steps

**Content on Slide:**
- Four parts: KB, inference engine, UI, explanation.
- People: domain expert and knowledge engineer.
- Goal: backward chaining starts with a possible answer.
- Sub-goal: condition with its own proof.
- Dead end: backtrack.
- Explanation: rule chain shows why.
- One-line version: **Start from a goal. Ask only what you need. Backtrack at dead ends.**
- Next: Chapter 6 — Strengths, Limits & What Next.

**Visuals / Layout:**
- Six summary cards.
- Bottom one-line version and next-chapter card.
- Small resource line: Study Guide, video storyboard, image credits.

**Presenter Notes:**
> The chapter in six points. Four parts; two builder roles; one goal; sub-goals; dead ends and backtracking; explanation.
>
> One-line version: start from a goal, ask only what you need, backtrack at dead ends.
>
> Next, Chapter 6 looks at strengths and limits.
>
> Media credits: Figures 5.1 and 5.2 are from the Chapter 5 asset pack; wording follows `ch05-expert-systems-and-search.md` V2.0.

---

## Video Plan: Chapter 5 — Expert Systems and Search

| Field | Value |
| --- | --- |
| **Module** | Software & Symbolic AI |
| **Based on** | This slide plan and the 15-slide deck |
| **Format** | Slide recording with captions; optional voiceover from presenter notes |
| **Language** | English |
| **Target Duration** | ~16 minutes |
| **Status** | Draft |

### Structure and Timing

| Section | Slides | Est. Duration | Purpose |
| --- | --- | --- | --- |
| **Open** | 1–2 | ~2 min | Title, twenty-questions hook, roadmap |
| **Parts** | 3–5 | ~4 min | Architecture, four roles, forward vs backward |
| **Search** | 6–9 | ~5 min | Rules/goals, loop, search tree, trace |
| **Explain and practise** | 10–13 | ~3 min | Explanation, two traces, direction choice |
| **Real system and close** | 14–15 | ~2 min | MYCIN, summary |
| | **Total** | **~16 min** | |

> The target is 16 minutes. Trim the practice debriefs if needed; keep the search tree and trace.
### Scene-by-Scene Breakdown

| Scene | Slide | On-Screen Beat | Caption / Narration Cue |
| --- | --- | --- | --- |
| 1 | 1 | Title and search preview | “Expert systems and search.” |
| 2 | 2 | Ask everything vs search for a goal | “How should the system choose its next question?” |
| 3 | 3 | Expert-system parts diagram | “An expert system has four parts.” |
| 4 | 4 | Four role cards | “Who does what?” |
| 5 | 5 | Forward vs backward table | “Start from facts or from a goal.” |
| 6 | 6 | Rules and goals | “Four rules. Two goals.” |
| 7 | 7 | Five-step backward loop | “Search one path at a time.” |
| 8 | 8 | Search-tree diagram | “The penguin branch dies; the eagle branch succeeds.” |
| 9 | 9 | Two-column trace | “One dead end. One answer.” |
| 10 | 10 | Explanation block and why panel | “Why this answer?” |
| 11 | 11 | Penguin practice | “Trace the questions.” |
| 12 | 12 | Cat prediction | “What if no rule covers a cat?” |
| 13 | 13 | Three direction scenarios | “Forward or backward?” |
| 14 | 14 | MYCIN facts | “Same search idea, real stakes.” |
| 15 | 15 | Summary and next step | “Start from a goal; backtrack at dead ends.” |

### Recording and Caption Notes

| Item | Guidance |
| --- | --- |
| **Pace** | Pause 3–5 seconds on slides 2, 11, 12, and 13. |
| **Answers** | Do not show answer boxes; reveal answers from presenter notes after the pause. |
| **Captions** | Keep captions to 1–2 lines; use the opening sentence of each note. |
| **Diagram slides** | Hold slides 3 and 8 longer; walk the arrows slowly. |
| **Trace slides** | Hold slide 9; read one column at a time. |
| **Transitions** | Simple fades or cuts; no entrance animations are required. |

### Production Notes

| Item | Detail |
| --- | --- |
| **Recording method** | PowerPoint slideshow recording, OBS, or a screen recorder |
| **Resolution** | 1080p or higher |
| **Audio** | Optional voiceover; if no voice, captions must carry the explanation |
| **Font** | Arial for body, Consolas for rules and labels |
| **Colour consistency** | Dark background; blue questions, yellow rules, green success, red dead ends |
| **Export format** | MP4 |
| **Length check** | If the cut passes 18 minutes, trim the practice debriefs, not the search tree |

### Review Checklist

- [ ] Confirm all 15 slides open and the deck file is the submitted copy.
- [ ] Replace `[ADD TEAM NAME]` on the title slide.
- [ ] Check that body text and both diagrams are readable from the back.
- [ ] Verify slides 11–13 show no answers before the presenter reveals them.
- [ ] Check the trace: penguin branch dead-ends at “cannot fly”; eagle branch succeeds.
- [ ] Confirm “swims” is never asked in the eagle run.
- [ ] Check that the explanation on slide 10 matches the search tree.
- [ ] Rehearse the search-tree walk and the two-column trace.
- [ ] Check the Study Guide and video references on slide 15.
- [ ] Record a 3-slide test and check caption readability.

### Next Steps

- **Content lead:** confirm the rule set and the MYCIN facts.
- **Visual lead:** check the two diagram boards at projection size.
- **Video lead:** choose voiceover or caption mode and record slides 2–4 as a test.
- **Reviewer:** rehearse the search tree and the two traces; flag any point where the story loses a beginner.
