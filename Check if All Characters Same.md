## 01. Check if All Characters Same

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/check-string1818/1)

### Problem Description

**Task:** Given a string, check if all its characters are the same or not.

#### Examples

##### Example 1

- **Input:**
```text
s = "geeks"
```
- **Output:**
```text
false
```
- **Explanation:** The string contains different character 'g', 'e', 'k' and 's'.

##### Example 2

- **Input:**
```text
s = "gggg"
```
- **Output:**
```text
true
```
- **Explanation:** The string contains only one character 'g'.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(|s|)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-01 16:44:00
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
    Boolean allCharactersSame(String s) {
        for(int i=0;i<s.length();i++)
        {  
            if(s.charAt(i)!=s.charAt(0))
            {
                return false;
            }
        }
        return true;
    }
}
```

*Generated on: 1/12/2026, 4:44:12 pm*