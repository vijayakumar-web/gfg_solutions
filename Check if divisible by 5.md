## 01. Check if divisible by 5

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/check-if-divisible-by-52730/1)

### Problem Description

**Task:** Given a number n in the form of string, check if the number is divisible by 5.

#### Examples

##### Example 1

- **Input:**
```text
n = "5"
```
- **Output:**
```text
trueExplanation: 5 is divisible by 5.
```

##### Example 2

- **Input:**
```text
n = "121"
```
- **Output:**
```text
false
```
- **Explanation:** 121 is not divisible by 5.

#### Constraints

- **1.** `1 ≤ n ≤ 10⁵`

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-02 10:11:33
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
     public boolean divisibleBy5(String n) {

         char digit = n.charAt(n.length()-1);

         if(digit == '0' || digit == '5')
         {
             return true;
         }
         return false;
     }
//  }
}
```

*Generated on: 2/12/2026, 10:11:47 am*