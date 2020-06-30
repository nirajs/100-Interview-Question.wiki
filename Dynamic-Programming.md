[**1027. Longest Airthematic sequence**](https://leetcode.com/problems/longest-arithmetic-sequence/)  

Intuition
1. Similar to LIS
2. DP[i][diff] = ending at index i with diff what is the max length of AP
3. DP[j][diff] where j > i check if DP[j][diff] = DP[i][diff] + 1
4. We can only extend current sequence ending at j by one if we have same sequence with some i 

Observation
1. vector of map is better as we need sparse matrix;
2. Can be calculated with both forward and backward traversal of array.

<details>
<summary> Dynamic Programming </summary>

```cpp
int longestArithSeqLength(vector<int>& A) {
        
        int n = A.size();
        if (n <= 2) return n;
        
        // DP[i][diff] = ending at index i with diff what is the max length of AP
        vector<unordered_map<int,int>> dp(n);
        int ans = 2;
        for(int i=0; i<n; i++) {
            for(int j=i+1; j<n; j++) {
                
                int diff = A[j] - A[i];
                if (dp[i].count(diff) > 0) {
                    dp[j][diff] = dp[i][diff] + 1;
                } else 
                    dp[j][diff] = 2;
                ans = max (ans, dp[j][diff]);  
            }
        }
        return ans; 
    }
};
```
</details>