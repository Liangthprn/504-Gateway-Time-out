# Chapter 1: What Is Software?

| Field | Value |
| --- | --- |
| Module | Software & Symbolic AI |
| Owner | Loh Jun Hoong (@junhoong) |
| Version | V3.0 |
| Status | Reviewed |
| Last reviewed by | Meiji (@MeijiKJ), 2026-11-28, on the V3.0 version |

## Who this chapter is for

A complete beginner. You do not need to know how to program or how a computer works inside. Everything you need is explained here. Chapter 2 (Programs, Algorithms and Decisions) builds on this chapter. A short version of the main ideas is in the key terms below.

## Learning objectives

After this chapter, a learner can:

1. Explain in plain words what software is, and how it differs from hardware.
2. Describe a program as a list of instructions that a computer follows in order.
3. Name the two main kinds of software (system software and application software) and give examples of each.
4. Trace, step by step, what happens when you use an app on a device.

## Key terms

| Term | Plain-language definition |
| --- | --- |
| Hardware | The physical parts of a computer or phone that you could touch, such as the screen, the battery and the processor. |
| Software | The instructions that tell hardware what to do, together with the files those instructions need. You cannot touch it, but it is stored on hardware. |
| Instruction | One small, exact step a computer can carry out, such as "add these two numbers" or "show this letter on the screen". |
| Program | A list of instructions, written in a particular order, to do one job. |
| Data | The information a program works with, such as a price, a photo or a typed message. |
| Input | Data that goes into a program, for example what you type or tap. |
| Output | Data that comes out of a program, for example text on the screen or a sound. |
| Storage | Where programs and files are kept, even when the device is switched off. |
| Memory | The working space where a program is held while it is running. It is usually emptied when the device is switched off. |
| Run (execute) | To carry out the instructions of a program. |
| Application software (app) | Software you use to do a task, such as a web browser, a messaging app or a game. |
| System software | Software that manages the hardware and gives other software a way to use it. |
| Operating system (OS) | The main piece of system software. Examples: Windows, macOS, Linux, Android, iOS. |

## Explanation

A computer or phone has two sides. **Hardware** is the physical side: the screen, the battery, the chips inside. **Software** is the side made of instructions. One way to picture it: a piano is hardware, and the sheet music is software. The piano can make sounds, but it is the music that decides which sounds. Software has no weight or colour, but it is not magic: it is stored on the hardware as files.

A computer does not guess what you mean. It follows instructions **exactly**, one after another. A single instruction is very small, for example "add these two numbers" or "show this letter on the screen". A list of instructions that does one job is a **program**. Software is made of programs, plus the files they need to work, such as images and settings.

Most programs follow the same pattern:

```
input  ->  process  ->  output
```

For example, a calculator app takes your taps as **input**, works out the answer (the **process**) and shows it on the screen as **output**.

There are two main kinds of software:

- **Application software** (apps) helps you do a task: browse the web, send a message, edit a photo.
- **System software** looks after the hardware. The main piece is the **operating system**. Apps usually ask the operating system to use the hardware for them, instead of controlling the hardware themselves.

When you open an app, the computer copies its program from **storage** into **memory**. Then it repeats one simple loop: take the next instruction, carry it out, and go on to the next, until there are no more.

![Flowchart of how a program runs: open the app and copy it into memory, check whether there is a next instruction, carry it out and repeat, or stop when there are none left.](../assets/ch01-how-software-runs.png)

_Figure 1.1. How a program runs. Read it from the top. The loop on the left is what "repeat" means._

Two simplifications to keep in mind. First, a real processor goes around this loop very fast, often billions of times a second. Second, many apps with a screen do not stop by themselves: they keep waiting for your next tap until you close them. In this chapter, "stop" means the program has finished or you closed it.

## Worked example: what happens when you tap Send

Imagine you type "Hi!" in a messaging app on a phone and tap **Send**. Three things work together:

| Layer | Kind | Its job in this example |
| --- | --- | --- |
| Messaging app | Application software | Works out what message to send. |
| Operating system | System software | Manages the Wi-Fi chip, so the app does not have to. |
| Wi-Fi chip | Hardware | Turns data into a radio signal. |

Things ready at the start: **you type "Hi!"**, **you tap Send**, **Wi-Fi is on**.

| Step | What is ready at the start | Who acts | Result |
| --- | --- | --- | --- |
| 1 | you type "Hi!", you tap Send, Wi-Fi is on | The app | message is ready |
| 2 | the above, plus message is ready | The operating system | the Wi-Fi chip is told to send |
| 3 | the Wi-Fi chip is told to send | The hardware (Wi-Fi chip) | a radio signal leaves the phone |

