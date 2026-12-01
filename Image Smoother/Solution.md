## LeetCode Solutions

### Image Smoother

- **Problem:** Image Smoother 
- **Platform:** LeetCode  
- **Language:** Java  
- **Solution Link:** [View on LeetCode](https://leetcode.com/problems/image-smoother/submissions/2207341080)

#### Code
```java
class Solution {
    public int[][] imageSmoother(int[][] img) {
        int m = img.length;
        int n = img[0].length;
        int[][] res = new int[m][n];
        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                int sum = img[i][j];
                int count = 1;
                if ((i - 1) >= 0) {
                    sum += img[i - 1][j];
                    count++;
                }
                if ((i - 1) >= 0 && (j - 1) >= 0) {
                    sum += img[i - 1][j - 1];
                    count++;
                }
                if ((i - 1) >= 0 && (j + 1) < n) {
                    sum += img[i - 1][j + 1];
                    count++;
                }
                if ((j - 1) >= 0) {
                    sum += img[i][j - 1];
                    count++;
                }
                if (j + 1 < n) {
                    sum += img[i][j + 1];
                    count++;
                }
                if ((i + 1) < m && (j - 1) >= 0) {
                    sum += img[i + 1][j - 1];
                    count++;
                }
                if ((i + 1) < m) {
                    sum += img[i + 1][j];
                    count++;
                }
                if ((i + 1) < m && (j + 1) < n) {
                    sum += img[i + 1][j + 1];
                    count++;
                }
                res[i][j] = sum / count;
            }
        }
        return res;
    }
}
```
