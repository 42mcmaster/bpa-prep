# Step 06 Practical — Functions and Lists (Python)

This practical has one short program with two functions. You have **20 minutes**.

**You may use:** the 355 Python study guide PDF from Google Classroom. Nothing else.

**Point value:** 5 points. The due date is in Google Classroom.

## Table of Contents
- [Rules](#rules)
- [The Program: Price List](#the-program-price-list)
- [Turn It In](#turn-it-in)
- [Checklist](#checklist)

---

## Rules

1. Put the whole program in one file: `step06_practical.py`.
2. Start the file with a header comment (name, date, program name).
3. Use the **exact** function names, prompts, and output shown. Same words, same spaces.
4. Run the program with the test input and check that it matches.

---

## The Program: Price List

Write **two functions**, then call them.

**Function 1: `get_prices(count)`**
- Make an empty list.
- Use a `for` loop to ask for `count` prices. Use the prompt `Price 1: `, `Price 2: `, and so on.
- Turn each answer into a `float` and **append** it to the list.
- **Return** the list.

**Function 2: `print_prices(prices)`**
- Use a `for` loop to go through the list.
- Use an **f-string** to print each price as `Item 1: $3.50`. Every price must show **two decimal places**.

**Calling the functions**

At the bottom of the file (not inside a function):
- Call `get_prices(4)` and save what it returns in a variable named `prices`.
- Call `print_prices(prices)`.

**Example**
```
Price 1: 3.5
Price 2: 12
Price 3: 0.99
Price 4: 7.25
Item 1: $3.50
Item 2: $12.00
Item 3: $0.99
Item 4: $7.25
```

**Test input:** `2.5`, `10`, `4.75`, `0.5`

---

## Turn It In

When Mr. M says the internet is back on:

1. Save `step06_practical.py` in your Python repo (the one you use for the step lessons).
2. Commit and push with GitHub Desktop.
3. Turn in the link on the Classroom assignment.

## Checklist
- [ ] Header comment at the top
- [ ] `get_prices(count)` appends to a list and returns it
- [ ] `print_prices(prices)` uses a `for` loop and an f-string
- [ ] Every price prints with two decimal places
- [ ] Both functions are called at the bottom of the file
- [ ] The test input runs with no errors
- [ ] Pushed to your Python repo
