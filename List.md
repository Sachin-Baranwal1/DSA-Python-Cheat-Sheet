# 📘 Python List (Easy Guide with Examples)

In Python, a **List** is used to store multiple values in one variable.

👉 Lists are:

* Ordered ✅
* Mutable (can change) ✅
* Allow duplicates ✅

---

## 📌 1. Create a List

```python
lst = [1, 2, 3, 4]
print(lst)
```

👉 Output:

```
[1, 2, 3, 4]
```

---

## 📌 2. Access Elements

```python
lst = [10, 20, 30, 40]

print(lst[0])   # first element
print(lst[-1])  # last element
```

👉 Output:

```
10
40
```

---

## 📌 3. Add Elements

```python
lst = [1, 2, 3]

lst.append(4)        # add at end
lst.insert(1, 10)    # insert at index 1

print(lst)
```

👉 Output:

```
[1, 10, 2, 3, 4]
```

---

## 📌 4. Remove Elements

```python
lst = [1, 2, 3, 4]

lst.remove(2)   # removes value 2
lst.pop()       # removes last element
lst.pop(0)      # removes index 0

print(lst)
```

👉 Output:

```
[3]
```

---

## 📌 5. Update Elements

```python
lst = [1, 2, 3]

lst[0] = 100

print(lst)
```

👉 Output:

```
[100, 2, 3]
```

---

## 📌 6. Loop Through List

```python
lst = [1, 2, 3]

for x in lst:
    print(x)
```

👉 Output:

```
1
2
3
```

---

## 📌 7. List Length

```python
lst = [1, 2, 3, 4]

print(len(lst))
```

👉 Output:

```
4
```

---

## 📌 8. Sorting

```python
lst = [4, 1, 3, 2]

lst.sort()
print(lst)

lst.sort(reverse=True)
print(lst)
```

👉 Output:

```
[1, 2, 3, 4]
[4, 3, 2, 1]
```

---

## 📌 9. Reverse List

```python
lst = [1, 2, 3]

lst.reverse()

print(lst)
```

👉 Output:

```
[3, 2, 1]
```

---

## 📌 10. Slicing

```python
lst = [10, 20, 30, 40, 50]

print(lst[1:4])
```

👉 Output:

```
[20, 30, 40]
```

---

## 📌 11. List Comprehension (🔥 Important)

```python
lst = [x*x for x in range(5)]

print(lst)
```

👉 Output:

```
[0, 1, 4, 9, 16]
```

---

## 📌 12. Nested List (2D List)

```python
mat = [
    [1, 2],
    [3, 4]
]

print(mat[0][1])   # access element
```

👉 Output:

```
2
```

---

## 🎯 Summary

* List = most used data structure in Python
* Supports indexing & slicing
* Mutable and flexible
* Used in almost every DSA problem

---

## 🚀 When to Use?

* Store ordered data
* When duplicates are allowed
* When frequent updates are needed

---

💡 Simple Rule:
👉 If you need an **ordered, changeable collection → use List**

---
