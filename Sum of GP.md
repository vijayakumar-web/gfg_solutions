## 01. Sum of GP

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/sum-of-gp2120/1?source=explore)

### Problem Description

**Task:** Given n, a and r as the number of terms, first term and common ratio respectively of a Geometric Progression series. Find the sum of the series up to nth term.
The Geometric Progression series looks like :- a, ar, ar^2, ar^3, ar^4, .....

#### Examples

##### Example 1

- **Input:**
```text
n = 3, a = 3, r = 2
```
- **Output:**
```text
21
```
- **Explanation:** Series upto 3rd term is 3 6 12, so sum will be 21.

##### Example 2

- **Input:**
```text
n = 3, a = 1, r = 2
```
- **Output:**
```text
7
```
- **Explanation:** Series upto 3rd term is 1 2 4, so sum will be 7.

#### Constraints

- **1.** `1 ≤ n, a, r ≤ 9`

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-17 23:54:48
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
    public int sumOfGP(int n, int a, int r) {
        // code here
        // class Solution {
        //     public int sumOfGP(int n, int a, int r) {

                int sum = 0;

                for (int i = 1; i <= n; i++) {
                    sum = sum + a;
                    a = a * r;
                }

                return sum;
    }
}
```

*Generated on: 17/12/2026, 11:55:00 pm*