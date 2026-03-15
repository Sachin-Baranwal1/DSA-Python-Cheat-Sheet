# 📘 Dictionary in Python (Easy Guide with Examples)

In Python, a **Dictionary (`dict`)** is used to store data in **key → value** pairs.

👉 It is:

* Unordered (in older versions) / Ordered (Python 3.7+) ✅
* Mutable (can change) ✅
* Fast (uses hashing) ✅

---

## 📌 1. Create a Dictionary

```python
mp = {}
print(mp)
```

👉 Output:

```
{}
```

---

## 📌 2. Add Elements

```python
mp = {}

mp["apple"] = 10
mp["banana"] = 5

print(mp)
```

👉 Output:

```
{'apple': 10, 'banana': 5}
```

---

## 📌 3. Access Values

```python
mp = {"apple": 10, "banana": 5}

print(mp["apple"])
```

👉 Output:

```
10
```

---

## 📌 4. Update Value

```python
mp = {"apple": 10}

mp["apple"] += 5

print(mp)
```

👉 Output:

```
{'apple': 15}
```

---

## 📌 5. Delete Element

```python
mp = {"apple": 10, "banana": 5}

del mp["banana"]

print(mp)
```

👉 Output:

```
{'apple': 10}
```

---

## 📌 6. Check if Key Exists

```python
mp = {"apple": 10}

if "apple" in mp:
    print("Yes")
```

👉 Output:

```
Yes
```

---

## 📌 7. Loop Through Dictionary

```python
mp = {"apple": 10, "banana": 5}

for key, value in mp.items():
    print(key, value)
```

👉 Output:

```
apple 10
banana 5
```

---

## 📌 8. Get Method (Safe Access)

```python
mp = {"apple": 10}

print(mp.get("apple"))
print(mp.get("banana", 0))   # default value
```

👉 Output:

```
10
0
```

---

## 📌 9. Most Important (Frequency Count 🔥)

```python
arr = [1, 2, 2, 3, 1, 1]

freq = {}

for num in arr:
    freq[num] = freq.get(num, 0) + 1

print(freq)
```

👉 Output:

```
{1: 3, 2: 2, 3: 1}
```

---

## 📌 10. Keys, Values, Items

```python
mp = {"a": 1, "b": 2}

print(mp.keys())
print(mp.values())
print(mp.items())
```

👉 Output:

```
dict_keys(['a', 'b'])
dict_values([1, 2])
dict_items([('a', 1), ('b', 2)])
```
## 📌11. Dictionary Keys

```python
student = {
    "name": "Rahul",
    "age": 20,
    "course": "B.Tech"
}

print(list(student.keys()))
```
👉 Output:

```
['name', 'age', 'course']

```
## 📌12. Iterate Through Dictionary (Keys and Values)

```python
student = {
    "name": "Rahul",
    "age": 20,
    "course": "B.Tech"
}

for key, value in student.items():
    print(key, value)

```
👉 Output:

```
name Rahul
age 20
course B.Tech

```

## 📌 Map with Vector (Bucket Example in C++)

```cpp
    map<int, vector<int>> bucket;
    bucket[1].push_back(10);
    bucket[1].push_back(20);
    bucket[2].push_back(30);

    for(auto &p : bucket) {
        cout << "Bucket " << p.first << ": ";
        for(int x : p.second)
            cout << x << " ";
        cout << endl;
    }
}
```

👉 **Output**

```
Bucket 1: 10 20
Bucket 2: 30
```

---

## 🎯 Summary

* `dict` stores **key → value pairs**
* Keys are unique
* Fast operations (**O(1)** average)
* Very useful in DSA

---

## 🚀 When to Use?

* Mapping data (name → marks)
* Counting frequency
* Fast lookup problems

---

💡 Simple Rule:
👉 If you need **key-based access → use Dictionary**

---
