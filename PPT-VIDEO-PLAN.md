# PPT Slide Plan & Storyboard: Chapter 4

| Field | Value |
| --- | --- |
| **Project Module** | Software & Symbolic AI |
| **Source Content** | `ch04-if-then-rules-and-reasoning.md` |
| **Target Audience** | Complete beginners (no programming background) |
| **Status** | Draft - Needs Review |
| **Owner** | Visual Design Lead / Content Lead |
| **Total Slides** | 12 |

## Purpose of this Document
This document maps the Markdown content of Chapter 4 into a visual presentation. It ensures that the PPT slides and the Video script are perfectly aligned. The **Speaker Notes** column will serve as the script for the video narration and the presenter notes in the PPT.

---

## Part 1: Introduction and Core Concepts

### Slide 1: Title Slide
*   **Content on Slide:** Chapter 4: If-Then Rules and Reasoning. Module: Software & Symbolic AI. Team Name.
*   **Visuals / Layout:** Clean title slide. Include a simple graphic: "IF [Icon] THEN [Icon]".
*   **Speaker Notes / Video Script:** Welcome! Today we are looking at how Symbolic AI thinks. It doesn't guess; it uses rules. By the end of this chapter, you'll be able to trace how a computer reaches a conclusion step-by-step.

### Slide 2: What is Symbolic AI?
*   **Content on Slide:** 
    *   AI stores knowledge as text symbols (e.g., "has feathers").
    *   The computer matches symbols; it doesn't "understand" them.
*   **Visuals / Layout:** Side-by-side comparison. A human brain icon looking at a bird vs. a computer text box displaying the raw text `"has feathers"`.
*   **Speaker Notes / Video Script:** Computers don't understand what a bird is. They just match text symbols. We call these symbols "facts."

### Slide 3: The If-Then Rule
*   **Content on Slide:** 
    *   **IF** [condition] **THEN** [conclusion]
    *   *Example:* **IF** it has feathers **THEN** it is a bird.
*   **Visuals / Layout:** Large, bold text highlighting the IF block (blue) and the THEN block (green).
*   **Speaker Notes / Video Script:** The simplest way to give a computer knowledge is an if-then rule. The "IF" part is the condition. The "THEN" part is the conclusion.

### Slide 4: Multiple Conditions (AND)
*   **Content on Slide:** 
    *   Rules can have multiple conditions joined by **AND**.
    *   *All* conditions must be true for the rule to fire.
    *   *Example:* **IF** it is a bird **AND** it cannot fly **AND** it swims **THEN** it is a penguin.
*   **Visuals / Layout:** Three green checkboxes next to the three conditions, with arrows pointing to the conclusion.
*   **Speaker Notes / Video Script:** If a rule has multiple conditions joined by "AND," every single one must be true for the rule to work.

---

## Part 2: The Mechanism

### Slide 5: Forward Chaining (The Loop)
*   **Content on Slide:** 
    *   Start with known facts.
    *   Apply rules to get new facts.
    *   Repeat until nothing new appears.
*   **Visuals / Layout:** Insert **Image 2** (The Flowchart: Start -> Is there a rule? -> Fire -> Repeat/Stop).
*   **Speaker Notes / Video Script:** How does the system actually work? We use a process called "Forward Chaining." We start with what we know and move forward, step-by-step.

### Slide 6: Rule Engine vs. Ordinary Code
*   **Content on Slide:** 
    *   **Ordinary code:** Programmer decides the order of checks.
    *   **Rule Engine:** Knowledge is stored as data; the engine decides what to fire.
*   **Visuals / Layout:** A simple two-column table comparing "Where is knowledge stored?" and "Who decides the order?".
*   **Speaker Notes / Video Script:** You might think this is just like `if/else` in coding. But in a rule engine, the rules are stored as data. You can add a new rule without rewriting the whole program.

### Slide 7: The Knowledge Base
*   **Content on Slide:** Facts + Rules = Knowledge Base.
*   **Visuals / Layout:** A graphic showing "Facts" (blue) and "Rules" (yellow) merging into a database cylinder labeled "Knowledge Base."
*   **Speaker Notes / Video Script:** Together, our list of facts and list of rules make up our Knowledge Base. 

---

## Part 3: Worked Example

### Slide 8: The Setup (Penguin Example)
*   **Content on Slide:** 
    *   **Rules:** R1 (feathers->bird), R2 (bird+cannot fly+swims->penguin), R3 (bird->lays eggs).
    *   **Starting Facts:** has feathers, cannot fly, swims.
*   **Visuals / Layout:** Display the rules and starting facts clearly on the left. Leave the right side blank.
*   **Speaker Notes / Video Script:** Let's put this into practice. Here are our rules and our starting facts. Take a moment to think: which rule can fire first?

