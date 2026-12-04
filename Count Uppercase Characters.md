## 01. Count Uppercase Characters

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/find-the-camel3348/1)

### Problem Description

**Task:** Given a string s, count the total number of uppercase English letters present in it.Examples:Input: s = "ckjkUUYII"

#### Examples

##### Example 1

- **Output:**
```text
5
```
- **Explanation:** The uppercase characters present in the string are 'U', 'U', 'Y', 'I', and 'I'.

##### Example 2

- **Input:**
```text
s = "abcd"
```
- **Output:**
```text
0
```
- **Explanation:** There are no uppercase characters present in the string.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-04 07:33:08
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
    int countCamelCase(String s) {
        int count=0;
    for(int i=0;i<s.length();i++)
    {
        if(s.charAt(i)>=65 && s.charAt(i)<=90)
        {
            count++;
        }
    }
    return count;
        // code here
        
    }
}
```

*Generated on: 4/12/2026, 7:33:25 am*