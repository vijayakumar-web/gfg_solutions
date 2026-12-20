## 01. Calculate nPr

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/npr4253/1?source=explore)

### Problem Description

**Task:** Given two integers n and r, find the value of ^nP_r, the number of ways to arrange r elements selected from n distinct elements. The value of ^nP_r is given by: ^nP_r = n! / (n − r)!, where ! denotes the factorial of a number.Examples:Input: n = 5, r = 2

#### Examples

##### Example 1

- **Output:**
```text
120
```
- **Explanation:** 6!/(6-3)! = 6!/3! = 720/6 = 120.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(r)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-20 13:14:11
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
    public long nPr(int n, int r) {
        // code here
      long fact=1;
      for(int i=n;i>n-r;i--)
      {
          fact=fact*i;
      }
      return fact;
    }
}
```

*Generated on: 20/12/2026, 1:14:23 pm*