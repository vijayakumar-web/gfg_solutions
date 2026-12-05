## 01. Toggle Case

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/toggle-case/1?source=dsa-step-by-step-learning)

### Problem Description

**Task:** Given a string s, convert the characters of the string into the opposite case, i.e., if a character is lowercase, then convert it into uppercase and vice versa. Examples:Input: s = "geeksForgEeks"

#### Examples

##### Example 1

- **Output:**
```text
HELLOeVERYoNE
```
- **Explanation:** The cases of the characters in "helloEveryOne" are flipped.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-05 09:55:03
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    public String toggleCase(String s) {
                // String s="HelloWorld";
                String result="";
                // char ch=s.charAt(i);
                for(int i=0;i<s.length();i++)
                {
                    char ch=s.charAt(i);
                    if(s.charAt(i)>='A'&& s.charAt(i)<='Z')
                    {
                        ch=(char)(ch+32);

                    }
                    else if(s.charAt(i)>='a'&&s.charAt(i)<='z')
                    {
                        ch=(char)(ch-32);
                    }
                    result+=ch;
                }
                    return result;
    }
}
```

*Generated on: 5/12/2026, 9:55:14 am*