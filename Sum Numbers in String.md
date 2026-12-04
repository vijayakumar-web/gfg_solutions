## 01. Sum Numbers in String

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/sum-of-numbers-in-string-1587115621/1)

### Problem Description

**Task:** Given a string s containing alphanumeric characters. You have to calculate the sum of all the numbers present in the string.Examples:Input: s = "1abc23"

#### Examples

##### Example 1

- **Output:**
```text
24
```
- **Explanation:** 1 and 23 are numbers in the string which is added to get the sum as 24.

##### Example 2

- **Input:**
```text
s = "geeks4geeks"
```
- **Output:**
```text
4
```
- **Explanation:** 4 is the only number, so the sum is 4.Constraints:1 ≤ |s|≤ 10⁵The sum of Numbers ≤ 10⁵

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-04 08:40:40
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    public static int findSum(String s) {
        // public class Basestr {
        //     public static void main(String[] args) {

                // String s = "12abc34xyz5";

                int num = 0;
                int sum = 0;

                for (int i = 0; i < s.length(); i++) {

                    char ch = s.charAt(i);

                    if (Character.isDigit(ch)) {
                        num = num * 10 + (ch - '0');
                    } 
                    else {
                        sum = sum + num;
                        num = 0;
                    }
                }

                sum = sum + num;
                return sum;
            }
        }
```

*Generated on: 4/12/2026, 8:40:59 am*