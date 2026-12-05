# Two Pointer Pattern: 9 Problems (Easy → Medium → Hard)

Solving these 9 problems covers all the main Two Pointer variants. Each problem teaches a distinct logic.

| # | LC | Problem | Difficulty | Variant (Detailed) | Status |
|---|---|---|---|---|---|
| 1 | [26](https://leetcode.com/problems/remove-duplicates-from-sorted-array/) | Remove Duplicates from Sorted Array | Easy | **Slow/fast (read-write):** Both pointers move in the same direction. `fast` reads every element. `slow` marks the position for the next unique element. Whenever a new unique value is found, do `slow++` and write it there (in-place overwrite). | ⬜ |
| 2 | [283](https://leetcode.com/problems/move-zeroes/) | Move Zeroes | Easy | **Slow/fast (partition):** Same idea as #1. `fast` finds a non-zero element and swaps it into `slow`'s position. The relative order of non-zero elements is preserved and zeroes end up at the back. | ⬜ |
| 3 | [88](https://leetcode.com/problems/merge-sorted-array/) | Merge Sorted Array | Easy | **Two arrays, back to front:** One pointer on each sorted array, plus a third pointer for writing. Place the larger element at the end first and move backwards, so unprocessed elements are never overwritten. | ⬜ |
| 4 | [167](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/) | Two Sum II - Input Array Is Sorted | Medium | **Opposite ends (converge):** `left` at the start, `right` at the end. If `sum` is too large, do `right--`; if too small, do `left++`. This works because the array is sorted. | ⬜ |
| 5 | [11](https://leetcode.com/problems/container-with-most-water/) | Container With Most Water | Medium | **Opposite ends + greedy:** area = `width × min(height)`. Width is already at its maximum, so move only the pointer at the **shorter height**. Moving the taller one can never increase the area. | ⬜ |
| 6 | [75](https://leetcode.com/problems/sort-colors/) | Sort Colors | Medium | **Three pointers (Dutch National Flag):** `low` (boundary of 0s), `mid` (current element), `high` (boundary of 2s). If `mid==0`, swap with `low` and do `low++`, `mid++`. If `mid==2`, swap with `high` and do only `high--` (the swapped-in element hasn't been checked yet). | ⬜ |
| 7 | [15](https://leetcode.com/problems/3sum/) | 3Sum | Medium | **Fix one element + two pointers:** Sort the array. Fix index `i`, then run opposite-ends pointers like #4 on the remaining part (target = `-nums[i]`). To avoid duplicates, skip repeated values for `i`, `left` and `right`. | ⬜ |
| 8 | [142](https://leetcode.com/problems/linked-list-cycle-ii/) | Linked List Cycle II | Medium | **Floyd's fast/slow:** `slow` moves 1 step, `fast` moves 2 steps. If they meet, a cycle exists. Then reset one pointer to `head` and move both 1 step at a time. The node where they meet again is the start of the cycle. | ⬜ |
| 9 | [42](https://leetcode.com/problems/trapping-rain-water/) | Trapping Rain Water | Hard | **Opposite ends + `leftMax`/`rightMax`:** The side with the smaller `max` determines its own water level (the other side is guaranteed to be at least as tall). Process that side and move its pointer inward. `water += max - height[i]`. | ⬜ |

## Self-Test (new problems: you should recognize the variant)

| LC | Problem | Which variant it matches |
|---|---|---|
| [125](https://leetcode.com/problems/valid-palindrome/) | Valid Palindrome | Like #4 (opposite ends) |
| [680](https://leetcode.com/problems/valid-palindrome-ii/) | Valid Palindrome II | Like #4, plus one allowed skip |
| [16](https://leetcode.com/problems/3sum-closest/) | 3Sum Closest | Like #7 |
| [18](https://leetcode.com/problems/4sum/) | 4Sum | Extension of #7 |
| [392](https://leetcode.com/problems/is-subsequence/) | Is Subsequence | Like #3 (two sequences) |
| [876](https://leetcode.com/problems/middle-of-the-linked-list/) | Middle of the Linked List | The slow/fast part of #8 |
