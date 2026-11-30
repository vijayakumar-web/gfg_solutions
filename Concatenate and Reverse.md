## 01. Concatenate and Reverse

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/java-strings-set-15112/1?selectedLang=java)

### Problem Description

**Task:** Given two strings s1 and s2 as input, concatenate two strings and then reverse the joined string.

#### Examples

##### Example 1

- **Input:**
```text
s1 = "Geeks" , s2 = "forGeeks"
```
- **Output:**
```text
"skeeGrofskeeG"
```
- **Explanation:** Concatenating s1 and s2 to get "GeeksforGeeks" then reversing it to "skeeGrofskeeG".

##### Example 2

- **Input:**
```text
s1 = "Practice" , s2 = "Geeks"
```
- **Output:**
```text
"skeeGecitcarP"
```
- **Explanation:** Concatenating s1 and s2 to get "PracticeGeeks" then reversing it to"skeeGecitcarP".

#### Constraints

- **1.** `1 ≤ |s1| ≤10³¹ ≤ |s2| ≤10³`

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(|s1| + |s2|)
- **Expected Auxiliary Space Complexity:** O(|s1| + |s2|)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-11-30 10:44:15
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
    static String conRevstr(String s1, String s2) {
        // code here
        StringBuffer sc1=new StringBuffer();
        sc1.append(s1);
        sc1.append(s2);
        sc1.reverse();
        return sc1.toString();
    }
}
```

*Generated on: 30/11/2026, 10:44:23 am*