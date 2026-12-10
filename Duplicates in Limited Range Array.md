## 01. Duplicates in Limited Range Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/find-duplicates-in-an-array/1?source=explore)

### Problem Description

**Task:** Given an array arr[] of size n, containing elements from the range 1 to n, and each element appears at most twice, return an array of all the integers that appears twice.Note: You can return the elements in any order but the driver code will print them in sorted order.Examples:Input: arr[] = [2, 3, 1, 2, 3]

#### Examples

##### Example 1

- **Output:**
```text
[2, 3]
```
- **Explanation:** 2 and 3 occur more than once in the given array.Input: arr[] = [3, 1, 2] Output: []Explanation: There is no repeating element in the array, so the output is empty.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-10 10:22:30
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
     public ArrayList<Integer> findDuplicates(int[] arr) {

         ArrayList<Integer> result = new ArrayList<>();
         HashSet<Integer> set = new HashSet<>();

         for(int i = 0; i < arr.length; i++)
         {
             if(set.contains(arr[i]))
             {
                 result.add(arr[i]);
             }
             else
             {
                 set.add(arr[i]);
             }
         }

         return result;
     }
 }
```

*Generated on: 10/12/2026, 10:22:48 am*