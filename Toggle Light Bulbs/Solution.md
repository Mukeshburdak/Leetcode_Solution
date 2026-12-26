## LeetCode Solutions

### Toggle Light Bulbs

- **Problem:** Toggle Light Bulbs  
- **Platform:** LeetCode  
- **Language:** Java  
- **Solution Link:** [View on LeetCode](https://leetcode.com/problems/toggle-light-bulbs/submissions/2225290926)

#### Code
```java
class Solution {
    public List<Integer> toggleLightBulbs(List<Integer> bulbs) {
        List<Integer> res = new ArrayList<>();
        int[] arr = new int[101];
        for (int i = 0; i < bulbs.size(); i++) {
            if (arr[bulbs.get(i)] == 0)
                arr[bulbs.get(i)] = 1;
            else
                arr[bulbs.get(i)] = 0;
        }
        for (int i = 1; i < 101; i++) {
            if (arr[i] == 1) {
                res.add(i);
            }
        }
        return res;
    }
}
```
