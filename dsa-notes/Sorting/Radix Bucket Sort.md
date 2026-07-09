# Radix Sort

## Definition

Radix Sort is a **non-comparison-based** sorting algorithm that sorts numbers **digit by digit** (or character by character).

Instead of comparing elements, it groups numbers according to their digits.

It commonly uses **Counting Sort** as a stable subroutine.

---

# Types of Radix Sort

### 1. LSD (Least Significant Digit)

Sorting starts from the **rightmost digit**.

Example

```text
329

Step 1 → Units

Step 2 → Tens

Step 3 → Hundreds
```

Most commonly used.

---

### 2. MSD (Most Significant Digit)

Sorting starts from the **leftmost digit**.

Example

```text
329

Step 1 → Hundreds

Step 2 → Tens

Step 3 → Units
```

Used mainly for strings.

---

# How Radix Sort Works (LSD)

Given

```text
170 45 75 90 802 24 2 66
```

### Pass 1 (Units)

```text
170
90
802
2
24
45
75
66
```

Result

```text
170 90 802 2 24 45 75 66
```

---

### Pass 2 (Tens)

```text
802
2
24
45
66
170
75
90
```

Result

```text
802 2 24 45 66 170 75 90
```

---

### Pass 3 (Hundreds)

```text
2
24
45
66
75
90
170
802
```

Final Sorted Array

```text
2 24 45 66 75 90 170 802
```

---

# Algorithm

```text
Find Maximum Number

for each digit position

    Apply Stable Counting Sort

Repeat until all digits are processed
```

---

# C# Implementation

```csharp
using System;

class Program
{
    static void RadixSort(int[] arr)
    {
        int max = arr[0];

        foreach (int num in arr)
            if (num > max)
                max = num;

        for (int exp = 1; max / exp > 0; exp *= 10)
            CountingSort(arr, exp);
    }

    static void CountingSort(int[] arr, int exp)
    {
        int n = arr.Length;
        int[] output = new int[n];
        int[] count = new int[10];

        for (int i = 0; i < n; i++)
            count[(arr[i] / exp) % 10]++;

        for (int i = 1; i < 10; i++)
            count[i] += count[i - 1];

        for (int i = n - 1; i >= 0; i--)
        {
            output[count[(arr[i] / exp) % 10] - 1] = arr[i];
            count[(arr[i] / exp) % 10]--;
        }

        for (int i = 0; i < n; i++)
            arr[i] = output[i];
    }

    static void Main()
    {
        int[] arr = {170,45,75,90,802,24,2,66};

        RadixSort(arr);

        foreach(int x in arr)
            Console.Write(x + " ");
    }
}
```

### Output

```text
2 24 45 66 75 90 170 802
```

---

# Dry Run

Initial

```text
329 457 657 839 436 720 355
```

Units

```text
720 355 436 457 657 329 839
```

Tens

```text
720 329 436 839 355 457 657
```

Hundreds

```text
329 355 436 457 657 720 839
```

---

# Time Complexity

Let

- n = Number of elements
- d = Number of digits
- b = Base (usually 10)

| Case | Complexity |
|------|------------|
| Best | O(d × (n + b)) |
| Average | O(d × (n + b)) |
| Worst | O(d × (n + b)) |

When **b = 10**

```text
O(d × n)
```

---

# Space Complexity

```text
O(n + b)
```

---

# Radix Sort Characteristics

| Property | Value |
|----------|-------|
| Sorting Type | Non-comparison |
| Stable | ✅ Yes |
| In-place | ❌ No |
| Adaptive | ❌ No |
| Recursive | ❌ No |

---

# Advantages

- Faster than O(n log n) comparison sorts for integers.
- Stable sorting algorithm.
- Excellent for fixed-length integers and strings.
- Linear time when the number of digits is small.

---

# Disadvantages

- Extra memory required.
- Not suitable for floating-point numbers without modification.
- Works best for fixed-length keys.
- Depends on a stable subroutine (typically Counting Sort).

---

# Applications

- Sorting employee IDs.
- ZIP codes.
- Phone numbers.
- Student roll numbers.
- Large integer datasets.

---

# Exam Tips (IBPS SO / PSU IT / RBI / SEBI / NIC / GATE)

Remember these points:

- Non-comparison sorting.
- Uses Counting Sort internally.
- Stable.
- Not in-place.
- Time = O(d × (n + b)).
- Excellent for integers with limited digits.

---

# Frequently Asked MCQs

### Q1. Radix Sort is based on?

> **Answer:** Digits.

---

### Q2. Which sorting algorithm is commonly used inside Radix Sort?

> **Answer:** Counting Sort.

---

### Q3. Is Radix Sort comparison-based?

> **Answer:** No.

---

### Q4. Is Radix Sort stable?

> **Answer:** Yes.

---

### Q5. Time Complexity?

> **Answer:** O(d × (n + b))

---

# Memory Trick

```text
Digits

↓

Counting Sort

↓

Next Digit

↓

Repeat

↓

Sorted
```

---

# Bucket Sort

## Definition

Bucket Sort is a **distribution-based** sorting algorithm.

It distributes elements into several **buckets**, sorts each bucket individually (often using Insertion Sort), and then concatenates the buckets.

Bucket Sort performs best when the input is **uniformly distributed**.

---

# How Bucket Sort Works

