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
</details>

[**85. Maximal Rectangle**](https://leetcode.com/problems/maximal-rectangle/)  

Intuition
1. We know how to calculate largest rectangle in histogram.  
2. for each row or column we can calculate largest rectangle. height will be row/ column wise RLE.  

Observation for histogram  
- 1.) Maintain a stack in increasing order  
- 2.) Whenever there is element to process which smaller than top of stack  
   - a.) the top element can only expand towards its right  
   -  b.) as the left heights are all smaller.  
   -  c.) Gap created will be larger than top of stack.  
- 3.) Get max area rectangle from top and move continue   

<details>
<summary> Using Stack Histogram as prerequisite </summary>

```cpp
class Solution {
public:
    int getHistogram(vector<int>& heights) {
        int n = heights.size(), result = 0;
        stack<int> st;
        for (int i=0; i<n; i++) {
            while (!st.empty() && heights[st.top()] > heights[i]) {
                int h = heights[st.top()];
                st.pop();
                int l = st.empty() ? -1 : st.top();
                result = max (result, h*(i-l-1));
            }
            st.push(i);
        }
        
        return result;
    }
    int maximalRectangle(vector<vector<char>>& matrix) {
        
        if (matrix.empty()) return 0;
        int r = matrix.size(), c = matrix[0].size();
        vector<int> heights(c+1,0);
        int best = 0;
        for (int i=0; i<r; i++) {
            for (int j=0; j<c; j++){
                if (matrix[i][j] == '0') heights[j] = 0;
                else heights[j]++ ;
            }
            best = max(best, getHistogram(heights));
        }
        return best;
    }
};
```

</details>