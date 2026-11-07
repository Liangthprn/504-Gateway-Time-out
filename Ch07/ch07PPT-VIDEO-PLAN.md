# PPT Slide Plan & Storyboard: Chapter 7 (Stage 2)

| Field | Value |
| --- | --- |
| **Project Module** | Software & Symbolic AI |
| **Source Content** | `ch07-symbolic-ai-in-real-life.md` |
| **Deck File** | `504_Gateway_Time-out_Stage2_PPT_V1_Ch07.pptx` (inside the ZIP `504_Gateway_Time-out_Stage2_PPT_V1.zip`) |
| **Team** | 504 Gateway Time-out |
| **Chapter Owner** | Elvina (@bnelvina-ai) |
| **Reviewer** | Meiji (@MeijiKJ) |
| **Target Audience** | Complete beginners; large classroom; no programming background assumed |
| **Format** | 20 × 11.25 in widescreen, dark neon learning theme |
| **Total Slides** | 14 |
| **Study Guide / Test Bank** | Unit 7 (Activities 7.1, 7.2); Ch7-TF1 to Ch7-OE2 |
| **Estimated Run Time** | ~28 minutes live (sum of the slide timings in the notes, including discussion) |
| **Status** | V1 for team review (final check before submission) |

## Purpose of This Document

This plan maps Chapter 7 into a 14-slide classroom deck. It is the shared reference for the teaching sequence, on-screen content, presenter notes, activities, and optional video recording.

The chapter answers: **where do rule-based systems actually get used, and why do people still choose them?** The deck tells that story through four cases: MYCIN, loan checking, XCON and chatbots.

**Readability rule:** the slides are 20 × 11.25 in, about 1.5 times a standard 13.33 × 7.5 in slide, so type is sized for that canvas: headings 48–56 pt, main teaching text 24–28 pt, code and table text 24 pt, small labels, footers and slide numbers smaller. The Visual lead checks the real deck at projection size, slide by slide; if text does not fit, split the slide or move detail to the notes. Do not shrink it.

---

## Deck at a Glance

| Section | Slides | Purpose |
| --- | --- | --- |
| **Open** | 1–2 | Title, “hidden in plain sight” hook, four uses |
| **Shape and cases** | 3–10 | Expert-system shape, loan trace, explanation, gaps/conflicts, MYCIN, XCON, chatbot |
| **Choose** | 11–12 | Task-sorting activity, rule-of-thumb comparison |
| **Close** | 13–14 | Quick checks, summary and next step |

**Timing check:** the slide timings in the presenter notes add up to about 28 minutes.

---

## Part 1: Open

### Slide 1: Title Slide

**Content on Slide:**
- Chapter 07: **Symbolic AI in Real Life**
- Subtitle: four places rule-based systems do real work — and what they still cannot do.
- Three outcomes: **RECOGNISE** four real uses, **TRACE** a loan policy, **SPOT** gaps and conflicts.
- Right card: rules at work in medicine, loans, computer orders and chatbots.
- Team 504 Gateway Time-out, Stage 2, V1.0.

**Visuals / Layout:**
- Large title on the left.
- “Rules at work” card on the right with four large rows.
- Bottom badges, team line, slide count.

**Presenter Notes:**
> Welcome to the final chapter of the module. The question is: where do rule-based systems actually get used, and why do people still choose them?
>
> The card previews four real uses: medical advice, business decisions, computer configuration and rule-based chatbots. They are not museum pieces; they are quietly inside real software.
>
> Timing: about 30 seconds. The team name comes from the module team.

---

### Slide 2: Hook — Not Old. Hidden in Plain Sight.

**Content on Slide:**
- Medical advice: MYCIN suggested antibiotics and explained why.
- Business rules: banks apply loan policies written as rules.
- Configuration: XCON checked computer orders for missing parts.
- Chatbots: phone menus match keywords and send a reply.
- All four need clear rules. All four can show their work.

**Visuals / Layout:**
- Four large use-case cards in a 2 × 2 grid.
- Icons for medical, business, configuration and chat.
- Bottom callout and a line about rules being written by people.

**Presenter Notes:**
> Four real uses. MYCIN advised on antibiotics. Banks use business rules engines for loans, discounts and benefits. XCON checked computer orders. Rule-based chatbots match keywords in customer messages.
>
> All four need knowledge that can be written down clearly, and all four can show which rule led to an answer.
>
> Timing: about 2 minutes. Ask which of the four they have interacted with.

---

## Part 2: Shape and Cases

### Slide 3: Four Parts, One Explainable Loop