Given

```text
0.78 0.17 0.39 0.26 0.72 0.94 0.21 0.12 0.23 0.68
```

Create 10 buckets.

### Distribution

```text
Bucket 0 : -

Bucket 1 : 0.12 0.17

Bucket 2 : 0.21 0.23 0.26

Bucket 3 : 0.39

Bucket 4 : -

Bucket 5 : -

Bucket 6 : 0.68

Bucket 7 : 0.72 0.78

Bucket 8 : -

Bucket 9 : 0.94
```

Sort individual buckets.

Merge

```text
0.12

0.17

0.21

0.23

0.26

0.39

0.68

0.72

0.78

0.94
```

---

# Algorithm

```text
Create Buckets

Distribute Elements

Sort Every Bucket

Merge Buckets
```

---

# C# Implementation

```csharp
using System;
using System.Collections.Generic;

class Program
{
    static void BucketSort(float[] arr)
    {
        int n = arr.Length;

        List<float>[] buckets = new List<float>[n];

        for (int i = 0; i < n; i++)
            buckets[i] = new List<float>();

        foreach (float value in arr)
        {
            int index = (int)(value * n);
            buckets[index].Add(value);
        }

        for (int i = 0; i < n; i++)
            buckets[i].Sort();

        int k = 0;

        for (int i = 0; i < n; i++)
        {
            foreach (float value in buckets[i])
                arr[k++] = value;
        }
    }

    static void Main()
    {
        float[] arr = {0.78f,0.17f,0.39f,0.26f,0.72f,0.94f,0.21f,0.12f,0.23f,0.68f};

        BucketSort(arr);

        foreach(float x in arr)
            Console.Write(x + " ");
    }
}
```

### Output

```text
0.12 0.17 0.21 0.23 0.26 0.39 0.68 0.72 0.78 0.94
```

---

# Dry Run

Initial

```text
0.42 0.32 0.23 0.52 0.25
```

Buckets

```text
Bucket 2

0.23

0.25

Bucket 3

0.32

Bucket 4

0.42

Bucket 5

0.52
```

Merge

```text
0.23 0.25 0.32 0.42 0.52
```

---

# Time Complexity

| Case | Complexity |
|------|------------|
| Best | O(n + k) |
| Average | O(n + k) |
| Worst | O(n²) |

Where

- n = Number of elements
- k = Number of buckets

Worst case occurs when all elements fall into the same bucket.

---

# Space Complexity

```text
O(n + k)
```

---

# Bucket Sort Characteristics

| Property | Value |
|----------|-------|
| Sorting Type | Distribution Based |
| Stable | ✅ Yes (if bucket sort is stable) |
| In-place | ❌ No |
| Adaptive | ❌ No |
| Comparison Based | ❌ No |

---

# Advantages

- Very fast for uniformly distributed data.
- Can achieve linear average time.
- Easy to parallelize.
- Stable when stable sorting is used inside buckets.

---

# Disadvantages

- Performance depends heavily on data distribution.
- Extra memory required.
- Worst case is O(n²).
- Bucket selection is important.

---

# Applications

- Floating-point numbers.
- Uniformly distributed data.
- Parallel processing.
- Graphics and simulation data.

---

# Radix Sort vs Bucket Sort

| Feature | Radix Sort | Bucket Sort |
|----------|------------|-------------|
| Based On | Digits | Buckets |
| Comparison Based | ❌ No | ❌ No |
| Stable | ✅ Yes | ✅ Usually |
| Best Time | O(d × (n + b)) | O(n + k) |
| Worst Time | O(d × (n + b)) | O(n²) |
| Suitable For | Integers | Uniformly Distributed Data |

---

# Exam Tips (IBPS SO / PSU IT / RBI / SEBI / NIC / GATE)

### Radix Sort

- Digit-by-digit sorting.
- Uses Counting Sort.
- Stable.
- Non-comparison.
- Time = O(d × (n + b)).

### Bucket Sort

- Distributes into buckets.
- Best for uniformly distributed data.
- Average = O(n + k).
- Worst = O(n²).
- Usually uses Insertion Sort within buckets.

---

# Frequently Asked MCQs

### Q1. Which sorting algorithm sorts digit by digit?

> **Answer:** Radix Sort.

---

### Q2. Which sorting algorithm is best for uniformly distributed data?

> **Answer:** Bucket Sort.

---

### Q3. Which sorting algorithm commonly uses Counting Sort?

> **Answer:** Radix Sort.

---

### Q4. Is Bucket Sort comparison-based?

> **Answer:** No.

---

### Q5. Worst-case complexity of Bucket Sort?

> **Answer:** O(n²)

---

### Q6. Average-case complexity of Bucket Sort?

> **Answer:** O(n + k)

---

# Memory Trick

## Radix Sort

```text
Digits

↓

Counting Sort

↓

Repeat

↓

Sorted
```

## Bucket Sort

```text
Create Buckets

↓

Distribute

↓

Sort Buckets

↓

Merge

↓

Sorted
```

## One-Line Revision

> **Radix Sort sorts elements digit by digit using a stable algorithm like Counting Sort, achieving O(d × (n + b)) time. Bucket Sort distributes elements into buckets, sorts each bucket individually, and achieves O(n + k) average time for uniformly distributed data, but O(n²) in the worst case.**