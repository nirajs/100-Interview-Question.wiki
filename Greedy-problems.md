Welcome to Greedy Algoritms

[**759. Employee Free time**](https://leetcode.com/problems/employee-free-time/)  

Intitution
1. Similar to interval scheduling problem
2. Here we need to sort base on start time.

Observation
1. Some times it is transform the input such as map for code clarity
2. Using Sort is also fine but it require one more transformation of input data.

<details>
<summary> Sorted Order with Map </summary>

```cpp
class Solution {
public:
    vector<Interval> employeeFreeTime(vector<vector<Interval>> schedule) {
        map<int,int> mp;
        vector<Interval> ans;
        for (auto employee: schedule) 
            for(auto slot: employee) 
                mp[slot.start] = max (mp[slot.start], slot.end);
                 
        int end = mp.begin()->second;
        for (auto it: mp){
            if (it.first > end) 
                ans.push_back({end, it.first});
            end = max(end, it.second);   
        }
        
        return ans;       
    }
};
```
</details>

<details>
<summary> Sorted order with priority queue </summary>

```cpp
class Solution {
public:
    vector<Interval> employeeFreeTime(vector<vector<Interval>> schedule) {
        using p = pair<int,int>;
        priority_queue< p, vector<p>, greater<p> > pq;
        vector<Interval> ans;
        for (auto employee: schedule) 
            for(auto slot: employee) 
                pq.push({slot.start, slot.end});
            

        int end = pq.top().second;
        while(!pq.empty()) {
            auto it = pq.top(); pq.pop();
            if (it.first > end) 
                ans.push_back({end, it.first});
            end = max(end, it.second);   
        }
        
        return ans;       
    }
};
```
</details>
