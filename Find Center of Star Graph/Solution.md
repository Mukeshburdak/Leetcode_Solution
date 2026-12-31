## LeetCode Solutions

### Find Center of Star Graph

- **Problem:** Find Center of Star Graph
- **Platform:** LeetCode  
- **Language:** Java  
- **Solution Link:** [View on LeetCode](https://leetcode.com/problems/find-center-of-star-graph/submissions/2228977975)

#### Code
```java
class Solution {
    public int findCenter(int[][] edges) {
        if (edges[0][0] == edges[1][0]) {
            return edges[0][0];
        }
        if (edges[0][0] == edges[1][1]) {
            return edges[0][0];
        }
        if (edges[0][1] == edges[1][0]) {
            return edges[0][1];
        }
        if (edges[0][1] == edges[1][1]) {
            return edges[0][1];
        }
        return 1;
    }
}
```
