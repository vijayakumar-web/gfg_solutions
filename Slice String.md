## 01. Slice String

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/slice-the-string--141628/1?selectedLang=java&source=java-programming)

### Problem Description

**Task:** Given a string s, slice it so that the output is a substring containing the entire string s except the first and last characters.Examples:Input: s = "Hello"

#### Examples

##### Example 1

- **Output:**
```text
ell
```
- **Explanation:** The first and last character are ignored.Input: s = "World"Output: orlExplanation: The first and last characters are ignored.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-08 21:12:28
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
     public String sliceString(String s) {
         return s.substring(1, s.length() - 1);
     }
 }
```

*Generated on: 8/12/2026, 9:12:47 pm*