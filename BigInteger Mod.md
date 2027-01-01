## 01. BigInteger Mod

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/biginteger-mod/1?selectedLang=java&source=java-programming)

### Problem Description

**Task:** Given two BigIntegers a and b. You have to find the remainder when a divides b.Examples:Input: a = 3, b = 4

#### Examples

##### Example 1

- **Output:**
```text
2
```
- **Explanation:** 2 is the remainder when a divides b.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2027-01-01 19:15:41
- **Status:** Correct
- **Marks:** 2

```java
import java.math.BigInteger;

class MathematicalOperation {
    static BigInteger mod(BigInteger a, BigInteger b) {
        // Code here
        return b.remainder(a);
}
}
```

*Generated on: 1/1/2027, 7:15:51 pm*