**Content on Slide:**
- Figure 7.1: user, inference engine, knowledge base, explanation.
- Knowledge base · inference engine · user interface · explanation.
- The engine applies rules; the interface asks; the explanation records.
- Same shape, four different jobs: medicine, loans, computers, chat.

**Visuals / Layout:**
- Full-width Figure 7.1 (the parts of an expert system) on a white board.
- Large labels below the diagram.
- Bottom callout.

**Presenter Notes:**
> This is the shape of an expert system. The knowledge base holds rules and facts. The inference engine applies the rules. The user interface gives facts and reads the answer. The explanation records which rules fired.
>
> The knowledge is data, separate from the engine. That is why a policy change is a rule change, not a rewrite of the whole program.
>
> Timing: about 2 minutes. Follow the arrows left to right.

---

### Slide 4: A Policy, Traced in Two Rounds

**Content on Slide:**
- Applicant A: stable income, no missed payments, small amount.
- Figure 7.2 loan chain: starting facts → R1 → low risk → R3 → approve loan.
- Round 1 adds low risk.
- Round 2 adds approve loan.

**Visuals / Layout:**
- Full-width Figure 7.2 (applicant A as a chain) on a white board.
- No extra paragraph; the diagram is the explanation.

**Presenter Notes:**
> Applicant A has three starting facts. In round 1, R1 combines stable income and no missed payments and adds “low risk”. In round 2, R3 combines “low risk” and “amount is small” and adds “approve loan”. Round 3 adds nothing.
>
> Only the rules that fire for A are shown. R2 and R4 do not fire for A.
>
> Timing: about 2 minutes. Ask which fact is new in round 1.

---

### Slide 5: Same Policy. Different Applicant.

**Content on Slide:**
- A, approved:
  - Round 1: R1 → low risk
  - Round 2: R3 → approve loan
  - Round 3: stop
- B, human review:
  - Round 1: R2 → high risk
  - Round 2: R4 → send to human
  - Round 3: stop
- R1 does not fire for B: “no missed payments” is not a known fact.

**Visuals / Layout:**
- Two large trace cards, green and red.
- Round labels at 24 pt; trace content at 28 pt.
- Bottom callout.

**Presenter Notes:**
> Applicant B has income stable, has missed payments, amount small. R1 cannot fire because “no missed payments” is not known. R2 fires on “has missed payments” and adds “high risk”. In round 2, R4 sends the case to a human officer.
>
> This is the same policy, two different branches. The rule engine hands over what it cannot approve.
>
> Timing: about 2.5 minutes. Ask why “no missed payments” and “has missed payments” are separate facts.
>
> Study Guide link: Unit 7, Activity 7.1 starts from this loan policy.

---

### Slide 6: Why This Answer?

**Content on Slide:**
- Customer asks: “Why was my loan not approved automatically?”
- System answers: “Because R2 fired: you have missed payments.”
- Rule engine: add one rule; engine unchanged.
- Ordinary if/else: edit the function; add a new input.
- With hundreds of rules, separate data beats hidden logic.

**Visuals / Layout:**
- Left: customer question and explanation.
- Right: rule-engine change vs ordinary code change.
- Bottom callout.

**Presenter Notes:**
> The explanation is the rule chain. A customer can ask why, and the system can answer: R2 fired because you have missed payments. A regulator can audit the same chain.
>
> Adding a policy shows why the separation matters. In a rule engine, add one rule and leave the engine alone. In ordinary if/else code, edit the function, add an input, and retest the logic.
>
> For a tiny policy that never changes, plain if/else is fine. With hundreds of rules, the rule engine is easier to manage.
>
> Timing: about 2.5 minutes.

---

### Slide 7: Two Ways a Rule Set Goes Wrong

**Content on Slide:**
- **Gap:** C has stable income, no missed payments, large amount. R1 adds low risk; R3 needs small; R4 needs high risk. Only low risk — no loan decision.
- **Conflict:** R1 simplified to “income is stable”; D also has missed payments. Low risk and high risk; approve and send to human.
- The engine only adds facts. People must test and fix.

**Visuals / Layout:**
- Two large cards: gap and conflict.
- Bottom callout in coral.
- Answers/explanations in presenter notes.