Why the app did not send the message in step 1: the app only knows how to build a message. It does not control the Wi-Fi chip. It had to hand the message to the operating system first. This is the "chain": the result of one layer becomes the input of the next.

![Diagram of the tap Send example: typing Hi, tapping Send and Wi-Fi being on feed the app and the operating system, which produce message is ready, then the Wi-Fi chip is told to send, then a radio signal leaves the phone.](../assets/ch01-tap-send-chain.png)

_Figure 1.2. The same example as a chain. Blue boxes are what is ready at the start, yellow circles are software (the app and the operating system), green boxes are new results, and the grey box is the hardware doing the physical work. Notice that "message is ready" is a result first, and then becomes an input to the operating system._

This example is simplified. In a real phone, the operating system also reads your tap from the touchscreen and tells the app about it, and the message then travels over the internet to other computers. We stop at the phone to keep the example short.

## Hardware vs software

Both are needed. The difference is what each one is, and how you change it.

| | Hardware | Software |
| --- | --- | --- |
| What is it? | Physical parts | Instructions and files |
| Can you touch it? | Yes | No (but it is stored on hardware) |
| How do you change it? | Repair or replace the part | Install an update or edit the program |
| Examples | Screen, battery, processor, Wi-Fi chip | Messaging app, web browser, operating system, a game |

A useful test: if you can drop it on your foot, it is hardware.

## Level-up: languages, translators and machine code

A computer's processor (CPU) understands only **machine code**: long lists of numbers. Nobody enjoys writing those, so people invented programming languages that look more like human words, and **translators** that turn them into machine code. The ideas of this chapter still hold at this lower level: a program is an ordered list of instructions, and the data is kept separate from the instructions.

Instructions on cards are older than computers. In the 1800s a loom read holes punched in cards to decide which threads to lift: the same idea as a program, a list of simple instructions that a machine follows without thinking. Early computers were programmed the same way, with one punched card for every program line, so one typing mistake meant punching a new card.

### Compiler and interpreter

| | Compiler (for example C) | Interpreter (for example Python) |
| --- | --- | --- |
| What it does | Translates the whole program into machine code first, then you run the result | Reads and runs the program step by step |
| Good for | Programs that must run fast | Trying things out and fixing them quickly |
| Usual cost | You must compile again after every change | Usually slower to run |

(Real Python mixes both ideas inside, but this picture is enough for a beginner.)

```
You write                 A TRANSLATOR                 MACHINE CODE
Python / C / JavaScript -> interpreter or compiler  -> numbers the CPU can run
```

### Why are there so many languages?

No language is best at everything. Each one is a trade-off between easy to read, fast to run and good at one kind of job.

| Language | Typical use | Why people choose it |
| --- | --- | --- |
| Python | Learning, data, AI, quick scripts | Short, readable lines. Great for beginners. |
| C / C++ | Operating systems, games, devices | Very fast and close to the hardware, but easier to make serious mistakes. |
| JavaScript | Web pages in your browser | It is the language every browser can run. |
| SQL | Asking questions of databases | Made for one job: finding and changing stored data. |
| Prolog | Facts and rules (Symbolic AI) | You state what is true, the system finds the answers (Chapter 4). |

Three words to keep apart: **source code** is what a person writes, **machine code** is what the CPU runs, and **assembly language** is machine code written with short names such as `ADD` instead of raw numbers.

### The Little Man Computer

The Little Man Computer (LMC) is a pretend computer with a tiny CPU, 100 memory boxes and a handful of instructions. It is a safe way to see what a program looks like one level below Python. This program reads two numbers and prints their sum:

```
INP
STA FIRST
INP
ADD FIRST
OUT
HLT
FIRST DAT
```

