---
slug: leetcode-3sum-en
title: 'LeetCode Note: Array Day 2, 3SUM'
description: >-
  Three ways to solve 3SUM, from brute force to a hash set to sorted two
  pointers, and how each handles duplicate triplets.
date: '2026-04-15'
tags:
  - LeetCode
  - Arrays
  - Two Pointers
  - Hash Set
published: true
lang: en
translationKey: leetcode-3sum
---

## Problem Breakdown

As usual, let's start with what the problem says:

```
Given an integer array nums, return all the triplets [nums[i], nums[j], nums[k]] such that i != j, i != k, and j != k, and nums[i] + nums[j] + nums[k] == 0.

Notice that the solution set must not contain duplicate triplets.
```

First, let's analyze the input and output:

```
input -> nums: List[int]
output -> res: List[List[int]]
```

This problem is pretty straightforward. It says up front that we get an int array and return an array containing every combination that hits the target. Since I'm solving it in Python, I just use lists for both here!

So what does the problem ask for?

```
such that i != j, i != k, and j != k, and nums[i] + nums[j] + nums[k] == 0

.....

Notice that the solution set must not contain duplicate triplets.
```

From this, we can see that our goal is to find three numbers that add up to 0 and record each triplet. Note that duplicate combinations have to be removed.

Approach:

This problem can also be solved by brute force: nest three loops to find every combination and check them, which gives a time complexity of O(n³).

The space complexity is O(1) (the problem doesn't ask us to count the space for res, and we don't allocate any extra space during execution).

Let's think about how to optimize it:

- HashSet + 2 nested loops

This problem reminds me of 2Sum, which also had a solution using a HashMap and a single loop.

Building on that approach, we need to make a few changes. First, create a set() to hold res (the set is mainly there to remove duplicates).

```python
    res = set()
```

At first, I did consider following the 2Sum solution and using a HashMap to store every nums[i] + nums[j] result, but if we do that:

```python
pair_sum = {}  # key: nums[i]+nums[j], value: list of (i, j)
for i in range(n):
    for j in range(i+1, n):
        s = nums[i] + nums[j]
        pair_sum.setdefault(s, []).append((i, j))
```

For space complexity, we can think of all the pair combinations as C(n, 2), which is n!/2!(n-2)! = n(n-1)/2.

That means we'd need to store n(n-1)/2 combinations, which is O(n²). That blows up.

On top of that, the problem doesn't allow duplicates, so we have to deduplicate; doing it this way would repeatedly store triplets that count as the same combination.

```python
#e.g. duplicated triplets

nums = [-1, 0, 1, 2, -1]

#-> same result

[-1, 0, 1]
[0, -1, 1]
[1, 0, -1]

```

So here we need both sorted and set() to deduplicate:

```python
res = set()
triplet = tuple(sorted([nums[i], nums[j], target]))

res.add(triplet)
```

So we should shift our approach: instead of precomputing all the pairs, fix two numbers and use a HashSet to check on the fly whether the third number exists.

```python
# hashset with tuple sorting
def threeSum(nums):
    res = set()
    n = len(nums)
    
    for i in range(n):
        seen = set()
        for j in range(i+1, n):
            target = -(nums[i] + nums[j])
            if target in seen:
                triplet = tuple(sorted([nums[i], nums[j], target]))
                res.add(triplet)
            seen.add(nums[j])
    
    return [list(t) for t in res]

#e.g.
# nums = [-1, 0, 1, 2, -1]

# i = -1
# seen set()
# seen {0}
# triplet (-1, 0, 1)
# seen {0, 1}
# seen {0, 1, 2}
# triplet (-1, -1, 2)

# i = 0
# seen set()
# seen {1}
# seen {1, 2}
# triplet (-1, 0, 1)

# i = 1
# seen set()
# seen {2}

# i = 2
# seen set()
# [[-1, -1, 2], [-1, 0, 1]]

```

Complexity analysis:

- Time: O(n²), two nested loops
- Space: O(n), since the seen set in each iteration of i holds at most n elements, plus res, which uses a set to deduplicate

- 2 pointers

The idea behind the two-pointer approach is to sort the array first so it's ordered, then fix the first number and close in from both ends to find the numbers whose sum cancels out the value at the outer loop's current index.

Since the array is already sorted, we don't need separate deduplication logic, and we can just make res a list.

```python
nums.sort()
res = []
n = len(nums) # find the length of the list
```

Next, we prune the cases we can skip:

1. The smallest number is already > 0 (the sum can never cancel out)
2. The outer loop's value is the same as the one at the previous index (we'd be looking for the same answer again)
3. While the inner loop is running (left < right), the left pointer's value is the same as the one at the previous index (we'd be looking for the same answer again)
4. While the inner loop is running (left < right), the right pointer's value is the same as the one at the previous index (we'd be looking for the same answer again)

Putting it all together looks like this:

```python
def threeSum(nums):
    nums.sort()
    res = []
    n = len(nums)

    for i in range(n):
        # impossible to get 0 sum if the smallest elment > 0
        if nums[i] > 0:
            break
        # skip the repetitive outer loop index
        if i > 0 and nums[i] == nums[i-1]:
            continue

        left, right = i+1, n-1
        while left < right:
            total = nums[i] + nums[left] + nums[right]
            if total == 0:
                res.append([nums[i], nums[left], nums[right]])
                # skip the repetitive left and right pointer
                while left < right and nums[left] == nums[left+1]:
                    left += 1
                while left < right and nums[right] == nums[right-1]:
                    right -= 1
                left += 1
                right -= 1
            elif total < 0:
                left += 1
            else:
                right -= 1

    return res

```

Complexity analysis:

- Time: O(n log n) (the initial sort) + O(n²) (two pointers) = O(n²)
- Space: O(1) (the sort is in-place, and res doesn't count). Strictly speaking, Python's `list.sort()` uses Timsort, which can take O(n) extra temporary space in the worst case; excluding the sort's own overhead, it is O(1)

We don't need any extra space to hold the values we've seen so far, so excluding the sort's overhead, we've managed to bring the space complexity down to O(1).
