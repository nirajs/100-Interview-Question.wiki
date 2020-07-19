
Welcome to Advance Data Theory :)

[**399. Evaluate Division**](https://leetcode.com/problems/evaluate-division/)     
Disjoint set union, Floyd Warshall , dfs/bfs

Intuition:    
1. a/b * b/c * c/d  => a/d 
2. Good Idea to apply Floyd here or Disjoint set union.

Observation:     
1.) for using adj matrix we have used  two dimensional unordered_map to handle string as nodes. 

<details> 
  <summary>  Flyod Warshall Algorithm  </summary>   

```C++
class Solution {
public:
    vector<double> calcEquation(vector<vector<string>>& equations, vector<double>& values, vector<vector<string>>& queries) {
        
        // Standard Flyod warshall style
        unordered_map<string, unordered_map<string , double>> adj;
        
        for (int i=0; i<equations.size(); i++) {
            auto &p = equations[i];
            adj[p[0]][p[1]] = values[i];
            adj[p[1]][p[0]] = 1/values[i];
            adj[p[0]][p[0]] = adj[p[1]][p[1]] = 1.0;
        }
        
        /*
        for (int k=0; k<n; k++)
        for (int i=0; i<n; i++)
        for (int j=0l j<n; j++)
        adj[i][j] = min (adj[i][j], adj[i][k] + adj[k][j]);
        */
        for (auto &k: adj) // this will run number of nodes times
            for (auto &i: adj[k.first])
                for (auto &j: adj[k.first])
                    adj[i.first][j.first] = adj[i.first][k.first] * adj[k.first][j.first]; 
        
        vector<double> res;
        for (auto &q: queries) {
            // Imp check entries in the map
            if (adj.count(q[0]) && adj[q[0]].count(q[1])) res.push_back(adj[q[0]][q[1]]);
            else res.push_back(-1);
        }
        return res;
        
    }
};
```

</details>   