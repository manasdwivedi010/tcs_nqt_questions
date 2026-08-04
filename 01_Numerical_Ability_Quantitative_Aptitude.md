# 01. Numerical Ability (Quantitative Aptitude) - TCS NQT Question Bank

---

## Topic 1: Number System, Remainders, HCF & LCM

### Q1.1 (Remainders with Modular Arithmetic)
**Question:** What is the remainder when $7^{84}$ is divided by $342$?  
A) $1$  
B) $7$  
C) $49$  
D) $341$  

**Solution:**  
1. Observe $7^3 = 343$.
2. Note that $343 = 342 + 1 \implies 343 \equiv 1 \pmod{342}$.
3. Express $7^{84}$ as $(7^3)^{28} = (343)^{28}$.
4. Therefore, $(343)^{28} \equiv 1^{28} \pmod{342} \equiv 1$.  
**Answer: A) 1**

---

### Q1.2 (HCF and LCM Relation)
**Question:** The HCF of two numbers is $16$ and their product is $3072$. What is their LCM?  
A) $180$  
B) $192$  
C) $210$  
D) $256$  

**Solution:**  
- Formula: $\text{HCF} \times \text{LCM} = \text{Product of Numbers}$
- $16 \times \text{LCM} = 3072 \implies \text{LCM} = \frac{3072}{16} = 192$.  
**Answer: B) 192**

---

### Q1.3 (Divisibility Rules)
**Question:** If the 6-digit number $4x572y$ is divisible by $72$, find the value of $(2x + y)$.  
A) $12$  
B) $14$  
C) $16$  
D) $18$  

**Solution:**  
1. $72 = 8 \times 9$. A number is divisible by $72$ if it is divisible by both $8$ and $9$.
2. **Divisibility by 8:** Last three digits $72y$ must be divisible by $8$.  
   $720 / 8 = 90$, $728 / 8 = 91$. So $y$ can be $0$ or $8$.
3. **Divisibility by 9:** Sum of digits $(4 + x + 5 + 7 + 2 + y) = 18 + x + y$ must be divisible by $9$.
   - If $y = 0$, $18 + x$ is div by $9 \implies x = 0$ or $9$ ($x=9$ as single digit). $2x+y = 18$.
   - If $y = 8$, $18 + x + 8 = 26 + x \implies x = 1$. $2x+y = 2(1)+8 = 10$.
   - Options check: $18$ is present in options.  
**Answer: D) 18**

---

## Topic 2: Progressions (AP, GP, HP)

### Q2.1 (Arithmetic Progression Sum)
**Question:** The 5th term of an AP is $18$ and the 12th term is $46$. Find the sum of the first $20$ terms.  
A) $780$  
B) $800$  
C) $820$  
D) $860$  

**Solution:**  
- $T_n = a + (n-1)d$
- $a + 4d = 18$
- $a + 11d = 46$
- Subtracting equations: $7d = 28 \implies d = 4$.
- Substitute $d=4 \implies a + 16 = 18 \implies a = 2$.
- $S_{20} = \frac{20}{2} [2(2) + (20-1)4] = 10 [4 + 76] = 800$.  
**Answer: B) 800**

---

## Topic 3: Percentages, Profit & Loss, SI & CI

### Q3.1 (Profit and Loss with Discount)
**Question:** A merchant marks his goods $40\%$ above the cost price and gives a discount of $15\%$ on the marked price. Find his net gain percentage.  
A) $19\%$  
B) $20\%$  
C) $22\%$  
D) $25\%$  

**Solution:**  
- Let $\text{Cost Price (CP)} = 100$.
- $\text{Marked Price (MP)} = 140$.
- $\text{Selling Price (SP)} = 140 \times (1 - 0.15) = 140 \times 0.85 = 119$.
- $\text{Gain \%} = 119 - 100 = 19\%$.  
**Answer: A) 19%**

---

### Q3.2 (Compound Interest 2-Year Difference)
**Question:** The difference between CI and SI for 2 years at $10\%$ per annum is ₹$250$. Find the principal sum.  
A) ₹$20,000$  
B) ₹$25,000$  
C) ₹$30,000$  
D) ₹$35,000$  

