## 01. Diagonal Sum in Matrix

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/diagonal-sum0158/1?source=explore)

### Problem Description

**Task:** Given a square matrix mat[][]. Your task is to calculate the sum of its diagonals.Note : When matrix size is odd, there is center value which is counted twice in the diagonal sum.Examples:Input: mat[][] = [[1, 0, 1], [0, 1, 0], [1, 0, 1]]Output: 6

#### Examples

##### Example 1

- **Input:**
```text
mat[][] = [[1, 2], [3, 4]] Output: 10
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-11 11:27:23
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
     public int diagonalSum(int[][] mat) {
         int sum = 0;
         int n = mat.length;

         for(int i = 0; i < n; i++)
         {
             sum = sum + mat[i][i];
             sum = sum + mat[i][n-1-i];
         }

         return sum;
     }
 }
```

*Generated on: 11/12/2026, 11:27:35 am*