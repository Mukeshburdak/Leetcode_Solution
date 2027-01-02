## LeetCode Solutions

### Find Right Interval

- **Problem:** Find Right Interval  
- **Platform:** LeetCode  
- **Language:** Java  
- **Solution Link:** [View on LeetCode](https://leetcode.com/problems/find-right-interval/submissions/2229963184)

#### Code
```java
class Solution {
    public int[] findRightInterval(int[][] intervals) {
        int n = intervals.length;
        int[] res = new int[n];
        for (int i = 0; i < n; i++) {
            int min = Integer.MAX_VALUE;
            int k = -1;
            for (int j = 0; j < n; j++) {
                int stj = intervals[j][0];
                int endi = intervals[i][1];
                if (stj >= endi && min > stj) {
                    min = stj;
                    k = j;
                }
            }
            res[i] = k;
        }
        return res;
    }
}
```
