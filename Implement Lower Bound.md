## 01. Implement Lower Bound

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/implement-lower-bound/1?source=dsa-step-by-step-learning)

### Problem Description

**Task:** Given a sorted array arr[] (following 0-based indexing) and a number target, find the lower bound of the target in this given array. The lower bound of a number is defined as the smallest index in the sorted array where the element is greater than or equal to the given number. If all the elements in the given array are smaller than the target, the lower bound will be the length of the array. Examples :Input: arr[] = [2, 3, 7, 10, 11, 11, 25], target = 9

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

- **Submitted:** 2026-12-22 18:51:44
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    int lowerBound(int[] arr, int target) {
        // code here
        // int lowbound=0;
        for(int i=0;i<arr.length;i++)
        {
            if(arr[i]>=target)
            {
                 return i;
            }
        }
        return arr.length;
    }
}
```

*Generated on: 22/12/2026, 6:51:57 pm*