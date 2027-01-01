## LeetCode Solutions

### First Bad Version

- **Problem:** First Bad Version 
- **Platform:** LeetCode  
- **Language:** Java  
- **Solution Link:** [View on LeetCode](https://leetcode.com/problems/first-bad-version/submissions/2229431866)

#### Code
```java
/* The isBadVersion API is defined in the parent class VersionControl.
      boolean isBadVersion(int version); */

public class Solution extends VersionControl {
    public int firstBadVersion(int n) {
        int start = 0;
        int end = n;
        int ans = 0;
        int mid = start + (end - start) / 2;
        while (start <= end) {
            if (isBadVersion(mid) == true) {
                ans = mid;
                end = mid - 1;
            } else {
                start = mid + 1;
            }
            mid = start + (end - start) / 2;
        }
        return ans;
    }
}
```
