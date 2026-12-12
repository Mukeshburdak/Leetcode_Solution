## LeetCode Solutions

### Maximum Product of Three Elements After One Replacement

- **Problem:** Maximum Product of Three Elements After One Replacement 
- **Platform:** LeetCode  
- **Language:** Java  
- **Solution Link:** [View on LeetCode](https://leetcode.com/problems/maximum-product-of-three-elements-after-one-replacement/submissions/2215506875)

#### Code
```java
class Solution {
    public long maxProduct(int[] nums) {
        int n = nums.length;
        for (int i = 0; i < n; i++) {
            if (nums[i] < 0) {
                nums[i] = -nums[i];
            }
        }
        Arrays.sort(nums);
        long m = 100000L * nums[n - 1] * nums[n - 2];
        return m;
    }
}
```
