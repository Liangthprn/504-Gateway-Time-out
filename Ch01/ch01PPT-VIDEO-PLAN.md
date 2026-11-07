# PPT Slide Plan & Storyboard: Chapter 1 (Stage 2)

| Field | Value |
| --- | --- |
| **Project Module** | Software & Symbolic AI |
| **Source Content** | `ch01-what-is-software.md` |
| **Deck File** | `504_Gateway_Time-out_Stage2_PPT_V1_Ch01.pptx` (all chapter decks go into one ZIP named `504_Gateway_Time-out_Stage2_PPT_V1.zip`, numbered in teaching order, as the teacher asks for several decks) |
| **Owner** | Content Lead / Visual Design Lead |
| **Target Audience** | Complete beginners; large classroom; no programming background assumed |
| **Format** | 20 × 11.25 in widescreen, dark neon learning theme |
| **Total Slides** | 18 |
| **Estimated Run Time** | ~33 minutes in class (sum of the slide timings in the notes, including discussion). A 15-minute video needs a shorter cut: see "Video Plan" |
| **Status** | Draft for team review |

## Purpose of this Document

This document maps Chapter 1 into the final 18-slide classroom deck. It is the shared reference for the teaching sequence, slide content, presenter notes, activities, and optional video recording.

The slides are designed for projection in a large room. They carry the main teaching points, diagrams, and activity prompts; the presenter notes carry the fuller explanation, timing, answers, misconceptions, and resource links.

