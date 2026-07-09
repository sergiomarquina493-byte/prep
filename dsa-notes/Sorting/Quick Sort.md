# Quick Sort

## Definition

Quick Sort is a **Divide and Conquer** sorting algorithm.

It selects a **pivot** element, partitions the array into two parts:

- Elements **smaller than the pivot**
- Elements **greater than the pivot**

Then it recursively sorts the left and right subarrays.

It is one of the **fastest sorting algorithms** in practice.

---

# Divide and Conquer Approach

```text
Array

↓

Choose Pivot

↓

Partition Array

↓

Left Subarray      Pivot      Right Subarray

↓

Recursively Sort Left

↓

Recursively Sort Right

↓

Merge Result (No Extra Merge Step)

↓

Sorted Array
```

---

# How Quick Sort Works

Given the array:

```text
50 23 9 18 61 32
```

Choose the **last element** as Pivot.

```text
Pivot = 32
```

Partition

```text
23 9 18 32 61 50
```

Now,

```text
Left = 23 9 18

Pivot = 32

Right = 61 50
```

Recursively sort left

```text
9 18 23
```

Recursively sort right

```text
50 61
```

Final Array

```text
9 18 23 32 50 61
```

---

# Partition Process (Lomuto Partition)

Initial Array

```text
50 23 9 18 61 32

Pivot = 32
```

| Step | Action | Array |
|------|--------|-------|
|Start|Pivot = 32|50 23 9 18 61 32|
|23 < 32|Swap|23 50 9 18 61 32|
|9 < 32|Swap|23 9 50 18 61 32|
|18 < 32|Swap|23 9 18 50 61 32|
|61 > 32|No Swap|23 9 18 50 61 32|
|Place Pivot|Swap|23 9 18 32 61 50|

Pivot is now in its correct position.

---

# Algorithm

```text
QuickSort(array, low, high)

if low < high

    pivotIndex = Partition(array, low, high)

    QuickSort(array, low, pivotIndex - 1)

    QuickSort(array, pivotIndex + 1, high)
```

---

# C# Implementation

```csharp
using System;

class Program
{
    static void QuickSort(int[] arr, int low, int high)
    {
        if (low < high)
        {
            int pivotIndex = Partition(arr, low, high);

            QuickSort(arr, low, pivotIndex - 1);
            QuickSort(arr, pivotIndex + 1, high);
        }
    }

    static int Partition(int[] arr, int low, int high)
    {
        int pivot = arr[high];
        int i = low - 1;

        for (int j = low; j < high; j++)
        {
            if (arr[j] < pivot)
            {
                i++;

                int temp = arr[i];
                arr[i] = arr[j];
                arr[j] = temp;
            }
        }

        int t = arr[i + 1];
        arr[i + 1] = arr[high];
        arr[high] = t;

        return i + 1;
    }

    static void Main()
    {
        int[] arr = { 50, 23, 9, 18, 61, 32 };

        QuickSort(arr, 0, arr.Length - 1);

        Console.WriteLine("Sorted Array:");

        foreach (int num in arr)
            Console.Write(num + " ");
    }
}
```

### Output

```text
Sorted Array:
9 18 23 32 50 61
```

---

# Dry Run

Initial Array

```text
10 7 8 9 1 5
```

### First Partition

```text
Pivot = 5

1 5 8 9 10 7
```

### Left

```text
1
```

Already sorted.

### Right

```text
8 9 10 7
```

Pivot = 7

```text
7 9 10 8
```

Continue recursively

Final Array

```text
1 5 7 8 9 10
```

---

# Time Complexity

| Case | Complexity |
|------|------------|
| Best | O(n log n) |
| Average | O(n log n) |
| Worst | O(n²) |

Worst case occurs when the pivot is always the smallest or largest element.

Example:

```text
1 2 3 4 5
```

Choosing the last element as pivot every time results in O(n²).

---

# Space Complexity

| Case | Complexity |
|------|------------|
| Average | O(log n) |
| Worst | O(n) |

Extra space is due to the recursion stack.

---

# Number of Comparisons

### Best / Average

```text
O(n log n)
```

### Worst

```text
O(n²)
```

---

# Quick Sort Characteristics

| Property | Value |
|----------|-------|
| Sorting Type | Divide & Conquer |
| Stable | ❌ No |
| In-place | ✅ Yes |
| Adaptive | ❌ No |
| Online | ❌ No |
| Recursive | ✅ Yes |

---

# Why is Quick Sort Not Stable?

Consider

```text
4A 4B 2
```

After partitioning,

```text
2 4B 4A
```

The order of equal elements changes.

Therefore, Quick Sort is **not stable**.

---

# Pivot Selection Techniques

1. First Element
2. Last Element
3. Middle Element
4. Random Pivot
5. Median of Three (**Most Common**)

