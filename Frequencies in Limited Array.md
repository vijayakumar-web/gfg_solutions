## 01. Frequencies in Limited Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/frequency-of-array-elements-1587115620/1?source=explore)

### Problem Description

**Task:** Given an array arr[] containing positive integers, the elements in the array arr[] range from 1 to n (where n is the size of the array), and some numbers may be repeated or absent. Count frequencies of all numbers in the range 1 to n and return an array of size n such that result[i] represents the frequency of the number i (1-based indexing).Examples:Input: arr[] = [2, 3, 2, 3, 5]

#### Examples

##### Example 1

- **Output:**
```text
[1]
```
- **Explanation:** We have: 1 occurring 1 time, and there are no other numbers between 1 and the size of the array.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-27 11:34:40
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
     public ArrayList<Integer> frequencyCount(int[] arr) {

         ArrayList<Integer> a = new ArrayList<>();

         // Initialize with zeros
         for(int i = 0; i < arr.length; i++) {
             a.add(0);
         }

         // Count frequencies
         for(int i = 0; i < arr.length; i++) {
             int index = arr[i] - 1;
             a.set(index, a.get(index) + 1);
         }

         return a;
     }
 }
```

*Generated on: 27/12/2026, 11:34:54 am*