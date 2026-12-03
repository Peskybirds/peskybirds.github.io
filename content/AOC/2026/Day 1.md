---
title: AOC  Day 1
draft: false
tags:
  - Advent_Of_Code
description: Day 1 of Advent of code, using it to learn how to code and some code examples
---

First day setting out how Advent of code is going to work.
Ive chosen to work in python for this. 


Today's puzzles are simple of find the three most common numbers and multiplying them and doing the same but finding the three least common 

The solution i got for nearly both of them was (i am still learning python so google was used to help even start this)

```python 
from collections import Counter
with open("list_of_id","r") as boop:

c=Counter(line.rstrip() for line in boop)

print(c.most_common())
```
with least common changing this one line
```python
print(c.most_common()[-1])
```
theres definitely better ways but this worked. 

