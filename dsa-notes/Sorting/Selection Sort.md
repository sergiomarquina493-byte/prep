# Selection Sort

## Definition

Selection Sort is a simple **comparison-based** sorting algorithm that repeatedly finds the **smallest (or largest) element** from the unsorted part of the array and places it at its correct position.

Unlike Bubble Sort, Selection Sort performs **only one swap per pass**.

---

# How Selection Sort Works

Given the array:

```text
5 3 8 4 2
```

### Pass 1

Find the minimum element from the entire array.

```text
5 3 8 4 2

Minimum = 2
```

Swap with the first element.

```text
2 3 8 4 5
```

Sorted Part

```text
2
```

---

### Pass 2

Find the minimum element from the remaining array.

```text
3 8 4 5

Minimum = 3
```

Already at the correct position.

```text
2 3 8 4 5
```

Sorted Part

```text
2 3
```

---

### Pass 3

Find the minimum element.

```text
8 4 5

Minimum = 4
```

Swap.

```text
2 3 4 8 5
```

Sorted Part

```text
2 3 4
```

---

### Pass 4

Find the minimum element.

```text
8 5

Minimum = 5
```

Swap.

```text
2 3 4 5 8
```

Sorted Array

```text
2 3 4 5 8
```

---

# Algorithm

```text
SelectionSort(array)

for i = 0 to n-2

    minIndex = i

    for j = i+1 to n-1

        if array[j] < array[minIndex]

            minIndex = j

    swap(array[i], array[minIndex])
```

---

# C# Implementation

```csharp
using System;

class Program
{
    static void SelectionSort(int[] arr)
    {
        int n = arr.Length;

        for (int i = 0; i < n - 1; i++)
        {
            int minIndex = i;

            for (int j = i + 1; j < n; j++)
            {
                if (arr[j] < arr[minIndex])
                {
                    minIndex = j;
                }
            }

            int temp = arr[i];
            arr[i] = arr[minIndex];
            arr[minIndex] = temp;
        }
    }

    static void Main()
    {
        int[] arr = { 5, 3, 8, 4, 2 };

        SelectionSort(arr);

        Console.WriteLine("Sorted Array:");

        foreach (int num in arr)
            Console.Write(num + " ");
    }
}
```

### Output

```text
Sorted Array:
2 3 4 5 8
```

---

# Optimized Selection Sort

Avoid unnecessary swapping when the minimum element is already at its correct position.

```csharp
using System;

class Program
{
    static void SelectionSort(int[] arr)
    {
        int n = arr.Length;

        for (int i = 0; i < n - 1; i++)
        {
            int minIndex = i;

            for (int j = i + 1; j < n; j++)
            {
                if (arr[j] < arr[minIndex])
                {
                    minIndex = j;
                }
            }

            if (minIndex != i)
            {
                int temp = arr[i];
                arr[i] = arr[minIndex];
                arr[minIndex] = temp;
            }
        }
    }
}
```

This optimization reduces unnecessary swaps but **does not improve the time complexity**.

---

# Dry Run

Initial Array

```text
64 25 12 22 11
```

| Pass | Minimum | Array |
|------|---------|-------|
| Initial | - | 64 25 12 22 11 |
| Pass 1 | 11 | 11 25 12 22 64 |
| Pass 2 | 12 | 11 12 25 22 64 |
| Pass 3 | 22 | 11 12 22 25 64 |
| Pass 4 | 25 | 11 12 22 25 64 |

Sorted Array

```text
11 12 22 25 64
```

---

# Time Complexity

| Case | Complexity |
|------|------------|
| Best | O(n²) |
| Average | O(n²) |
| Worst | O(n²) |

Unlike Bubble Sort and Insertion Sort, the best case is still **O(n²)** because Selection Sort always scans the remaining unsorted elements.

---

# Space Complexity

```text
O(1)
```

Only one temporary variable is used for swapping.

---

# Number of Comparisons

Selection Sort always performs the same number of comparisons.

```text
(n - 1) + (n - 2) + ... + 2 + 1

= n(n - 1) / 2
```

Example

```text
n = 5

4 + 3 + 2 + 1

= 10 comparisons
```

---

# Number of Swaps

Maximum

```text
n - 1
```

Example

```text
n = 5

Maximum Swaps = 4
```

Selection Sort performs **far fewer swaps** than Bubble Sort.

---

# Selection Sort Characteristics

| Property | Value |
|----------|-------|
| Sorting Type | Comparison Based |
| Stable | ❌ No |
| In-place | ✅ Yes |
| Adaptive | ❌ No |
| Online | ❌ No |
| Extra Memory | O(1) |

