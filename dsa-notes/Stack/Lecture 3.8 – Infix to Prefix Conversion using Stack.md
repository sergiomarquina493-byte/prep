# C Masterclass Notes
# Lecture 3.8 – Infix to Prefix Conversion using Stack

> **Lecture Objective**
>
> In previous lectures, we learned how to convert an **Infix expression into Postfix** using a Stack.
>
> In this lecture, we will learn how to convert an **Infix expression into Prefix** using the Stack technique.
>
> Unlike Postfix conversion, Prefix conversion requires reversing the expression before processing. Once the conversion is complete, the generated output is reversed again to obtain the final Prefix expression.

---

# 1. Why is Prefix Conversion Different?

For Postfix conversion, we scan the expression from **Left → Right**.

For Prefix conversion, if we also scan from Left → Right, operator precedence and associativity become difficult to handle.

Therefore, we follow a simple trick.

---

# 2. Algorithm for Infix → Prefix Conversion

Instead of creating a completely new algorithm, we modify the Postfix algorithm.

### Step 1

Reverse the Infix expression.

---

### Step 2

Replace every

```
(
```

with

```
)
```

and every

```
)
```

with

```
(
```

---

### Step 3

Convert the modified expression into Postfix using the normal Stack algorithm.

Note: if same precedence operator arrived then check associativity. if associativity is Left to Right then just pust it to stack, else pop from stack.

---

### Step 4

Reverse the obtained Postfix expression.

The result becomes the Prefix expression.

---

# 3. Why Do We Reverse the Parentheses?

Consider

```text
(A+B)
```

After reversing

```text
)B+A(
```

Now the opening and closing brackets have changed positions.

Therefore

```
)
```

must become

```
(
```

and

```
(
```

must become

```
)
```

After swapping

```text
(B+A)
```

Now the expression becomes valid again.

---

# 4. Summary of Complete Algorithm

```
Infix

↓

Reverse

↓

Swap Parentheses

↓

Convert to Postfix

↓

Reverse Postfix

↓

Prefix
```

---

# 5. Example Used in the Lecture

## Original Infix Expression

```text
K + L - M * N + ( O ^ P ) * W / U / V * T + Q
```

---

## Step 1 : Reverse the Expression

Reverse every symbol.

```text
Q + T * V / U / W * ( P ^ O ) + N * M - L + K
```

---

## Step 2 : Swap Parentheses

Replace

```
(
```

with

```
)
```

and vice versa.

Result

```text
Q + T * V / U / W * ( P ^ O ) + N * M - L + K
```

(After reversing and swapping, this is the expression processed using the Stack.)

---

# 6. Conversion Table