**Presenter Notes:**
> A gap: applicant C has stable income, no missed payments and a large amount. R1 adds low risk. R3 needs a small amount; R4 needs high risk. Nothing decides the loan. The applicant is left without an answer.
>
> A conflict: simplify R1 to “income is stable” alone. Applicant D has stable income and missed payments. R1 adds low risk; R2 adds high risk. Then R3 approves and R4 sends to a human — two incompatible outcomes.
>
> Fix the gap with R5: IF amount is large THEN send to human. Fix the conflict by restoring “no missed payments” to R1.
>
> Timing: about 2.5 minutes. Ask which is worse: no answer or two answers.
>
> Study Guide link: Unit 7, Activity 7.1 (applicants E and F); chapter Exercises 2 and 3. Test Bank: Ch7-MC1, Ch7-OE1.

---

### Slide 8: MYCIN — Advice, Not Replacement

**Content on Slide:**
- 1970s Stanford: research program for serious bacterial infections.
- Hundreds of rules: written with medical experts; asked only needed questions.
- Why and how: a doctor could inspect the reasoning.
- Uncertainty: many conclusions carried a certainty number.
- It advised doctors. It did not replace them.

**Visuals / Layout:**
- Four fact cards in a 2 × 2 grid.
- Large central callout.
- Bottom line: not routine patient care; design lived on.

**Presenter Notes:**
> MYCIN was a Stanford research program from the 1970s. It helped doctors choose antibiotics for serious bacterial infections. It had several hundred rules written with medical experts and searched backward from a goal.
>
> A doctor could ask why a question was asked and how a conclusion was reached. MYCIN also attached certainty numbers, because medicine is rarely true or false.
>
> It was tested and performed well in studies, but it was not used routinely with patients. Its legacy is the design: knowledge base, inference engine, explanation.
>
> Misconception: expert systems replaced doctors. They did not; they advised, and a trained person checked.
>
> Timing: about 2 minutes.

---

### Slide 9: XCON — Configuration Chains

**Content on Slide:**
- Facts: has GPU, small case, small power supply.
- R1: GPU → strong PSU.
- R3: GPU + small case → cooling.
- R2: strong PSU + small PSU → replace.
- Round 1: R1 + R3 → strong PSU, extra cooling.
- Round 2: R2 → replace power supply.
- Round 3: stop.
- Thousands of rules. Powerful, but costly to keep correct.

**Visuals / Layout:**
- Three round cards across the slide.
- Rule lines above the cards at 24 pt.
- Bottom callout and chaining note.

**Presenter Notes:**
> XCON, originally called R1, was used by Digital Equipment Corporation in the early 1980s to check orders for VAX computers. It grew to thousands of rules.
>
> The invented mini example: with a GPU, a small case and a small power supply, R1 adds “needs strong power supply” and R3 adds “needs extra cooling” in round 1. R2 cannot fire yet because “needs strong power supply” is not known at the start. In round 2, R2 fires and adds “replace power supply”.
>
> Configuration problems are natural for rules because parts create requirements for other parts. The long-term problem: keeping thousands of rules correct as products changed.
>
> Timing: about 2 minutes.

---

### Slide 10: Chatbots Match Words, Not Meaning

**Content on Slide:**
- “How do I open an account?” → “We are open 9:00–17:00.”
- “I cannot log in to get my refund.” → “Refunds take 5 working days.”
- Why: “open” matches inside “open an account”; the first matching rule wins; the reply is prepared text.
- It returns an answer. It does not understand.
- Brittle: wrong answers, not just “I don’t know.”

**Visuals / Layout:**
- Left: two short conversations.
- Right: three reasons.
- Bottom callout.

**Presenter Notes:**
> ELIZA in 1966 matched keywords and returned prepared replies. Many phone menus and FAQ bots still do the same.
>
> The first conversation asks about opening an account. The keyword “open” matches inside “open an account”, so the bot returns opening hours. The keyword is too broad.
>
> The second message mentions logging in and a refund. The refund rule is earlier, so the refund answer wins. The first matching rule wins.
>
> The bot does not understand the message; it matches text and returns text. That is why it can be confidently wrong.
>
> Fix example: use phrases such as “opening hours” and “are you open” instead of the bare word “open”. It is better, but still not perfect.
>
> Timing: about 2.5 minutes.
>
> Study Guide link: Unit 7, Activity 7.2 (fix the chatbot); chapter Exercise 5. Test Bank: Ch7-TF3, Ch7-MC2.

---

## Part 3: Choose

### Slide 11: Which Approach Fits?

**Content on Slide:**
- A: check a tax form against written tax rules.
- B: read handwritten digits on bank cheques.
- C: apply a fixed company discount policy.
- D: flag card fraud, then decide what to do.
- Rules, learning, or both? Give one reason.

