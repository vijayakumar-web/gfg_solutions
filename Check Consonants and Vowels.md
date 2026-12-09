## 01. Check Consonants and Vowels

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/consonants-and-vowels-check-java/1?selectedLang=java&source=java-programming)

### Problem Description

**Task:** You are given a string s, containing only lowercase letters. Count the number of vowels and the number of consonants. If vowel count > consonant return 1.If vowel count < consonant return -1.If vowel count = consonant return 0.Examples:Input: s = thequickbrownfoxjumpsoverthelazydog

#### Examples

##### Example 1

- **Output:**
```text
1Explanation: The string contains 6 vowels and 0 consonants. Since the number of consonants is lesser than the number of vowels, the output is 1Input: s = ababOutput: 0Explanation: The string contains 2 vowels and 2 consonants. Since the number of consonants is same as than the number of vowels, the output is 0
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-09 22:41:59
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    static int checkString(String s) {
                int vowelCount = 0;
                int consonantCount = 0;

                for (int i = 0; i < s.length(); i++) {
                    char ch = s.charAt(i);

                    if (ch == 'a' || ch == 'e' || ch == 'i' ||
                        ch == 'o' || ch == 'u') {
                        vowelCount++;
                    } else {
                        consonantCount++;
                    }
                }

                if (vowelCount > consonantCount) {
                    return 1;
                } else if (vowelCount < consonantCount) {
                    return -1;
                } else {
                    return 0;
                }
            }
        }
```

*Generated on: 9/12/2026, 10:43:29 pm*