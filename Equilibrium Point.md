## 01. Equilibrium Point

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/equilibrium-point-1587115620/1?utm_source=chatgpt.com)

### Problem Description

**Task:** Given an array of integers arr[], the task is to find the first equilibrium point in the array.The equilibrium point in an array is an index (0-based indexing) such that the sum of all elements before that index is the same as the sum of elements after it. Return -1 if no such point exists. Examples:Input: arr[] = [1, 2, 0, 3]Output: 2

#### Examples

##### Example 1

- **Explanation:** The sum of left of index 3 is -7 + 1 + 5 = -1 and sum on right of index 3 is -4 + 3 + 0 = -1.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-29 22:49:27
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    public static int findEquilibrium(int arr[]) {
        // code here
        int sum=0;
        for(int i=0;i<arr.length;i++)
        {
            sum+=arr[i];
        }
        int leftsum=0;
        for(int i=0;i<arr.length;i++)
        {
            int rightsum=sum-leftsum-arr[i];
        if(leftsum==rightsum)
        {
            return i;
        }
        leftsum+=arr[i];
    }
    return -1;
    }
}
```

*Generated on: 29/12/2026, 10:49:37 pm*