---

# Why is Selection Sort Not Stable?

Consider the array:

```text
4A 4B 2
```

After selecting the minimum element (2):

```text
2 4B 4A
```

The order of **4A** and **4B** changes.

Therefore, Selection Sort is **not stable**.

---

# Advantages

- Very easy to understand.
- Requires only O(1) extra space.
- Performs fewer swaps than Bubble Sort.
- Useful when swapping is expensive.
- Good for small datasets.

---

# Disadvantages

- O(n²) in every case.
- Not adaptive.
- Not stable.
- Inefficient for large datasets.

---

# Selection Sort Flow

```text
Start
  │
  ▼
Find Minimum Element
  │
  ▼
Swap with First Unsorted Element
  │
  ▼
Sorted Portion Grows
  │
  ▼
Repeat
  │
  ▼
Array Sorted
```

---

# Complexity Summary

| Property | Value |
|----------|-------|
| Best Time | O(n²) |
| Average Time | O(n²) |
| Worst Time | O(n²) |
| Space | O(1) |
| Stable | ❌ No |
| In-place | ✅ Yes |
| Adaptive | ❌ No |
| Online | ❌ No |

---

# Bubble Sort vs Selection Sort

| Feature | Bubble Sort | Selection Sort |
|----------|-------------|----------------|
| Technique | Adjacent Swapping | Find Minimum & Swap |
| Stable | ✅ Yes | ❌ No |
| Adaptive | ✅ (Optimized) | ❌ No |
| Best Case | O(n) | O(n²) |
| Swaps | Many | Few |
| Comparisons | Same | Same |

---

# Insertion Sort vs Selection Sort

| Feature | Insertion Sort | Selection Sort |
|----------|----------------|----------------|
| Stable | ✅ Yes | ❌ No |
| Adaptive | ✅ Yes | ❌ No |
| Online | ✅ Yes | ❌ No |
| Swaps | Few | Exactly n - 1 (Maximum) |
| Best Case | O(n) | O(n²) |

---

# Real-Life Example

Suppose you have a stack of exam answer sheets.

You repeatedly search for the sheet with the **smallest roll number**, place it first, and repeat the process for the remaining sheets.

This is exactly how Selection Sort works.

---

# Applications

- Small datasets.
- Systems where memory is limited.
- Situations where minimizing the number of swaps is important.
- Educational purposes.

---

# Exam Tips (IBPS SO / PSU IT / RBI / SEBI / NIC / GATE)

Remember these points:

- Finds the minimum element in each pass.
- Performs only one swap per pass.
- Not stable.
- In-place algorithm.
- Not adaptive.
- Best, Average, and Worst Case = O(n²).
- Space Complexity = O(1).

---

# Frequently Asked MCQs

### Q1. Selection Sort selects which element in every pass?

> **Answer:** The smallest (minimum) element.

---

### Q2. Is Selection Sort stable?

> **Answer:** No.

---

### Q3. Is Selection Sort adaptive?

> **Answer:** No.

---

### Q4. Is Selection Sort in-place?

> **Answer:** Yes.

---

### Q5. Best Case Time Complexity?

> **Answer:** O(n²)

---

### Q6. Average Case Time Complexity?

> **Answer:** O(n²)

---

### Q7. Worst Case Time Complexity?

> **Answer:** O(n²)

---

### Q8. Space Complexity?

> **Answer:** O(1)

---

### Q9. What is the maximum number of swaps?

> **Answer:** n - 1

---

### Q10. Why is Selection Sort preferred over Bubble Sort in some cases?

> **Answer:** Because it performs significantly fewer swaps.

---

# Interview Questions

### 1. Why is Selection Sort not adaptive?

Because it always scans the entire unsorted portion, even if the array is already sorted.

---

### 2. Why is Selection Sort not stable?

Because swapping the minimum element can change the relative order of equal elements.

---

### 3. When is Selection Sort preferred?

When the cost of swapping elements is high and minimizing swaps is important.

---

### 4. How many passes are required?

```text
n - 1
```

---

### 5. How many comparisons are performed?

```text
n(n - 1) / 2
```

---

# Memory Trick

```text
Selection

↓

Find Minimum

↓

Swap Once

↓

Sorted Portion Grows

↓

Repeat

↓

Sorted
```

## One-Line Revision

> **Selection Sort repeatedly selects the smallest element from the unsorted portion and places it at its correct position. It is In-place but Not Stable, Not Adaptive, has O(n²) time complexity in all cases, O(1) space complexity, and performs at most n − 1 swaps.**