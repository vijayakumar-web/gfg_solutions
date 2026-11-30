## 01. Armstrong Numbers

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/armstrong-numbers2727/1)

### Problem Description

**Task:** Given a positive integer n, determine whether it is an Armstrong number or not.An Armstrong number is a number where, sum of each digit raised to the power digit count, is equal to the original number.Examples:Input: n = 153

#### Examples

##### Example 1

- **Output:**
```text
true
```
- **Explanation:** 1³ + 5³ + 3³ = 153, which is equal to the original number.

##### Example 2

- **Input:**
```text
n = 1634Output: true
```
- **Output:**
```text
false
```
- **Explanation:** 1³ + 0³ + 0³ = 1, which is not equal to 100.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(d), where d is the number of digits in nAuxiliary Space: O(d)
- **Expected Auxiliary Space Complexity:** O(d)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-11-30 10:51:21
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    public boolean armstrongNumber(int n) {
        int sum = 0;
        int digit = 0;
        int org = n;
        int count = 0;
        int temp = n;

        while(temp != 0)
        {
            count++;
            temp = temp / 10;
        }

        while(n != 0)
        {
            digit = n % 10;
            int power = 1;

            for(int i = 1; i <= count; i++)
            {
                power = power * digit;
            }

            sum = sum + power;
            n = n / 10;
        }

        return sum == org;
    }
}
```

*Generated on: 30/11/2026, 10:52:03 am*