**Readability rule (changed to match the teacher's guide of about 28–32 pt or larger for main text):** headings are 52–56 pt, main statements and card text are at least 28 pt, supporting labels are at least 20 pt. Only footers and page numbers may be smaller. If text does not fit, split the slide or move the detail to the notes. Do not shrink it.

---

## Deck at a Glance

| Section | Slides | Purpose |
| --- | --- | --- |
| **Open and foundations** | 1–6 | Hook, roadmap, hardware vs software, instructions, input–process–output, software families |
| **Layers and the Tap Send chain** | 7–11 | How a program runs, the Tap Send setup, chain diagram, trace, comparison |
| **Inside a program** | 12–14 | Program vs data, the tip calculator, and why order matters |
| **Practice and close** | 15–18 | Hardware/software sort, application/system sort, five checks, summary and next steps |

---

## Part 1: Open and Foundations

### Slide 1: Title Slide

**Content on Slide:**
- Chapter 01: **What Is Software?**
- Subtitle: “The instructions behind every tap.”
- Four outcomes: **SPOT** hardware vs software, **TRACE** a tap through the layers, **READ** a small program, **TEST** yourself with five quick checks (the same four steps as the route on slide 2).
- Visual preview: app → operating system → hardware.
- Team, stage, and version information, written exactly as: **504 Gateway Time-out · Stage 2 · V1.0**.

**Visuals / Layout:**
- Large title on the left; “THE STACK” card on the right.
- Bottom badges: “No programming needed” and team/version line.
- The stack previews the chapter but does not reveal the full trace.

**Presenter Notes:**
> Welcome to Chapter 1. You do not need any programming background. We are answering one question: what is software, and where does it sit inside a device?
>
> The stack on the right previews the story: an app, an operating system, and a hardware chip. Do not explain the full chain yet — that is the mystery we will solve.
>
> Timing: about 30 seconds. Replace the team placeholder before submission.

---

### Slide 2: Hook and Roadmap — One Tap, Four Questions

**Content on Slide:**
- **You tap Send. The message disappears in under a second. What had to happen?**
- Four questions:
  1. What is the device made of?
  2. What is the invisible part?
  3. How do the layers hand off?
  4. What does a program do?
- Roadmap: **SPOT → TRACE → READ → TEST**.

**Visuals / Layout:**
- Four large question cards across the slide.
- Bottom route strip maps the lesson sequence.
- No answer revealed yet.

**Presenter Notes:**
> Begin with a show of hands: who has tapped Send and wondered what actually happened? Take two or three predictions, but do not confirm them.
>
> Explain that the lesson answers the four questions on the cards. The route is spot, trace, read, test. Tell learners that the Tap Send example will return later, and they will trace the whole chain before the end.
>
> Timing: about 2 minutes. Common misconception: learners often say “the app sends the message.” Hold that answer until slide 9.

---

### Slide 3: Hardware vs Software

**Content on Slide:**
- **Hardware:** physical parts you can touch — screen, battery, processor.
- **Software:** instructions that tell the hardware what to do, plus the files those instructions need.
- Piano analogy: piano = hardware; sheet music = software.
- Drop test: “If you can drop it on your foot, it is hardware.”

**Visuals / Layout:**
- Two large cards with a VS badge.
- Blue hardware card and mint software card.
- Example chips and a wide piano-analogy callout.

**Presenter Notes:**
> Hardware is the physical side: screen, battery, processor, Wi-Fi chip. You can touch it and drop it.
>
> Software is instructions plus the files they need. You cannot touch it, but it is stored on hardware as files.
>
> Use the piano analogy: the piano makes sound; the music decides which sound. Watch for the misconception that a file is hardware. The file lives on hardware; the instructions inside it are software.
>
> Timing: about 2 minutes.

---

### Slide 4: Instructions Become Programs

**Content on Slide:**
- **Instruction:** one exact step, such as “add 20 + 2.”
- **Program:** an ordered list of instructions for one job.
- **Software:** programs plus the files they need.
- A computer follows each instruction exactly, one after another.
- Data is what the program works on.

**Visuals / Layout:**
- Left: Instruction → Program → Software stack.
- Right: a short “add, store, show” sequence.
- Bottom note: the computer follows steps; it does not understand the goal.

**Presenter Notes:**
> An instruction is one small, exact step. A program is an ordered list for one job. Software is broader: programs plus files such as images and settings.
>
> The right side shows why order matters. The computer does not read the whole list and guess the goal; it takes the next instruction, carries it out, and moves on.
>
> Data is what the program works on: numbers, words, photos, messages. Program and data are separate.
>
> Timing: about 2 minutes. Transition: now that we know the invisible part, look at the shape almost every program follows.

---

### Slide 5: Input → Process → Output

**Content on Slide:**
- **Input:** data that goes in — “20 + 2 tapped.”
- **Process:** the work the program does — “add the numbers.”
- **Output:** the result that comes out — “22 on screen.”
- Same pattern in messaging: type “Hi!” → build message → message ready.

**Visuals / Layout:**
- Three wide cards connected by arrows.
- Each card has a step number, icon, example, and short explanation.
- Bottom strip compares calculator and messaging examples.

**Presenter Notes:**
> Most programs follow an input–process–output pattern. A calculator takes taps as input, works out the answer, and shows it as output.
>
> The messaging app is the same shape: you type “Hi!”, the app builds the message, and “message ready” comes out.
>
> This is a reading strategy for almost any program: what goes in, what happens, what comes out.
>
> Timing: about 2 minutes.

---

### Slide 6: Application vs System Software

**Content on Slide:**
- **Application software** helps you do a task: browser, messaging app, photo editor, game.
- **System software** manages the hardware and gives other software a way to use it.
- The main system software is the **operating system**: Windows, macOS, Linux, Android, iOS.
- Apps ask the OS; the OS uses the hardware.

**Visuals / Layout:**
- Two family cards, magenta for applications and yellow for system software.
- Bottom layer strip: Apps → Operating System → Hardware.
- Callout: a browser is an app, even though it feels built in.

**Presenter Notes:**
> Application software helps you do a task. System software manages the hardware and gives apps a way to use it. The main system software is the operating system.
>
> Apps usually ask the operating system to use the hardware instead of controlling it directly. The OS is the manager in the middle, not the app you tap.
>
> A browser is an app, even though it feels built in.
>
> Timing: about 2 minutes. Transition: now open an app and follow what the computer does.

---

## Part 2: Layers and the Tap Send Chain

### Slide 7: How a Program Runs

**Content on Slide:**
- Storage keeps programs and files when the device is off.
- Memory is the working space while the program runs.
- The processor repeats: next instruction → carry it out → repeat.
- Stop when there is no next instruction, or the user closes the app.
- A real processor can repeat this loop billions of times a second.

**Visuals / Layout:**
- Left: Figure 1.1 flowchart on a white board.
- Right: Storage, Memory, The Loop.
- Bottom note covers the simplification about screen apps waiting for taps.

**Presenter Notes:**
> When you open an app, the computer copies its program from storage into memory. Storage keeps things when the device is off; memory is the working space while it runs.
>
> Then the processor repeats one loop: is there a next instruction? If yes, carry it out and go round again. If no, stop.
>
> The diagram is simplified: real processors run incredibly fast, and screen apps often wait for the next tap.
>
> Timing: about 2 minutes.

---

### Slide 8: Tap Send — Three Layers

**Content on Slide:**
- Messaging app (application): works out what message to send.
- Operating system (system): manages the Wi-Fi chip.
- Wi-Fi chip (hardware): turns data into a radio signal.
- Ready at start: you type “Hi!”, you tap Send, Wi-Fi is on.
- The app hands the message to the operating system.

**Visuals / Layout:**
- Left: three-row table of layer, kind, and job.
- Right: ready-at-start fact chips and a prediction question.
- Bottom callout: the app does not control the chip.

**Presenter Notes:**
> Here is the worked example. You type “Hi!” and tap Send; Wi-Fi is already on, so three things are ready at the start.
>
> The app is application software: it builds the message. The operating system is system software: it manages the Wi-Fi chip. The chip is hardware: it turns data into a radio signal.
>
> Ask: what can the app do by itself? It can build the message, but it cannot control the chip.
>
> Timing: about 2 minutes.

---

### Slide 9: The Tap Send Chain

**Content on Slide:**
- One layer hands off to the next.
- App builds the message → OS manages the Wi-Fi chip → chip sends the signal.
- Blue = starting facts; yellow = software; green = new results; grey = hardware.
- “Why didn’t the app send it? Because only the OS controls the Wi-Fi chip.”

**Visuals / Layout:**
- Full-width Figure 1.2 chain diagram.
- Three colour-coded notes below: App, OS, Chip.
- Strong bottom callout.

**Presenter Notes:**
> This is the same example as a chain. Blue boxes are what is ready at the start; yellow circles are software; green boxes are new results; grey is hardware.
>
> The app produces “message is ready.” That result goes to the OS, which produces “Wi-Fi chip is told to send.” That result goes to the hardware, which produces the radio signal.
>
> The key sentence: the app only knows how to build a message. The layers have to cooperate.
>
> Video link: Chapter 1 video, Tap Send chain scenes (video title and file name to be confirmed by Sultanmurat).
>
> Timing: about 2 minutes. This resolves the opening question; pause and let it land.

---

### Slide 10: Three Steps, One Chain

**Content on Slide:**
- Step 1: app acts → “message is ready.”
- Step 2: OS acts → “Wi-Fi chip is told to send.”
- Step 3: hardware acts → “radio signal leaves the phone.”
- Step 1’s result is step 2’s input.
- Simplification: real phones also read touch and use the internet.

**Visuals / Layout:**
- Four-column trace table: step, ready at start, who acts, result.
- Rows colour-coded by layer.
- Bottom callout explains the chain rule.

**Presenter Notes:**
> This table is the trace. The app produces “message is ready”; that result becomes available to the OS; the OS produces “Wi-Fi chip is told to send”; then the hardware produces the radio signal.
>
> Notice that step 2 needs the result of step 1. That is what “a result becomes an input” means.
>
> This is simplified; a real phone also reads the touchscreen and uses the internet.
>
> Timing: about 2 minutes.

---

### Slide 11: Hardware vs Software Comparison

**Content on Slide:**
| | Hardware | Software |
| --- | --- | --- |
| What is it? | Physical parts | Instructions and files |
| Can you touch it? | Yes | No, but it is stored on hardware |
| How do you change it? | Repair or replace the part | Install an update or edit the program |
| Examples | Screen, battery, processor, Wi-Fi chip | Messaging app, browser, OS, game |

- Closing line: “Hardware without software is silent; software without hardware has nowhere to run.”

**Visuals / Layout:**
- Large comparison table.
- Blue hardware column and mint software column.
- One closing callout.

**Presenter Notes:**
> Hardware is physical: you can touch it, repair it or replace it. Software is instructions and files: you cannot touch it directly, but you can update or edit it.
>
> Both are needed. Hardware without software is silent; software without hardware has nowhere to run.
>
> Timing: about 1.5 minutes. Transition: now zoom in from the whole system to a small program.

---

## Part 3: Inside a Program

### Slide 12: Program vs Data

**Content on Slide:**
- The program is the list of instructions; it does not change.
- The data is the information you feed it.
- Same program, two runs:
  - price 20.00, tip 10% → Tip 2.0, Total 22.0
  - price 50.00, tip 20% → Tip 10.0, Total 60.0
- Variables are names that hold values.

**Visuals / Layout:**
- Left: four program lines.
- Right: two run cards with different data.
- Bottom callout: program is the list, data is what you feed it.

**Presenter Notes:**
> A program and its data are separate. The program is the list of instructions; the data is the information those instructions work on.
>
> The instructions do not change. With price 20.00 and tip 10 percent, the total is 22.0. With price 50.00 and tip 20 percent, the total is 60.0.
>
> Change the data, not the instructions, and the same program gives a different answer.
>
> Timing: about 2 minutes.

---

### Slide 13: A Program You Can Read

**Content on Slide:**
- Subtitle: “Input, process, output, in nine short lines.” (The code on the slide has nine lines, not eleven.)
```python
# Input
price = 20.00
tip_percent = 10

# Process
tip = price * tip_percent / 100
total = price + tip

# Output
print("Tip:", tip)
print("Total:", total)
```
- Output: `Tip: 2.0` / `Total: 22.0`
- `=` means “store this value in this name.”

**Visuals / Layout:**
- Large code block on the left.
- Right: Input, Process, Output, “store not equals.”
- Bottom-right output box.

**Presenter Notes:**
> This is the tip program. The top is input: price and tip_percent store the starting numbers. The middle is process: tip is calculated, then total adds price and tip. The bottom is output: print shows the result.
>
> In code, `=` means “store this value under this name,” not mathematical equality. The names are variables.
>
> Expected output: Tip: 2.0 and Total: 22.0. The program has no indentation; it runs top to bottom.
>
> Study Guide link: Study Guide Unit 1, Activity 1.2 (Predict, then break the tip program). The line-by-line table is in Chapter 1, “What every line does.”
>
> Timing: about 2 minutes.

---

### Slide 14: Order Matters

**Content on Slide:**
- Works:
  ```python
  tip = price * tip_percent / 100
  total = price + tip
  print("Total:", total)
  ```
- Broken:
  ```python
  total = price + tip
  tip = price * tip_percent / 100
  print("Total:", total)
  ```
- Error: `NameError: name 'tip' is not defined`
- The computer reaches `total` before `tip` exists.

**Visuals / Layout:**
- Left: two small code panels, “WORKS” and “BROKEN.”
- Right: red error panel with explanation.
- Bottom callout: order is part of meaning.

**Presenter Notes:**
> Exercise 5 moves `total = price + tip` above the line that calculates `tip`. The program stops with `NameError: name 'tip' is not defined`.
>
> The computer runs lines in order. When it reaches `total`, the name `tip` does not exist yet because the line that creates it has not run.
>
> Order matters: the same instructions can work or fail depending on where they appear.
>
> Study Guide link: Study Guide Unit 1, Activity 1.2, step 3 (move the line and predict). Chapter 1: “Try it yourself,” Exercise 5.
>
> Timing: about 2 minutes.

---

## Part 4: Practice and Close

### Slide 15: Practice — Hardware or Software?

**Content on Slide:**
- Eight items: keyboard, web browser, battery, Android, spreadsheet app, Wi-Fi chip, touchscreen, photo editing app.
- Prompt: **Which four are hardware? Which four are software?**
- Hint: “Can you drop it on your foot?”
- Answers and explanations are in the presenter notes.

**Visuals / Layout:**
- Eight large item chips.
- A wide pause/sort panel with a 30-second instruction.
- No answer boxes on screen.

**Presenter Notes:**
> Hardware: keyboard, battery, Wi-Fi chip and touchscreen. Software: web browser, Android, spreadsheet app and photo editing app.
>
> The drop test is a memorable first filter, not a perfect definition. Ask why Android is software even though it comes preinstalled: it is a set of instructions that manages the hardware.
>
> Timing: about 2 minutes. Give 30 seconds of pair thinking, then take answers by show of hands.
>
> Study Guide link: Chapter 1, “Try it yourself,” Exercise 1. Test Bank: Ch1-MC2 asks the same idea in a new form.

---

### Slide 16: Practice — Application or System Software?

**Content on Slide:**
- Six items: Windows, Google Chrome, Linux, calculator app, iOS, video game.
- Prompt: **Which three are applications? Which three are system software?**
- Hint: “Does it do a task, or manage the hardware?”
- Answers and explanations are in the presenter notes.

**Visuals / Layout:**
- Six large item chips.
- A wide pause/sort panel.
- No answers on screen before the vote.

**Presenter Notes:**
> Application software: Google Chrome, a calculator app and a video game. System software: Windows, Linux and iOS.
>
> The hint is the question: does it help me do a task, or does it manage the hardware for other programs? A browser is a big, important app, but it is still an app.
>
> Timing: about 2 minutes. Vote item by item, then explain the browser case.
>
> Study Guide link: Chapter 1, “Try it yourself,” Exercise 2. Test Bank: Ch1-MC1 asks the same idea in a new form.

---

### Slide 17: Five Quick Checks

**Content on Slide:**
1. Software is the physical parts of a computer. True or false?
2. A computer follows a program’s instructions exactly, in order. True or false?
3. A web browser is which kind of software?
4. In the Tap Send chain, which step is done by hardware?
5. How is software different from hardware?

- Answers and explanations are in the presenter notes.

**Visuals / Layout:**
- Five wide question rows, no answers visible.
- Large question text.
- Bottom instruction: “Answer silently or on paper.”

**Presenter Notes:**
> Answers: 1 false, that is hardware. 2 true. 3 application software. 4 step 3, where the Wi-Fi chip turns data into a radio signal. 5 hardware is physical; software is instructions and files.
>
> Ask learners to explain their answers in their own words. The goal is to use the vocabulary, not memorise a sentence.
>
> Timing: 2–3 minutes. Take answers by show of hands, then explain before moving on.
>
> These five questions are the “Check your understanding” questions of Chapter 1. For new practice, point to the Test Bank: Ch1-TF1 to Ch1-TF3 and Ch1-MC1 to Ch1-MC3 (file 504_Gateway_Time-out_TestBank_Chapter1_Jun.docx).

---

### Slide 18: Summary and Next Steps

**Content on Slide:**
- Hardware is physical; software is instructions and files.
- A program is an ordered list of instructions.
- Most programs follow input → process → output.
- Applications do tasks; system software manages the hardware.
- Runtime: storage → memory → repeat the next instruction.
- Layers: apps ask the OS; the OS uses the hardware.
- One-line version: **Hardware is the instrument. Software is the music.**
- Back to the start: the tap on Send needed an app, an operating system and a chip, and each result fed the next layer. (This answers the four questions of slide 2.)
- Next: Chapter 2 — Programs, Algorithms & Decisions.
- Footer line, exactly: **Study Guide: Unit 1 (Activities 1.1 and 1.2) · Test Bank: Ch1-TF1 to Ch1-MC3 · Video: Chapter 1 video [title to be confirmed]**

**Visuals / Layout:**
- Six summary cards.
- Bottom “one-line version” and “Next” card.
- Small footer line with Study Guide, Test Bank, and video references.

**Presenter Notes:**
> Here is the whole chapter in six points. Hardware is physical; software is instructions and files. Programs are ordered instructions. Most programs follow input, process, output. Applications do tasks; system software manages hardware. At runtime, storage → memory → repeat. Apps ask the OS; the OS uses the hardware.
>
> One-line version: hardware is the instrument, software is the music.
>
> First answer the opening question: tapping Send needed an app, an operating system and a chip, and each result fed the next layer. Next, Chapter 2 looks at programs, algorithms and decisions. The Study Guide Unit 1 has two activities (trace a tap on Play, and predict then break the tip program). The Test Bank has six new questions for practice.
>
> Timing: about 1 minute.
>
> Media credits: Figures 1.1 and 1.2 are from the Chapter 1 asset pack (assets/ch01-how-software-runs.png and assets/ch01-tap-send-chain.png); the wording follows `ch01-what-is-software.md` V2.0.

---

## Video Plan: Chapter 1 — What Is Software?

| Field | Value |
| --- | --- |
| **Module** | Software & Symbolic AI |
| **Based on** | This slide plan and the 18-slide deck |
| **Format** | Slide recording with captions; optional voiceover from presenter notes |
| **Language** | English |
| **Target Duration** | ~15 minutes (a cut of the deck: the slide timings in class add up to about 33 minutes) |
| **Status** | Draft. Open point for Sultanmurat and Jun: the team plan is 1 to 3 videos for the whole module, and the teacher wants a hook, a demo, a "pause and predict" moment and a conclusion. A plain recording of these slides repeats the deck. Decide whether this is Video 01 (overview) or only a practice recording. |

### Structure and Timing

| Section | Slides | Est. Duration | Purpose |
| --- | --- | --- | --- |
| **Open** | 1–2 | ~2 min | Title, hook, and roadmap |
| **Foundations** | 3–6 | ~3 min | Hardware vs software, instructions, input–process–output, software families |
| **Layers and chain** | 7–11 | ~4 min | Runtime loop, Tap Send, chain, trace, comparison |
| **Program** | 12–14 | ~3 min | Program vs data, code, order |
| **Practice and close** | 15–18 | ~3 min | Two sorts, quick checks, summary and resources |
| | **Total** | **~15 min** | |

> The timings above are rehearsal estimates. Keep the chain and code explanations intact; trim practice debriefs if the lesson is running long.

### Scene-by-Scene Breakdown

| Scene | Slide | On-Screen Beat | Caption / Narration Cue |
| --- | --- | --- | --- |
| 1 | 1 | Title and stack preview | “What is software? It is the instructions behind every tap.” |
| 2 | 2 | Four question cards and route | “You tap Send. What had to happen?” |
| 3 | 3 | Hardware/software cards, piano callout | “Hardware is what you can touch. Software tells it what to do.” |
| 4 | 4 | Instruction → program → software | “A computer follows exact steps, in order.” |
| 5 | 5 | Input, process, output cards | “Most programs share the same simple shape.” |
| 6 | 6 | Application/system cards, layer strip | “Apps do tasks. The operating system manages the machine.” |
| 7 | 7 | Runtime flowchart | “Open an app, copy it into memory, repeat the next instruction.” |
| 8 | 8 | Three-layer Tap Send table | “One tap needs three layers.” |
| 9 | 9 | Full Tap Send chain | “The result of one step becomes the input of the next.” |
| 10 | 10 | Trace table | “Follow what is ready, who acts, and what changes.” |
| 11 | 11 | Hardware/software comparison | “Both are needed — and you change them in different ways.” |
| 12 | 12 | Program lines and two runs | “Same instructions, new data, new answer.” |
| 13 | 13 | Tip code and output | “A program you can read: input, process, output.” |
| 14 | 14 | Works vs broken code; `NameError` | “Move one line, and the program breaks.” |
| 15 | 15 | Eight item chips; pause panel | “Sort first. Do not reveal the answer yet.” |
| 16 | 16 | Six item chips; pause panel | “Task or manager? Vote, then explain.” |
| 17 | 17 | Five question rows | “Answer silently, then check the notes.” |
| 18 | 18 | Six summary cards and next steps | “Hardware is the instrument; software is the music.” |

### Recording and Caption Notes

| Item | Guidance |
| --- | --- |
| **Pace** | Pause 3–5 seconds on slides 2, 15, 16, and 17 so viewers can think. |
| **Answers** | Do not show answer boxes. Reveal answers verbally from the presenter notes after the pause. |
| **Captions** | Keep captions to 1–2 lines; use the bold opening sentence of each note as the caption. |
| **Transitions** | Simple fades or cuts; the deck needs no entrance animations. |
| **Diagram slides** | Hold slides 7 and 9 longer; let viewers read the arrows. |
| **Code slides** | Hold slides 13–14; point to the changed line, do not scroll. |
| **Highlighting** | If editing, add a subtle highlight to the row being discussed on slides 8–10. |

### Production Notes

| Item | Detail |
| --- | --- |
| **Recording method** | PowerPoint slideshow recording, OBS, or a screen recorder |
| **Resolution** | 1080p or higher |
| **Audio** | Optional voiceover; if no voice, captions must carry the explanation |
| **Font** | Arial for body, Consolas for code and labels |
| **Colour consistency** | Dark background; blue hardware, mint software, yellow system, magenta application |
| **Export format** | MP4 |
| **Length check** | If the cut passes 17 minutes, trim the practice debriefs, not the chain or code explanation |

### Review Checklist

- [ ] Confirm all 18 slides open and the deck file is the submitted copy.
- [ ] Replace `[ADD TEAM NAME]` on the title slide.
- [ ] Check body text from the back of a classroom at presentation size.
- [ ] Confirm both diagrams are sharp and their labels are readable.
- [ ] Check that slides 15–17 show no answers before the presenter reveals them.
- [ ] Verify the code output on slides 13–14: `Tip: 2.0`, `Total: 22.0`, and the `NameError`.
- [ ] Check that the trace on slide 10 matches the chain on slide 9.
- [ ] Rehearse slides 2–6 and 15–18 with the presenter notes.
- [ ] Check the Study Guide, Test Bank, and video references on slide 18.
- [ ] Record a 3-slide test and check caption readability.

### Next Steps

- **Content lead:** confirm definitions, examples, and the Chapter 2 hand-off.
- **Visual lead:** check the two diagram boards and the code panels at projection size.
- **Video lead:** choose voiceover or caption mode and record slides 2–5 as a test.
- **Reviewer:** rehearse the hook and the Tap Send chain; note any place where the story loses a beginner.
