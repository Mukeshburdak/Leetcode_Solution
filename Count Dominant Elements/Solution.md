## LeetCode Solutions

### Count Dominant Elements

- **Problem:** Count Dominant Elements
- **Platform:** LeetCode  
- **Language:** Java  
- **Solution Link:** [View on LeetCode](https://leetcode.com/problems/count-dominant-elements/submissions/2213183156)

#### Code
```java
class Solution {
    public int countDominantElements(int[] nums) {
        int count = 0;
        int n = nums.length;
        if (n == 1) {
            return 1;
        }
        for (int i = 0; i < n; i++) {
            if (i == 0) {
                if (nums[i] >= nums[i + 1]) {
                    count++;
                }
            } else if (i == (n - 1)) {
                if (nums[i] >= nums[i - 1]) {
                    count++;
                }
            } else {
                double t = (nums[i + 1] + nums[i - 1]) / 2.0;
                if (nums[i] >= t) {
                    count++;
                }
            }
        }
        return count;
    }
}
```
