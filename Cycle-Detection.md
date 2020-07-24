
[**207. Course Schedule**](https://leetcode.com/problems/course-schedule/)

Cycle detection in directed graph.

Intuition.    
1.) Do a dfs if we land on some active path we got a cycle.   
2.) Of if there is a back edge we have a cycle.   
3.) Do a topological ordering if ordering not found there would be a cycle.

Observation


<details> 
<summary> DFS method to detect cycle </summary>

```C++
class Solution {
public:
    
    bool cycle(int node, vector<vector<int>>&adj, unordered_set<int>& vis) {
        
        vis.insert(node);
        for (int child: adj[node]) {
            if (vis.count(child) == 0 && cycle(child, adj, vis)) return true;
            if (vis.count(child) > 0) return true;
        }
        vis.erase(node);
        return false;
    }
    bool canFinish(int n, vector<vector<int>>& prerequisites) {
        
        vector<vector<int>> adj(n);
        for (auto edge: prerequisites) {
            adj[edge[1]].push_back(edge[0]);
        }
        
        unordered_set<int> vis;
        for (int i=0; i<n; i++) {
            if (cycle(i, adj, vis)) return false;
        }
        
        return true;
    }
};
```
</details>

<details> 
<summary> BFS method to detect cycle if not find a topological order than must have been cycle </summary>

```C++
class Solution {
public:
    // now cycle detetion with bfs
    bool canFinish(int n, vector<vector<int>>& edges) {
        vector<vector<int>> adj(n);
        vector<int> indegree(n,0);
        queue<int> que;
        vector<int> vis(n);  
        
        for (auto edge: edges) {
            adj[edge[1]].push_back(edge[0]);
            indegree[edge[0]]++;
        }
        
        for (int i=0; i<n; i++) {
            if (indegree[i] == 0) {
                que.push(i);
                vis[i] = 1;
            }  
        }
        
        // Total Nodes to process if total == 0  we got one topological ordering.
        int total = n;
        while (!que.empty()) {
            int sz = que.size();
            for (int i=0; i<sz; i++) {
                auto node = que.front(); que.pop();
                total --;
                for (int child: adj[node]) {
                    if (vis[child]) return false;
                    indegree[child]--;
                    if (indegree[child] == 0) {
                        que.push(child);
                        vis[child] = 1;
                    }
                }
            }
        }
        
        return total == 0;
    }
};
```
</details>