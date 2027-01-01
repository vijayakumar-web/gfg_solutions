## 01. Check for Subsequence

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/given-two-strings-find-if-first-string-is-a-subsequence-of-second/1?source=dsa-step-by-step-learning)

### Problem Description

**Task:** Given two strings s1 and s2. Check that s1 is a subsequence of s2 or not. Note: A subsequence is a sequence that can be derived from another sequence by deleting some elements without changing the order of the remaining elements.Examples:Input: s1 = "AXY", s2 = "YADXCP"

#### Examples

##### Example 1

- **Output:**
```text
true
```
- **Explanation:** If we combine the bold character of "geeksforgeeks", it equals to s1. So s1 is a subsequence of s2.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2027-01-01 19:07:02
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
     public boolean isSubSeq(String s1, String s2) {

         char[] s = s1.toCharArray();
         char[] t = s2.toCharArray();

         int i = 0;

         for (int j = 0; j < t.length; j++) {

             if (i < s.length && s[i] == t[j]) {
                 i++;
             }
         }

         return i == s.length;
     }
 }
```

*Generated on: 1/1/2027, 7:07:12 pm*