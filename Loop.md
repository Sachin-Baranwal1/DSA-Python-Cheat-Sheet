# 🔁 Python Loops & Basics (Easy Guide with Examples)

Loops are used to **repeat a block of code multiple times**.

---

# 📌 1. `for` Loop

Used when you know how many times to run.

```python
for i in range(5):
    print(i)
```

👉 Output:

```
0
1
2
3
4
```

---

## ✅ Example

```python
for i in range(1, 6):
    print(i)
```

👉 Output:

```
1
2
3
4
5
```

---

# 📌 2. `while` Loop

Runs until a condition becomes false.

```python
i = 1

while i <= 5:
    print(i)
    i += 1
```

👉 Output:

```
1
2
3
4
5
```

---

## ✅ Example

```python
n = 3

while n > 0:
    print(n)
    n -= 1
```

👉 Output:

```
3
2
1
```

---

# 📌 3. Loop with List

```python
lst = [10, 20, 30]

for x in lst:
    print(x)
```

👉 Output:

```
10
20
30
```

---

# 📌 4. Loop with String

```python
s = "hello"

for ch in s:
    print(ch)
```

👉 Output:

```
h
e
l
l
o
```

---

# 📌 5. `break` Statement

Stops the loop early.

```python
for i in range(5):
    if i == 3:
        break
    print(i)
```

👉 Output:

```
0
1
2
```

---

# 📌 6. `continue` Statement

Skips current iteration.

```python
for i in range(5):
    if i == 2:
        continue
    print(i)
```

👉 Output:

```
0
1
3
4
```

---

# 📌 7. `pass` Statement

Does nothing (placeholder).

```python
for i in range(3):
    pass
```

---

# 📌 8. Nested Loop

Loop inside another loop.

```python
for i in range(3):
    for j in range(2):
        print(i, j)
```

👉 Output:

```
0 0
0 1
1 0
1 1
2 0
2 1
```

---

# 📌 9. Loop with Index (`enumerate`) 🔥

```python
lst = [10, 20, 30]

for i, val in enumerate(lst):
    print(i, val)
```

👉 Output:

```
0 10
1 20
2 30
```

---

# 📌 10. Basic Input + Loop Example

```python
n = int(input("Enter number: "))

for i in range(1, n+1):
    print(i)
```

---

# 🎯 Summary

* `for` loop → fixed iterations
* `while` loop → condition-based
* `break` → stop loop
* `continue` → skip iteration
* `nested loop` → loop inside loop

---

# 🚀 When to Use?

* Repeating tasks
* Traversing lists/strings
* Solving DSA problems

---

💡 Simple Rule:
👉 If you need to **repeat something → use loops**

---
