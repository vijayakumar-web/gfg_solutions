## 01. Reverse Vowels

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/reversing-the-vowels5304/1)

### Problem Description

**Task:** Given a string consisting of lowercase English alphabets, reverse only the vowels present in it and print the resulting string.

#### Examples

##### Example 1

- **Input:**
```text
s = "geeksforgeeks"
```
- **Output:**
```text
"geeksforgeeks"
```
- **Explanation:** The vowels are: e, e, o, e, e. Reverse of these is also e, e, o, e, e.

##### Example 2

- **Input:**
```text
s = "practice"
```
- **Output:**
```text
"prectica"
```
- **Explanation:** The vowels are a, i, e. Reverse of these is e, i, a.

##### Example 3

- **Input:**
```text
s = "bcdfg"
```
- **Output:**
```text
"bcdfg"
```
- **Explanation:** There are no vowels in s.

#### Constraints

- **1.** `1 <= |s| <= 10⁵`

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-01 16:17:52
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
    public String modify(String s) {
        // code here
            //  String s="practice";
             char[]a=s.toCharArray();
             String vowels="";
             for(int i=0;i<s.length();i++)
             {
             if(s.charAt(i)=='a'||s.charAt(i)=='e'||s.charAt(i)=='i'||s.charAt(i)=='o'||s.charAt(i)=='u')
             {
                 vowels+=s.charAt(i);

             }
             }
             String rev = new StringBuilder(vowels).reverse().toString();
             int k = 0;
           for(int i = 0; i < a.length; i++)
         {
             if(a[i]=='a'||a[i]=='e'||a[i]=='i'||a[i]=='o'||a[i]=='u')
             {
                 a[i] = rev.charAt(k);
                 k++;
             }
         }
         return new String(a);
     }
     }
```

*Generated on: 1/12/2026, 4:18:05 pm*