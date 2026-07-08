# C Masterclass Notes
# Lecture 3.4 – Infix, Prefix and Postfix Expressions (Introduction)

> **Lecture Objective**
>
> This lecture introduces the three different ways of writing mathematical expressions in programming and explains why Prefix and Postfix notations exist. This is only the introductory concept. Conversion between Infix ↔ Prefix ↔ Postfix and evaluation algorithms will be covered separately.

---

# 1. What is an Expression?

An **expression** is a combination of:

- Operands (Variables or Constants)
- Operators
- Parentheses (optional)

that together produce a single value.

Example

```c
a + b
```

Here,

- `a` → Operand
- `b` → Operand
- `+` → Operator

Result = Sum of two operands.

Another example

```c
(5 + 1) * 6
```

Operands

- 5
- 1
- 6

Operators

- +
- *

This entire expression produces one value.

---

# 2. What are Operands?

Operands are simply the values on which operators perform operations.

Examples

```c
10 + 20
```

Operands

```
10
20
```

Operator

```
+
```

Example

```c
a * b
```

Operands

```
a
b
```

Operator

```
*
```

---

# 3. What are Operators?

Operators tell the compiler what operation should be performed.

Examples

Arithmetic Operators

```
+
-
*
/
%
^ (Power in mathematical notation)
```

Example

```c
8 * 5
```

Operator

```
*
```

Operation

Multiply 8 and 5.

---

# 4. Why Do We Need Different Expression Notations?

Humans naturally write expressions like

```
a + b
```

The operator is written **between** operands.

Computers, however, internally find it easier to evaluate expressions if the operator appears before or after the operands.

Therefore, three notations exist.

```
Infix
Prefix
Postfix
```

All three represent exactly the same computation.

Only their arrangement differs.

---

# 5. Infix Expression

Definition

In an Infix expression, the operator is placed **between** two operands.

General Form

```
Operand Operator Operand
```

Example

```
A + B
```

```
5 * 6
```

```
A - B
```

```
10 / 2
```

All normal mathematical expressions are Infix expressions.

---

## General Representation

```
<operand> <operator> <operand>
```

Example

```
A + B
```

becomes

```
Operand
Operator
Operand
```

---

# 6. Prefix Expression

Definition

In Prefix notation, the operator comes **before** its operands.

General Form

```
Operator Operand Operand
```

Example

Infix

```
A + B
```

Prefix

```
+ A B
```

Another example

Infix

```
A * B
```

Prefix

```
* A B
```

Notice

Operator moves to the front.

---

# 7. Postfix Expression

Definition

In Postfix notation, the operator comes **after** both operands.

General Form

```
Operand Operand Operator
```

Example

Infix

```
A + B
```

Postfix

```
A B +
```

Example

```
A * B
```

Postfix

```
A B *
```

Operator shifts to the end.

---

# 8. Comparison of All Three

Expression

```
A + B
```

| Notation | Representation |
|----------|----------------|
| Infix | A + B |
| Prefix | + A B |
| Postfix | A B + |

---

Another example

Expression

```
A - B
```

| Notation | Representation |
|----------|----------------|
| Infix | A - B |
| Prefix | - A B |
| Postfix | A B - |

---

# 9. Why is Infix Difficult for Computers?

Suppose we write

```
5 + 1 * 6
```

A computer cannot simply evaluate from left to right.

It first needs to know

- Which operator has higher priority?
- Which operation should execute first?
- Are there parentheses?
- Is exponent present?

So additional rules are required.

These rules are called

**Operator Precedence**

and

**Associativity**

Prefix and Postfix remove this ambiguity.

---

# 10. Operator Precedence

When multiple operators are present, precedence decides which operation executes first.

Higher precedence operators execute before lower precedence operators.

Example

```
5 + 2 * 3
```

The multiplication executes first.

```
2 * 3 = 6
```

Then

```
5 + 6 = 11
```

Result

```
11
```

NOT

```
(5 + 2) * 3
```

---

# 11. Parentheses Have Highest Priority

Parentheses always override normal precedence.

Example

```
(5 + 2) * 3
```

Step 1

```
5 + 2 = 7
```

Step 2

```
7 * 3 = 21
```

Without parentheses

```
5 + 2 * 3

=11
```

With parentheses

```
21
```

Huge difference.

---

# 12. Operator Precedence Table

The lecture introduces this order.

Highest

```
()
[]
{}
```

↓

Exponent

```
^
```

↓

Multiplication and Division

```
*
/
%
```

↓

Addition and Subtraction

```
+
-
```

Lowest

---

Meaning

Always solve from top to bottom.

---

# 13. Associativity

Sometimes operators have the same precedence.

Example

```
10 / 2 * 5
```

Both

```
/
*
```

have equal precedence.

Now which executes first?

Associativity decides this.

---

## Left-to-Right Associativity

Operators

```
+
-
*
/
%
```

