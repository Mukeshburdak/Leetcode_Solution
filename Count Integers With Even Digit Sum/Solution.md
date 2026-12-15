## LeetCode Solutions

### Count Integers With Even Digit Sum

- **Problem:** Count Integers With Even Digit Sum
- **Platform:** LeetCode  
- **Language:** Java  
- **Solution Link:** [View on LeetCode](https://leetcode.com/problems/count-integers-with-even-digit-sum/submissions/2217845998)

#### Code
```java
class Solution {
    public int countEven(int num) {
        int count = 0;
        int n = 2;
        while (n <= num) {
            int sum = 0;
            int temp = n;
            while (temp > 0) {
                sum += (temp % 10);
                temp /= 10;
            }
            if (sum % 2 == 0) {
                count++;
            }
            n++;
        }
        return count;
    }
}
```
