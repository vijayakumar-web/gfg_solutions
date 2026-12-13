## 01. Common in 3 Sorted

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/common-elements1132/1?source=explore)

### Problem Description

**Task:** Given three sorted arrays in non-decreasing order, return all common elements in non-decreasing order across these arrays. If there are no common, return an empty array. Include each common element only once in the output.Examples :Input: a[] = [1, 5, 10, 20, 40, 80], b[] = [6, 7, 20, 80, 100], c[] = [3, 4, 15, 20, 30, 70, 80, 120]

#### Examples

##### Example 1

- **Output:**
```text
[]
```
- **Explanation:** Since none of the elements in arrays a, b, and c appear in all three arrays, there are no common elements, so the output is [].Input: a[] = [1, 1, 1, 2, 2, 2], b[] = [1, 1, 2, 2, 2], c[] = [1, 1, 1, 1, 2, 2, 2, 2]Output: [1, 2]Explanation: Ignoring duplicates, 1 and 2 are present in all three arrays, so the output is [1, 2].

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-13 23:35:05
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    public ArrayList<Integer> commonElements(int[] a, int[] b, int[] c) {
        
                HashSet<Integer> set1 = new HashSet<>();
                HashSet<Integer> set2 = new HashSet<>();
                HashSet<Integer> set3 = new HashSet<>();

                // Store array a
                for(int i = 0; i < a.length; i++) {
                    set1.add(a[i]);
                }

                // Find common elements in a and b
                for(int i = 0; i < b.length; i++) {
                    if(set1.contains(b[i])) {
                        set2.add(b[i]);
                    }
                }

                // Find common elements in all three arrays
                for(int i = 0; i < c.length; i++) {
                    if(set2.contains(c[i])) {
                        set3.add(c[i]);
                    }
                }

                ArrayList<Integer> result = new ArrayList<>(set3);

                Collections.sort(result);

                return result;
    }

}
```

*Generated on: 13/12/2026, 11:35:22 pm*