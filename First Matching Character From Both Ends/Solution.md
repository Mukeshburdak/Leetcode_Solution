## LeetCode Solutions

### First Matching Character From Both Ends

- **Problem:** First Matching Character From Both Ends  
- **Platform:** LeetCode  
- **Language:** Java  
- **Solution Link:** [View on LeetCode](https://leetcode.com/problems/first-matching-character-from-both-ends/submissions/2209513927)

#### Code
```java
class Solution {
    public int firstMatchingIndex(String s) {
        int n = s.length();
        for (int i = 0; i < n; i++) {
            if (s.charAt(i) == s.charAt(n - i - 1)) {
                return i;
            }
        }
        return -1;
    }
}
```
