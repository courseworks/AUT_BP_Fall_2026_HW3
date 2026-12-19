<h1 align="center">AUT_BP_2026_Fall Homework 3</h1>

  

<p align="center"><strong>Deadline: 12 Dey 1405 (January 2, 2027) - Saturday - 23:59 (Iran Time)</strong></p>

  

---

  

## Instructions

  

- **Submission Method:** Submit your `.c` source files via your account at [courses.aut.ac.ir](https://courses.aut.ac.ir/).

- **File Naming Convention:** Zip everything and for naming, use this template. `StudentNumber_HW3.zip`

- **Plagiarism Notice:** All submissions must be your own work. Plagiarism will result in disciplinary action.

  

---

  

## Table of Contents

- [1. Array Processing](#1-array-processing)

- [2. Maximum Subarray Sum](#2-maximum-subarray-sum)

- [3. Array Partitioning](#3-array-partitioning)

- [4. Merge Overlapping Intervals](#4-merge-overlapping-intervals)

- [5. Rotate a Subarray](#5-rotate-a-subarray)

- [6. Trapping Rain Water](#6-trapping-rain-water)


## 1. Array Processing
### Description

Write a C program that receives an array of `n` integers and performs the following operations:

**Part 1: Sorting**
Sort the elements of the array in **ascending order** and print the sorted array.

**Part 2: Removing Duplicates**
After sorting, remove all duplicate elements so that each distinct number appears exactly once.
Print the resulting array and the number of unique elements.

**Part 3: Longest Increasing Streak**
Using the **original unsorted array**, find the longest contiguous sequence of elements in which each element is strictly greater than the previous one.

**Your program must print:**
- The length of the longest increasing streak.
- The starting index of the streak (zero-based).
- The elements belonging to the streak.
### Input Format

- The first line contains a positive integer `n`, representing the number of elements.
- The second line contains `n` space-separated integers.

### Output Format

Print the following:

1. The sorted array.
2. The array after removing duplicates.
3. The number of unique elements.
4. The length of the longest increasing streak.
5. The starting index of the streak.
6. The elements of the longest increasing streak.
### Example input/output

**Input** 

```
9
3 5 7 2 4 6 8 1 2
```

**Output**
```
Sorted array: 1 2 2 3 4 5 6 7 8
Unique elements: 1 2 3 4 5 6 7 8
Unique count: 8
Longest increasing streak: 4
Starting index: 3
Streak elements: 2 4 6 8
```


## 2. Maximum Subarray Sum
### Description
Given an array of integers, a **subarray** is a contiguous sequence of elements from the original array.
For example, consider the following array:

`[2, -3, 4, -1, 5, -2]`

Some possible subarrays are:
- `[2, -3, 4]`
- `[4, -1, 5]`
- `[-1, 5, -2]`

Your program must print:
1. The maximum subarray sum.
2. The starting index of the subarray.
3. The ending index of the subarray.
4. The elements of the subarray.

### Input Format
- The first line contains a positive integer `n`, representing the number of elements.
- The second line contains `n` space-separated integers.

### Output Format
Print the maximum sum, starting index, ending index, and elements of the selected subarray.
### Example Input/Output

**Input**

```
8
-2 1 -3 4 -1 2 1 -5
```

 **Output**

```
Maximum sum: 6
Starting index: 3
Ending index: 6
Subarray: 4 -1 2 1
```

### **Bonus:** 
Find the maximum subarray sum by traversing the array only once, without using nested loops.

### Constraints
- The selected subarray must contain at least one element.

## 3. Array Partitioning

## Description

Array partitioning is the process of rearranging the elements of an array into groups based on a given condition.

Write a C program that receives an array of `n` integers and a **pivot value** `p`. Your task is to rearrange the array into three groups:

1. **Smaller elements:** All elements strictly smaller than `p` must appear at the beginning.
2. **Equal elements:** All elements equal to `p` must appear after the smaller elements.
3. **Greater elements:** All elements strictly greater than `p` must appear at the end.

The relative order of elements within each group does not matter, and the resulting array does not need to be sorted.

Your program must also print the number of elements in each group.

### Function Requirement

You must implement the following function:

```c
void partition(int arr[], int n, int pivot);
```

The function must rearrange the elements of the original array **in place**, without creating another array.

The `main()` function should read the input, call `partition()`, and print the resulting array and group counts.

### Input Format

- The first line contains a positive integer `n`, representing the number of elements.
- The second line contains `n` space-separated integers.
- The third line contains an integer `p`, representing the pivot value.

### Output Format

Print the partitioned array followed by the number of elements smaller than, equal to, and greater than the pivot.

Since the relative order within each group does not matter, multiple partitioned arrays may be correct.
### Example Input/Output

**Input**

```
8
5 2 8 3 5 1 9 4
5
```

**Output**

```
Partitioned array: 1 2 3 4 5 5 9 8
Smaller: 4
Equal: 2
Greater: 2
```



## 4. Merge Overlapping Intervals

## Description

An **interval** is a range of numbers represented by two integers: a starting point and an ending point.

For example, the interval `[2, 6]` represents all numbers between 2 and 6, including both endpoints.

Two intervals overlap if they share at least one point. Overlapping intervals can be combined into a single interval covering both ranges.

For example:

- `[1, 4]` and `[3, 7]` merge into `[1, 7]`.
- `[2, 5]` and `[5, 9]` merge into `[2, 9]`.
- `[1, 3]` and `[5, 7]` do not overlap.

Write a C program that receives `n` intervals and **merges all overlapping intervals**, producing a collection of non-overlapping intervals sorted by their starting points.

Your program must use **two one-dimensional arrays**: one to store the starting points and another to store the ending points.

### Function Requirement

You must implement the following function:

```c
int mergeIntervals(int start[], int end[], int n);
```

The function must:

1. Sort the intervals in ascending order of their starting points.
2. Merge intervals that overlap or share an endpoint.
3. Store the resulting intervals in the original `start[]` and `end[]` arrays.
4. Return the number of intervals remaining after merging.

The `main()` function must read the intervals, call `mergeIntervals()`, and print the resulting intervals.

### Input Format

- The first line contains a positive integer `n`, representing the number of intervals.
- Each of the following `n` lines contains two space-separated integers, representing the starting and ending points of an interval.

### Output Format

- Print the number of merged intervals on the first line.
- Then print each resulting interval on a separate line, with its starting and ending points separated by a space.
- The resulting intervals must be sorted by their starting points.
## Example Input/Output

**Input**

```
4
1 3
2 6
8 10
9 12
```

**Output**

```
2
1 6
8 12
```


## 5. Rotate a Subarray
## Description

Array rotation is the process of shifting elements to new positions while preserving their relative order in a circular manner.

In this problem, you must rotate **only a specific portion of an array**, leaving all elements outside that portion unchanged.

Write a C program that receives an array of `n` integers, two indices `l` and `r`, and a nonnegative integer `k`.

Your task is to **rotate the subarray from index** `l` **to index** `r` **(inclusive) by** `k` **positions to the right**.

During a right rotation, each element moves one position to the right, and the last element of the selected subarray moves to its first position.

For example, consider the array:

`[1, 2, 3, 4, 5, 6, 7, 8]`

If `l = 2`, `r = 6`, and `k = 2`, the selected subarray is:

`[3, 4, 5, 6, 7]`

After rotating it two positions to the right:

`[6, 7, 3, 4, 5]`

The final array becomes:

`[1, 2, 6, 7, 3, 4, 5, 8]`

### Function Requirement

You must implement the following function:

```c
void rotateSubarray(int arr[], int n, int l, int r, int k);
```

The function must:

1. Rotate only the elements between indices `l` and `r`, inclusive.
2. Perform exactly the same transformation as `k` successive one-position right rotations.
3. Leave all elements outside the specified range unchanged.
4. Modify the original array directly, without returning a new array.

The `main()` function must read the input, call `rotateSubarray()`, and print the resulting array.

### Input Format

- The first line contains a positive integer `n`, representing the number of elements.
- The second line contains `n` space-separated integers.
- The third line contains three space-separated integers `l`, `r`, and `k`.

All indices are **zero-based**.
### Output Format

Print the resulting array on a single line, with elements separated by a single space.
## Example Input/Output

```
8
1 2 3 4 5 6 7 8
2 6 2
```

Output:

```
1 2 6 7 3 4 5 8
```

### Hint

Rotating a subarray by its own length leaves it unchanged.

Think about how the **modulo operator (`%`)** can help reduce the number of rotations when `k` is larger than the subarray length.

Also, consider whether reversing different portions of an array could help perform the rotation without requiring extra storage.

## 6. Trapping Rain Water

### Description

Imagine a landscape consisting of vertical walls of different heights. After rainfall, water may become trapped between these walls.

You are given an array of `n` non-negative integers, where each element represents the height of a wall. Each wall has a width of **one unit**, and there is no space between adjacent walls.

Water can accumulate in the spaces between taller walls, but it cannot remain trapped if it can flow off either end of the landscape.

Write a C program that calculates the **total amount of rainwater trapped** between the walls.

For example, consider the following array:

`[3, 0, 2, 0, 4]`

The walls can trap a total of **7 units of water**.

### Function Requirement

You must implement the following function:

```c
int trapRainWater(const int heights[], int n);
```

The function must:

1. Receive the array containing the heights of the walls.
2. Calculate the total amount of trapped rainwater.
3. Return the total amount as an integer.
4. Leave the original array unchanged.

The `main()` function must read the input, call `trapRainWater()`, and display the result.

### Input Format

- The first line contains a positive integer `n`, representing the number of walls.
- The second line contains `n` space-separated non-negative integers representing the heights of the walls.


### Output Format

Print the total amount of trapped water as follows:

```text
Trapped water: X
```

Replace `X` with the calculated amount.

### Example Input/Output

**Example 1**

Input:

```text
5
3 0 2 0 4
```

Output:

```text
Trapped water: 7
```

### Hint

The amount of water that can be trapped at a particular position depends on the heights of the walls surrounding it.

Consider how the tallest wall to the left and the tallest wall to the right of a position affect the water level at that position.

You may find it useful to calculate the amount of water at each position separately and then add the results.

![Trapping Rain Water](images/Read_me_image.png)
