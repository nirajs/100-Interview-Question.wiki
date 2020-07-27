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
            smallerCount = countSmall(matrix, mid);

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



[**34. Find First and Last Position of Element in Sorted Array**](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/)  

Intuition:  
1. Here we can search on Range and reduce of range with some observation.
2. Given a value x we can find number of element which is smaller or equal than x (# <= x). 

Binary Search Template
1.) Always have low <= high
2.) Never return low or high
3.) always update your potential answer as res ( eg. lower_bound, upper_bound or last matching element etc)
4.) Be careful when selecting in your initial range (low, high)
5.) Think carefully about how to reduce search space. and update answer properly. 
6.) Initialize the result with some invalid so if nothing found return invalid like here -1;

<details> 
  <summary>  Binary Search of lower bound and upper bound  </summary> 

```cpp
class Solution {
public:
    
    // here lowerboudn is first occurence
    int getLowerBound(vector<int>& nums, int target) {
        int lo = 0, hi = nums.size()-1;
        int res = -1;
        while (lo <= hi) {
            int mid = (lo + (hi - lo)/2 );
            
            if (target > nums[mid]) {
                lo = mid + 1;
            } else {
                hi = mid - 1;
                if (target == nums[mid])
                    res = mid;
            } 
        }
        return res; 
    }
    
    // here upper bound is last occurrence 
    int getUpperBound(vector<int>& nums, int target) {
        int lo = 0, hi = nums.size()-1;
        int res = -1;
        while (lo <= hi) {
            int mid = (lo + (hi - lo)/2 );
            
            if (target >= nums[mid]) {
                lo = mid + 1;
                if (target == nums[mid])
                res = mid;
            } else if ( target < nums[mid]) {
                hi = mid - 1;
            } 
        }
        return res; 
    }
    
    
    vector<int> searchRange(vector<int>& nums, int target) {
        return {getLowerBound(nums, target), getUpperBound(nums, target) }; 
    }
};
```

</details>

[**1060. Missing Element in Sorted Array**](https://leetcode.com/problems/missing-element-in-sorted-array/)  

Intuition:    
1. Given a Index I can know how many elements are missing towards my left.  
2. if more number or equal to K number are missing I will search in left subarray.  
3. if less number than K number are missing in my left I will go right.  

Observation:    
1. missing >= k go left
2. Think why high at end is left side of missing number HINT use copy pen to see.
3. Question is easy if we run one good example  and write the code.


<details>
<summary> Binary Search Solution </summary>

```C++
class Solution {
public:
    int missingElement(vector<int>& A, int k) {
        int lo = 0 , hi = A.size() - 1;
        
        while (lo <= hi) {
            int mid = (hi - (hi-lo)/2);
            int missingLeft = (A[mid] - A[0] + 1) - (mid + 1); // this many number are missing towards my left;
            if (missingLeft >= k) {
                hi = mid - 1;
            } else {
                lo = mid  +1;
            }
        }
        
        // think and run case in copy pen to see why hi will be like leftside 
        int index = hi; // left now missing element is towards my right;
        int missingLeft = (A[index] - A[0] + 1) - (index + 1);
        return A[index] + k - missingLeft;
        
    }
};
```

</details> 