Written algorithm (five steps)

  1. Start with a total of 0.
	2. Take the next day's study minutes from the list (Day 1, Day 2, Day 3).
	3. If the value is a valid number and is not negative, add it to the total. Otherwise, skip it.
	4. Repeat steps 2 and 3 until all three days have been checked.
	5. Display the final total.

Three predictions

| Case | Input | Prediction |
|---|---|---|
| Normal | [25, -5, 35] | Start at 0, add 25, skip -5, add 35, so the total is **60** |
| Empty | [] | There is nothing to add, so the total is **0** |
| Invalid | [30, "abc", 20] | Add 30, skip "abc" because it is not a number, add 20, so the total is **50** |

Short explanation of my design:

I started the total at 0 so an empty list gives a sensible answer. I used one rule, "only add valid, non-negative numbers", so the algorithm behaves predictably on bad data instead of crashing or giving a wrong total. I wrote the expected results before coding so I can test my program against them later.
