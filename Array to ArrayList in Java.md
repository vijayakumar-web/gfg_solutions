## 01. Array to ArrayList in Java

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/arraylist-insertion/1?selectedLang=java&source=java-programming)

### Problem Description

**Task:** Given an array arr[] containing integers. The task is to insert elements of given array to an ArrayList and return that ArrayList.Examples:Input: arr[] = [1, 2, 3, 4]

#### Examples

##### Example 1

- **Output:**
```text
1 2 3 4
```
- **Explanation:** Simply insert into ArrayList and return it.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-23 12:01:10
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
    public static ArrayList<Integer> fillArrayList(int arr[]) {
        // Your code here
        ArrayList<Integer>ar=new ArrayList<>();
        for(int i=0;i<arr.length;i++)
        {
            ar.add(arr[i]);
            
        }
        return ar;
    }
}
```

*Generated on: 23/12/2026, 12:02:01 pm*