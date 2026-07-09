# Merge Sort

## Definition

Merge Sort is a **Divide and Conquer** sorting algorithm that recursively divides the array into smaller halves, sorts each half, and then merges the sorted halves into a single sorted array.

Unlike Quick Sort, Merge Sort guarantees **O(n log n)** time complexity in **all cases**.

---

# Divide and Conquer Approach

```text
Array

↓

Divide into Two Halves

↓

Recursively Divide Until Single Elements

↓

Merge Sorted Subarrays

↓

Sorted Array
```

---

# How Merge Sort Works

Given the array:

```text
38 27 43 3 9 82 10
```

## Step 1: Divide

```text
38 27 43 3 9 82 10

↓

38 27 43 | 3 9 82 10

↓

38 | 27 43     3 9 | 82 10

↓

38 | 27 | 43     3 | 9 | 82 | 10
```

Now every subarray contains only one element.

---

## Step 2: Merge

Merge adjacent sorted arrays.

```text
27 43

↓

27 38 43

↓

3 9

↓

10 82

↓

3 9 10 82

↓

Merge Both Halves

↓

3 9 10 27 38 43 82
```

Final Sorted Array

```text
3 9 10 27 38 43 82
```

---

# Merge Process Example

Merge

```text
2 5 8

and

1 3 6
```

Comparison Process

```text
2 vs 1 → 1

2 vs 3 → 2

5 vs 3 → 3

5 vs 6 → 5

8 vs 6 → 6

Remaining → 8
```

Merged Array

```text
1 2 3 5 6 8
```

---

# Algorithm

```text
MergeSort(array)

if size <= 1

    return

Find Middle

MergeSort(Left Half)

MergeSort(Right Half)

Merge(Left, Right)
```

---

# C# Implementation

```csharp
using System;

class Program
{
    static void MergeSort(int[] arr, int left, int right)
    {
        if (left >= right)
            return;

        int mid = (left + right) / 2;

        MergeSort(arr, left, mid);
        MergeSort(arr, mid + 1, right);

        Merge(arr, left, mid, right);
    }

    static void Merge(int[] arr, int left, int mid, int right)
    {
        int[] temp = new int[right - left + 1];

        int i = left;
        int j = mid + 1;
        int k = 0;

        while (i <= mid && j <= right)
        {
            if (arr[i] <= arr[j])
                temp[k++] = arr[i++];
            else
                temp[k++] = arr[j++];
        }

        while (i <= mid)
            temp[k++] = arr[i++];

        while (j <= right)
            temp[k++] = arr[j++];

        for (int m = 0; m < temp.Length; m++)
            arr[left + m] = temp[m];
    }

    static void Main()
    {
        int[] arr = { 38, 27, 43, 3, 9, 82, 10 };

        MergeSort(arr, 0, arr.Length - 1);

        Console.WriteLine("Sorted Array:");

        foreach (int num in arr)
            Console.Write(num + " ");
    }
}
```

### Output

```text
Sorted Array:
3 9 10 27 38 43 82
```

---

# Dry Run

Initial Array

```text
8 4 2 6
```

### Divide

```text
8 4 | 2 6

↓

8 | 4 | 2 | 6
```

### Merge

```text
8 + 4

↓

4 8

2 + 6

↓

2 6

↓

Merge

↓

2 4 6 8
```

Final Sorted Array

```text
2 4 6 8
```

---

# Recursion Tree

```text
            38 27 43 3

           /          \

      38 27         43 3

      /   \         /   \

    38    27      43     3

      \   /         \    /

      27 38         3 43

           \        /

        3 27 38 43
```

---

# Time Complexity

| Case | Complexity |
|------|------------|
| Best | O(n log n) |
| Average | O(n log n) |
| Worst | O(n log n) |

Unlike Quick Sort, Merge Sort always divides the array into nearly equal halves.

---

# Space Complexity

```text
O(n)
```

Extra memory is required for the temporary array used during merging.

---

# Number of Comparisons

| Case | Complexity |
|------|------------|
| Best | O(n log n) |
| Average | O(n log n) |
| Worst | O(n log n) |

---

# Merge Sort Characteristics

| Property | Value |
|----------|-------|
| Sorting Type | Divide & Conquer |
| Stable | ✅ Yes |
| In-place | ❌ No |
| Adaptive | ❌ No |
| Online | ❌ No |
| Recursive | ✅ Yes |
| Extra Memory | O(n) |

---

# Why is Merge Sort Stable?

Consider

```text
4A 6 7

and

4B 5 8
```

During merging, if equal elements are found, the element from the **left subarray** is copied first.

Result

```text
4A 4B 5 6 7 8
```

The order of equal elements remains unchanged.

