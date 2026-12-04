# Python Conditionals and Boolean Logic Assignment



## Introduction

This assignment covers Python data types, conditional statements, Boolean logic, and decision-making using if, elif, and else.

## Questions and Answers

### 1. What does this print?

```python
print(type("100.5"))
```

**Answer:** `<class 'str'>`

**Explanation:** The value `"100.5"` is enclosed in quotation marks, so Python treats it as a string rather than a float.

### 2. What does this print?

```python
age = 20
has_ticket = False

if age >= 18 and has_ticket:
    print("Welcome")
else:
    print("Entry denied")
```

**Answer:** `Entry denied`

**Explanation:** The age condition is True, but `has_ticket` is False. The `and` operator requires both conditions to be True, so the else block runs.

### 3. What does this print?

```python
score = 72

if score >= 80:
    print("A")
elif score >= 70:
    print("B")
elif score >= 50:
    print("C")
else:
    print("F")
```

**Answer:** `B`

**Explanation:** The score is 72. It does not meet the first condition (80 or above), but it meets the second condition (70 or above). Therefore, Python prints B.

## Key Concepts Learned

- **if:** Executes code when a condition is True.
- **elif:** Checks another condition when the previous condition is False.
- **else:** Executes when all previous conditions are False.
- **and:** Returns True when both conditions are True.
- **Boolean values:** True and False represent logical values.
- **type():** Identifies the data type of a value.

## Conclusion

Conditional statements and Boolean logic help Python programs make decisions. Understanding these concepts is important when developing interactive and useful applications.
