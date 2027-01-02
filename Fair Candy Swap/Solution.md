## LeetCode Solutions

### Fair Candy Swap

- **Problem:** Fair Candy Swap
- **Platform:** LeetCode  
- **Language:** Java  
- **Solution Link:** [View on LeetCode](https://leetcode.com/problems/fair-candy-swap/submissions/2229996104)

#### Code
```java
class Solution {
    public int[] fairCandySwap(int[] aliceSizes, int[] bobSizes) {
        int asum = 0;
        int bsum = 0;
        for (int i = 0; i < aliceSizes.length; i++) {
            asum += aliceSizes[i];
        }
        for (int i = 0; i < bobSizes.length; i++) {
            bsum += bobSizes[i];
        }
        int[] answer = new int[2];
        for (int i = 0; i < aliceSizes.length; i++) {
            for (int j = 0; j < bobSizes.length; j++) {
                int a = aliceSizes[i];
                int c = bobSizes[j];
                int b = a + (bsum - asum) / 2;
                if (b == c) {
                    answer[0] = a;
                    answer[1] = b;
                    return answer;
                }
            }
        }

        return answer;
    }
}
```