| Instruction | What it does | Accumulator after it (typing 7, then 5) |
| --- | --- | --- |
| `INP` | Waits for a number you type and puts it in the accumulator (the CPU's one working box) | 7 |
| `STA FIRST` | Copies the accumulator into the memory box named FIRST | 7 |
| `INP` | Waits for the second number; it replaces what was in the accumulator | 5 |
| `ADD FIRST` | Adds the box FIRST to the accumulator | 12 |
| `OUT` | Shows the accumulator | 12 (shown) |
| `HLT` | Stops | |

`FIRST DAT` reserves a memory box named FIRST for data. The first number must be saved before the second `INP`, because the second `INP` overwrites the accumulator. This is the same rule as in the tip program: order matters, and data lives in named places.

### Activity 1.6: Run the Little Man Computer (level-up)

| Part | What to do |
| --- | --- |
| Goal | See that every program ends up as simple fetch-and-calculate steps. |
| Preparation | Read this section. Open the free simulator by Peter Higginson at `peterhigginson.co.uk/lmc` (no install). Without internet, use the table above and the answer below. |
| Task | 1. Predict the output if you type 7 and then 5. Which instruction waits for a number? Which one shows the result? 2. Paste the program into the code area, press ASSEMBLE INTO RAM, then RUN, and type 7 and 5. 3. Change `ADD FIRST` to `SUB FIRST`. Predict, then run with 7 and 5. 4. Say in one sentence what `FIRST DAT` does. |
| Observation | A small table: instruction, what it did, accumulator after it. Mark where your prediction was wrong. |
| Reflection | Which two ideas from this chapter appear here again? Why must the first number be stored before the second is read? |
| Feedback | The output is 12. With `SUB FIRST` the accumulator holds 5 when SUB runs, so the result is 5 − 7 = −2. `FIRST DAT` reserves a named memory box for data. |

**Check yourself.** (1) Which runs on the CPU: Python source code or machine code? (Machine code. Python must first be translated.) (2) Which translator turns the whole program into machine code before it runs? (A compiler.) (3) Why does almost nobody write assembly for everyday work? (It is slow to write and easy to get wrong, but seeing it once shows what every language is turned into.)

## Try it yourself (activity)

**Exercise 1.** Sort these into hardware or software: keyboard, web browser, battery, Android, spreadsheet app, Wi-Fi chip, touchscreen, photo editing app.

*Hint:* Use the test from the table above: could you drop it on your foot?

**Exercise 2.** Say whether each one is application software or system software: Windows, Google Chrome, Linux, a calculator app, iOS, a video game.

*Hint:* Ask: does it help me do a task, or does it manage the hardware for other programs?

**Exercise 3.** You tap **Play** on a song that is already saved on your phone, and sound comes out of the speaker. Make a table like the one in the worked example with three steps: the app, the operating system, and the hardware. Write what is ready at the start, who acts, and the result in each step.

*Hint:* Copy the layout of the worked example table. The result of one step is what the next step needs.

**Exercise 4 (run the code).** Run the Python program below (see "How to run it"). Then change the data only: set `price` to `50.00` and `tip_percent` to `20`, and do not touch any other line. Predict the output before you run it.

**Exercise 5 (think, then run).** In the program, move the line `total = price + tip` so that it comes **before** the line `tip = price * tip_percent / 100`. Predict what will happen. Then run it to check.

### The program

```python
# A tiny program: a list of instructions the computer follows, one after another.

# Input: the data the program starts with.
price = 20.00          # the price of a meal
tip_percent = 10       # the tip we want to leave, as a percentage

# Process: work something out from the input.
tip = price * tip_percent / 100
total = price + tip

# Output: show the result.
print("Tip:", tip)
print("Total:", total)
```

### How to run it

Save the code in a file called `tip.py`, then run `python tip.py` in a terminal. On some computers the command is `python3 tip.py`. Or paste it into any online Python 3 editor. This program has no indented lines. It simply runs from the top to the bottom, one line at a time.

### What every line does

| Line of code | What it does, in plain words |
| --- | --- |
| `# ...` (lines that start with `#`) | A **comment**. The computer ignores it. It is a note for people who read the code. |
| `price = 20.00` | Stores the value 20.00 under the name `price`. Here `=` does not mean "equals" as in maths. It means "store this value under this name". A name that holds a value is called a **variable**. |
| `tip_percent = 10` | Stores the value 10 under the name `tip_percent`. |
| `tip = price * tip_percent / 100` | First the computer works out the right-hand side: `*` means multiply and `/` means divide, so 20.00 times 10 is 200.0, and 200.0 divided by 100 is 2.0. Then it stores that result under the name `tip`. |
| `total = price + tip` | Adds `price` and `tip`, and stores the result under the name `total`. |
| `print("Tip:", tip)` | Shows the text `Tip:` and then the value of `tip` on the screen. This is **output**. |
| `print("Total:", total)` | Shows the text `Total:` and then the value of `total`. |

Expected output:

```
Tip: 2.0
Total: 22.0
```

Notice that the program and the data are separate. The program is the list of instructions. The data is the two numbers at the top. Change the data and you get a different answer, without changing any instruction.

## Answers

**Exercise 1.**

| Hardware | Software |
| --- | --- |
| keyboard, battery, Wi-Fi chip, touchscreen | web browser, Android, spreadsheet app, photo editing app |

**Exercise 2.**

| Application software | System software |
| --- | --- |
| Google Chrome, a calculator app, a video game | Windows, Linux, iOS |

A web browser is an app, even though it is a big and important one. An operating system is system software because it manages the hardware for other programs.

**Exercise 3.** Answers vary a little. A good answer has three steps where each result feeds the next step. Example:

| Step | What is ready at the start | Who acts | Result |
| --- | --- | --- | --- |
| 1 | you tap Play, the song is saved on the phone | The app | the song's sound data is ready |
| 2 | the sound data is ready | The operating system | the sound chip is told to play it |
| 3 | the sound chip is told to play it | The hardware (sound chip and speaker) | sound comes out of the speaker |

**Exercise 4.** The price is now 50.00 and the tip is 20, so the tip is 50.00 times 20 divided by 100, which is 10.0. The total is 50.00 plus 10.0, which is 60.0. Output:

```
Tip: 10.0
Total: 60.0
```

**Exercise 5.** The program stops with an error. Python shows a `NameError` that says `name 'tip' is not defined`. (Newer versions of Python add a hint after it, such as `Did you mean: 'zip'?`. Ignore the hint.) The reason is that the computer carries out the lines in order. When it reaches `total = price + tip`, the name `tip` does not exist yet, because the line that creates it has not run. This shows that the **order of instructions matters**. Chapter 2 builds on this idea.

## Check your understanding

1. True or false: software is the physical parts of a computer. **False.** That is hardware.
2. True or false: a computer follows the instructions of a program exactly, in order. **True.**
3. An app such as a web browser is which kind of software? (a) system software (b) application software (c) hardware. **(b) application software.**
4. In Figure 1.2, which step is done by hardware? (a) step 1 (b) step 2 (c) step 3. **(c) step 3.**
5. In your own words: what is the difference between hardware and software? _Sample answer: hardware is the physical parts you can touch; software is the instructions (and files) that tell the hardware what to do._

## Common beginner questions

**Is a program the same as software?**
Nearly. A program is one list of instructions. Software can be one program or a group of programs together with the files they need. For example, a messaging app is software, and it is made of many programs and files.

**Is a website software?**
A website is made of files that your web browser (which is software) reads and shows. Many websites also include software: code that runs in your browser, and often code that runs on another computer called a server.

**Does software wear out like hardware?**
Not physically. But it can contain mistakes (called bugs), and it can become out of date. This is why we install updates.

**Where is software kept?**
In storage, as files. When you run it, the computer copies it into memory.

**Does the computer understand the instructions?**
Not in the way a person does. It carries them out exactly as written. It does not know what "tip" means. It only follows the steps. Chapter 3 returns to this idea when it explains symbols.

**Is AI software?**
Yes. AI systems are programs too. The rest of this module looks at one kind, Symbolic AI, which stores knowledge as rules.

## Where this chapter is used

| Resource | Where |
| --- | --- |
| Study Guide | Unit 1 of the Study Guide (Final V2.0): Mission 1.1 (layers), Mission 1.2 (tip.py and tip_broken.py), and Mission 1.3, which is the Little Man Computer level-up (Activity 1.6 here) |
| Test Bank | Ch1-TF1 to Ch1-TF7, Ch1-MC1 to Ch1-MC6 and Ch1-OE1 (Test Bank Final V2.0) |
| Slides | The Chapter 1 deck |
| Video | Video 1 |

## Summary

- Hardware is the physical parts. Software is the instructions and files that tell the hardware what to do.
- A program is a list of instructions. The computer follows them exactly, in order.
- Most programs follow the pattern input, process, output.
- Application software helps you do tasks. System software, mainly the operating system, manages the hardware.
- When you run an app, the computer copies it from storage into memory and repeats: take the next instruction, carry it out.
- Software usually works in layers. The app asks the operating system, and the operating system uses the hardware.
- Every language needs a translator to machine code, the only thing the CPU runs. A compiler translates the whole program first; an interpreter reads and runs it step by step.
- Assembly language is machine code written with short names. The Little Man Computer shows that the same two ideas hold at that level: instructions run in order and data lives in named places.

## What next

Chapter 2 (Programs, Algorithms and Decisions) shows how a program makes a choice with if / else, and how an algorithm differs from a program. Chapter 3 then explains Symbolic AI, which stores knowledge as rules instead of hiding it inside code.

## References

1. "Software", Wikipedia. <https://en.wikipedia.org/wiki/Software>. Suggested for cross-checking the definition of software and the difference from hardware.
2. "Operating system", Wikipedia. <https://en.wikipedia.org/wiki/Operating_system>. Suggested for cross-checking what an operating system does.
3. Python Software Foundation. *The Python Tutorial*, section "An Informal Introduction to Python". <https://docs.python.org/3/tutorial/introduction.html>. Suggested for cross-checking numbers, the `=` sign and `#` comments.
