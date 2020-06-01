Welcome to Graph Theory :)

[**200. Number of Islands:**](https://leetcode.com/problems/number-of-islands/)     
  
Intuition:  
1. We need to find number of connected components in un-directed graph.
2. We can use DFS (recursion) or non recursive solution with BFS or DFS (stack).  

Observation:  
1. Direction Vector can make code look clean.
2. Queue and Stack solution are exactly the same you can swap Queue with Stack or vice versa.


<details> 
  <summary>  Recursive Solution  </summary> 
  
```cpp
// Recursive Solution
class Solution {
public:
    void dfs(int i, int j, vector<vector<char>>& grid, vector<vector<bool>>& vis) {
        
        int r = grid.size(), c = grid[0].size();
        if (i < 0 || j < 0 || i>= r || j>= c ) return;
        if (vis[i][j] == 1 || grid[i][j] == '0') return;
        vis[i][j] = 1;
        
        dfs(i-1,j,grid,vis);
        dfs(i+1,j,grid,vis);
        dfs(i,j-1,grid,vis);
        dfs(i,j+1,grid,vis);
    }
    
    int numIslands(vector<vector<char>>& grid) {
        
        if (grid.empty()) return 0;
        int n = grid.size(), m = grid[0].size();
        int cc = 0;
        vector<vector<bool>> vis(n,vector<bool>(m,0));
        
        for(int i=0; i<grid.size(); i++) {
            for (int j=0; j<grid[0].size(); j++) {
                if (vis[i][j] != 0 || grid[i][j] == '0') continue;
                dfs(i,j,grid,vis);
                cc++;
            }
        }
        return cc;
        
    }
};
```
</details>
  
<details> 
  <summary>  BFS solution </summary> 
  
```c++
// BFS solution
class Solution {
public:
    int numIslands(vector<vector<char>>& grid) {
        
        if (grid.empty()) return 0;
        int r = grid.size(), c = grid[0].size();
        vector<vector<bool>> vis(r, vector<bool>(c,0));
        queue<pair<int,int>> q;
        int cc = 0;
        vector<pair<int,int>> dir = {{-1,0} , {1,0} , {0,1} , {0,-1}};
        for (int i=0; i<r; i++) {
            for (int j=0; j<c; j++) {
                
                if (vis[i][j] == 1 || grid[i][j] == '0') continue;
                q.push({i,j});
                vis[i][j] = 1;
                cc++;
                
                while (!q.empty()) {
                    pair p = q.front(); q.pop();
                    int x = p.first;
                    int y = p.second;
                    for (int i=0; i<4; i++) {
                        int dx = x + dir[i].first;
                        int dy = y + dir[i].second;
                        if (dx <0 || dx >= r || dy < 0 || dy >= c ) continue;
                        if (grid[dx][dy] == '0' || vis[dx][dy] == 1) continue;
                        vis[dx][dy] = 1;
                        q.push({dx,dy});
                    }
                }
            }
        }
        return cc;
        
    }
};
```
</details>
  
<details> 
  <summary> Stack Solution </summary> 

```c++
// Stack Solution
class Solution {
public:
    int numIslands(vector<vector<char>>& grid) {
        
        if (grid.empty()) return 0;
        int r = grid.size(), c = grid[0].size() , cc = 0;
        vector<vector<bool>> vis(r, vector<bool>(c,0));
        stack<pair<int,int>> st;
        vector<pair<int,int>> dir = {{-1,0} , {1,0} , {0,1} , {0,-1}};
        for (int i=0; i<r; i++) {
            for (int j=0; j<c; j++) {
                if (vis[i][j] == 1 || grid[i][j] == '0') continue;
                st.push({i,j});
                vis[i][j] = 1;
                cc++;
                while (!st.empty()) {
                    pair p = st.top(); st.pop();
                    int x = p.first;
                    int y = p.second;
                    for (int i=0; i<4; i++) {
                        int dx = x + dir[i].first;
                        int dy = y + dir[i].second;
                        if (dx <0 || dx >= r || dy < 0 || dy >= c ) continue;
                        if (grid[dx][dy] == '0' || vis[dx][dy] == 1) continue;
                        vis[dx][dy] = 1;
                        st.push({dx,dy});
                    }
                }
            }
        }
        return cc;
        
    }
};
```
</details>
