# Best One Line of Python

One line of Python: Zeller's congruence as a reusable function that returns
the weekday of any date, demonstrated on 20 July 1969 — the day Apollo 11
landed on the Moon (a Sunday).

```python
z=lambda q,m,y:(lambda m,y:['Sat','Sun','Mon','Tue','Wed','Thu','Fri'][(q+13*(m+1)//5+y%100+y%100//4+y//100//4-2*(y//100))%7])(m+12*(m<3),y-(m<3));print(z(20,7,1969))
```

`main.py` (stdlib only) writes that line to `/output/entry.txt`.
Verified against `datetime` for 20,000 random dates, 1600–2100: 0 mismatches.

Entry for [Best One Line of Python](https://make.fun/c/u-mfnakmal-best-one-line-of-python-04eb5875) ($2) by [@chanjume](https://make.fun).