Therefore, Merge Sort is **stable**.

---

# Advantages

- Guaranteed O(n log n) in every case.
- Stable sorting algorithm.
- Excellent for linked lists.
- Suitable for very large datasets.
- Ideal for external sorting (files stored on disk).

---

# Disadvantages

- Requires O(n) extra memory.
- Recursive implementation.
- Slower than Quick Sort for small arrays due to additional memory operations.

---

# Merge Sort Flow

```text
Start
  │
  ▼
Divide Array
  │
  ▼
Single Elements?
  │
  ▼
Yes
  │
  ▼
Merge Sorted Parts
  │
  ▼
Repeat Until One Array
  │
  ▼
Sorted Array
```

---

# Complexity Summary

| Property | Value |
|----------|-------|
| Best Time | O(n log n) |
| Average Time | O(n log n) |
| Worst Time | O(n log n) |
| Space | O(n) |
| Stable | ✅ Yes |
| In-place | ❌ No |
| Adaptive | ❌ No |

---

# Merge Sort vs Quick Sort

| Feature | Merge Sort | Quick Sort |
|----------|------------|------------|
| Best Time | O(n log n) | O(n log n) |
| Average Time | O(n log n) | O(n log n) |
| Worst Time | O(n log n) | O(n²) |
| Space | O(n) | O(log n) Average |
| Stable | ✅ Yes | ❌ No |
| In-place | ❌ No | ✅ Yes |
| Linked Lists | Excellent | Poor |
| Arrays | Good | Excellent |

---

# Merge Sort vs Heap Sort

| Feature | Merge Sort | Heap Sort |
|----------|------------|-----------|
| Stable | ✅ Yes | ❌ No |
| Worst Time | O(n log n) | O(n log n) |
| Space | O(n) | O(1) |
| Cache Performance | Better | Poor |

---

# Real-Life Example

Imagine two already sorted decks of playing cards.

You repeatedly compare the top card of each deck and place the smaller one into a new deck.

Continue until both decks become empty.

This is exactly how the **Merge** step works.

---

# Applications

- External sorting (large files).
- Sorting linked lists.
- Parallel processing.
- Database systems.
- Stable sorting requirements.
- Divide-and-Conquer problems.

---

# Exam Tips (IBPS SO / PSU IT / RBI / SEBI / NIC / GATE)

Remember these points:

- Divide and Conquer algorithm.
- Recursively divides the array.
- Merges sorted subarrays.
- Stable sorting algorithm.
- Not in-place.
- Best, Average, Worst = O(n log n).
- Space Complexity = O(n).
- Excellent for linked lists and external sorting.

---

# Frequently Asked MCQs

### Q1. Which technique does Merge Sort use?

> **Answer:** Divide and Conquer.

---

### Q2. Is Merge Sort stable?

> **Answer:** Yes.

---

### Q3. Is Merge Sort in-place?

> **Answer:** No.

---

### Q4. Best Case Time Complexity?

> **Answer:** O(n log n)

---

### Q5. Worst Case Time Complexity?

> **Answer:** O(n log n)

---

### Q6. Space Complexity?

> **Answer:** O(n)

---

### Q7. Which operation combines two sorted arrays?

> **Answer:** Merge.

---

### Q8. Is Merge Sort adaptive?

> **Answer:** No.

---

### Q9. Which data structure is Merge Sort especially suitable for?

> **Answer:** Linked List.

---

### Q10. Why is Merge Sort preferred for external sorting?

> **Answer:** Because it efficiently handles data that cannot fit entirely into main memory.

---

# Interview Questions

### 1. Why is Merge Sort called a Divide and Conquer algorithm?

Because it recursively divides the array into smaller subarrays, sorts them independently, and then merges the sorted results.

---

### 2. Why is Merge Sort stable?

Because during the merge operation, equal elements from the left subarray are placed before equal elements from the right subarray, preserving their original order.

---

### 3. Why is Merge Sort not an in-place algorithm?

Because it requires an additional temporary array of size O(n) during the merge process.

---

### 4. Why is Merge Sort preferred over Quick Sort for linked lists?

Because linked lists can be efficiently split and merged without requiring random access, making Merge Sort more suitable.

---

### 5. What is the main drawback of Merge Sort?

Its O(n) auxiliary space requirement.

---

# Memory Trick

```text
Merge Sort

↓

Divide

↓

Divide Again

↓

Single Elements

↓

Merge

↓

Merge Again

↓

Sorted
```

## One-Line Revision

> **Merge Sort is a Divide and Conquer algorithm that recursively divides an array into halves, sorts each half, and merges them back together. It is Stable but Not In-place, guarantees O(n log n) time complexity in all cases, and requires O(n) extra space.**