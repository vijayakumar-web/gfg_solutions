## 01. Recursively Sum n Numbers

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/recursively-sum-n-numbers/1?source=explore)

### Problem Description

**Task:** Given a number n, recursively sum the numbers from 1 to n and return the sum.

#### Examples

##### Example 1

- **Input:**
```text
n = 5
```
- **Output:**
```text
15Explanation: Sum from 1 to 5 is 1 + 2 + 3 + 4 + 5 = 15.
```

##### Example 2

- **Input:**
```text
n = 4
```
- **Output:**
```text
10Explanation: Sum from 1 to 4 is 1 + 2 + 3 + 4 = 10.
```

#### Constraints

- **1.** `0 ≤ n ≤ 100`

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-20 13:49:06
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    public int recursiveSum(int n) {
        // code here
        int sum=0;
        for(int i=1;i<=n;i++)
        {
            sum+=i;
        }
        return sum;
    }
}
```

*Generated on: 20/12/2026, 1:54:08 pm*