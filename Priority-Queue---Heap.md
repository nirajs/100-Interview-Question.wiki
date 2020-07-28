Welcome to Priroity queue Questions  
[**692. Top K Frequent Words**](https://leetcode.com/problems/top-k-frequent-words/)   

Intuition
1.) One we have frequency map we have two option to go with min heap or max heap.  
2.) in min heap we can always reject the smallest one which will not part of top K at end  
3.) Min heap has better time complexity of nlog(k) vs nlog(n) for max heap.  

Observation.  
1.) as comparative is not very straight forward we need to compare on frequency and ordering of string so we make our our customer comperator.  
2.) while creating comparator assume which element you want at top return true.  
3.) At the end its has top K element but in reverse order.  


<details>  
<summary> map and priority queue </summary>  

```C++
class Solution {
public:
    struct comp {
      
        bool operator()(const pair<int,string>& a, const pair<int,string>& b) {
            
            if (a.first != b.first) return a.first > b.first;
            return a.second < b.second;
            
        }
    };
    vector<string> topKFrequent(vector<string>& words, int k) {
        
        unordered_map<string,int> mp;
        for (auto word: words) mp[word]++;
        
        priority_queue<pair<int,string>, vector<pair<int,string>>, comp> pq;
        vector<string> res;
        
        for (auto ele: mp) {
            pq.push({ele.second, ele.first});   
            if (pq.size() > k) pq.pop();
        }
        
        while(!pq.empty()) {
            res.push_back(pq.top().second);
            pq.pop();
        }
        reverse(res.begin(), res.end());
        return res;
    }
};
```

</details>

