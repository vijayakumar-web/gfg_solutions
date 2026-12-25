## 01. Majority Element - More Than n/3

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/majority-vote/1?source=dsa-step-by-step-learning)

### Problem Description

**Task:** Given an array arr[] consisting of n integers, find all the array elements which occurs more than floor(n/3) times. Return the resulting array in strictly increasing order. If no such elements exist, return an empty array.Examples:Input: arr[] = [2, 2, 3, 1, 3, 2, 1, 1]

#### Examples

##### Example 1

- **Output:**
```text
[-5]Explanation: The frequency of -5 is 2, which is more than floor n/3 (3/3 = 1).Input: arr[] = [3, 2, 2, 4, 1, 4]Output: []Explanation: There is no majority element.
```
- **Explanation:** The frequency of 1 and 2 is 3, which is more than floor n/3 (8/3 = 2).Input: arr[] = [-5, 3, -5]

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-25 23:32:13
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
     public ArrayList<Integer> findMajority(int[] arr) {

         HashMap<Integer, Integer> map = new HashMap<>();
         ArrayList<Integer> result = new ArrayList<>();

         // Count frequency
         for(int i = 0; i < arr.length; i++) {

             if(map.containsKey(arr[i])) {
                 map.put(arr[i], map.get(arr[i]) + 1);
             }
             else {
                 map.put(arr[i], 1);
             }
         }

         // Find majority elements
         for(int key : map.keySet()) {

             if(map.get(key) > arr.length / 3) {
                 result.add(key);
             }
         }

         // Sort in increasing order
         Collections.sort(result);

         return result;
     }
 }
```

*Generated on: 25/12/2026, 11:32:27 pm*