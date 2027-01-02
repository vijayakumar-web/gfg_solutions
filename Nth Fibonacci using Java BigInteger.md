## 01. Nth Fibonacci using Java BigInteger

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/nth-fibonacci-number-using-bigintegers/1?selectedLang=java&source=java-programming)

### Problem Description

**Task:** Given one integer n. Your task is to find nth Fibonacci Number. You have to return value of nth fibonacci number in BigInteger.Examples:Input: n = 50

#### Examples

##### Example 1

- **Output:**
```text
12586269025
```
- **Explanation:** 50th Fibonacci number is 12586269025.

##### Example 2

- **Input:**
```text
n = 6Output: 8Explanation: 6th Fibonacci number is 8.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** Not found
- **Expected Auxiliary Space Complexity:** Not found

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2027-01-02 18:33:41
- **Status:** Correct
- **Marks:** 2

```java
import java.math.BigInteger;

class Solution {
    public static BigInteger fib(int n) {
    BigInteger a=BigInteger.ZERO;
    BigInteger b=BigInteger.ONE;
    if(n==0)
    {
        return a;
    }
    for(int i=2;i<=n;i++)
    {
        BigInteger c = a.add(b);

              a = b;
              b = c;
          }

          return b;
      }
}
```

*Generated on: 2/1/2027, 6:33:57 pm*