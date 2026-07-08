# C Masterclass Notes
# Lecture 3.7 – Infix to Postfix Conversion using Stack (Worked Example)

> **Lecture Objective**
>
> In the previous lecture, we learned all the rules for converting an Infix expression into a Postfix expression using a Stack.
>
> In this lecture, we will apply those rules step by step on a complete expression and observe:
>
> - What is scanned?
> - What gets pushed into the stack?
> - What gets popped?
> - How the Postfix expression is built.

---

# Given Infix Expression

```text
A - B + ( M ^ N ) * ( O + P ) - Q / R ^ S * T + Z
```

---

# Operator Precedence

| Operator | Precedence | Associativity |
|----------|------------|---------------|
| `()` | Highest | - |
| `^` | High | Right → Left |
| `* / %` | Medium | Left → Right |
| `+ -` | Low | Left → Right |

---

# Conversion Rules Used

- Operand → Print immediately.
- `(` → Push into stack.
- `)` → Pop until `(`.
- Higher precedence → Push.
- Lower precedence → Pop then push.
- Equal precedence:
  - Left-to-Right → Pop first.
  - Right-to-Left (`^`) → Push.
- End of expression → Pop remaining operators.

---

# Step-by-Step Conversion

| Step | Scan | Action | Stack (Bottom → Top) | Postfix Output |
|-----:|------|--------|----------------------|----------------|
| 1 | A | Operand → Print | | **A** |
| 2 | - | Stack empty → Push | - | A |
| 3 | B | Operand → Print | - | **AB** |
| 4 | + | Equal precedence (`-`,`+`) → Pop `-`, Push `+` | + | **AB-** |
| 5 | ( | Push | + ( | AB- |
| 6 | M | Print | + ( | **AB-M** |
| 7 | ^ | Push | + ( ^ | AB-M |
| 8 | N | Print | + ( ^ | **AB-MN** |
| 9 | ) | Pop until `(` | + | **AB-MN^** |
|10 | * | Higher precedence than `+` → Push | + * | AB-MN^ |
|11 | ( | Push | + * ( | AB-MN^ |
|12 | O | Print | + * ( | **AB-MN^O** |
|13 | + | Push | + * ( + | AB-MN^O |
|14 | P | Print | + * ( + | **AB-MN^OP** |
|15 | ) | Pop until `(` | + * | **AB-MN^OP+** |
|16 | - | Lower precedence → Pop `*`, Pop `+`, then Push `-` | - | **AB-MN^OP+*+** |
|17 | Q | Print | - | **AB-MN^OP+*+Q** |
|18 | / | Higher precedence → Push | - / | AB-MN^OP+*+Q |
|19 | R | Print | - / | **AB-MN^OP+*+QR** |
|20 | ^ | Higher precedence → Push | - / ^ | AB-MN^OP+*+QR |
|21 | S | Print | - / ^ | **AB-MN^OP+*+QRS** |
|22 | * | Lower than `^` → Pop `^`; still lower than `/` → Pop `/`; Push `*` | - * | **AB-MN^OP+*+QRS^/** |
|23 | T | Print | - * | **AB-MN^OP+*+QRS^/T** |
|24 | + | Lower than `*` → Pop `*`; Equal with `-` → Pop `-`; Push `+` | + | **AB-MN^OP+*+QRS^/T*-** |
|25 | Z | Print | + | **AB-MN^OP+*+QRS^/T*-Z** |
|26 | End | Pop remaining `+` | Empty | **AB-MN^OP+*+QRS^/T*-Z+** |

---

# Final Postfix Expression

```text
AB-MN^OP+*+QRS^/T*-Z+
```

---

# Visual Understanding

## Initial Expression

```text
A - B + (M^N) * (O+P) - Q/R^S*T + Z
```

---

### First Part

```text
A-B
```

becomes

```text
AB-
```

---

### Second Part

```text
M^N
```

becomes

```text
MN^
```

---

### Third Part

```text
O+P
```

becomes

```text
OP+
```

---

### Fourth Part

```text
(M^N)*(O+P)
```

becomes

```text
MN^OP+*
```

---

### Fifth Part

Now combine with

```text
A-B+
```

Result

```text
AB-MN^OP+*+
```

---

### Sixth Part

Expression

```text
Q/R^S
```

Since `^` has higher precedence,

First

```text
R^S

↓

RS^
```

Then

```text
Q / (R^S)

↓

QRS^/
```

---

### Seventh Part

Multiply by T

```text
(Q/R^S)*T

↓

QRS^/T*
```

---

### Eighth Part

Subtract

```text
AB-MN^OP+*+
QRS^/T*

↓

AB-MN^OP+*+QRS^/T*-
```

---

### Final Part

Add Z

```text
AB-MN^OP+*+QRS^/T*-Z+
```

---

# Why Were `*` and `+` Popped at Step 16?

Incoming operator:

```text
-
```

Stack:

```text
+
*
```

Since

```text
* > -
```

Pop `*`

Now stack top

```text
+
```

Same precedence as `-`

Both are Left-to-Right associative.

Therefore

Pop `+`

Finally

Push `-`

---

# Why Were `^` and `/` Popped at Step 22?

Incoming operator

```text
*
```

Stack

```text
-
/
^
```

Top is

```text
^
```

Higher precedence

Pop it.

Now top becomes

```text
/
```

Equal precedence with `*`

Since `/` and `*` are Left-to-Right associative,

Pop `/`

Finally push `*`.

---

# Why Were `*` and `-` Popped at Step 24?

Incoming operator

```text
+
```

Stack

```text
-
*
```

Top

```text
*
```

Higher precedence

Pop it.

Next

```text
-
```

Equal precedence

Left-to-Right associativity

Pop it.

Push

```text
+
```

---

# Common Mistakes

### Mistake 1

Printing operators immediately.

❌ Wrong

Operators should first be compared with the stack.

---

### Mistake 2

Printing parentheses.

❌ Wrong

Parentheses are never printed in Postfix.

---

### Mistake 3

Forgetting associativity.

Remember:

```text
+
-
*
/
%
```

Left → Right

```text
^
```

Right → Left

---

### Mistake 4

Stopping after reading the expression.

Always pop the remaining operators after reaching the end.

---

# Interview Questions

### Q1. Why is a Stack used instead of a Queue?

Because operators must leave in **reverse order** of insertion according to precedence rules. A Stack follows **LIFO (Last In, First Out)**, making it ideal for this purpose.

---

### Q2. Why are operands never pushed onto the stack?

Operands directly become part of the output. Only operators and parentheses need temporary storage during conversion.

---

### Q3. Why are parentheses not included in the Postfix expression?

Parentheses are only required to control the order of operations in Infix notation. Postfix notation already encodes the correct evaluation order, so parentheses become unnecessary.

---

### Q4. What is the time complexity of this algorithm?

Each symbol is processed once, and each operator is pushed and popped at most once.

**Time Complexity:** `O(n)`

**Space Complexity:** `O(n)`

---

# One-Minute Revision

- Scan the expression from left to right.
- Print operands immediately.
- Push `(` onto the stack.
- On `)`, pop until `(`.
- Higher precedence → Push.
- Lower precedence → Pop then Push.
- Equal precedence → Apply associativity.
- At the end, pop all remaining operators.
- **Final Postfix Expression:**

```text
AB-MN^OP+*+QRS^/T*-Z+
```