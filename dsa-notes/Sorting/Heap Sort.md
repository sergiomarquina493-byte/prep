# Heap Sort

## Definition

Heap Sort is a **comparison-based**, **in-place** sorting algorithm that uses a **Binary Heap** data structure.

It first converts the array into a **Max Heap** (for ascending order) and then repeatedly removes the root (maximum element) and places it at the end of the array.

Heap Sort combines the efficiency of **O(n log n)** sorting with **O(1)** auxiliary space.

---

# What is a Heap?

A **Heap** is a **Complete Binary Tree** that satisfies the Heap Property.

There are two types of heaps:

### 1. Max Heap

Every parent is **greater than or equal to** its children.

```text
        50
      /    \
    30      40
   /  \    /  \
 10   20 35   25
```

Parent ≥ Children

---

### 2. Min Heap

Every parent is **less than or equal to** its children.

```text
        10
      /    \
    20      30
   /  \    /  \
 40   50 35   60
```

Parent ≤ Children

---

# Binary Heap Properties

- Complete Binary Tree.
- Stored efficiently in an array.
- No pointers are required.

For index `i`

```text
Left Child  = 2*i + 1

Right Child = 2*i + 2

Parent      = (i - 1) / 2
```

Example

```text
Array

50 30 40 10 20 35 25

Index

0 1 2 3 4 5 6
```

---

# How Heap Sort Works

Suppose

```text
4 10 3 5 1
```

## Step 1

Build Max Heap

```text
        10
      /    \
     5      3
    / \
   4   1
```

Array

```text
10 5 3 4 1
```

---

## Step 2

Swap Root with Last Element

```text
1 5 3 4 10
```

Heap Size = 4

Heapify again

```text
5 4 3 1 10
```

---

## Step 3

Swap

```text
1 4 3 5 10
```

Heapify

```text
4 1 3 5 10
```

Continue

Final

```text
1 3 4 5 10
```

---

# Heap Sort Algorithm

```text
Build Max Heap

for i = n-1 to 1

    Swap(root, last)

    Reduce Heap Size

    Heapify(root)
```

---

# Heapify Method

Heapify is the process of restoring the heap property after insertion, deletion, or swapping.

There are two commonly discussed heapify operations:

- Heapify Up (Insertion)
- Heapify Down (Deletion / Heap Sort)

---

# Heapify for Insertion (Heapify Up)

Suppose we insert **60**.

Current Heap

```text
        50
      /    \
    30      40
   /  \
 10   20
```

Insert at the last position.

```text
        50
      /    \
    30      40
   /  \    /
 10   20 60
```

Since

```text
60 > 40
```

Swap

```text
        50
      /    \
    30      60
   /  \    /
 10   20 40
```

Again

```text
60 > 50
```

Swap

```text
        60
      /    \
    30      50
   /  \    /
 10   20 40
```

Heap restored.

### Time Complexity

```text
O(log n)
```

Because the element moves upward through the height of the tree.

---

# Heapify for Deletion (Heapify Down)

Delete the root.

Current Heap

```text
        60
      /    \
    30      50
   /  \    /
 10   20 40
```

Replace root with the last element.

```text
        40
      /    \
    30      50
   /  \
 10   20
```

Compare with children.

Largest child

```text
50
```

Swap

```text
        50
      /    \
    30      40
   /  \
 10   20
```

Heap restored.

### Time Complexity

```text
O(log n)
```

Because the element moves downward through the tree height.

---

# ⚠️ Important Exam Point

Many students write:

> Heapify takes **O(n)** time.

This statement is **partially correct** and depends on the context.

### Heapify a Single Node

```text
Heapify(root)

Time = O(log n)
```

---

### Heapify After Insertion

```text
Heapify Up

Time = O(log n)
```

---

### Heapify After Deletion

```text
Heapify Down

Time = O(log n)
```

---

### Build Heap (Build Max Heap)

When heapifying **all non-leaf nodes** from bottom to top,

```text
for i = n/2 - 1 down to 0

    Heapify(i)
```

Overall complexity

```text
O(n)
```

**This is the famous O(n) Heap Construction**, not a single heapify operation.

> **Exam Tip:**  
> - **Single Heapify (Insertion/Deletion)** → **O(log n)**  
> - **Building an Entire Heap** → **O(n)**

---

# C# Implementation

```csharp
using System;

class Program
{
    static void HeapSort(int[] arr)
    {
        int n = arr.Length;

        // Build Max Heap
        for (int i = n / 2 - 1; i >= 0; i--)
            Heapify(arr, n, i);

        // Extract elements one by one
        for (int i = n - 1; i > 0; i--)
        {
            int temp = arr[0];
            arr[0] = arr[i];
            arr[i] = temp;

            Heapify(arr, i, 0);
        }
    }

    static void Heapify(int[] arr, int n, int i)
    {
        int largest = i;

        int left = 2 * i + 1;
        int right = 2 * i + 2;

        if (left < n && arr[left] > arr[largest])
            largest = left;

        if (right < n && arr[right] > arr[largest])
            largest = right;

        if (largest != i)
        {
            int temp = arr[i];
            arr[i] = arr[largest];
            arr[largest] = temp;

            Heapify(arr, n, largest);
        }
    }

    static void Main()
    {
        int[] arr = { 4, 10, 3, 5, 1 };

        HeapSort(arr);

        Console.WriteLine("Sorted Array:");

        foreach (int num in arr)
            Console.Write(num + " ");
    }
}
```

### Output

