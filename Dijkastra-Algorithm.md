[**315. Count of Smaller Numbers After Self:**](https://leetcode.com/problems/count-of-smaller-numbers-after-self/submissions/)   
Inversion Count, BIT Tree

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
</Summary>