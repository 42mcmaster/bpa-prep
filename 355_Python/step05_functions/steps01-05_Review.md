# Steps 01–05 Review Practice (Python)

**Do these after you finish Step 5.** Each problem uses something from every step so far: printing and escape sequences (Step 1), variables, input, and f-strings (Step 2), if statements (Step 3), loops (Step 4), and functions with `main()` (Step 5).

**Need help?** Each problem lists the study guide sections that show how.

## Table of Contents
- [Rules for every problem](#rules-for-every-problem)
- [Problem 1: Movie tickets](#problem-1-movie-tickets)
- [Problem 2: Step counter](#problem-2-step-counter)
- [Problem 3: Parking garage](#problem-3-parking-garage)
- [Problem 4: Draw a box](#problem-4-draw-a-box)
- [Problem 5: Unit converter menu](#problem-5-unit-converter-menu)
- [Turn it in](#turn-it-in)
- [Checklist](#checklist)

---

## Rules for every problem

1. Put each problem in its own file: `review_p01.py`, `review_p02.py`, and so on.
2. Start each file with a header comment (name, date, program name).
3. **Every function gets a comment** with its Purpose, Parameters, and Returns.
4. Put the input and output in a `main()` function, and end the file with `if __name__ == "__main__":` and `main()`.
5. Use named constants (ALL_CAPS) for prices, rates, and goals.
6. Use the **exact** prompts and output shown. Same words, same spaces.
7. Run your program with the sample input and compare your output to the sample run, line by line.

---

## Problem 1: Movie tickets

Write a function `ticket_price(age)` that **returns** the price of one ticket:

| Age | Price |
|---|---|
| under 12 | $8.00 |
| 65 and up | $9.00 |
| everyone else | $12.50 |

In `main()`, print the banner, ask how many tickets, then use a `for` loop to ask for each person's age. Print each ticket's price and the total at the end.

**Sample run**
```
=========================
   Medina Movie Night
=========================
How many tickets? 3
Age of person 1: 10
  Ticket 1: $8.00
Age of person 2: 34
  Ticket 2: $12.50
Age of person 3: 70
  Ticket 3: $9.00
Total: $29.50
Thanks for coming to "Movie Night"!
```

**Hints**
- Make constants for the three prices: `CHILD_PRICE`, `ADULT_PRICE`, `SENIOR_PRICE`.
- `range(1, tickets + 1)` counts from 1 up to the number of tickets.
- The last line has quote marks inside it. Use `\"` for each one.

**Study guides:** [Escape sequences](../step01_outputAndComments/step01_StudyGuide.md#escape-sequences) · [elif for more than two choices](../step03_ifStatements/step03_StudyGuide.md#elif-for-more-than-two-choices) · [Running totals](../step04_loops/step04_StudyGuide.md#running-totals) · [Return values](step05_StudyGuide.md#return-values)

---

## Problem 2: Step counter

The daily goal is 8000 steps. Write a function `met_goal(steps)` that **returns** `True` if the steps reach the goal and `False` if they don't.

In `main()`, use a `for` loop to ask for the steps on each of 5 days. Keep a running total, and count how many days met the goal. Then print the summary. If the goal was met all 5 days, also print `Perfect week!`

**Sample run 1**
```
Steps on day 1: 9200
Steps on day 2: 6500
Steps on day 3: 8000
Steps on day 4: 12040
Steps on day 5: 7100

Total steps:   42840
Average steps: 8568.0
Goal met on 3 of 5 days
```

**Sample run 2**
```
Steps on day 1: 8000
Steps on day 2: 9000
Steps on day 3: 10000
Steps on day 4: 8500
Steps on day 5: 8100

Total steps:   43600
Average steps: 8720.0
Goal met on 5 of 5 days
Perfect week!
```

**Hints**
- Make constants: `DAILY_GOAL = 8000` and `DAYS = 5`.
- Exactly 8000 counts as meeting the goal, so use `>=`.
- `if met_goal(steps):` calls the function and checks what it returns.
- Print the average to 1 decimal place with `:.1f`.

**Study guides:** [Comparison operators](../step03_ifStatements/step03_StudyGuide.md#comparison-operators) · [Counters](../step04_loops/step04_StudyGuide.md#counters) · [Averages](../step04_loops/step04_StudyGuide.md#averages) · [Return values](step05_StudyGuide.md#return-values)

---

## Problem 3: Parking garage

Write a function `parking_fee(hours)` that **returns** the fee for one car:
- 2 hours or less: $3.00
- More than 2 hours: $3.00 plus $1.50 for each hour after the first 2
- The fee is never more than $12.00

In `main()`, keep asking for hours until the user enters `0`. Print each car's fee. When the loop ends, print how many cars parked and the money collected.

**Sample run**
```
Hours parked (0 to stop): 1
Fee: $3.00
Hours parked (0 to stop): 5
Fee: $7.50
Hours parked (0 to stop): 9
Fee: $12.00
Hours parked (0 to stop): 0
Cars: 3
Money collected: $22.50
```

**Hints**
- Check it by hand: 5 hours is 3.00 + (3 × 1.50) = 7.50. 9 hours works out to 13.50, so it is capped at 12.00.
- This is a sentinel loop: ask once before the loop, and again at the bottom of the loop.
- After you figure the fee, use a second `if` to cap it at the maximum.

**Study guides:** [The if statement](../step03_ifStatements/step03_StudyGuide.md#the-if-statement) · [Sentinel loops: ask before and inside](../step04_loops/step04_StudyGuide.md#sentinel-loops-ask-before-and-inside) · [Return values](step05_StudyGuide.md#return-values)

---

## Problem 4: Draw a box

Write two functions:

| Function | What it does |
|---|---|
| `get_size(prompt)` | asks the question in `prompt` until the answer is 2 to 20, then **returns** it. A bad answer prints `Please enter 2 to 20.` |
| `draw_box(width, height)` | **prints** a box of `#` signs that is `width` wide and `height` tall |

In `main()`, call `get_size` twice (once for width, once for height), draw the box, and print how many `#` signs it used.

**Sample run**
```
Width (2-20): 25
Please enter 2 to 20.
Width (2-20): 6
Height (2-20): 3
######
######
######
That box used 18 "#" signs.
```

**Hints**
- `get_size("Width (2-20): ")` sends the prompt in as an argument, so one function works for both questions.
- `"#" * width` makes one row. A `for` loop prints that row `height` times.
- `or` is True when the number is too low **or** too high.

**Study guides:** [Logical operators and or not](../step03_ifStatements/step03_StudyGuide.md#logical-operators-and-or-not) · [Ask again until the answer is good](../step04_loops/step04_StudyGuide.md#ask-again-until-the-answer-is-good) · [Functions that return nothing](step05_StudyGuide.md#functions-that-return-nothing)

---

## Problem 5: Unit converter menu

Write these functions:

| Function | What it does |
|---|---|
| `inches_to_cm(inches)` | **returns** inches × 2.54 |
| `pounds_to_kg(pounds)` | **returns** pounds × 0.4536 |
| `print_menu()` | **prints** the menu using **one** `print` with `\n` |

In `main()`, show the menu and ask for a choice. Keep going until the user picks `3`. A choice that isn't 1, 2, or 3 prints `Please choose 1, 2, or 3.`

**Sample run**
```

--- Unit Converter ---
1. Inches to centimeters
2. Pounds to kilograms
3. Quit
Choice: 1
Inches: 10
10.0 in = 25.40 cm

--- Unit Converter ---
1. Inches to centimeters
2. Pounds to kilograms
3. Quit
Choice: 2
Pounds: 150
150.0 lb = 68.04 kg

--- Unit Converter ---
1. Inches to centimeters
2. Pounds to kilograms
3. Quit
Choice: 7
Please choose 1, 2, or 3.

--- Unit Converter ---
1. Inches to centimeters
2. Pounds to kilograms
3. Quit
Choice: 3
Goodbye!
```

**Hints**
- The menu string starts with `\n`, which makes the blank line above each menu.
- Keep the choice as text: compare to `"1"`, not `1`.
- Set `choice = ""` before the loop so `while choice != "3":` can start.
- Use `float()` for inches and pounds. That is why `10` prints as `10.0`.

**Study guides:** [Escape sequences](../step01_outputAndComments/step01_StudyGuide.md#escape-sequences) · [Comparing text](../step03_ifStatements/step03_StudyGuide.md#comparing-text) · [The while loop](../step04_loops/step04_StudyGuide.md#the-while-loop) · [Functions that call other functions](step05_StudyGuide.md#functions-that-call-other-functions)

---

## Turn it in
1. In your `bpaPrep` repo, make a `python_review01-05` folder.
2. Save the problems as `review_p01.py` through `review_p05.py`.
3. Commit and push with GitHub Desktop.
4. Turn in the link on the Classroom assignment.

## Checklist
- [ ] Every program runs with no errors
- [ ] Every sample run matches exactly (count the spaces)
- [ ] Header comment in every file, and a comment on every function
- [ ] Each program uses `main()` and `if __name__ == "__main__":`
- [ ] Pushed to `bpaPrep/python_review01-05`
