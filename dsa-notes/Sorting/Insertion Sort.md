# Insertion Sort

## Definition

Insertion Sort is a simple **comparison-based** sorting algorithm that builds the sorted array **one element at a time**.

It works similarly to how we arrange playing cards in our hands. At each step, the current element (called the **key**) is inserted into its correct position in the already sorted part of the array.

---

# How Insertion Sort Works

Given the array:

```text
5 3 8 4 2
```

### Pass 1

Key = **3**

```text
5 | 3 8 4 2

5 > 3

Shift 5 to the right

3 5 | 8 4 2
```

Sorted Part

```text
3 5
```

---

### Pass 2

Key = **8**

```text
3 5 | 8 4 2

8 > 5

Already in correct position
```

Sorted Part

```text
3 5 8
```

---

### Pass 3

Key = **4**

```text
3 5 8 | 4 2

8 > 4 → Shift

3 5 8 8 2

5 > 4 → Shift

3 5 5 8 2

3 < 4

Insert 4

3 4 5 8 | 2
```

---

### Pass 4

Key = **2**

```text
3 4 5 8 | 2

Shift 8

Shift 5

Shift 4

Shift 3

Insert 2

2 3 4 5 8
```

Final Sorted Array

```text
2 3 4 5 8
```

---

# Algorithm

```text
InsertionSort(array)

for i = 1 to n-1

    key = array[i]

    j = i - 1

    while j >= 0 and array[j] > key

        array[j + 1] = array[j]

        j--

    array[j + 1] = key
```

---

# C# Implementation

```csharp
using System;

class Program
{
    static void InsertionSort(int[] arr)
    {
        int n = arr.Length;

        for (int i = 1; i < n; i++)
        {
            int key = arr[i];
            int j = i - 1;

            while (j >= 0 && arr[j] > key)
            {
                arr[j + 1] = arr[j];
                j--;
            }

            arr[j + 1] = key;
        }
    }

    static void Main()
    {
        int[] arr = { 5, 3, 8, 4, 2 };

        InsertionSort(arr);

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

# Dry Run

Initial Array

```text
9 6 4 8
```

| Pass | Key | Array |
|------|-----|-------|
| Initial | - | 9 6 4 8 |
| Pass 1 | 6 | 6 9 4 8 |
| Pass 2 | 4 | 4 6 9 8 |
| Pass 3 | 8 | 4 6 8 9 |

Final Sorted Array

```text
4 6 8 9
```

---

# Time Complexity

| Case | Complexity |
|------|------------|
| Best | O(n) |
| Average | O(n²) |
| Worst | O(n²) |

---

# Space Complexity

```text
O(1)
```

Only one extra variable (`key`) is used.

---

# Number of Comparisons

### Best Case

Already Sorted

```text
1 2 3 4 5
```

Comparisons

```text
n - 1
```

---

### Worst Case

Reverse Sorted

```text
5 4 3 2 1
```

Comparisons

```text
n(n - 1) / 2
```

---

# Number of Shifts

### Best Case

```text
0
```

### Worst Case

```text
n(n - 1) / 2
```

Unlike Bubble Sort, **Insertion Sort shifts elements instead of repeatedly swapping adjacent elements**.

---

# Insertion Sort Characteristics

| Property | Value |
|----------|-------|
| Sorting Type | Comparison Based |
| Stable | ✅ Yes |
| In-place | ✅ Yes |
| Adaptive | ✅ Yes |
| Online | ✅ Yes |
| Extra Memory | O(1) |

---

# Advantages

- Easy to understand and implement.
- Efficient for small datasets.
- Performs very well on nearly sorted arrays.
- Stable sorting algorithm.
- In-place sorting algorithm.
- Adaptive in nature.
- Used as a subroutine in advanced sorting algorithms like Tim Sort.

---

# Disadvantages

- Inefficient for large datasets.
- Worst-case complexity is O(n²).
- Not suitable for sorting very large arrays.

---

# Insertion Sort Flow

```text
Start
  │
  ▼
Take Next Element (Key)
  │
  ▼
Compare with Left Elements
  │
  ▼
Shift Larger Elements Right
  │
  ▼
Insert Key at Correct Position
  │
  ▼