Better pivot selection reduces the chance of the worst case.

---

# Advantages

- Very fast in practice.
- Average complexity is O(n log n).
- Requires very little extra memory.
- In-place sorting.
- Widely used in standard libraries.

---

# Disadvantages

- Worst-case complexity is O(n²).
- Recursive implementation.
- Not stable.
- Performance depends on pivot selection.

---

# Quick Sort Flow

```text
Start
  │
  ▼
Choose Pivot
  │
  ▼
Partition Array
  │
  ▼
Pivot in Correct Position
  │
      ┌──────────────┐
      ▼              ▼
Sort Left       Sort Right
      │              │
      └──────┬───────┘
             ▼
        Array Sorted
```

---

# Complexity Summary

| Property | Value |
|----------|-------|
| Best Time | O(n log n) |
| Average Time | O(n log n) |
| Worst Time | O(n²) |
| Space | O(log n) (Average) |
| Stable | ❌ No |
| In-place | ✅ Yes |
| Adaptive | ❌ No |

---

# Quick Sort vs Merge Sort

| Feature | Quick Sort | Merge Sort |
|----------|------------|------------|
| Best Time | O(n log n) | O(n log n) |
| Average Time | O(n log n) | O(n log n) |
| Worst Time | O(n²) | O(n log n) |
| Space | O(log n) | O(n) |
| Stable | ❌ No | ✅ Yes |
| In-place | ✅ Yes | ❌ No |
| Faster in Practice | ✅ Yes | ❌ Usually No |

---

# Quick Sort vs Heap Sort

| Feature | Quick Sort | Heap Sort |
|----------|------------|-----------|
| Average Time | O(n log n) | O(n log n) |
| Worst Time | O(n²) | O(n log n) |
| Cache Performance | Better | Poor |
| Stable | ❌ No | ❌ No |

---

# Real-Life Example

Imagine arranging students around a teacher.

Choose one student as the **pivot**.

Move shorter students to the left and taller students to the right.

Repeat the same process on both groups until everyone is arranged.

---

# Applications

- Large datasets.
- Internal sorting.
- Standard library implementations (with optimizations).
- Databases.
- Competitive programming.
- General-purpose sorting.

---

# Exam Tips (IBPS SO / PSU IT / RBI / SEBI / NIC / GATE)

Remember these points:

- Divide and Conquer algorithm.
- Uses a Pivot element.
- Partitioning is the key step.
- Average Time = O(n log n).
- Worst Time = O(n²).
- In-place sorting.
- Not stable.
- Recursive algorithm.
- Fastest practical comparison sort for most in-memory data.

---

# Frequently Asked MCQs

### Q1. Which technique does Quick Sort use?

> **Answer:** Divide and Conquer.

---

### Q2. What is the key element in Quick Sort?

> **Answer:** Pivot.

---

### Q3. Average Time Complexity?

> **Answer:** O(n log n)

---

### Q4. Worst Case Time Complexity?

> **Answer:** O(n²)

---

### Q5. Space Complexity (Average)?

> **Answer:** O(log n)

---

### Q6. Is Quick Sort stable?

> **Answer:** No.

---

### Q7. Is Quick Sort in-place?

> **Answer:** Yes.

---

### Q8. Which step places the pivot in its correct position?

> **Answer:** Partition.

---

### Q9. What causes the worst case?

> **Answer:** Poor pivot selection (e.g., smallest or largest element every time).

---

### Q10. Why is Quick Sort faster than Merge Sort in practice?

> **Answer:** Better cache locality and lower constant factors.

---

# Interview Questions

### 1. Why is Quick Sort called a Divide and Conquer algorithm?

Because it divides the array into smaller subarrays around a pivot and recursively sorts them.

---

### 2. What is the role of the pivot?

The pivot partitions the array into elements smaller and larger than itself, and ends up in its correct sorted position.

---

### 3. Why does Quick Sort have O(n²) worst-case complexity?

When the pivot repeatedly creates highly unbalanced partitions, such as when the array is already sorted and the first or last element is always chosen as the pivot.

---

### 4. Why is Quick Sort preferred over Merge Sort for arrays?

Because it is in-place, has better cache performance, and generally runs faster in practice despite having a worse theoretical worst case.

---

### 5. How can the worst case be avoided?

- Choose a random pivot.
- Use the Median-of-Three technique.
- Use randomized Quick Sort.

---

# Memory Trick

```text
Quick Sort

↓

Choose Pivot

↓

Partition

↓

Left < Pivot < Right

↓

Recursively Sort

↓

Sorted
```

## One-Line Revision

> **Quick Sort is a Divide and Conquer algorithm that selects a pivot, partitions the array into smaller and larger elements, and recursively sorts both parts. It is In-place but Not Stable, has O(n log n) average time, O(n²) worst-case time, and O(log n) average space complexity due to recursion.**