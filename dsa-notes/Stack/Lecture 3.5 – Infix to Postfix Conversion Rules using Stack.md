# C Masterclass Notes
# Lecture 3.5 – Infix to Postfix Conversion Rules using Stack

> **Lecture Objective**
>
> In the previous lecture, we learned about Infix, Prefix, and Postfix expressions. In this lecture, we will learn **how to convert an Infix expression into a Postfix expression using a Stack**.
>
> This lecture focuses only on the **conversion rules**. The implementation in C and expression evaluation will be covered later.

---

# 1. Why Convert Infix to Postfix?

Humans naturally write expressions in **Infix notation**.

Example:

```text
A + B * C
```

Unfortunately, computers cannot directly evaluate this expression efficiently because they have to constantly check:

- Operator precedence
- Parentheses
- Associativity

To simplify evaluation, compilers convert the expression into **Postfix notation**.

Example

```text
Infix

A + B * C

↓

Postfix

A B C * +
```

Now the computer can evaluate it using a simple stack without checking precedence repeatedly.

---

# 2. Why is Stack Used?

A Stack follows the **LIFO (Last In First Out)** principle.

During conversion,

- Operands are printed immediately.
- Operators are temporarily stored inside the stack.
- Parentheses are used to control when operators leave the stack.

Example

```text
Input

A + B * C
```

Stack

```
+
*
```

Output

```
ABC*+
```

---

# 3. Rules for Infix to Postfix Conversion

The lecture explains **8 important rules**.

These rules are the foundation of every compiler's expression parser.

---

# Rule 1 : Print Operands Immediately

Whenever an operand (variable or number) appears, **print it immediately**.

Do NOT push operands into the stack.

Example

```
Expression

A+B
```

Read

```
A
```

Output

```
A
```

Read

```
B
```

Output

```
AB
```

Only operators go into the stack.

---

# Rule 2 : If Stack is Empty or Top is '(' Push the Operator

If

- Stack is empty

OR

- Top of stack is '('

Simply push the incoming operator.

Example

Stack

```
Empty
```

Incoming operator

```
+
```

Push

```
+
```

---

Example

Stack

```
(
```

Incoming operator

```
*
```

Push

```
(
*
```

---

# Rule 3 : If Incoming Symbol is '(' Push It

Whenever a left parenthesis arrives,

simply push it.

Reason

It marks the beginning of a higher-priority subexpression.

Example

Expression

```
A+(B*C)
```

Read

```
(
```

Push it

Stack

```
+
(
```

---

# Rule 4 : If Incoming Symbol is ')' Pop Until '('

Whenever a right parenthesis is encountered,

Pop operators and print them

until

```
(
```

is found.

Discard both parentheses.

Example

Stack

```
+
(
*
-
```

Incoming

```
)
```

Output

```
-*
```

Remove

```
(
```

Do NOT print parentheses.

---

# Rule 5 : Incoming Operator Has Higher Precedence

If incoming operator has higher precedence than stack top,

simply push it.

Example

Stack

```
+
```

Incoming

```
*
```

Since

```
* > +
```

Push

Stack

```
+
*
```

---

# Rule 6 : Incoming Operator Has Lower Precedence

If incoming operator has lower precedence,

Pop operators from the stack until

either

- stack becomes empty

OR

- lower precedence condition disappears

Then push the incoming operator.

Example

Stack

```
*
```

Incoming

```
+
```

Since

```
+ < *
```

Pop

```
*
```

Print

```
*
```

Now push

```
+
```

---

# Rule 7 : Equal Precedence Uses Associativity

If incoming operator has the same precedence,

Associativity decides.

---

## Left to Right Associativity

Operators

```
+
-
*
/
%
```

Rule

```
POP first

then PUSH incoming operator.
```

Example

Stack

```
+
```

Incoming

```
-
```

Same precedence

Since + and - are Left→Right

Pop

```
+
```

Print

```
+
```

Push

```
-
```

---

## Right to Left Associativity

Operator

```
^
```

Rule

```
PUSH directly
```

Do NOT pop.

Example

Stack

```
^
```

Incoming

```
^
```

Push directly.

Reason

Exponent follows Right→Left associativity.

---

# Rule 8 : End of Expression

After scanning the entire expression,

Pop every remaining operator.

Example

Stack

```
+
*
-
```

Output

```
-*+
```

Stack becomes empty.

---

# 4. Operator Precedence Table

| Priority | Operators |
|----------|-----------|
| Highest | () |
| High | ^ |
| Medium | *, /, % |
| Low | +, - |

---

# 5. Associativity Table

| Operator | Associativity |
|-----------|---------------|
| + | Left to Right |
| - | Left to Right |
| * | Left to Right |
| / | Left to Right |
| % | Left to Right |
| ^ | Right to Left |

---

# 6. Complete Example 1

Convert

```
A+B
```

| Scan | Stack | Output |
|------|--------|---------|
| A | | A |
| + | + | A |
| B | + | AB |
| End | | AB+ |

Answer

```
AB+
```

---

# 7. Complete Example 2

Convert

```
A+B*C
```

