# 📘 Set in Python (Easy Guide with Examples)

In Python, a **Set (`set`)** is a collection used to store **unique elements**.

👉 Sets are:

* Unordered ✅
* Mutable ✅
* Do NOT allow duplicates ❌

---

## 📌 1. Create a Set

```python
s = {1, 2, 3}
print(s)
```

👉 Output:

```
{1, 2, 3}
```

---

## 📌 2. Add Elements

```python
s = {1, 2}

s.add(3)
s.add(2)   # duplicate (ignored)

print(s)
```

👉 Output:

```
{1, 2, 3}
```

---

## 📌 3. Remove Elements

```python
s = {1, 2, 3}

s.remove(2)   # error if not present
s.discard(5)  # no error

print(s)
```

👉 Output:

```
{1, 3}
```

---

## 📌 4. Search Element

```python
s = {1, 2, 3}

print(2 in s)
print(5 in s)
```

👉 Output:

```
True
False
```

---

## 📌 5. Loop Through Set

```python
s = {1, 2, 3}

for x in s:
    print(x)
```

👉 Output:

```
1
2
3
```

---

## 📌 6. Set Length

```python
s = {1, 2, 3}

print(len(s))
```

👉 Output:

```
3
```

---

## 📌 7. Set Operations (🔥 Important)

```python
a = {1, 2, 3}
b = {3, 4, 5}

print(a | b)   # Union
print(a & b)   # Intersection
print(a - b)   # Difference
```

👉 Output:

```
{1, 2, 3, 4, 5}
{3}
{1, 2}
```

---

## 📌 8. Remove All Elements

```python
s = {1, 2, 3}

s.clear()

print(s)
```

👉 Output:

```
set()
```

---

## 📌 9. Convert List to Set (Remove Duplicates 🔥)

```python
lst = [1, 2, 2, 3, 3, 3]

s = set(lst)

print(s)
```

👉 Output:

```
{1, 2, 3}
```

---

## 📌 10. Frozen Set (Immutable Set)

```python
fs = frozenset([1, 2, 3])

# fs.add(4) ❌ not allowed
print(fs)
```

👉 Output:

```
frozenset({1, 2, 3})
```

---

## 🎯 Summary

* Set stores **unique elements only**
* No duplicates allowed
* Fast operations (**O(1)** average)
* Unordered collection

---

## 🚀 When to Use?

* Remove duplicates
* Fast searching
* Mathematical set operations

---

💡 Simple Rule:
👉 If you need **unique + fast lookup → use Set**

---
