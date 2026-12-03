## LeetCode Solutions

### Lucky Numbers in a Matrix

- **Problem:** Lucky Numbers in a Matrix 
- **Platform:** LeetCode  
- **Language:** Java  
- **Solution Link:** [View on LeetCode](https://leetcode.com/problems/lucky-numbers-in-a-matrix/submissions/2208748725)

#### Code
```java
class Solution {
    public List<Integer> luckyNumbers(int[][] matrix) {
        List<Integer> l = new ArrayList<>();
        int m = matrix.length;
        int n = matrix[0].length;
        for (int i = 0; i < m; i++) {
            int min = Integer.MAX_VALUE;
            for (int j = 0; j < n; j++) {
                int t = matrix[i][j];
                if (t < min) {
                    min = t;
                }
            }
            l.add(min);
        }
        List<Integer> p = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            int max = Integer.MIN_VALUE;
            for (int j = 0; j < m; j++) {
                int t = matrix[j][i];
                if (t > max) {
                    max = t;
                }
            }
            for (int k = 0; k < l.size(); k++) {
                if (l.get(k) == max) {
                    p.add(max);
                    break;
                }
            }
        }
        return p;
    }
}
```
