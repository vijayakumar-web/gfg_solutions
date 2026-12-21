## 01. Lambda Expression

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/lambda-expression-in-c/1?selectedLang=java&source=java-programming)

### Problem Description

**Task:** You need to use lambda expression to calculate square of a given number n.Examples :Input: n = 5

#### Examples

##### Example 1

- **Output:**
```text
36
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-21 08:25:35
- **Status:** Correct
- **Marks:** 2

```java
import java.util.function.IntUnaryOperator;
class Solution {
    public static int square(int n) {
        // code here
      IntUnaryOperator sq = x -> x * x;
      return sq.applyAsInt(n);
       
    }
}
```

*Generated on: 21/12/2026, 8:25:49 am*