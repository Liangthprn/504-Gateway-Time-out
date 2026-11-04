# Chapter 1: What Is Software?

| Field | Value |
| --- | --- |
| Module | Software & Symbolic AI |
| Owner | Loh Jun Hoong (@junhoong) |
| Version | V2.0 |
| Status | Needs review |
| Last reviewed by | _not yet reviewed_ |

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

## Try it yourself (activity)

**Exercise 1.** Sort these into hardware or software: keyboard, web browser, battery, Android, spreadsheet app, Wi-Fi chip, touchscreen, photo editing app.

*Hint:* Use the test from the table above: could you drop it on your foot?

**Exercise 2.** Say whether each one is application software or system software: Windows, Google Chrome, Linux, a calculator app, iOS, a video game.

*Hint:* Ask: does it help me do a task, or does it manage the hardware for other programs?

**Exercise 3.** You tap **Play** on a song that is already saved on your phone, and sound comes out of the speaker. Make a table like the one in the worked example with three steps: the app, the operating system, and the hardware. Write what is ready at the start, who acts, and the result in each step.

*Hint:* Copy the layout of the worked example table. The result of one step is what the next step needs.

**Exercise 4 (run the code).** Run the Python program below (see "How to run it"). Then change the price to `50.00` and the tip to `20`. Predict the output before you run it.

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

## Summary

- Hardware is the physical parts. Software is the instructions and files that tell the hardware what to do.
- A program is a list of instructions. The computer follows them exactly, in order.
- Most programs follow the pattern input, process, output.
- Application software helps you do tasks. System software, mainly the operating system, manages the hardware.
- When you run an app, the computer copies it from storage into memory and repeats: take the next instruction, carry it out.
- Software usually works in layers. The app asks the operating system, and the operating system uses the hardware.

## What next

Chapter 2 (Programs, Algorithms and Decisions) shows how a program makes a choice with if / else, and how an algorithm differs from a program. Chapter 3 then explains Symbolic AI, which stores knowledge as rules instead of hiding it inside code.

## References

1. "Software", Wikipedia. <https://en.wikipedia.org/wiki/Software>. Suggested for cross-checking the definition of software and the difference from hardware.
2. "Operating system", Wikipedia. <https://en.wikipedia.org/wiki/Operating_system>. Suggested for cross-checking what an operating system does.
3. Python Software Foundation. *The Python Tutorial*, section "An Informal Introduction to Python". <https://docs.python.org/3/tutorial/introduction.html>. Suggested for cross-checking numbers, the `=` sign and `#` comments.

**To check before review:** the three links above were added while drafting and were not opened (the drafting environment had no internet access). Open each one and confirm it supports the point before keeping the "Suggested for" line. Add a textbook reference if the module needs one.

The structure follows Chapter 4. The examples, exercises, diagrams and code were written for this chapter. The code was run with Python 3.12 and the outputs above are the real outputs, including the Exercise 4 and Exercise 5 variants.
