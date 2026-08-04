# 07. LeetCode Equivalent Questions for TCS NQT

This document maps official **LeetCode Problems (Problem Numbers & Links)** to their corresponding **TCS NQT previous year coding questions**, categorised by topic and difficulty level.

---

## 📌 LeetCode vs. TCS NQT Difficulty Mapping

- **80% of TCS NQT Coding Questions** correspond to **LeetCode Easy**.
- **20% of TCS NQT Coding Questions** (Advanced Coding Section) correspond to **LeetCode Medium**.
- TCS NQT **never asks LeetCode Hard** questions.

---

## 🗺️ Master LeetCode Problem Mapping Table

| LeetCode # | LeetCode Problem Name | Category | Difficulty | TCS NQT Story / Problem Variant |
|---|---|---|---|---|
| **#283** | [Move Zeroes](https://leetcode.com/problems/move-zeroes/) | Array / Two Pointers | Easy | Move all zero-value packages to end of inventory. |
| **#169** | [Majority Element](https://leetcode.com/problems/majority-element/) | Array / Boyer-Moore | Easy | Find candidate with $> N/2$ votes in election. |
| **#189** | [Rotate Array](https://leetcode.com/problems/rotate-array/) | Array / Manipulation | Medium | Rotate vehicle sensor measurements by $K$ steps. |
| **#121** | [Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) | Array / Greedy | Easy | Maximize profit from daily commodity stock prices. |
| **#1** | [Two Sum](https://leetcode.com/problems/two-sum/) | Array / Hashing | Easy | Find 2 item prices that sum up to a target gift card. |
| **#1365** | [Smaller Than Current Number](https://leetcode.com/problems/how-many-numbers-are-smaller-than-the-current-number/) | Array / Counting | Easy | Compare employee test score rankings. |
| **#844** | [Backspace String Compare](https://leetcode.com/problems/backspace-string-compare/) | String / Stack | Easy | Process text stream with `#` backspace key. |
| **#242** | [Valid Anagram](https://leetcode.com/problems/valid-anagram/) | String / Hashing | Easy | Compare encrypted security key character frequencies. |
| **#125** | [Valid Palindrome](https://leetcode.com/problems/valid-palindrome/) | String / Two Pointers | Easy | Check if alphanumeric code reads same backward. |
| **#3** | [Longest Substring Without Repeating](https://leetcode.com/problems/longest-substring-without-repeating-characters/) | String / Sliding Window | Medium | Find longest unique sub-sequence of data packets. |
| **#13** | [Roman to Integer](https://leetcode.com/problems/roman-to-integer/) | String / Math | Easy | Convert historical serial numbers to integers. |
| **#509** | [Fibonacci Number](https://leetcode.com/problems/fibonacci-number/) | Math / Recursion | Easy | Generate $N$-th growth term in sequence. |
| **#9** | [Palindrome Number](https://leetcode.com/problems/palindrome-number/) | Math / Digits | Easy | Check if integer ticket is palindrome without string conversion. |
| **#202** | [Happy Number](https://leetcode.com/problems/happy-number/) | Math / Hashing | Easy | Digit sum square cycle test for lucky phone numbers. |
| **#231** | [Power of Two](https://leetcode.com/problems/power-of-two/) | Math / Bit Manipulation | Easy | Verify if memory allocation size is a power of 2. |
| **#20** | [Valid Parentheses](https://leetcode.com/problems/valid-parentheses/) | Stack | Easy | Verify balanced brackets `()`, `{}`, `[]` in source code. |
| **#53** | [Maximum Subarray](https://leetcode.com/problems/maximum-subarray/) | Array / DP (Kadane) | Medium | Find contiguous subarray with maximum profit sum. |
| **#322** | [Coin Change](https://leetcode.com/problems/coin-change/) | Dynamic Programming | Medium | Minimum currency notes needed to make change. |
| **#70** | [Climbing Stairs](https://leetcode.com/problems/climbing-stairs/) | Dynamic Programming | Easy | Count ways to reach step $N$ by taking 1 or 2 steps. |

---

## 💻 Sample Code Implementations

### 1. LeetCode #844: Backspace String Compare
```python
def backspaceCompare(s: str, t: str) -> bool:
    def build(st):
        stack = []
        for c in st:
            if c != '#':
                stack.append(c)
            elif stack:
                stack.pop()
        return "".join(stack)
    return build(s) == build(t)
```

### 2. LeetCode #283: Move Zeroes
```cpp
#include <vector>
using namespace std;

void moveZeroes(vector<int>& nums) {
    int lastNonZero = 0;
    for (int i = 0; i < nums.size(); i++) {
        if (nums[i] != 0) {
            swap(nums[lastNonZero++], nums[i]);
        }
    }
}
```

### 3. LeetCode #53: Maximum Subarray (Kadane's Algorithm)
```python
def maxSubArray(nums: list[int]) -> int:
    max_so_far = nums[0]
    curr_max = nums[0]
    for i in range(1, len(nums)):
        curr_max = max(nums[i], curr_max + nums[i])
        max_so_far = max(max_so_far, curr_max)
    return max_so_far
```

---

## 💡 TCS iON Exam Strategy for LeetCode Practitioners

1. **Input Parsing Difference:** LeetCode passes data as function parameters (e.g., `vector<int>& nums`). TCS iON requires reading input manually via standard I/O (e.g., `cin >> n` or `input().split()`).
2. **Whitespace Matching:** Ensure exact output formatting. Extra trailing spaces can break automated test case evaluation.
3. **Partial Test Case Scoring:** TCS awards partial points for passing some test cases. Always submit a working solution even if it is brute-force.