```text
Sorted Array:
1 3 4 5 10
```

---

# Dry Run

Initial Array

```text
4 10 3 5 1
```

Build Heap

```text
10 5 3 4 1
```

Swap Root

```text
1 5 3 4 10
```

Heapify

```text
5 4 3 1 10
```

Swap

```text
1 4 3 5 10
```

Heapify

```text
4 1 3 5 10
```

Continue

Sorted Array

```text
1 3 4 5 10
```

---

# Time Complexity

| Case | Complexity |
|------|------------|
| Best | O(n log n) |
| Average | O(n log n) |
| Worst | O(n log n) |

---

# Space Complexity

```text
O(1)
```

Heap Sort is an **in-place** sorting algorithm.

---

# Heap Sort Characteristics

| Property | Value |
|----------|-------|
| Sorting Type | Comparison Based |
| Technique | Heap |
| Stable | ❌ No |
| In-place | ✅ Yes |
| Adaptive | ❌ No |
| Recursive | Optional |
| Extra Memory | O(1) |

---

# Advantages

- Guaranteed O(n log n) time complexity.
- In-place sorting.
- No worst-case degradation like Quick Sort.
- Suitable when memory is limited.

---

# Disadvantages

- Not stable.
- Slower than Quick Sort in practice due to poorer cache locality.
- More complex than Bubble, Selection, or Insertion Sort.

---

# Heap Sort Flow

```text
Start

↓

Build Max Heap

↓

Swap Root with Last Element

↓

Reduce Heap Size

↓

Heapify Root

↓

Repeat

↓

Sorted Array
```

---

# Complexity Summary

| Property | Value |
|----------|-------|
| Best Time | O(n log n) |
| Average Time | O(n log n) |
| Worst Time | O(n log n) |
| Space | O(1) |
| Stable | ❌ No |
| In-place | ✅ Yes |
| Adaptive | ❌ No |

---

# Heap Sort vs Quick Sort

| Feature | Heap Sort | Quick Sort |
|----------|-----------|------------|
| Best Time | O(n log n) | O(n log n) |
| Average Time | O(n log n) | O(n log n) |
| Worst Time | O(n log n) | O(n²) |
| Space | O(1) | O(log n) |
| Stable | ❌ No | ❌ No |
| In-place | ✅ Yes | ✅ Yes |
| Faster in Practice | ❌ | ✅ |

---

# Heap Sort vs Merge Sort

| Feature | Heap Sort | Merge Sort |
|----------|-----------|------------|
| Worst Time | O(n log n) | O(n log n) |
| Space | O(1) | O(n) |
| Stable | ❌ No | ✅ Yes |
| In-place | ✅ Yes | ❌ No |

---

# Applications

- Priority Queues.
- Operating Systems (CPU Scheduling).
- Graph Algorithms (Dijkstra's, Prim's).
- Event-driven simulations.
- Embedded systems with limited memory.

---

# Exam Tips (IBPS SO / PSU IT / RBI / SEBI / NIC / GATE)

Remember these points:

- Based on **Binary Heap**.
- Uses a **Max Heap** for ascending order.
- Build Heap = **O(n)**.
- Single Heapify = **O(log n)**.
- Heap Sort = **O(n log n)** in all cases.
- In-place sorting.
- Not stable.
- Extra space = **O(1)**.

---

# Frequently Asked MCQs

### Q1. Which data structure is used in Heap Sort?

> **Answer:** Binary Heap.

---

### Q2. Time complexity of Build Heap?

> **Answer:** O(n)

---

### Q3. Time complexity of Heapify (single node)?

> **Answer:** O(log n)

---

### Q4. Time complexity of Heap Sort?

> **Answer:** O(n log n)

---

### Q5. Is Heap Sort stable?

> **Answer:** No.

---

### Q6. Is Heap Sort in-place?

> **Answer:** Yes.

---

### Q7. Which heap is used for ascending order?

> **Answer:** Max Heap.

---

### Q8. Auxiliary Space?

> **Answer:** O(1)

---

### Q9. Which node is removed first from a Max Heap?

> **Answer:** Root (Maximum element).

---

### Q10. Why does Build Heap take O(n) instead of O(n log n)?

> **Answer:** Because most nodes are near the leaves and require very little heapify work. The total work across all nodes sums to **O(n)**, not **O(n log n)**.

---

# Interview Questions

### 1. Why does Heap Sort use a Max Heap for ascending order?

Because the maximum element is repeatedly moved to the end of the array, producing ascending order.

---

### 2. Why is Heap Sort not stable?

Because swapping the root with the last element can change the relative order of equal elements.

---

### 3. Why is Build Heap O(n) while Heapify is O(log n)?

A single Heapify operation traverses at most the height of the heap (O(log n)), but Build Heap starts from the last non-leaf node and heapifies all internal nodes. Since most nodes are at lower levels with smaller heights, the total work across all heapify operations is O(n).

---

### 4. Which sorting algorithm guarantees O(n log n) time while using O(1) extra space?

> **Answer:** Heap Sort.

---

# Memory Trick

```text
Heap Sort

↓

Build Max Heap (O(n))

↓

Swap Root with Last

↓

Heapify (O(log n))

↓

Repeat

↓

Sorted
```

## One-Line Revision

> **Heap Sort is a comparison-based, in-place sorting algorithm that uses a Binary Max Heap. It builds the heap in O(n), repeatedly removes the maximum element using Heapify in O(log n), achieves O(n log n) time in all cases, requires O(1) extra space, and is not stable.**