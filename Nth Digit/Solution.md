## LeetCode Solutions

### Nth Digit

- **Problem:** Nth Digit
- **Platform:** LeetCode  
- **Language:** Java  
- **Solution Link:** [View on LeetCode](https://leetcode.com/problems/nth-digit/submissions/2229590667)

#### Code
```java
class Solution {
    public int findNthDigit(int n) {
        long prev = 0, total_digit = 0;
        int i;
        for (i = 1; i <= 9; i++) {
            prev = total_digit;
            total_digit += (long) i * 9 * (long) Math.pow(10, i - 1);
            if (n <= total_digit) {
                break;
            }
        }
        long position = n - prev;
        long num = (long) Math.pow(10, i - 1) + (position - 1) / i;

        return String.valueOf(num).charAt((int) ((position - 1) % i)) - '0';
    }
}
```
