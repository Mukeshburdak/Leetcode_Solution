## LeetCode Solutions

### Traffic Signal Color

- **Problem:** Traffic Signal Color
- **Platform:** LeetCode  
- **Language:** Java  
- **Solution Link:** [View on LeetCode](https://leetcode.com/problems/traffic-signal-color/submissions/2225721806)

#### Code
```java
class Solution {
    public String trafficSignal(int timer) {
        if (timer == 0) {
            return "Green";
        } else if (timer == 30) {
            return "Orange";
        } else if (30 < timer && timer <= 90) {
            return "Red";
        } else {
            return "Invalid";
        }
    }
}
```
