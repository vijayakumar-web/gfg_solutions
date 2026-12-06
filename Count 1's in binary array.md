## 01. Count 1's in binary array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/count-1s-in-binary-array-1587115620/1?source=explore)

### Problem Description

**Task:** Given a binary array arr[] that is sorted in non-increasing order, meaning all the 1's appear before the 0's. Find the total number of 1's present in the array.Examples:Input: arr[] = [1, 1, 1, 1, 1, 0, 0, 0]Output: 5Explanation: Count of 1's in the array is 5.Input: arr[] = [1, 1, 1, 1, 1, 1, 1]Output: 7Explanation: Count of 1's in the array is 7.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-06 14:12:31
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    public int countOnes(int[] arr) {
        int count=0;
        for(int i=0;i<arr.length;i++){
            if(arr[i]==1)
            {
                count++;
            }
        // code here
        // return count;
        
    }
    return count;
}
}
```

*Generated on: 6/12/2026, 2:12:46 pm*