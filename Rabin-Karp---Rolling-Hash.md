[**718. Maximum Length of Repeated Subarray**](https://leetcode.com/problems/maximum-length-of-repeated-subarray)     
Rabin Karp, Rolling hash, binary search.

Intuition:    
1. One way to solve is Dynamic programming 
2. We can guess for longest subarray size and do our binary search.

Observation:     
1.) we can slide in both array and can check for all hashes generated to check if there is some common substring.

<details> 
  <summary>  Rabin Karp Rolling Hash + binary search  nlogn solution  </summary>   

```C++
class Solution {
public:
    
    bool isOkay(string& AA, string& BB, int k) {
        unordered_set<string> mp;
        for (int i=0; i + k <= AA.size(); i++) 
            mp.insert(AA.substr(i,k));

        for (int i=0; i+k <= BB.size(); i++) {
            if (mp.count(BB.substr(i,k))) return true;
        }
        
        return false;
    }
    int findLength(vector<int>& A, vector<int>& B) {
        
        string AA, BB;
        for (int ele: A) AA += ('0' + ele);
        for (int ele: B) BB += ('0' + ele);
        int res = 0;
        int lo = 0 , hi = A.size();
        while (lo <= hi) {
            int mid = (lo + (hi-lo)/2);
            if (isOkay(AA, BB, mid)) {
                res = mid;
                lo = mid + 1;
            } else hi = mid - 1;
        }
        
        return res;
        
    }
};
```

</details>   

<details> 
  <summary>  Standard DP Solution  n^2  </summary>   

```C++
class Solution {
public:
    int findLength(vector<int>& A, vector<int>& B) {
        
        int m = A.size(), n = B.size();
        vector<vector<int>> dp(m+1, vector<int>(n+1, 0));
        int best = 0;
        for (int i=1; i<=m; i++) {
            for (int j=1; j<=n; j++) {
                if (A[i-1] == B[j-1])
                    dp[i][j] = dp[i-1][j-1] + 1;
                best = max (best, dp[i][j]);
            }
        }
        
        return best;
    }
};
```

</details>   