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
