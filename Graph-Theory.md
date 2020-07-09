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

[**1263. minimum-moves-to-move-a-box-to-their-target-location**](https://leetcode.com/problems/minimum-moves-to-move-a-box-to-their-target-location/)    
0 - 1 BFS, State Model   
https://leetcode.com/problems/minimum-moves-to-move-a-box-to-their-target-location/


Intuition:  
1. We need to Model given problem into graph.
2. Node is (Px, Py, Bx, By) with edge weight 0 if only player moved and edge weight 1 if stone moved.
3. Good candidate to think about 0 - 1 BFS

Observation:  
1. We use dequeue instead of queue. push_front 0 weight edges push_back 1 weight edges.
2. we use string value of 4 tuple coordinates for hashing.
3. Advance: we can reduced state by just storing Bx, By * 4  // 4 position of person.

<details> 
  <summary>  BFS solution with dequeue  </summary> 

```cpp
struct Node {
    pair<int,int> player,box;
    int dist;
    Node(pair<int,int> p, pair<int,int> b, int d): player(p), box(b), dist(d) {}
};


class Solution {
set<string> vis;
string hash(pair<int,int> player, pair<int,int> box) {
    string key = to_string(player.first) + ":" + to_string(player.second) + ":" +
        to_string(box.first) + ":" + to_string(box.second);
    //vis.insert(key);
    return key;
}
    
public:
    int minPushBox(vector<vector<char>>& grid) {
        int m = grid.size(), n = grid[0].size();
        pair<int,int> player, box, target;
        for (int i=0; i<m; i++) {
            for(int j=0; j<n; j++) {
                if (grid[i][j] == 'S') player = {i,j};
                if (grid[i][j] == 'B') box = {i,j};
                if (grid[i][j] == 'T') target = {i,j};
            }
        }

        deque<Node> que;
        que.push_back(Node(player,box,0));
        vis.insert(hash(player,box));
        vector<pair<int,int>> dir = {{1,0}, {-1,0}, {0,1} , {0,-1}};
        
        while (!que.empty()) {
            auto curNode = que.front(); que.pop_front();
            if (curNode.box.first == target.first && curNode.box.second == target.second) {
                return curNode.dist;
            }
            
            for (int i=0; i<4; i++) {
                int boxX = curNode.box.first , boxY = curNode.box.second;
                int dist = curNode.dist;
                int px = curNode.player.first + dir[i].first;
                int py = curNode.player.second + dir[i].second;
                if (px < 0 || py < 0 || px >= m || py >=n || grid[px][py] == '#') continue;
                if (px == curNode.box.first && py == curNode.box.second) {
                   boxX +=  dir[i].first;
                   boxY += dir[i].second;
                   dist++;
                } // else nothing
                string key = hash({px, py}, {boxX, boxY});
                if (boxX < 0 || boxY < 0 || boxX >= m || boxY >= n || grid[boxX][boxY] == '#' || vis.find(key) != vis.end())
                    continue;

                vis.insert(key);
                if (dist == curNode.dist) 
                    que.push_front(Node({px,py}, {boxX, boxY}, dist));  
                else 
                    que.push_back(Node({px,py}, {boxX, boxY}, dist));     
            }
        }
        
        return -1;
    }
};

```
</details>


[**1376. Time Needed to Inform All Employees:**](https://leetcode.com/problems/time-needed-to-inform-all-employees/)     
<details>
 <summary> 
 Depth of tree. Here the graph is tree.
 </summary>

Intuition:   
1.) Depth of n-array tree   
2.) Model this as graph and do dfs to get depth of tree.   

Observation   
1.) Depth is maximum of all depth of all child.  
2.) Notice we are returning value in dfs.  

```cpp
class Solution {
public:
    
    int dfs(int node, vector<vector<int>>& adj, vector<int>& time) {
        int depth = 0;
        for (int child: adj[node]) {
            depth = max (depth, dfs(child, adj, time));
        }
        
        return depth + time[node];
    }
    
    int numOfMinutes(int n, int headID, vector<int>& manager, vector<int>& informTime) {
        
        vector<vector<int>> adj(n);
        for (int i=0; i<manager.size(); i++) {
            if (manager[i] == -1) continue;
            adj[manager[i]].push_back(i);
        }
        
        return dfs(headID, adj, informTime);  
    }
};
```

</details>
