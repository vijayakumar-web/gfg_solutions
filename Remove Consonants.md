## 01. Remove Consonants

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/c-program-to-remove-consonants-from-a-string1945/1?source=explore)

### Problem Description

**Task:** Given a string s, remove all consonants and return the modified string containing only vowels.
If the string does not contain any vowels, return an empty string.

#### Examples

##### Example 1

- **Input:**
```text
s = "abEkipo"
```
- **Output:**
```text
"aEio"
```
- **Explanation:** a, E, i, o are only vowels in the string.

##### Example 2

- **Input:**
```text
s = "rrty"
```
- **Output:**
```text
""Explanation: There are no vowels.
```

#### Constraints

- **1.** `1 ≤ n ≤ 10⁵, n is length of the stringThe string should consist of only alphabets.`

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-06 15:18:15
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
    String remConsonants(String s) {
        // code here
                String em = "";

                for(int i = 0; i < s.length(); i++) {

                    char ch = s.charAt(i);

                    if(ch=='a'||ch=='A'||ch=='e'||ch=='E'||
                       ch=='i'||ch=='I'||ch=='o'||ch=='O'||
                       ch=='u'||ch=='U') {

                        em = em + ch;
                    }
                }

                return em;
            }
        }
```

*Generated on: 6/12/2026, 3:18:29 pm*