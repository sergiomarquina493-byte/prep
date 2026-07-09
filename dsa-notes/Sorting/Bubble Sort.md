# Bubble Sort

## Definition

Bubble Sort is the simplest comparison-based sorting algorithm. It repeatedly compares **adjacent elements** and swaps them if they are in the wrong order.

After every pass, the **largest unsorted element "bubbles up" to the end** of the array.

---

# How Bubble Sort Works

Given the array:

```text
5 3 8 4 2
```

### Pass 1

```text
5 3 8 4 2
↑ ↑
Swap

3 5 8 4 2
  ↑ ↑
No Swap

3 5 8 4 2
    ↑ ↑
Swap

3 5 4 8 2
      ↑ ↑
Swap

3 5 4 2 8
```

Largest element (**8**) reaches the last position.

### Pass 2

```text
3 5 4 2 8

3 4 5 2 8

3 4 2 5 8
```

### Pass 3

```text
3 4 2 5 8

3 2 4 5 8
```

### Pass 4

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
BubbleSort(array)

for i = 0 to n-2

    for j = 0 to n-i-2

        if array[j] > array[j+1]

            swap(array[j], array[j+1])
```

---

# C# Implementation

```csharp
using System;

class Program
{
    static void BubbleSort(int[] arr)
    {
        int n = arr.Length;

        for (int i = 0; i < n - 1; i++)
        {
            for (int j = 0; j < n - i - 1; j++)
            {
                if (arr[j] > arr[j + 1])
                {
                    int temp = arr[j];
                    arr[j] = arr[j + 1];
                    arr[j + 1] = temp;
                }
            }
        }
    }