**Solution:**  
- Formula: $\text{Difference} = P \times \left(\frac{R}{100}\right)^2$
- $250 = P \times \left(\frac{10}{100}\right)^2 \implies 250 = P \times \frac{1}{100} \implies P = 25,000$.  
**Answer: B) ₹25,000**

---

## Topic 4: Ratios, Proportions, Mixtures & Averages

### Q4.1 (Rule of Alligation)
**Question:** In what ratio must a grocer mix tea at ₹$60$/kg with tea at ₹$75$/kg so that the resulting mixture is worth ₹$65$/kg?  
A) $1:2$  
B) $2:1$  
C) $3:2$  
D) $2:3$  

**Solution:**  
- Cheaper ($C$) = $60$, Dearer ($D$) = $75$, Mean ($M$) = $65$.
- Ratio = $(D - M) : (M - C) = (75 - 65) : (65 - 60) = 10 : 5 = 2 : 1$.  
**Answer: B) 2:1**

---

### Q4.2 (Average Replacement)
**Question:** The average weight of $24$ students is $48$ kg. If one student weighing $72$ kg leaves and is replaced by a new student weighing $48$ kg, find the new average.  
A) $46$ kg  
B) $47$ kg  
C) $47.5$ kg  
D) $48$ kg  

**Solution:**  
- Net change in total weight = $48 - 72 = -24$ kg.
- Change in average = $\frac{-24}{24} = -1$ kg.
- New Average = $48 - 1 = 47$ kg.  
**Answer: B) 47 kg**

---

## Topic 5: Time & Work, Pipes & Cisterns

### Q5.1 (Combined Efficiency)
**Question:** A can do a job in $12$ days, B in $18$ days. They work together for $4$ days, then A leaves. How many more days will B take to complete the work alone?  
A) $6$ days  
B) $8$ days  
C) $10$ days  
D) $12$ days  

**Solution:**  
- Total Work = LCM$(12, 18) = 36$ units.
- Efficiency: $A = 3$ units/day, $B = 2$ units/day.
- Work done together in 4 days = $4 \times (3 + 2) = 20$ units.
- Remaining work = $36 - 20 = 16$ units.
- Time taken by B = $\frac{16}{2} = 8$ days.  
**Answer: B) 8 days**

---

## Topic 6: Time, Speed, Distance, Trains & Boats

### Q6.1 (Trains in Opposite Directions)
**Question:** Two trains of lengths $140$ m and $160$ m are moving in opposite directions at $60$ km/h and $48$ km/h respectively. How long will they take to cross each other?  
A) $8$ sec  
B) $10$ sec  
C) $12$ sec  
D) $15$ sec  

**Solution:**  
- Total Distance = $140 + 160 = 300$ m.
- Relative Speed = $60 + 48 = 108$ km/h.
- Convert to m/s: $108 \times \frac{5}{18} = 30$ m/s.
- Time = $\frac{300}{30} = 10$ seconds.  
**Answer: B) 10 sec**

---

## Topic 7: Permutations, Combinations & Probability

### Q7.1 (Letter Arrangement with Vowels Together)
**Question:** In how many ways can the letters of the word **"DETAIL"** be arranged such that the vowels always stay together?  
A) $72$  
B) $144$  
C) $288$  
D) $720$  

**Solution:**  
- Word "DETAIL": Vowels = {E, A, I} (3), Consonants = {D, T, L} (3).
- Treat vowels as 1 single block $\implies$ Total items = $3 \text{ consonants} + 1 \text{ block} = 4$ items.
- Arrange 4 items in $4! = 24$ ways.
- Arrange 3 vowels inside the block in $3! = 6$ ways.
- Total arrangements = $24 \times 6 = 144$.  
**Answer: B) 144**

---

## Topic 8: Elementary Statistics & Data Interpretation

### Q8.1 (Median Calculation)
**Question:** Find the median of the following set of values: $[14, 28, 12, 19, 25, 33, 21, 18]$.  
A) $19.5$  
B) $20$  
C) $21$  
D) $22.5$  

**Solution:**  
- Ascending order: $[12, 14, 18, 19, 21, 25, 28, 33]$.
- $N = 8$ (even).
- Median = Average of 4th and 5th term = $\frac{19 + 21}{2} = 20$.  
**Answer: B) 20**
