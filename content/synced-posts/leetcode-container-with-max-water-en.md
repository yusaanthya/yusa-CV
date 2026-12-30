---
slug: leetcode-container-with-max-water-en
title: 'LeetCode Note: Array Day 1, Container with Max Water'
description: >-
  From brute force to two pointers on Container with Max Water, with time and
  space complexity for each.
date: '2025-09-08'
tags:
  - LeetCode
  - Arrays
  - Two Pointers
published: true
lang: en
translationKey: leetcode-container-with-max-water
---

Even though this is Day 1, I had actually already worked through a few problems across different topics before this. It just occurred to me today that I should start writing down my solution approaches, so our first problem is Container with Max Water, a medium problem from the array topic. Let's go!

**Problem Breakdown:**

First, let's see what the problem says:

> You are given an integer array height of length n. There are n vertical lines drawn such that the two endpoints of the ith line are (i, 0) and (i, height[i]).

> Find two lines that together with the x-axis form a container, such that the container contains the most water.

> Return *the maximum amount of water a container can store*.

> **Notice** that you may not slant the container.

From this, we can tell that the problem gives us an array of different heights, containing n vertical heights in total. At each height value's x-axis position, a line is drawn from 0 to height[i] along the y-axis.

According to the problem, we need to use any two lines on the axes to form a container that holds water and find the maximum possible capacity.

**Approach:**

For the brute-force solution, the intuitive idea is to use two loops to enumerate every possibility:

```python
max_area = 0
for i in range(len(height)):
    for j in range(i+1, len(height)):
        max_area = max(max_area, (j - i) * min(height[i], height[j]))
return max_area
```

The time complexity of this solution is O(n²), since it runs two nested loops. Each iteration does use max() and min(), but they compare a fixed number of values, so they count as constant O(1) work here, making the overall complexity O(n²) * O(1) = O(n²).

For space complexity, there are no extra data structures, so it is O(1).

This solution is too inefficient, so let's look at what the problem needs and where we might optimize it:

1. First, the container is formed by any two lines, so we can break it down into a left wall, a base, and a right wall. The length of the base is the distance between the two coordinates.
2. We need to find the maximum of base length × water height. Since the base length varies, let's assume for now that we need to find the maximum height.
3. A property of water is that its height is determined by the shorter side.
4. So as we move the lines, if one side is shorter, we know we should move the shorter side to look for taller possibilities.

Putting these points together, we can come up with a two-pointer solution: first set the left and right pointers at both ends (to get the maximum base length), then move the two sides to try to find a greater water height -> in the end, the two pointers meet at the maximum height:

```python
left, right = 0, len(height) - 1
max_area = 0
while left < right:
    max_area = max(max_area, (right - left) * min(height[left], height[right]))
    if height[left] < height[right]:
        left += 1
    else:
        right -= 1
```

With this solution, we cut it down to a single loop, so the time complexity is O(n).

For space complexity, since there are no extra data structures, it is still O(1).

---

*Originally published on [Medium](https://medium.com/@yusaliudesign/leetcode-note-array-day1-container-with-max-water-875186704732).*
