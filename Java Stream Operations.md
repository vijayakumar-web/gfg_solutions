## 01. Java Stream Operations

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/java-streams-average/1?selectedLang=java&source=java-programming)

### Problem Description

**Task:** Given an integer array arr[], implement functions using Java Streams:double streamAverage(int[] arr): Return the average of all elements in the array as a double.int streamMin(int[] arr): Return the minimum element in the array.int streamMax(int[] arr): Return the maximum element in the array.int streamSum(int[] arr): Return the sum of all elements in the array.int streamFilter(int[] arr): Return the maximum odd element in the array. If no odd element exists, return -1.Your task is to complete the five methods in the Solution class. The driver code will handle printing the results.Examples:Input: arr[] = [1, 2, 3, 4]

#### Examples

##### Example 1

- **Output:**
```text
[11.666666666666666, 5, 20, 35, 5] Average: 35 / 3 = 11.666666666666666 Min: Minimum element is 5 Max: Maximum element is 20 Sum: 10 + 5 + 20 = 35Filter: Maximum odd element is 5.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-21 08:56:03
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
    public double streamAverage(int[] arr) {
        // code here
        int sum=0;
        for(int i=0;i<arr.length;i++)
        {
           sum=sum+arr[i];
        }
        return (double)sum/arr.length;
        
    }

    public int streamMin(int[] arr) {
        // code here
        int min=arr[0];
        for(int i=0;i<arr.length;i++)
        {
            if(arr[i]<min)
            {
                min=arr[i];
            }
        }
        return min;
    }

        
    public int streamMax(int[] arr) {
        // code here
        int max=arr[0];
        for(int i=0;i<arr.length;i++)
        {
            if(arr[i]>max)
            {
                max=arr[i];
            }
        }
        return max;
    }
        

    public int streamSum(int[] arr) {
        // code here
        int sum=0;
        for(int i=0;i<arr.length;i++)
        {
            sum+=arr[i];
        }
        return sum;
        
    }

    public int streamFilter(int[] arr) {
        int maxodd=-1;
        for(int i=0;i<arr.length;i++)
        {
            if((arr[i]%2!=0)&&(arr[i]>maxodd))
            {
                maxodd=arr[i];
            }
        }
        return maxodd;
        // code here
    }
}
```

*Generated on: 21/12/2026, 8:56:16 am*