Repeat Until End
  │
  ▼
Sorted Array
```

---

# Complexity Summary

| Property | Value |
|----------|-------|
| Best Time | O(n) |
| Average Time | O(n²) |
| Worst Time | O(n²) |
| Space | O(1) |
| Stable | ✅ Yes |
| In-place | ✅ Yes |
| Adaptive | ✅ Yes |
| Online | ✅ Yes |

---

# Bubble Sort vs Insertion Sort

| Feature | Bubble Sort | Insertion Sort |
|----------|-------------|----------------|
| Technique | Adjacent Swapping | Insert at Correct Position |
| Stable | ✅ Yes | ✅ Yes |
| In-place | ✅ Yes | ✅ Yes |
| Adaptive | ✅ (Optimized) | ✅ Yes |
| Best Case | O(n) | O(n) |
| Average Case | O(n²) | O(n²) |
| Worst Case | O(n²) | O(n²) |
| Faster for Nearly Sorted Array | ❌ | ✅ |

---

# Insertion Sort vs Selection Sort

| Feature | Insertion Sort | Selection Sort |
|----------|----------------|----------------|
| Stable | ✅ Yes | ❌ No |
| Adaptive | ✅ Yes | ❌ No |
| Best Case | O(n) | O(n²) |
| Swaps | Very Few | Exactly n - 1 |
| Nearly Sorted Data | Excellent | Poor |

---

# Real-Life Example

Imagine arranging playing cards in your hand.

You pick one card at a time and insert it into its correct position among the already sorted cards.

Insertion Sort works in exactly the same way.

---

# Applications

- Small datasets.
- Nearly sorted arrays.
- Online sorting (data arriving one by one).
- Used inside **Tim Sort** (Python) and **IntroSort** optimizations.

---

# Exam Tips (IBPS SO / PSU IT / RBI / SEBI / NIC / GATE)

Remember these points:

- Builds a sorted array one element at a time.
- Uses **shifting**, not repeated swapping.
- Stable sorting algorithm.
- In-place sorting algorithm.
- Adaptive algorithm.
- Online algorithm.
- Best Case = O(n)
- Average Case = O(n²)
- Worst Case = O(n²)
- Space Complexity = O(1)

---

# Frequently Asked MCQs

### Q1. Which sorting algorithm inserts each element into its correct position?

> **Answer:** Insertion Sort

---

### Q2. Which real-life activity resembles Insertion Sort?

> **Answer:** Arranging playing cards.

---

### Q3. Is Insertion Sort stable?

> **Answer:** Yes.

---

### Q4. Is Insertion Sort adaptive?

> **Answer:** Yes.

---

### Q5. Is Insertion Sort an online algorithm?

> **Answer:** Yes.

---

### Q6. Best Case Time Complexity?

> **Answer:** O(n)

---

### Q7. Average Case Time Complexity?

> **Answer:** O(n²)

---

### Q8. Worst Case Time Complexity?

> **Answer:** O(n²)

---

### Q9. Space Complexity?

> **Answer:** O(1)

---

### Q10. What operation is primarily performed instead of repeated swapping?

> **Answer:** Shifting elements.

---

# Interview Questions

### 1. Why is Insertion Sort considered adaptive?

Because it performs fewer operations when the array is already or nearly sorted.

---

### 2. Why is Insertion Sort stable?

Equal elements keep their original relative order after sorting.

---

### 3. Is Insertion Sort suitable for large datasets?

No. Its O(n²) time complexity makes it inefficient for large inputs.

---

### 4. Why is Insertion Sort faster than Bubble Sort for nearly sorted arrays?

Because it shifts only the required elements instead of performing repeated adjacent swaps.

---

### 5. What is the maximum number of passes?

```text
n - 1
```

---

# Memory Trick

```text
Insertion

↓

Take Next Element (Key)

↓

Shift Larger Elements

↓

Insert at Correct Position

↓

Repeat

↓

Sorted
```

## One-Line Revision

> **Insertion Sort builds the sorted array one element at a time by inserting each element into its correct position. It is Stable, In-place, Adaptive, Online, has O(n) best-case time complexity, O(n²) average/worst-case time complexity, and O(1) space complexity.**