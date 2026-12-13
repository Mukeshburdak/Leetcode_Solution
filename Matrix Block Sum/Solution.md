## LeetCode Solutions

### Matrix Block Sum

- **Problem:** Matrix Block Sum 
- **Platform:** LeetCode  
- **Language:** Java  
- **Solution Link:** [View on LeetCode](https://leetcode.com/problems/matrix-block-sum/submissions/2216149190)

#### Code
```java
class Solution {
    public int[][] matrixBlockSum(int[][] mat, int k) {
        int m = mat.length;
        int n = mat[0].length;
        int[][] answer = new int[m][n];
        int[][] dp = new int[m + 1][n + 1];
        for (int i = 0; i < m; i++) {
            int prefsum = 0;
            for (int j = 0; j < n; j++) {
                prefsum += mat[i][j];
                dp[i + 1][j + 1] = prefsum + dp[i][j + 1];
            }
        }
        for (int i = 0; i < m; i++) {
            int r1 = Math.max(0, i - k);
            int r2 = Math.min(i + k, m - 1);
            for (int j = 0; j < n; j++) {
                int c1 = Math.max(0, j - k);
                int c2 = Math.min(j + k, n - 1);
                answer[i][j] = dp[r2 + 1][c2 + 1] - dp[r1][c2 + 1] - dp[r2 + 1][c1] + dp[r1][c1];
            }
        }
        return answer;
    }
}
```