are evaluated

```
Left → Right
```

Example

```
20 / 5 * 2
```

Step 1

```
20 / 5 = 4
```

Step 2

```
4 * 2 = 8
```

NOT

```
20 / (5*2)
```

---

## Right-to-Left Associativity

Exponent operator

```
^
```

is evaluated

```
Right → Left
```

Example

```
2 ^ 2 ^ 3
```

This becomes

```
2^(2^3)
```

First

```
2^3 = 8
```

Then

```
2^8 = 256
```

NOT

```
(2^2)^3

=64
```

This is exactly the example shown in the lecture.

---

# 14. Example 1

Expression

```
1 + 2 * 5 + 30 / 5
```

Step 1

```
2*5 =10
```

Expression becomes

```
1 +10 +30/5
```

Step 2

```
30/5 =6
```

Expression becomes

```
1+10+6
```

Step 3

```
1+10=11
```

Step 4

```
11+6=17
```

Answer

```
17
```

---

# 15. Example 2

Expression

```
(5+1)*6
```

Parentheses first

```
5+1=6
```

Then

```
6×6=36
```

Answer

```
36
```

Without parentheses

```
5+1*6

=11
```

Notice the huge difference.

---

# 16. Example 3

Expression

```
(a-1)+5
```

Parentheses

```
a-1
```

computed first.

Then

```
+5
```

---

# 17. Why Prefix and Postfix Are Important

Although programmers write Infix expressions,

Compilers generally convert them internally into Prefix or Postfix because they are easier to evaluate.

Advantages

- No need for precedence rules while evaluating
- No ambiguity
- Faster expression evaluation
- Stack implementation becomes simple
- Used by compilers and interpreters

---

# 18. Where Are Prefix and Postfix Used?

Used in

- Compiler Design
- Expression Parsing
- Calculators
- Stack-based Evaluation
- Expression Trees
- Virtual Machines
- Reverse Polish Calculators
- Programming Language Translators

---

# 19. Real Life Analogy

Suppose someone says

```
Tea + Sugar
```

This is like Infix.

Prefix

```
Mix Tea Sugar
```

Verb comes first.

Postfix

```
Tea Sugar Mix
```

Verb comes last.

The action remains the same.

Only the order changes.

---

# 20. Summary Table

| Feature | Infix | Prefix | Postfix |
|----------|--------|---------|----------|
| Operator Position | Between operands | Before operands | After operands |
| Human Readability | Very High | Moderate | Moderate |
| Requires Precedence Rules | Yes | No | No |
| Parentheses Needed | Yes | Rarely | Rarely |
| Used by Humans | Yes | No | No |
| Used by Compilers | Internally converted | Yes | Yes |

---

# 21. Important Points to Remember

✓ Infix is the normal mathematical notation.

✓ Prefix places the operator before operands.

✓ Postfix places the operator after operands.

✓ Parentheses have the highest precedence.

✓ `^` has higher precedence than `*` and `/`.

✓ `*`, `/`, `%` have higher precedence than `+` and `-`.

✓ `+`, `-`, `*`, `/`, `%` follow Left-to-Right associativity.

✓ `^` follows Right-to-Left associativity.

✓ Compilers often convert Infix expressions into Prefix or Postfix for easier evaluation.

---

# 22. Frequently Asked Interview Questions

### Q1. What is an Infix expression?

An expression in which the operator is placed between two operands.

Example:

```text
A + B
```

---

### Q2. What is a Prefix expression?

An expression in which the operator appears before its operands.

Example:

```text
+ A B
```

---

### Q3. What is a Postfix expression?

An expression in which the operator appears after its operands.

Example:

```text
A B +
```

---

### Q4. Why do compilers prefer Prefix/Postfix over Infix?

Because Prefix and Postfix eliminate ambiguity, do not require precedence checks during evaluation, and can be efficiently evaluated using a stack.

---

### Q5. Which notation is easiest for humans?

Infix notation.

---

### Q6. Which notation is easiest for computers?

Postfix (most commonly) and Prefix, because they simplify parsing and evaluation.

---

### Q7. Which operator has the highest precedence?

Parentheses `()`, followed by exponent (`^`), then multiplication/division/modulus (`*`, `/`, `%`), and finally addition/subtraction (`+`, `-`).

---

### Q8. What is associativity?

Associativity determines the order of evaluation when operators have the same precedence.

Examples:
- `+`, `-`, `*`, `/`, `%` → Left-to-Right
- `^` → Right-to-Left

---

# Revision (One-Minute Recap)

- Expression = Operands + Operators.
- Infix: `A + B`
- Prefix: `+ A B`
- Postfix: `A B +`
- Parentheses have the highest precedence.
- `^` is Right-to-Left associative.
- `*`, `/`, `%`, `+`, and `-` are Left-to-Right associative.
- Compilers internally convert Infix expressions into Prefix or Postfix to simplify expression evaluation.