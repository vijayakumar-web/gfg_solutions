## 01. For-Each Loop

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/for-each-loop/1?selectedLang=java&source=java-programming)

### Problem Description

**Task:** Given an array of integers arr[]. Use a for-each loop to print each integer in the array on a new line.Examples:Input: arr[] = [1, 2, 3, 4, 5]

#### Examples

##### Example 1

- **Explanation:** The single integer in the array is printed on a new line.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-23 12:06:20
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
    public void printElements(int[] arr) {
        // code here
      for(int num:arr)
      {
          System.out.println(num);
      }
    }
}
```

*Generated on: 23/12/2026, 12:06:30 pm*