    static void Main()
    {
        int[] arr = { 5, 3, 8, 4, 2 };

        BubbleSort(arr);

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

# Optimized Bubble Sort

If no swapping occurs during a pass, the array is already sorted.

This optimization improves the **Best Case Time Complexity** from **O(n²)** to **O(n)**.

```csharp
using System;

class Program
{
    static void BubbleSort(int[] arr)
    {
        int n = arr.Length;

        for (int i = 0; i < n - 1; i++)
        {
            bool swapped = false;

            for (int j = 0; j < n - i - 1; j++)
            {
                if (arr[j] > arr[j + 1])
                {
                    int temp = arr[j];
                    arr[j] = arr[j + 1];
                    arr[j + 1] = temp;

                    swapped = true;
                }
            }

            if (!swapped)
                break;
        }
    }

    static void Main()
    {
        int[] arr = { 1, 2, 3, 4, 5 };

        BubbleSort(arr);

        foreach (int num in arr)
            Console.Write(num + " ");
    }
}
```

---

# Dry Run

Initial Array

```text
7 4 5 2
```

| Pass | Array |
|------|-------|
| Initial | 7 4 5 2 |
| Pass 1 | 4 5 2 7 |
| Pass 2 | 4 2 5 7 |
| Pass 3 | 2 4 5 7 |

Final Sorted Array

```text
2 4 5 7
```

---

# Time Complexity

| Case | Complexity |
|------|------------|
| Best (Optimized) | O(n) |
| Best (Normal) | O(n²) |
| Average | O(n²) |
| Worst | O(n²) |

---

# Space Complexity

```text
O(1)
```

Only one temporary variable is used for swapping.

---

# Number of Comparisons

For an array of size **n**:

```text
(n - 1) + (n - 2) + ... + 2 + 1

= n(n - 1) / 2
```

Example:

```text
n = 5

4 + 3 + 2 + 1 = 10 comparisons
```

---

# Number of Swaps

### Best Case

Already Sorted

```text
1 2 3 4 5
```

```text
Swaps = 0
```

### Worst Case

Reverse Sorted

```text
5 4 3 2 1
```

```text
Swaps = n(n - 1) / 2

For n = 5

Swaps = 10
```

---

# Bubble Sort Characteristics

| Property | Value |
|----------|-------|
| Sorting Type | Comparison Based |
| Stable | ✅ Yes |
| In-place | ✅ Yes |
| Adaptive | ✅ Yes (Optimized Version) |
| Online | ❌ No |
| Recursive | Usually No |
| Extra Memory | O(1) |

---

# Advantages

- Very easy to understand.
- Easy to implement.
- Requires no extra memory.
- Stable sorting algorithm.
- Performs well for very small datasets.
- Optimized version works efficiently on nearly sorted arrays.

---

# Disadvantages

- Very slow for large datasets.
- Performs many unnecessary comparisons.
- Inefficient compared to Quick Sort, Merge Sort, and Heap Sort.
- Rarely used in production systems.

---

# Bubble Sort Flow

```text
Start
  │
  ▼
Compare Adjacent Elements
  │
  ▼
Left > Right ?
 ┌───────┐
 │ Yes   │────► Swap
 └───────┘
      │
      ▼
Move to Next Pair
      │
      ▼
End of Pass?
      │
      ▼
Largest Element Fixed
      │
      ▼
Repeat for Remaining Array
      │
      ▼
Array Sorted
      │
      ▼
Stop
```

---

# Complexity Summary

| Property | Value |
|----------|-------|
| Best Time | O(n) *(Optimized)* |
| Average Time | O(n²) |
| Worst Time | O(n²) |
| Space | O(1) |
| Stable | ✅ Yes |
| In-place | ✅ Yes |
| Adaptive | ✅ Yes *(Optimized)* |

---

# Bubble Sort vs Selection Sort

| Feature | Bubble Sort | Selection Sort |
|----------|-------------|----------------|
| Stable | ✅ Yes | ❌ No |
| Swaps | More | Less |
| Comparisons | More | Same |
| Best Case | O(n) (Optimized) | O(n²) |
| Space | O(1) | O(1) |

---

# Exam Tips (IBPS SO / PSU IT / RBI / SEBI / NIC / GATE)

Remember these points:

- Bubble Sort compares **adjacent elements**.
- After each pass, the **largest element reaches the end**.
- It is a **Stable** sorting algorithm.
- It is an **In-place** sorting algorithm.
- Optimized Bubble Sort is **Adaptive**.
- Best Case = **O(n)** *(Optimized Version)*.
- Average Case = **O(n²)**.
- Worst Case = **O(n²)**.
- Space Complexity = **O(1)**.

---

# Frequently Asked MCQs

### Q1. Bubble Sort repeatedly compares which elements?

> **Answer:** Adjacent elements.

---

### Q2. Which element reaches its correct position after every pass?

> **Answer:** The largest unsorted element.

---

### Q3. Is Bubble Sort stable?

> **Answer:** Yes.

---

### Q4. Is Bubble Sort an in-place algorithm?

> **Answer:** Yes.

---

### Q5. Best Case Time Complexity of Optimized Bubble Sort?

> **Answer:** O(n)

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

### Q9. Is Bubble Sort adaptive?

> **Answer:** Yes (Optimized Version).

---

### Q10. Why is it called Bubble Sort?

> **Answer:** Because the largest elements gradually "bubble up" to the end of the array after each pass.

---

# Interview Questions

### 1. Why is Bubble Sort called a stable sorting algorithm?

Because equal elements maintain their original relative order after sorting.

---

### 2. Can Bubble Sort work in O(n)?

Yes, when the optimized version uses a `swapped` flag and the array is already sorted.

---

### 3. Is Bubble Sort suitable for large datasets?

No. Its **O(n²)** time complexity makes it inefficient for large inputs.

---

### 4. How many passes are required?

For an array of **n** elements:

```text
Maximum Passes = n - 1
```

---

### 5. How many comparisons are made in the worst case?

```text
n(n - 1) / 2
```

---

# Memory Trick

```text
Bubble

↓

Adjacent Compare

↓

Swap if Needed

↓

Largest Goes to End

↓

Repeat

↓

Sorted
```

### One-Line Revision

> **Bubble Sort repeatedly swaps adjacent elements, moving the largest unsorted element to the end after every pass. It is Stable, In-place, Adaptive (Optimized), with O(n²) average/worst-case time complexity and O(1) space complexity.**