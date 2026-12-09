## 01. Kth call

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/kth-call--141631/1?selectedLang=java&source=java-programming)

### Problem Description

**Task:** Given a function utility() which prints count every time it is called. The function will be called by the driver's code n times. You just need to declare count variable in its right place in the code.Examples:Input: n = 4

#### Examples

##### Example 1

- **Output:**
```text
1 2
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-09 23:01:52
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    // declare the variable count here
    int count=0;
    
    void utility() {

        // increases the value of count by 1
        count++;

        // print count
        System.out.print(count);
    }
}
```

*Generated on: 9/12/2026, 11:02:11 pm*