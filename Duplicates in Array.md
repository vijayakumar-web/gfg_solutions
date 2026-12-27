## 01. Duplicates in Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/unordered-set-find-duplicate/1?source=explore)

### Problem Description

**Task:** Given an integer array arr[], return a list containing all distinct elements that appear more than once in the array. The returned list must maintain the order in which these duplicate elements first appear in the original array.Note: Each duplicate element should appear exactly once in the result. If no duplicates exist return [-1].Examples:Input: arr[] = [1, 1, 2, 2]Output: [1, 2]Explanation: Both 1 and 2 appear more than once. The first appearance of 1 comes before the first appearance of 2.Input: arr[] = [2, 4, 1, 3, 4, 2, 2, 3]Output: [2, 4, 3]Explanation: The duplicate elements 2, 4, and 3 are returned in the order of their first appearance in the array.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-27 11:28:49
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
    public List<Integer> findDuplicates(int[] arr) {
        // code here
        List<Integer>a=new ArrayList<>();
        HashMap<Integer,Integer>map=new HashMap<>();
        for(int i=0;i<arr.length;i++)
        {
            if(map.containsKey(arr[i]))
            {
                map.put(arr[i], map.get(arr[i]) + 1);
            }
            else
            {
                map.put(arr[i],1);
            }
        }
        // Step 2: Find duplicates in original order
              for (int i = 0; i < arr.length; i++) {
                  if (map.get(arr[i]) > 1 && !a.contains(arr[i])) {
                      a.add(arr[i]);
                  }
              }

              // Step 3: Return -1 if no duplicates
              if (a.isEmpty()) {
                  a.add(-1);
              }

              return a;
    }
}
```

*Generated on: 27/12/2026, 11:29:01 am*