| Step | Scan | Stack (Bottom → Top) | Prefix/Postfix Output |
|------:|------|----------------------|-----------------------|
| 1 | Q | | Q |
| 2 | + | + | Q |
| 3 | T | + | QT |
| 4 | * | + * | QT |
| 5 | V | + * | QTV |
| 6 | / | + * / | QTV |
| 7 | U | + * / | QTVU |
| 8 | / | + * / / | QTVU |
| 9 | W | + * / / | QTVUW |
|10 | * | + * / / * | QTVUW |
|11 | ( | + * / / * ( | QTVUW |
|12 | P | + * / / * ( | QTVUWP |
|13 | ^ | + * / / * ( ^ | QTVUWP |
|14 | O | + * / / * ( ^ | QTVUWPO |
|15 | ) | + * / / * | QTVUWPO^ |
|16 | + | + + | QTVUWPO^*//\* |
|17 | N | + + | QTVUWPO^*//*N |
|18 | * | + + * | QTVUWPO^*//*N |
|19 | M | + + * | QTVUWPO^*//*NM |
|20 | - | + + - | QTVUWPO^*//*NM\* |
|21 | L | + + - | QTVUWPO^*//*NM\*L |
|22 | + | + + - + | QTVUWPO^*//*NM\*L |
|23 | K | + + - +| QTVUWPO^*//*NM\*LK |
|24 | End | Empty | QTVUWPO^*//*NM\*LK |

---

# 7. Postfix Obtained

```text
QTVUWPO^*//*NM*LK+-++
```

This is **NOT** the final answer.

It is only the postfix expression of the reversed Infix.

---

# 8. Reverse the Postfix Expression

Reverse

```text
QTVUWPO^*//*NM*LK+-++
```

Result

```text
++-+KL*MN*//W*^OPUVTQ
```

---

# 9. Final Prefix Expression

```text
++-+KL*MN*//W*^OPUVTQ
```

This is the required Prefix expression.

---

# 10. Understanding the Logic

Why do we reverse twice?

Instead of designing a new algorithm for Prefix conversion, we cleverly reuse the already known Postfix algorithm.

The first reverse changes the scanning direction.

The second reverse restores the correct operand order.

Thus,

```
Reverse

↓

Postfix

↓

Reverse Again

↓

Prefix
```

---

# 11. Common Mistakes

### Mistake 1

Forgetting to reverse the Infix expression.

Without reversing, the Prefix conversion will be incorrect.

---

### Mistake 2

Not swapping parentheses.

After reversing, every

```
(
```

must become

```
)
```

and every

```
)
```

must become

```
(
```

---

### Mistake 3

Returning the Postfix expression directly.

The generated expression must be reversed once more to obtain the Prefix expression.

---

### Mistake 4

Treating `^` as Left-to-Right associative.

Remember,

```
^
```

is Right-to-Left associative.

---

### Mistake 5

Ignoring operator precedence.

Always follow:

```
()

↓

^

↓

*,/,%

↓

+,-
```

---

# 12. Time Complexity

Each character is processed only once.

Therefore,

**Time Complexity**

```text
O(n)
```

**Space Complexity**

```text
O(n)
```

where `n` is the length of the expression.

---

# 13. Applications

Infix to Prefix conversion is used in:

- Compiler Design
- Expression Parsing
- Expression Trees
- Recursive Expression Evaluation
- Interpreter Design
- Mathematical Expression Processing
- Syntax Analysis

---

# 14. Difference Between Postfix and Prefix Conversion

| Feature | Infix → Postfix | Infix → Prefix |
|----------|-----------------|----------------|
| Scan Direction | Left → Right | Reverse expression first |
| Reverse Required | ❌ No | ✅ Yes |
| Swap Parentheses | ❌ No | ✅ Yes |
| Final Reverse | ❌ No | ✅ Yes |
| Stack Used | Yes | Yes |
| Time Complexity | O(n) | O(n) |

---

# 15. Frequently Asked Interview Questions

### Q1. Why do we reverse the expression before converting it to Prefix?

Reversing changes the processing direction, allowing us to reuse the standard Infix-to-Postfix conversion algorithm.

---

### Q2. Why are parentheses swapped after reversing?

Because reversing changes the positions of opening and closing parentheses, they must be swapped to preserve the original grouping.

---

### Q3. Why do we reverse the Postfix result?

The generated Postfix corresponds to the reversed Infix expression. Reversing it again produces the correct Prefix expression.

---

### Q4. Which data structure is used?

A **Stack (LIFO)** is used to temporarily store operators and parentheses during the conversion.

---

### Q5. What is the time complexity of Infix to Prefix conversion?

Both the reversal operations and the stack-based conversion process are linear.

**Time Complexity:** `O(n)`

---

# 16. One-Minute Revision

- Reverse the Infix expression.
- Swap every `(` with `)` and vice versa.
- Convert the modified expression into Postfix using the standard Stack algorithm.
- Reverse the obtained Postfix expression.
- The reversed result is the Prefix expression.
- Use a Stack to manage operators according to precedence and associativity.
- Overall time complexity is **O(n)**.