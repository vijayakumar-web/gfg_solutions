## 01. Sort in Descending

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/sort-in-descending--141631/1?selectedLang=java&source=java-programming)

### Problem Description

**Task:** Given an array arr[] of integers, sort the array in descending order, driver code will print arr to verify the solution.Examples :Input: arr = [324, 5, 2, 2]

#### Examples

##### Example 1

- **Output:**
```text
54 43 5 2 1
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-24 17:57:31
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    public void sortInDesc(int[] arr) {
        // class Solution {
        //     public void sortInDesc(int[] arr) {

                for(int i=0; i<arr.length; i++)
                {
                    for(int j=0; j<arr.length-1; j++)
                    {
                        if(arr[j] < arr[j+1])
                        {
                            int temp = arr[j];
                            arr[j] = arr[j+1];
                            arr[j+1] = temp;
                        }
                    }
                }
    }
}
```

*Generated on: 24/12/2026, 5:57:42 pm*