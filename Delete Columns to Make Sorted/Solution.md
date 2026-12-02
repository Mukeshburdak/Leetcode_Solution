## LeetCode Solutions

### Delete Columns to Make Sorted

- **Problem:** Delete Columns to Make Sorted 
- **Platform:** LeetCode  
- **Language:** Java  
- **Solution Link:** [View on LeetCode](https://leetcode.com/problems/delete-columns-to-make-sorted/submissions/2208009051)

#### Code
```java
class Solution {
    public int minDeletionSize(String[] strs) {
        int count = 0;
        int n = strs[0].length();
        int j = 0;
        while (j < n) {
            for (int i = 0; i < strs.length - 1; i++) {
                char c = strs[i].charAt(j);
                char t = strs[i + 1].charAt(j);
                if ((int) c > (int) t) {
                    count++;
                    break;
                }
            }
            j++;
        }
        return count;
    }
}
```
