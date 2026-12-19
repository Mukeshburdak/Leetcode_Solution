## LeetCode Solutions

### Binary Gap

- **Problem:** Binary Gap
- **Platform:** LeetCode  
- **Language:** Java  
- **Solution Link:** [View on LeetCode](https://leetcode.com/problems/binary-gap/submissions/2220469026)

#### Code
```java
class Solution {
    public int binaryGap(int n) {
        int i = -1, j = -1, k = 0;
        int max = 0;
        while (n > 0) {
            int rem = n % 2;
            n /= 2;
            if (rem == 1) {
                i = j;
                j = k;
                if (i != -1 && max < (j - i)) {
                    max = j - i;
                }
            }
            k++;
        }
        return max;
    }
}
```
