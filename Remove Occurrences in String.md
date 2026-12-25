## 01. Remove Occurrences in String

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/remove-all-occurrences-of-a-character-in-a-string/1?source=dsa-step-by-step-learning)

### Problem Description

**Task:** Given a string s and a character c, the task is to remove all occurrences of the given character from the string.Examples:Input: s = "geeksforgeeks", c = 'e'Output: s = "gksforgks"Explanation: All four occurrences of 'e' are removed from the string.Input: s = "geeksforgeeks", c = 'g'Output: s = "eeksforeeks"Explanation: Both occurrences of 'g' are removed from the string.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-25 23:20:16
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    public void removeCharacter(StringBuilder s, char c) {
        // code here
        StringBuilder s1=new StringBuilder();
        for(int i=0;i<s.length();i++)
        {
            if(s.charAt(i)!=c)
            {
                s1.append(s.charAt(i));
            }
        }
        s.replace(0,s.length(),s1.toString());
        // return s1.toString();
    }
}
```

*Generated on: 25/12/2026, 11:20:28 pm*