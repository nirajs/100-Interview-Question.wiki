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

[**1463. Cherry pickup**](https://leetcode.com/problems/cherry-pickup-ii/)  

Observation   
1.) Use dynammic programming, define DP[r][c1][c2]: The maximum cherries that both robots can take starting on the rth row, and column j1 and c2 of Robot 1 and 2 respectively.   
2.) Similar Problem  https://leetcode.com/problems/cherry-pickup/   

<details>
<summary> 3D DP solution.
</summary>

```cpp
class Solution {
public:
    int cherryPickup(vector<vector<int>>& grid) {
        int m = grid.size(), n = grid[0].size();
        vector<vector<vector<int>>> dp(m, vector<vector<int>> (n, vector<int> (n, INT_MIN)));
        
        dp[0][0][n-1] = grid[0][0] + grid[0][n-1];
        
        for (int r=1; r<m; r++){
            for (int c1=0; c1<n; c1++) {
                for (int c2=0; c2<n; c2++) {
                      
                    int tmp = INT_MIN;
                    for (int i: {1,0,-1})
                    for (int j: {1,0,-1}) {      
                        if (c1 + i < 0 || c2 + j < 0 || c1 + i>= n || c2 + j>= n) continue;
                        tmp = max (tmp, dp[r-1][c1+i][c2+j]);
                    }
                    dp[r][c1][c2] = tmp + grid[r][c1] ;
                    if (c1 != c2) dp[r][c1][c2] +=  grid[r][c2];
                    
                }
            }
        }
        
        int res = 0;
        for (int i=0; i<n; i++) {
            for (int j=0; j<n; j++){
                res = max (res, dp[m-1][i][j]);
            }
        }
        
        return res;     
    }
};
```
</details>