## LeetCode Solutions

### Split the Array

- **Problem:** Split the Array 
- **Platform:** LeetCode  
- **Language:** Java  
- **Solution Link:** [View on LeetCode](https://leetcode.com/problems/split-the-array/submissions/2211738985)

#### Code
```java
class Solution {
    public boolean isPossibleToSplit(int[] nums) {
        int n = nums.length;
        int[] freq = new int[101];
        for (int i = 0; i < n; i++) {
            freq[nums[i]]++;
        }
        for (int i = 1; i <= 100; i++) {
            if (freq[i] > 2) {
                return false;
            }
        }
        return true;
    }
}
```
