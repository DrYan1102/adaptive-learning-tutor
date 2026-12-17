# Python · Keep a running total

Illustrative exercise for a learner who knows loops and dictionaries.

> Learner — My totals look too small. Can you help without writing the solution?

```python
orders = [("A", 3), ("B", 4), ("A", 2)]
totals = {}
for city, amount in orders:
    totals[city] = amount
```

Tutor — We will fix one repeated-key bug in five minutes with one trace. No libraries or additional tests. We finish after feedback on the trace.

Task 1/1 — Trace the value stored for A after the first and third orders. What should the third order do to the earlier value?

> Learner — It replaces 3 with 2. I need to add the new amount to the previous total, using zero if the key is missing.

```python
totals = {}
for city, amount in orders:
    totals[city] = totals.get(city, 0) + amount
assert totals == {"A": 5, "B": 4}
```

Tutor — Your change handles both a first visit and a repeat visit. The trace was a hint. Independent transfer is still untested.

Session complete.

## Optional future task · only when requested

Group refunds by customer. Include repeated names, a negative adjustment and empty input. Write your own expected results before running the code. An assistant should distinguish a submitted assertion from an observed test run.
