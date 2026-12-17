## 01. Substring

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/substring/1?selectedLang=java&source=java-programming)

### Problem Description

**Task:** Given a string s and two integers l and r. Print the characters in the range l to r (both inclusive) of the string.Note: Assume zero based indexing.Examples:Input: s = "geeksforgeeks", l = 0 , r = 4

#### Examples

##### Example 1

- **Output:**
```text
"geeks"
```
- **Explanation:** Starting from index 0 ('g') to index 4 ('s').

##### Example 2

- **Input:**
```text
s = "geeks", l = 2 , r = 4
```
- **Output:**
```text
"eks"
```
- **Explanation:** Starting from index 2 ('e') to index 4 ('s').

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-17 23:04:06
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    String substring(String s, int l, int r) {
       return s.substring(l, r + 1);
           }
}
```

*Generated on: 17/12/2026, 11:04:19 pm*