**Visuals / Layout:**
- Four large task cards in a 2 × 2 grid.
- One-minute pair discussion.
- Answers in presenter notes.

**Presenter Notes:**
> Answers: A rules — written tax law, exact and checkable. B learning — nobody can write rules for every handwriting style. C rules — a fixed policy, same answer every time, explainable. D both — a learned model gives a suspicion score, rules decide the action.
>
> Accept other answers if the reason refers to clear written knowledge versus messy pattern-based knowledge.
>
> Timing: about 2 minutes. Take one answer per task.
>
> Study Guide link: chapter “Try it yourself,” Exercise 1. Test Bank: Ch7-MC3.

---

### Slide 12: A Simple Rule of Thumb

**Content on Slide:**
- Use rules when: knowledge is clear, stable and written down; decisions must be explained or audited; the same input must give the same answer.
- Use learning when: input is messy; nobody can write the rules; patterns are hiding in many examples.
- Many systems use both: a score from learning, an action from rules.
- Fraud example: learned score → IF score high AND amount large → human review.

**Visuals / Layout:**
- Two large comparison cards.
- Bottom callout and fraud example.
- No small print.

**Presenter Notes:**
> Rule of thumb: rules fit when knowledge is clear, stable and written down, and when decisions must be explained or audited. Learning fits when the input is messy and nobody can write the rules by hand.
>
> Many real systems use both. A fraud system might use a learned model for a suspicion score, then clear rules for the action.
>
> Rules provide control and explanation; learning provides pattern recognition.
>
> Timing: about 2 minutes.

---

## Part 4: Close

### Slide 13: Five Quick Checks

**Content on Slide:**
1. In an expert system, the inference engine stores the rules. True or false?
2. Why might a bank prefer rules for loan decisions?
3. A chatbot answers “How do I open an account?” with opening hours. Why?
4. What is the difference between a gap and a conflict?
5. A rule fires when its conclusion is already known. True or false?

**Visuals / Layout:**
- Five wide question rows at 24 pt.
- No answers visible.
- Answers in presenter notes.

**Presenter Notes:**
> Answers: 1 false, the knowledge base stores rules; the inference engine applies them. 2 rules can show which policy led to a decision; the answer is consistent and auditable. 3 the keyword “open” is too broad and matches “open an account”. 4 a gap is a case no rule answers; a conflict is a case where rules give answers that cannot both be right. 5 false, a rule fires when all conditions are known and the conclusion is new.
>
> Timing: 2–3 minutes.
>
> Test Bank link: check 1 is Ch7-TF1; check 2 is Ch7-OE2; check 3 is Ch7-MC2; check 4 is Ch7-OE1; check 5 is chapter “Check your understanding” Q7.

---

### Slide 14: Four Things to Take With You

**Content on Slide:**
- Real uses: medical advice, loan policies, computer orders, chatbots.
- Forward chain: apply rules round by round; new facts feed the next round.
- Failure modes: gaps, conflicts, keywords that match too much.
- The fit: rules for clear, stable, explainable knowledge; learning for messy input.
- One-line version: **Rules fit clear, stable knowledge — and they can show their work.**
- Closing line: “Practise: Study Guide Unit 7 (Activities 7.1, 7.2) · Test Bank Ch7-TF1 to Ch7-OE2.”

**Visuals / Layout:**
- Four large summary cards in a 2 × 2 grid.
- One-line version in a wide strip.
- Closing line at 24 pt.

**Presenter Notes:**
> The final chapter in four points. Rule-based systems are used in medicine, business, configuration and chat. Forward chaining applies rules round by round. Rule sets fail through gaps, conflicts and keywords that are too broad. Rules fit clear, stable, explainable knowledge; learning fits messy input; many systems use both.
>
> One-line version: rules fit clear, stable knowledge — and they can show their work.
>
> This is the last chapter. Practise by changing the rules or starting facts in the loan and chatbot programs, and predict the output before running.
>
> Timing: about 1 minute.
>
> Resources: Study Guide Unit 7 (Activities 7.1 and 7.2) and chapter Exercises 1–7; Test Bank Ch7-TF1 to Ch7-OE2; video storyboard in `ch07PPT-VIDEO-PLAN.md`.

---

## Video Plan: Chapter 7 — Symbolic AI in Real Life

| Field | Value |
| --- | --- |
| **Module** | Software & Symbolic AI |
| **Based on** | This slide plan and the 14-slide deck |
| **Format** | Slide recording with captions; optional voiceover from presenter notes |
| **Language** | English |
| **Target Duration** | Not fixed (see open point). Live class time is ~28 minutes. |
| **Status** | Draft |

