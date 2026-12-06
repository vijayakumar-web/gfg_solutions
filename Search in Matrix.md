## 01. Search in Matrix

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/search-in-a-matrix--021840/1?source=explore)

### Problem Description

**Task:** Given a 2D integer array mat[][] and a number x, find whether element x is present in the matrix or not.Examples:Input: mat[][] = [[6, 23, 21], [4, 45, 32], [69, 11, 87]], x = 32

#### Examples

##### Example 1

- **Output:**
```text
true
```
- **Explanation:** 32 is present in the matrix.

##### Example 2

- **Input:**
```text
mat[][] = [[14, 34, 23, 95, 43, 28]], x = 55Output: false
```
- **Explanation:** 101 is present in the matrix.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n * m)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-06 14:08:12
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
    public boolean searchMatrix(int[][] mat, int x) {
        // code here
        for(int i=0;i<mat.length;i++)
        {
            for(int j=0;j<mat[i].length;j++)
            {
                if((mat[i][j]==x))
                {
                    return true;
                }
            }
        }
        return false;
    }
}
```

*Generated on: 6/12/2026, 2:08:26 pm*