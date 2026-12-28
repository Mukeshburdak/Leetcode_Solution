## LeetCode Solutions

### Create Target Array in the Given Order

- **Problem:** Create Target Array in the Given Order
- **Platform:** LeetCode  
- **Language:** Java  
- **Solution Link:** [View on LeetCode](https://leetcode.com/problems/create-target-array-in-the-given-order/submissions/2226813818)

#### Code
```java
class Solution {
    public int[] createTargetArray(int[] nums, int[] index) {
        int n = nums.length;
        int[] res = new int[n];
        for (int i = 0; i < n; i++) {
            res[i] = -1;
        }
        for (int i = 0; i < n; i++) {
            if (res[index[i]] == -1) {
                res[index[i]] = nums[i];
            } else {
                for (int j = n - 1; j > index[i]; j--) {
                    res[j] = res[j - 1];
                }
                res[index[i]] = nums[i];
            }
        }
        return res;
    }
}```
