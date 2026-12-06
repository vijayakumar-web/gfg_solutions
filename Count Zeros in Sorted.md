## 01. Count Zeros in Sorted

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/count-the-zeros2550/1?source=explore)

### Problem Description

**Task:** Given an array arr of only 0's and 1's. The array is sorted in such a manner that all the 1's are placed first and then they are followed by all the 0's. Find the count of all the 0's.Examples:Input: arr[] = [1, 1, 1, 1, 1, 1, 1, 1, 1, 0, 0, 0]

#### Examples

##### Example 1

- **Output:**
```text
5
```
- **Explanation:** There are 5 0's in the array.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-06 14:10:18
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    int countZeroes(int[] arr) {
        int count=0;
        for(int i=0;i<arr.length;i++)
        {
            if(arr[i]==0)
            {
                count++;
            }
        }
        return count;
        // code here
        
    }
}
```

*Generated on: 6/12/2026, 2:10:33 pm*