## 01. Smaller and Larger in Sorted

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/smaller-and-larger4005/1?source=explore)

### Problem Description

**Task:** Given a sorted array arr[] and a value target, return an array of size 2. The first value is the number of elements less than or equal to the target, and the second value is the number of elements greater than or equal to the target.Examples:Input: arr[] = [1, 2, 8, 10, 11, 12, 19], target = 0

#### Examples

##### Example 1

- **Output:**
```text
[0, 7]
```
- **Explanation:** There are 6 elements less or equal to 12 and 4 elements greater or equal to 12.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-06 19:16:01
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
    int[] getMoreAndLess(int[] arr, int target) {
    // int max=arr[o];
    int more=0;
    int less=0;
    // int min=arr[o];
    for(int i=0;i<arr.length;i++)
    {
        if(arr[i]>=target)
        {
            // target=arr[i]+" ";
            more++;
        }
        if(arr[i]<=target)
        {
            // target=arr[i]+" ";
            less++;
        }
    }
    return new int[]{less,more};
    }
}
```

*Generated on: 6/12/2026, 7:16:18 pm*