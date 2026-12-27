## LeetCode Solutions

### Best Time to Buy and Sell Stock

- **Problem:** Best Time to Buy and Sell Stock 
- **Platform:** LeetCode  
- **Language:** Java  
- **Solution Link:** [View on LeetCode](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/submissions/2226041877)

#### Code
```java
class Solution {
    public int maxProfit(int[] prices) {
        int price = prices[0];
        int profit = 0;
        for (int i = 1; i < prices.length; i++) {
            int t = prices[i];
            if (price > t) {
                price = t;
            } else {
                profit = Math.max(profit, t - price);
            }
        }
        return profit;
    }
}
```
