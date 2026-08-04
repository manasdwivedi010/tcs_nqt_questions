# 05. Hands-on Coding Questions - TCS NQT Question Bank

---

## 1. Backspace String Comparison (`#` Symbol Simulation)
**Difficulty:** Foundation  

### Problem Description:
Given a string containing lowercase letters and `#` characters, where `#` represents pressing a backspace key, generate the final resulting string after applying all backspaces.

### Sample Inputs & Outputs:
- **Input:** `ab#c` $\rightarrow$ **Output:** `ac`
- **Input:** `a##c` $\rightarrow$ **Output:** `c`

---

### Python Solution:
```python
def process_backspace(s: str) -> str:
    stack = []
    for char in s:
        if char == '#':
            if stack:
                stack.pop()
        else:
            stack.append(char)
    return "".join(stack)

if __name__ == "__main__":
    import sys
    input_str = sys.stdin.read().strip()
    print(process_backspace(input_str))
```

---

### C++ Solution:
```cpp
#include <iostream>
#include <string>
using namespace std;

string processBackspace(const string &s) {
    string res = "";
    for (char ch : s) {
        if (ch == '#') {
            if (!res.empty()) {
                res.pop_back();
            }
        } else {
            res.push_back(ch);
        }
    }
    return res;
}

int main() {
    string s;
    if (cin >> s) {
        cout << processBackspace(s) << endl;
    }
    return 0;
}
```

---

## 2. Count Sundays in a Given Month
**Difficulty:** Foundation  

### Problem Description:
Given the starting day of a month (`mon`, `tue`, `wed`, `thu`, `fri`, `sat`, `sun`) and total number of days in the month `N`, count how many Sundays fall in that month.

### Sample Input:
```
mon
30
```
### Sample Output:
```
4
```

---

### Python Solution:
```python
def count_sundays(start_day: str, n_days: int) -> int:
    days_map = {"mon": 0, "tue": 1, "wed": 2, "thu": 3, "fri": 4, "sat": 5, "sun": 6}
    start_idx = days_map[start_day.lower()]
    
    sundays = 0
    for day in range(1, n_days + 1):
        if (start_idx + (day - 1)) % 7 == 6:
            sundays += 1
    return sundays

if __name__ == "__main__":
    start = input().strip()
    days = int(input().strip())
    print(count_sundays(start, days))
```

---

## 3. Move All Zeroes to End of Array
**Difficulty:** Foundation / Advanced  

### Problem Description:
Given an array of integers, shift all `0`s to the rightmost positions in-place while keeping non-zero elements in their original order. Time complexity must be $O(N)$.

### Sample Input:
```
8
4 5 0 1 9 0 5 0
```
### Sample Output:
```
4 5 1 9 5 0 0 0
```

---

### C++ Solution:
```cpp
#include <iostream>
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

int main() {
    int n;
    if (!(cin >> n)) return 0;
    vector<int> arr(n);
    for (int i = 0; i < n; i++) cin >> arr[i];
    
    moveZeroes(arr);
    
    for (int i = 0; i < n; i++) {
        cout << arr[i] << (i == n - 1 ? "" : " ");
    }
    cout << endl;
    return 0;
}
```

---

## 4. Maximum Subarray Sum (Kadane's Algorithm)
**Difficulty:** Advanced Coding  

### Problem Description:
Given an integer array `nums`, find the contiguous subarray (containing at least one number) which has the largest sum and return its sum.

### Sample Input:
```
9
-2 1 -3 4 -1 2 1 -5 4
```
### Sample Output:
```
6
```

---

### Java Solution:
```java
import java.util.Scanner;

public class Main {
    public static int maxSubArray(int[] nums) {
        int maxSoFar = nums[0];
        int currMax = nums[0];
        
        for (int i = 1; i < nums.length; i++) {
            currMax = Math.max(nums[i], currMax + nums[i]);
            maxSoFar = Math.max(maxSoFar, currMax);
        }
        return maxSoFar;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        if (sc.hasNextInt()) {
            int n = sc.nextInt();
            int[] arr = new int[n];
            for (int i = 0; i < n; i++) {
                arr[i] = sc.nextInt();
            }
            System.out.println(maxSubArray(arr));
        }
    }
}
```

---

## 5. Longest Substring Without Repeating Characters
**Difficulty:** Advanced Coding  

### Problem Description:
Given a string `s`, find the length of the longest substring without repeating characters.

### Sample Input:
`abcabcbb`  
### Sample Output:
`3` (Substring: `abc`)

---

### Python Solution:
```python
def length_of_longest_substring(s: str) -> int:
    char_map = {}
    left = 0
    max_len = 0
    
    for right in range(len(s)):
        if s[right] in char_map and char_map[s[right]] >= left:
            left = char_map[s[right]] + 1
        char_map[s[right]] = right
        max_len = max(max_len, right - left + 1)
        
    return max_len

if __name__ == "__main__":
    s = input().strip()
    print(length_of_longest_substring(s))
```
