## LeetCode Solutions

### Valid Mountain Array

- **Problem:** Valid Mountain Array 
- **Platform:** LeetCode  
- **Language:** Java  
- **Solution Link:** [View on LeetCode](https://leetcode.com/problems/valid-mountain-array/submissions/2228283225)

#### Code
```java
class Solution {
    public boolean validMountainArray(int[] arr) {
        int i = 0;
        int n = arr.length;
        if (n == 1) {
            return false;
        }
        for (i = 1; i < n; i++) {
            if (arr[i - 1] == arr[i]) {
                return false;
            } else if (arr[i - 1] > arr[i]) {
                if (i == 1) {
                    return false;
                }
                break;
            }
        }
        if (i == n) {
            return false;
        }
        while (i < n) {
            if (arr[i - 1] <= arr[i]) {
                return false;
            }
            i++;
        }
        return true;
    }
}
```
