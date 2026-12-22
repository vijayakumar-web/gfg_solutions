## 01. Implement Upper Bound

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/implement-upper-bound/1?source=dsa-step-by-step-learning)

### Problem Description

**Task:** Given a sorted array arr[] and a number target, the task is to find the upper bound of the target in this given array.The upper bound is the smallest index in the sorted array where the element is greater than the given target. If all the elements in the given array are smaller than or equal to the target, the upper bound will be the length of the array.Examples :Input: arr[] = [2, 3, 7, 10, 11, 11, 25], target = 9

#### Examples

##### Example 1

- **Output:**
```text
7
```
- **Explanation:** As no element in arr[] is greater than 100, return the length of array.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-22 18:56:03
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    int upperBound(int[] arr, int target) {
        // code here
        for(int i=0;i<arr.length;i++)
        {
            if(arr[i]>target)
            {
                return i;
            }
        }
        return arr.length;
    }
}
```

*Generated on: 22/12/2026, 6:56:17 pm*