## 01. Two Sum - Pair with Given Sum

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/key-pair5616/1)

### Problem Description

**Task:** Given an array arr[] of integers and another integer target. Determine if there exist two distinct indices such that the sum of their elements is equal to the target.Examples:Input: arr[] = [0, -1, 2, -3, 1], target = -2

#### Examples

##### Example 1

- **Output:**
```text
false
```
- **Explanation:** No pair is possible as only one element is present in arr[]

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-02 19:36:49
- **Status:** Correct
- **Marks:** 2

```java
import java.util.HashSet;

 class Solution {
     boolean twoSum(int arr[], int target) {

         HashSet<Integer> set = new HashSet<>();

         for(int i = 0; i < arr.length; i++) {

             int required = target - arr[i];

             if(set.contains(required)) {
                 return true;
             }

             set.add(arr[i]);
         }

         return false;
     }
 }
```

*Generated on: 2/12/2026, 7:37:03 pm*