### Slide 9: The Penguin Chain (Rounds 1 & 2)
*   **Content on Slide:** 
    *   **Round 1:** R1 fires -> adds "is a bird".
    *   **Round 2:** R2 and R3 fire -> adds "is a penguin" and "lays eggs".
*   **Visuals / Layout:** Insert **Image 1** (The Penguin Chain Diagram). Use animation so Round 1 appears first, then Round 2.
*   **Speaker Notes / Video Script:** In Round 1, only R1 can fire because we have feathers. Now we know "is a bird." Because of that, in Round 2, R2 and R3 can fire. This is the "chain" in forward chaining.

---

## Part 4: Active Learning & Summary

### Slide 10: Test Yourself (Part 1)
*   **Content on Slide:** 
    *   **Rules:** R1 (cloudy+humid->rain), R2 (rain->umbrella), R3 (rain+windy->raincoat).
    *   **Facts:** cloudy, humid, windy.
    *   *What happens?*
*   **Visuals / Layout:** Show the rules and facts. Include a "Pause" icon or a "Click to reveal" animation for the answer.
*   **Speaker Notes / Video Script:** Pause the video here and try this yourself. What fires in Round 1? What fires in Round 2? *(Pause)* Round 1: R1 fires. Round 2: R2 and R3 fire.

### Slide 11: Test Yourself (Part 2 - The Trick)
*   **Content on Slide:** 
    *   **Rules:** Same as Slide 10.
    *   **Facts:** ONLY cloudy and windy.
    *   *What happens?*
*   **Visuals / Layout:** Same layout as the previous slide, but with a question mark graphic.
*   **Speaker Notes / Video Script:** Let's try again. What if we only know it's cloudy and windy? *(Pause)* The answer is nothing happens. R1 needs "humid" to fire. The system doesn't guess; it only concludes what the facts and rules allow.

### Slide 12: Summary
*   **Content on Slide:** 
    1. If-Then rules state: IF conditions are met, THEN add a conclusion.
    2. Forward chaining fires rules in rounds until nothing new appears.
    3. Systems only conclude what their rules and facts strictly allow.
*   **Visuals / Layout:** Clean bullet points with simple icons for Rules, Rounds, and Limitations.
*   **Speaker Notes / Video Script:** To summarize: We use if-then rules, we fire them in rounds using forward chaining, and the system can only tell us what the rules and facts strictly allow.

---
**Next Steps for the Team:**
*   [ ] Content Lead: Review to ensure accuracy matches `ch04-if-then-rules-and-reasoning.md`.
*   [ ] Visual Lead: Begin designing the PPT based on this structure.
*   [ ] Video Lead: Review the Speaker Notes to prepare the recording script.

# Video Plan: Chapter 4 — If-Then Rules and Reasoning

| Field | Value |
| --- | --- |
| **Module** | Software & Symbolic AI |
| **Based on** | `PPT-VIDEO-PLAN.md` (Presentation Slide Plan) |
| **Format** | Slide recording with on-screen text and animations (no voiceover) |
| **Language** | English |
| **Owner** | Video Lead (Sultanmurat) |
| **Status** | Draft |

---

## 1. Video Overview

The video walks a complete beginner through Chapter 4 using the 12-slide presentation as the visual base. Because there is no voiceover, every explanation appears as **on-screen text or animated captions** timed to match the slide transitions. The viewer should be able to follow the full logic of if-then rules and forward chaining by reading the screen alone.

---

## 2. Structure and Timing

| Section | Slides | Est. Duration | Purpose |
| --- | --- | --- | --- |
| **Intro** | 1 | ~15 sec | Title, topic, module |
| **Core Concepts** | 2–4 | ~1.5 min | Symbolic AI, if-then rules, AND conditions |
| **Mechanism** | 5–7 | ~2 min | Forward chaining, rule engine vs code, knowledge base |
| **Worked Example** | 8–9 | ~2 min | Penguin example step-by-step |
| **Active Learning** | 10–11 | ~2 min | Two exercises with pause and reveal |
| **Summary** | 12 | ~30 sec | Three key takeaways |
| | **Total** | **~8 min** | |

---

## 3. Scene-by-Scene Breakdown

### Scene 1 — Title (Slide 1)
- **On screen:** Chapter title, module name, team name.
- **Text caption:** "How does Symbolic AI think? It uses rules, not guesses."
- **Animation:** Fade in title → fade in caption → hold 3 sec.
- **Transition:** Fade to next.

