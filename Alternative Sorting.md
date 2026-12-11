## 01. Alternative Sorting

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/alternative-sorting1311/1?source=explore)

### Problem Description

**Task:** Given an array arr of distinct integers. Rearrange the array in such a way that the first element is the largest and the second element is the smallest, the third element is the second largest and the fourth element is the second smallest, and so on.Examples:Input: arr[] = [7, 1, 2, 3, 4, 5, 6]

#### Examples

##### Example 1

- **Output:**
```text
[7, 1, 6, 2, 5, 3, 4]
```
- **Explanation:** The first element is first maximum and second element is first minimum and so on.

##### Example 2

- **Input:**
```text
arr[] = [1, 6, 9, 4, 3, 7, 8, 2]
```
- **Output:**
```text
[9, 1, 8, 2, 7, 3, 6, 4]Explanation: The first element is first maximum and second element is first minimum and so on.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n log n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-11 09:09:31
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
    public static ArrayList<Integer> alternateSort(int[] arr) {
        Arrays.sort(arr);
        int i=arr.length-1;
        int j=0;
        ArrayList<Integer>result=new ArrayList<>();
        while(j<=i)
        {
            result.add(arr[i]);
            if(i!=j)
            {
            result.add(arr[j]);
            }
            i--;
            j++;
            
        }
        return result;
        
        // code here
        
    }
}
```

*Generated on: 11/12/2026, 9:09:43 am*