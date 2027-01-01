## 01. BigInteger Multiply

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/biginteger-multiply/1?selectedLang=java&source=java-programming)

### Problem Description

**Task:** Given two BigIntegers a and b. You have to multiply a and b.Examples:Input: a = 3, b = 4

#### Examples

##### Example 1

- **Output:**
```text
16
```
- **Explanation:** Multiplication of a and b is 16.Constraints:1 <= a, b <= 10³⁰

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** Not found
- **Expected Auxiliary Space Complexity:** Not found

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2027-01-01 19:12:38
- **Status:** Correct
- **Marks:** 2

```java
import java.math.BigInteger;

class Solution {
    static BigInteger mul(BigInteger a, BigInteger b) {
        // code here
        return a.multiply(b);
    }
}
```

*Generated on: 1/1/2027, 7:12:48 pm*