### Structure and Timing

| Section | Slides | Est. Duration | Purpose |
| --- | --- | --- | --- |
| **Open** | 1–2 | ~2.5 min | Title, hidden-in-plain-sight hook, four uses |
| **Shape and cases** | 3–10 | ~18 min | Expert-system shape, loan trace, explanation, failures, three cases |
| **Choose** | 11–12 | ~4 min | Task sorting, rule-of-thumb comparison |
| **Close** | 13–14 | ~3.5 min | Quick checks, summary |
| | **Total** | **~28 min live** | |

> To shorten the recording, shorten the XCON detail before cutting the loan trace or the chatbot failure.
> **Open point (video):** this video is a recording of the slides, so it repeats the deck. The team plan is 1–3 videos for the whole module. Sultanmurat and Jun decide whether to keep one recording per chapter, or to make one longer video from selected slides. Until then, the timings above are live class time; a recorded cut with shortened pauses will be shorter.


### Scene-by-Scene Breakdown

| Scene | Slide | On-Screen Beat | Caption / Narration Cue |
| --- | --- | --- | --- |
| 1 | 1 | Title and rules-at-work card | “Symbolic AI in real life.” |
| 2 | 2 | Four use-case cards | “Not old. Hidden in plain sight.” |
| 3 | 3 | Expert-system diagram | “Four parts, one explainable loop.” |
| 4 | 4 | Loan-chain diagram | “A policy, traced in two rounds.” |
| 5 | 5 | A/B trace cards | “Same policy. Different applicant.” |
| 6 | 6 | Customer question and policy change | “Why this answer?” |
| 7 | 7 | Gap and conflict cards | “Two ways a rule set goes wrong.” |
| 8 | 8 | MYCIN fact cards | “Advice, not replacement.” |
| 9 | 9 | XCON round cards | “Configuration chains.” |
| 10 | 10 | Chatbot conversation | “It matches words, not meaning.” |
| 11 | 11 | Four task cards | “Which approach fits?” |
| 12 | 12 | Rules vs learning cards | “A simple rule of thumb.” |
| 13 | 13 | Five questions | “Check your understanding.” |
| 14 | 14 | Four summary cards | “Rules explain; they show their work.” |

### Recording and Caption Notes

| Item | Guidance |
| --- | --- |
| **Text size** | Main text 24–28 pt, tables 24 pt; do not downscale the slides in the video. |
| **Pace** | Pause 3–5 seconds on slides 4, 5, 10, and 11. |
| **Answers** | Do not show answer boxes; reveal answers from presenter notes after the pause. |
| **Loan diagram** | Hold slide 4; follow R1, then R3. |
| **Chatbot** | Hold slide 10; read the two conversations before explaining the keyword problem. |
| **Transitions** | Simple fades or cuts; no entrance animations are required. |

### Production Notes

| Item | Detail |
| --- | --- |
| **Recording method** | PowerPoint slideshow recording, OBS, or a screen recorder |
| **Resolution** | 1080p or higher |
| **Audio** | Optional voiceover; if no voice, captions must carry the explanation |
| **Font** | Arial for body, Consolas for rules and labels |
| **Colour consistency** | Mint for rules/answers, blue for facts, red for failures, magenta for chat/learning |
| **Export format** | MP4 |
| **Length check** | Shorten XCON and the task debrief, not the loan trace |

### Review Checklist

- [ ] Confirm all 14 slides open and the deck file is the submitted copy.
- [ ] Confirm the team name is **504 Gateway Time-out** and the filename matches.
- [ ] Check the readability rule (main text 24–28 pt, tables 24 pt) on every teaching slide.
- [ ] Check both diagrams remain readable at projection size.
- [ ] Verify slides 5, 7, 10, 11, and 13 show no answers before the presenter reveals them.
- [ ] Check the loan trace: A approves; B goes to a human officer.
- [ ] Check the gap/conflict examples and fixes.
- [ ] Check the chatbot explanation: `open` is too broad; first match wins.
- [ ] Confirm the summary resources point to the Study Guide and Test Bank.
- [ ] Record a 3-slide test and check caption readability.

### Next Steps

- **Content lead:** confirm the MYCIN, XCON and ELIZA details.
- **Visual lead:** check both supplied diagrams at projection size and the readability rule.
- **Video lead:** choose voiceover or caption mode and record slides 4–6 as a test.
- **Reviewer:** rehearse the loan A/B branch and the chatbot keyword failure; flag any point where the large-text layout loses detail.
