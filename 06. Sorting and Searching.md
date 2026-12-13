# Sorting & Searching: Final List (11 problems)

Solving these 11 problems covers all the main variants. Each problem teaches a distinct logic.

| Order | LC # | Problem | Difficulty | Pattern | Real-Life Example |
|---:|---:|---|---|---|---|
| 1 | 912 | [Sort an Array](https://leetcode.com/problems/sort-an-array/) | Medium | Implement merge sort / quick sort / heap sort yourself; know time and space of each | Understanding what happens inside "Sort by price" on a shopping site. |
| 2 | 75 | [Sort Colors](https://leetcode.com/problems/sort-colors/) | Medium | 3-way partition (Dutch National Flag): `low`, `mid`, `high` pointers, one pass, in place | Sorting parcels into three priority bins (low, medium, high) in a single pass. |
| 3 | 215 | [Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/) | Medium | Quickselect (partition, recurse on one side only), average O(n); min-heap of size k as the alternative | Finding the 10th highest score in a huge leaderboard without sorting everyone. |
| 4 | 148 | [Sort List](https://leetcode.com/problems/sort-list/) | Medium | Merge sort on a linked list: find middle (slow/fast), split, merge two sorted lists | Sorting a train of linked coaches where you can only move along one coach at a time (sequential access). |
| 5 | 56 | [Merge Intervals](https://leetcode.com/problems/merge-intervals/) | Medium | Sort by start, then sweep and merge overlapping intervals | Merging overlapping meetings in a calendar into continuous busy blocks. |
| 6 | 179 | [Largest Number](https://leetcode.com/problems/largest-number/) | Medium | Custom comparator: `a+b` vs `b+a` as strings | Arranging numbered tiles in a row to form the biggest possible number. |
| 7 | 347 | [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/) | Medium | Bucket sort by frequency (non-comparison, O(n)) | Finding the top K most searched words of the day from search logs. |
| 8 | 315 | [Count of Smaller Numbers After Self](https://leetcode.com/problems/count-of-smaller-numbers-after-self/) | Hard | Merge sort with index tracking; count while merging (inversion count idea) | Counting, for each customer, how many later customers placed cheaper orders. |
| 9 | 240 | [Search a 2D Matrix II](https://leetcode.com/problems/search-a-2d-matrix-ii/) | Medium | Staircase search from top-right: go left if too big, down if too small, O(m+n) | Finding a product in a price chart where rows and columns are both sorted. |
| 10 | 378 | [Kth Smallest Element in a Sorted Matrix](https://leetcode.com/problems/kth-smallest-element-in-a-sorted-matrix/) | Medium | Binary search on value range + count elements `<= mid` row by row (heap k-way merge as alternative) | Finding the k-th cheapest item across several sorted price lists. |
| 11 | 23 | [Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/) | Hard | k-way merge with a min-heap of size k: pop smallest, push next from the same list | Merging sorted log files from k servers into one timeline. |
