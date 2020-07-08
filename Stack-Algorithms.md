Welcome to Stack problems

[**739. Daily Tempratures**](https://leetcode.com/problems/daily-temperatures/)  

Intuition
1. Similar to finding Next greater element towards my right.
2. Maintain a stack in decreasing order 

Observation
1. In this type of question either we maintain stack in increasing or decreasing order
2. when we encounter a number either we know the answer or we create nesting problem.
3. Once we know the solution we close that solution and try to close further more solutions if we can.

<details>
<summary> Using Stack </summary>

```cpp
class Solution {
public:
    vector<int> dailyTemperatures(vector<int>& T) {
        stack<int> st;
        vector<int> ans(T.size(),0);
        for (int i=0; i<T.size(); i++) {
            if (st.empty()) st.push(i);
            else {
                while (st.size() > 0 && T[i] > T[st.top()]) {
                    ans[st.top()] = i - st.top(); // offset from current
                    st.pop();
                }
                st.push(i);
            }
        }
        
        return ans;
    }
};
```