## LeetCode Solutions

### Increasing Decreasing String

- **Problem:** Increasing Decreasing String 
- **Platform:** LeetCode  
- **Language:** Java  
- **Solution Link:** [View on LeetCode](https://leetcode.com/problems/increasing-decreasing-string/submissions/2224681724)

#### Code
```java
class Solution {
    public String sortString(String s) {
        int[] freq = new int[26];
        int n = s.length();
        for (int i = 0; i < n; i++) {
            int t = s.charAt(i) - 'a';
            freq[t]++;
        }
        StringBuilder sb = new StringBuilder();
        while (n > 0) {
            for (int i = 0; i < 26; i++) {
                if (freq[i] != 0) {
                    char c = (char) (97 + i);
                    sb.append(c);
                    freq[i]--;
                    n--;
                }
            }
            for (int i = 25; i >= 0; i--) {
                if (freq[i] != 0) {
                    char c = (char) (97 + i);
                    sb.append(c);
                    freq[i]--;
                    n--;
                }
            }
        }
        return sb.toString();
    }
}
```
