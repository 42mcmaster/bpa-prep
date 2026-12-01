# Step 04 Quiz — Loops and If Statements (Python)

This quiz has three short programs. Each one uses a loop (Step 4) and an `if` (Step 3). You have **20 minutes**.

**You may use:** the [Step 4 Study Guide](step04_StudyGuide.md), the [Step 3 Study Guide](../step03_ifStatements/step03_StudyGuide.md), and the other study guides in this repo. Nothing else.

## Table of Contents
- [Rules](#rules)
- [Problem 1: Count the even numbers](#problem-1-count-the-even-numbers)
- [Problem 2: Ticket type](#problem-2-ticket-type)
- [Problem 3: Passing scores](#problem-3-passing-scores)
- [Turn it in](#turn-it-in)
- [Checklist](#checklist)

---

## Rules

1. Put each problem in its own file: `step04_quiz_p01.py`, `step04_quiz_p02.py`, and `step04_quiz_p03.py`.
2. Start each file with a header comment (name, date, program name).
3. Use the **exact** prompts and output shown. Same words, same spaces.
4. Run each program with the example input, and check that it matches.
5. Then run it with the **test input**. Copy what it printed into a comment at the bottom of your file, like this:

```python
# Test run:
# Number 1: 4
# Number 2: 7
# ...
```

---

## Problem 1: Count the even numbers

Use a `for` loop to ask for 5 numbers. Count how many of them are even, then print the count.

**Example**
```
Number 1: 3
Number 2: 8
Number 3: 15
Number 4: 22
Number 5: 9
2 of 5 numbers are even.
```

**Test input:** `4`, `7`, `10`, `0`, `3`

---

## Problem 2: Ticket type

Ask for an age from 1 to 120. If the answer is out of range, print `Please enter 1 to 120.` and ask again. Once the age is good, print `Adult ticket.` for 18 and older, or `Youth ticket.` for everyone else.

**Example**
```
Age (1-120): 150
Please enter 1 to 120.
Age (1-120): 12
Youth ticket.
```

**Test input:** `0`, then `130`, then `18`

---

## Problem 3: Passing scores

Keep asking for test scores until the user enters `-1`. Count how many scores were entered (not counting the -1) and how many of them passed. A passing score is 70 or higher.

**Example**
```
Score (-1 to stop): 88
Score (-1 to stop): 52
Score (-1 to stop): 61
Score (-1 to stop): -1
1 of 3 scores passed.
```

**Test input:** `70`, `69`, `95`, `-1`

---

## Turn it in
1. In your `bpaPrep` repo, save the three files in your `python_step04` folder.
2. Commit and push with GitHub Desktop.
3. Turn in the link on the Classroom assignment.

## Checklist
- [ ] All three programs run with no errors
- [ ] The examples match exactly (count the spaces)
- [ ] Header comment in every file
- [ ] Test run pasted as a comment at the bottom of every file
- [ ] Pushed to `bpaPrep/python_step04`
