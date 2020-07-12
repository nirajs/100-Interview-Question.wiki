[**743. Network Delay Time**](https://leetcode.com/problems/network-delay-time/)   
Dijkstra, set

Link to DijKastra Algo   
http://e-maxx.ru/algo/dijkstra_sparse

Intuition:  
1. This problem is same as find shorter distance path.  
2. Implement standard Dijkstra Algorithm  

Observation:  
1. Count Number of Nodes for checking connectivity.  
2. Implementing que via set. We can update by deleting and inserting.  
3. Seperate our child and len for code clarity.  

<details> 
  <summary>  DijKstra Solution  </summary>    

```C++   
class Solution {
public:
    int networkDelayTime(vector<vector<int>>& times, int N, int K) {
        vector<vector<pair<int,int>>> adj(N+1);
       
        for (int i=0; i<times.size(); i++)
        adj[times[i][0]].push_back({times[i][1],times[i][2]});

        set<pair<int,int>> que;
        vector<int> dis(N+1,INT_MAX);
        dis[K] = 0;
        que.insert({0,K});
        int count = 0;
        while (!que.empty()) {
            int node = que.begin()->second ; que.erase(que.begin());
            count ++ ;
            for (auto v: adj[node]) {
                int child = v.first;
                int len = v.second;
                if (dis[child] > dis[node] + len) {
                    que.erase({dis[child], child});
                    dis[child] = dis[node] + len;
                    que.insert({dis[child], child});
                }
            }
        }
        
        // Not connected return -1
        if (count != N) return -1;
        return *max_element(dis.begin()+1, dis.end());
    }
};
```
</details>

[**1514. Path with Maximum Probability**](https://leetcode.com/problems/path-with-maximum-probability/)   
Dijkstra, set

Intuition:  
1. This problem is same as find shorter distance path.  
2. Implement standard Dijkstra Algorithm  

Observation:  
1. Here path is maximum it will work because of greedy nature of Dijkstra algo
2. Observe we need priority queue with decreasing order 
3. Separate our child and len for code clarity.  

<details> 
  <summary>  DijKstra Solution  </summary>    

```C++
class Solution {
public:
    double maxProbability(int n, vector<vector<int>>& edges, vector<double>& succProb, int start, int end) {
        vector<vector<pair<int,double>>> adj(n);
        for (int i=0; i<edges.size(); i++) {
            adj[edges[i][0]].push_back({edges[i][1], succProb[i]});
            adj[edges[i][1]].push_back({edges[i][0], succProb[i]});
        }
        
        // this is important here we need largest value first
        set<pair<double,int>, greater<pair<double,int>>> que;
        vector<double> dis(n,0);
        dis[start] = 1;
        que.insert({dis[start], start});
            
        while (!que.empty()) {
            int node = que.begin()->second; que.erase(que.begin());
            if (node == end) return dis[node];
            for (auto v: adj[node]) {
                int child = v.first;
                double len = v.second;
                if (dis[child] < len*dis[node]) {
                    que.erase({dis[child], child});
                    dis[child] = len*dis[node];
                    que.insert({dis[child], child});
                }
            }
        }
        
        return dis[end];   
    }
};
```
</details>