### Scene 2 — What is Symbolic AI? (Slide 2)
- **On screen:** Human brain icon vs. computer text box with `"has feathers"`.
- **Text captions (sequential):**
  1. "Computers don't understand what a bird is."
  2. "They match text symbols. We call these symbols 'facts.'"
- **Animation:** Show comparison graphic → caption 1 appears (3 sec) → caption 2 appears (3 sec).

### Scene 3 — The If-Then Rule (Slide 3)
- **On screen:** IF (blue) → THEN (green) structure with bird example.
- **Text captions:**
  1. "The IF part is the condition."
  2. "The THEN part is the conclusion."
- **Animation:** IF block slides in → THEN block slides in → example appears below.

### Scene 4 — Multiple Conditions / AND (Slide 4)
- **On screen:** Three checkboxes → conclusion arrow → penguin.
- **Text caption:** "Every condition must be true for the rule to fire."
- **Animation:** Checkboxes appear one by one with checkmarks → arrow → conclusion.

### Scene 5 — Forward Chaining (Slide 5)
- **On screen:** Flowchart (Start → Is there a rule? → Fire → Repeat/Stop).
- **Text captions:**
  1. "Start with known facts."
  2. "Apply rules to get new facts."
  3. "Repeat until nothing new appears."
- **Animation:** Flowchart builds step by step, captions appear alongside each step.

### Scene 6 — Rule Engine vs. Ordinary Code (Slide 6)
- **On screen:** Two-column comparison table.
- **Text caption:** "In a rule engine, rules are stored as data. You can add a new rule without rewriting the program."
- **Animation:** Left column appears → right column appears → caption.

### Scene 7 — Knowledge Base (Slide 7)
- **On screen:** Facts (blue) + Rules (yellow) → Knowledge Base (database icon).
- **Text caption:** "Facts + Rules = Knowledge Base."
- **Animation:** Two blocks merge into one.

### Scene 8 — Penguin Example Setup (Slide 8)
- **On screen:** Rules R1, R2, R3 listed on the left. Starting facts on the right.
- **Text caption:** "Which rule can fire first? Think before the next slide."
- **Animation:** Rules appear → facts appear → caption with pause (3 sec).

### Scene 9 — Penguin Chain: Rounds 1 & 2 (Slide 9)
- **On screen:** Chain diagram showing rounds.
- **Text captions:**
  1. "Round 1: R1 fires → adds 'is a bird.'"
  2. "Round 2: R2 and R3 fire → adds 'is a penguin' and 'lays eggs.'"
- **Animation:** Round 1 highlights and resolves → pause → Round 2 highlights and resolves.

### Scene 10 — Exercise 1 (Slide 10)
- **On screen:** Rules R1 (cloudy+humid→rain), R2 (rain→umbrella), R3 (rain+windy→raincoat). Facts: cloudy, humid, windy.
- **Text caption:** "Pause and try this yourself."
- **Animation:** Rules and facts appear → "PAUSE" icon holds for 5 sec → answer reveals:
  - "Round 1: R1 fires → rain."
  - "Round 2: R2 and R3 fire → umbrella, raincoat."

### Scene 11 — Exercise 2: The Trick (Slide 11)
- **On screen:** Same rules. Facts: ONLY cloudy and windy.
- **Text caption:** "What happens now? Pause and think."
- **Animation:** "PAUSE" icon holds 5 sec → answer reveals:
  - "Nothing fires. R1 needs 'humid.' The system does not guess."

### Scene 12 — Summary (Slide 12)
- **On screen:** Three key points with icons.
- **Text captions:**
  1. "If-then rules: IF conditions are met, THEN add a conclusion."
  2. "Forward chaining fires rules in rounds until nothing new appears."
  3. "The system only concludes what facts and rules allow."
- **Animation:** Points appear one by one → hold final slide 5 sec.

---

## 4. Production Notes

| Item | Detail |
| --- | --- |
| **Recording method** | Screen-record the finished PPT slideshow with animations |
| **Caption style** | White or light text on semi-transparent dark bar at the bottom of each slide |
| **Font** | Same font family as the PPT for consistency |
| **Transitions** | Simple fades between slides; avoid distracting effects |
| **Pause screens** | Exercises (Slides 10–11): show a countdown or "PAUSE" graphic for 5 seconds |
| **Export format** | MP4, 1080p |
| **Suggested tools** | PowerPoint (record slideshow) or OBS Studio (screen capture) |

---

## 5. Dependencies and Next Steps

- [ ] Wait for the finished PPT from Visual Design Lead.
- [ ] Review that all speaker notes are converted to on-screen captions.
- [ ] Do a test recording of 2–3 slides to check caption readability and timing.
- [ ] Record full video.
- [ ] Review with the team before final export.
