## LeetCode Solutions

### Minimum Average Difference

- **Problem:** Minimum Average Difference
- **Platform:** LeetCode  
- **Language:** Java  
- **Solution Link:** [View on LeetCode](https://leetcode.com/problems/minimum-average-difference/submissions/2212617634)

#### Code
```java
class Solution {
    public int minimumAverageDifference(int[] nums) {
        long total = 0;
        int n = nums.length;
        for (int i = 0; i < n; i++) {
            total += nums[i];
        }
        Long min = Long.MAX_VALUE;
        long leftsum = 0;
        long rightsum = 0;
        int index = 0;
        for (int i = 0; i < n; i++) {
            leftsum += nums[i];
            rightsum = total - leftsum;
            long t = 0;
            if (i != n - 1) {
                t = Math.abs(leftsum / (i + 1) - rightsum / (n - i - 1));
            } else {
                t = Math.abs(leftsum / (i + 1) - 0);
            }
            if (t < min) {
                min = t;
                index = i;
            }
        }
        return index;
    }
}
```
