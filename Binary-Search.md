Welcome to Binary Search

[**378. Kth Smallest Element in a Sorted Matrix:**](https://leetcode.com/problems/kth-smallest-element-in-a-sorted-matrix/)  

Intuition:  
1. Here we can search on Range and reduce of range with some observation.
2. Given a value x we can find number of element which is smaller or equal than x (# <= x). 

Observation:  
1. Range is betweeen mat[0][0] - mat[row][col]
2. Never rely on returning low or high or some hack 
3. always assume what your range and where can be your potential answer just update the answer on the fly in binary search.
4. Just use one template to rule them all.

Binary Search Template
1.) Always have low <= high
2.) Never return low or high
3.) always update your potential answer  ( eg. lower_bound, upper_bound or last matching element etc)
4.) Be careful when selecting in your initial range (low, high)
5.) Think carefully about how to reduce search space. and update answer properly. 

<details> 
  <summary>  Binary Search on Range  </summary> 

```cpp
class Solution {
public:
    
    int countSmall(vector<vector<int>>& matrix, int val) {
        int m = matrix.size(), n = matrix[0].size();
        int row = 0, col = n-1;
        int count = 0;
        while (row < m and col >= 0) {
            int ele = matrix[row][col];
            // imp include element
            if (val >= ele) {
                count += col + 1;
                row++;
            } else col--;  
        }
        return count;
    }
    
    int kthSmallest(vector<vector<int>>& matrix, int k) {
    
        int m = matrix.size(), n = matrix[0].size();
        int lo = matrix[0][0], hi = matrix[m-1][n-1];
        int ans = lo, smallerCount = 0; // Default answer is low
        
        while ( lo <= hi) {
            int mid = (lo + (hi -lo)/2);
            
            // find smaller element of mid
            //cout << smallerCount << endl;
            smallerCount = countSmall(matrix, mid);
            cout << mid << " " << smallerCount << endl;
            // even count == k go left to as mid might not be kth smallest
            // think it as finding lower_bound
            if (smallerCount < k) {
                lo = mid + 1;
                ans = lo;

            } else {
                hi = mid - 1;
            }
        }
        return ans;  
    }
};
```

</details>

<details> 
  <summary>  Priority Queue Solution  </summary> 

```cpp
    /* 
    Think it as of merging k sorted list and finding kth smallest
    Either insert all first element of all row and repeat
    Either insert all first element of all col and repeat
    */
int kthSmallest(vector<vector<int>>& matrix, int k) {
        
        multiset<pair<int,pair<int,int>>> mt;
        int n = matrix.size();
        for (int i=0; i<n; i++) mt.insert({matrix[i][0],{i,0}});
        for (int i=0; i<k-1; i++) {
            auto it = *mt.begin(); mt.erase(mt.begin());
            int x = it.second.first;
            int y = it.second.second;
            if (y + 1 < n) mt.insert({matrix[x][y+1], {x,y+1}});
        }
        return mt.begin()->first;
    }
```
</details>
