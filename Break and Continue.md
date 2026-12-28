## 01. Break and Continue

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/print-numbers-with-specific-conditions/1?selectedLang=java&source=java-programming)

### Problem Description

**Task:** Given an integer n, generate and return a list of numbers from 1 to n according to the following rules:Skip any number divisible by 3.Stop the iteration when a number divisible by 7 is encountered.Include all other numbers in the result.Examples:Input: n = 15

#### Examples

##### Example 1

- **Output:**
```text
[1, 2, 4, 5] 3 is skipped because it is divisible by 3 (continue). 6 is skipped for the same reason. When 7 is encountered, the loop terminates (break).
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-28 15:44:03
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    public ArrayList<Integer> printNumbers(int n) {
        // code here
        ArrayList<Integer>ar=new ArrayList<>();
        for(int i=1;i<=n;i++)
        {
            if(i%3==0)
            {
                continue;
            }
            if(i%7==0)
            {
                break;
            }
            ar.add(i);
        }
        return ar;
    }
}
```

*Generated on: 28/12/2026, 3:44:22 pm*