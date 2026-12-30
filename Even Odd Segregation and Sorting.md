## 01. Even Odd Segregation and Sorting

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/segregate-even-and-odd-numbers4629/1?source=explore)

### Problem Description

**Task:** Given an array arr[], segregate the even and odd elements such that all even elements appear first in ascending order, followed by all odd elements in ascending order.Note: Modify the given array in-place.Example:Input: arr[] = [12, 34, 45, 9, 8, 90, 3]

#### Examples

##### Example 1

- **Output:**
```text
[8, 12, 34, 90, 3, 9, 45]
```
- **Explanation:** The array is segregated into even elements [8, 12, 34, 90] and odd elements [3, 9, 45], both in ascending order.

##### Example 2

- **Input:**
```text
arr[] = [0, 1, 2, 3, 4]
```
- **Output:**
```text
[4, 6, 10, 22]
```
- **Explanation:** Since all elements are even, no segregation is required. The array is simply sorted in ascending order.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-30 23:17:12
- **Status:** Correct
- **Marks:** 1

```java
import java.util.Arrays;

 class Solution {
     void segregateEvenOdd(int arr[]) {

         Arrays.sort(arr);

         int[] temp = new int[arr.length];
         int index = 0;

         // Store even numbers
         for (int i = 0; i < arr.length; i++) {
             if (arr[i] % 2 == 0) {
                 temp[index++] = arr[i];
             }
         }

         // Store odd numbers
         for (int i = 0; i < arr.length; i++) {
             if (arr[i] % 2 != 0) {
                 temp[index++] = arr[i];
             }
         }

         // Copy back to original array
         for (int i = 0; i < arr.length; i++) {
             arr[i] = temp[i];
         }
     }
 }
```

*Generated on: 30/12/2026, 11:17:48 pm*