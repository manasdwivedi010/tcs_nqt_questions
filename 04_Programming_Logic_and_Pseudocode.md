# 04. Programming Logic & Pseudocode - TCS NQT Question Bank

---

## Topic 1: Recursion & Static Variable Scope

### Q1.1 (Static Variable Output Tracing)
**Question:** What will be the output of the following C code?
```c
#include <stdio.h>

int fun(int n) {
    static int x = 0;
    if (n <= 0) return 0;
    x++;
    return fun(n - 1) + x;
}

int main() {
    printf("%d", fun(5));
    return 0;
}
```
A) 15  
B) 25  
C) 5  
D) 10  

**Solution:**  
1. `x` is declared `static`, meaning it retains its value across recursive calls.
2. Calls made:
   - `fun(5)`: `x` becomes 1
   - `fun(4)`: `x` becomes 2
   - `fun(3)`: `x` becomes 3
   - `fun(2)`: `x` becomes 4
   - `fun(1)`: `x` becomes 5
   - `fun(0)` returns 0.
3. Unwinding stack:
   - `fun(1)` returns `0 + x` (where $x=5$) $\implies 5$.
   - `fun(2)` returns `5 + x` (where $x=5$) $\implies 10$.
   - `fun(3)` returns `10 + 5 = 15`.
   - `fun(4)` returns `15 + 5 = 20`.
   - `fun(5)` returns `20 + 5 = 25`.  
**Answer: B) 25**

---

## Topic 2: Bitwise Operators & Precedence

### Q2.1 (XOR Bitwise Operation)
**Question:** What is the output of `a ^ b` if `a = 12` and `b = 10`?  
A) 6  
B) 2  
C) 14  
D) 22  

**Solution:**  
- Binary representation:  
  `12` = `1100`  
  `10` = `1010`  
- Bitwise XOR (`^`):  
  `1100 ^ 1010 = 0110` (Decimal value = $6$).  
**Answer: A) 6**

---

### Q2.2 (Shift Operators)
**Question:** What is the result of `x << 3` if `x = 5`?  
A) 15  
B) 20  
C) 40  
D) 80  

**Solution:**  
- Formula for left shift: $x \ll n = x \times 2^n$.
- $5 \times 2^3 = 5 \times 8 = 40$.  
**Answer: C) 40**

---

## Topic 3: Pointers & Memory Address Arithmetic

### Q3.1 (Array Pointer Arithmetic)
**Question:** What is the output of the following C program?
```c
#include <stdio.h>

int main() {
    int arr[] = {10, 20, 30, 40, 50};
    int *ptr = arr;
    printf("%d", *(ptr + 3) - *(ptr + 1));
    return 0;
}
```
A) 10  
B) 20  
C) 30  
D) 40  

**Solution:**  
- `ptr` points to `arr[0]` ($10$).
- `*(ptr + 3)` accesses `arr[3]` ($40$).
- `*(ptr + 1)` accesses `arr[1]` ($20$).
- `40 - 20 = 20`.  
**Answer: B) 20**

---

## Topic 4: Data Structures & Complexity

### Q4.1 (Stack Postfix Evaluation)
**Question:** Which data structure is used for evaluating postfix arithmetic expressions?  
A) Queue  
B) Stack  
C) Tree  
D) Hash Table  

**Solution:**  
- Postfix evaluation (Reverse Polish Notation) uses a **Stack** to push operands and pop them when an operator is encountered.  
**Answer: B) Stack**

---

### Q4.2 (Time Complexity of Binary Search)
**Question:** What is the best-case and worst-case time complexity of Binary Search on a sorted array of size $N$?  
A) $O(1)$ and $O(N)$  
B) $O(1)$ and $O(\log N)$  
C) $O(\log N)$ and $O(N)$  
D) $O(N)$ and $O(N \log N)$  

**Solution:**  
- Best case: Element found at mid index on 1st step $\implies O(1)$.
- Worst case: Repeatedly halving search space $\implies O(\log_2 N)$.  
**Answer: B) O(1) and O(log N)**
