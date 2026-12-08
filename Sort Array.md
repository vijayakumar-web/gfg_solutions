## 01. Sort Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/sort-the-array0055/1?selectedLang=java&source=java-programming)

### Problem Description

**Task:** Given an unsorted array arr[] of numbers, sort the array in ascending order.Examples:Input: arr[] = [1, 5, 3, 2]

#### Examples

##### Example 1

- **Output:**
```text
[1, 2, 3]
```
- **Explanation:** It's already sorted in ascending order.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-08 19:46:34
- **Status:** Correct
- **Marks:** 2

```java
import java.util.Arrays;
class Solution {
    void sortArr(int[] arr) {
      Arrays.sort(arr);
    }
}
```

*Generated on: 8/12/2026, 7:46:58 pm*