| Scan | Stack | Output |
|------|--------|---------|
| A | | A |
| + | + | A |
| B | + | AB |
| * | + * | AB |
| C | + * | ABC |
| End | | ABC*+ |

Answer

```
ABC*+
```

Notice

Multiplication appears before addition.

---

# 8. Complete Example 3

Convert

```
(A+B)*C
```

| Scan | Stack | Output |
|------|--------|---------|
| ( | ( | |
| A | ( | A |
| + | ( + | A |
| B | ( + | AB |
| ) | | AB+ |
| * | * | AB+ |
| C | * | AB+C |
| End | | AB+C* |

Answer

```
AB+C*
```

---

# 9. Tricky Example 1

Convert

```
A+B*C-D
```

Step-by-step

```
Output

A

+

AB

+*

ABC

Incoming -

Pop *

Output

ABC*

Pop +

Output

ABC*+

Push -

Output

ABC*+D

End

ABC*+D-
```

Answer

```
ABC*+D-
```

---

# 10. Tricky Example 2

Convert

```
A*(B+C)
```

Result

```
ABC+*
```

Explanation

Parentheses force

```
B+C
```

to execute first.

---

# 11. Tricky Example 3

Convert

```
A*(B+C*D)
```

Answer

```
ABCD*+*
```

Explanation

Inside parentheses

```
C*D

↓

CD*
```

Then

```
B+

↓

BCD*+
```

Finally

```
A*

↓

ABCD*+*
```

---

# 12. Tricky Example 4

Convert

```
A+B*C/D-E
```

Answer

```
ABC*D/+E-
```

Explanation

```
B*C

↓

BC*

BC*/D

↓

BC*D/

Then

A+

↓

ABC*D/+

Finally

-E

↓

ABC*D/+E-
```

---

# 13. Tricky Example 5

Convert

```
A^B^C
```

This is the most common interview question.

Wrong Answer

```
AB^C^
```

Correct Answer

```
ABC^^
```

Reason

Exponent follows

Right-to-Left associativity.

Meaning

```
A^(B^C)
```

NOT

```
(A^B)^C
```

---

# 14. Tricky Example 6 (Very Popular Interview Question)

Convert

```
A+B*(C-D)/E
```

Step-wise

```
C-D

↓

CD-

B*( )

↓

BCD-*

Divide

↓

BCD-*E/

Add A

↓

ABCD-*E/+
```

Final Answer

```
ABCD-*E/+
```

---

# 15. Tricky Example 7

Convert

```
((A+B)*C)-D/E
```

Answer

```
AB+C*DE/-
```

---

# 16. Common Mistakes

### Mistake 1

Printing operators immediately.

Wrong.

Operators should usually be pushed into the stack first.

---

### Mistake 2

Printing '('

Never print parentheses.

They only control precedence.

---

### Mistake 3

Forgetting to empty the stack.

Always pop every remaining operator after scanning finishes.

---

### Mistake 4

Treating '^' like '+'.

Exponent is Right→Left associative.

---

### Mistake 5

Pushing operands into the stack.

Operands never enter the operator stack.

---

# 17. Algorithm (Simple Form)

```
For every symbol

If Operand

    Print

Else if '('

    Push

Else if ')'

    Pop until '('

Else if Stack Empty

    Push

Else if Higher Precedence

    Push

Else if Lower Precedence

    Pop until condition fails

Else if Equal Precedence

    Use Associativity

End

Pop remaining operators.
```

---

# 18. Time Complexity

Every operator is

- Pushed once
- Popped once

Therefore

```
Time Complexity

O(n)
```

Space Complexity

```
O(n)
```

---

# 19. Applications

- Compiler Design
- Expression Parsing
- Calculator Programs
- Expression Trees
- Stack-Based Virtual Machines
- Interpreter Design

---

# 20. Frequently Asked Interview Questions

### Q1. Why do we convert Infix to Postfix?

To simplify expression evaluation using a stack and eliminate ambiguity caused by precedence and parentheses.

---

### Q2. Which data structure is used?

Stack (LIFO).

---

### Q3. Why are operands never pushed onto the stack?

Because operands directly appear in the output; only operators need temporary storage.

---

### Q4. Why are parentheses never printed?

Parentheses only guide precedence during conversion. They are removed in the postfix expression.

---

### Q5. What happens when an operator with lower precedence arrives?

Operators with higher precedence already in the stack are popped and added to the output before pushing the new operator.

---

### Q6. What happens when operators have equal precedence?

Associativity determines the action:
- Left-to-Right (`+`, `-`, `*`, `/`, `%`) → Pop first, then push.
- Right-to-Left (`^`) → Push directly.

---

### Q7. What is the time complexity of Infix to Postfix conversion?

**O(n)**, where **n** is the length of the expression.

---

# Revision (One-Minute Recap)

- Print operands immediately.
- Push `'('` onto the stack.
- On `')'`, pop until `'('`.
- Higher precedence → Push.
- Lower precedence → Pop until the condition no longer holds, then push.
- Equal precedence → Use associativity.
- Left-to-Right operators → Pop first, then push.
- Right-to-Left operator (`^`) → Push directly.
- At the end, pop all remaining operators.
- Overall time complexity: **O(n)** using a **Stack (LIFO)**.