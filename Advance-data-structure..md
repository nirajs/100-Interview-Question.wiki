Welcome to Graph Theory :)

[**315. Count of Smaller Numbers After Self:**](https://leetcode.com/problems/count-of-smaller-numbers-after-self/submissions/)   
Inversion Count, BIT Tree

Binary Indexed Tree also called Fenwick Tree provides a way to represent an array of numbers in an array, allowing prefix sums to be calculated efficiently.

links:   
https://www.youtube.com/watch?v=kPaJfAUwViY   
https://www.topcoder.com/community/data-science/data-science-tutorials/binary-indexed-trees/   
https://www.hackerearth.com/practice/notes/binary-indexed-tree-or-fenwick-tree/   

Intuition:  
1. This problem is same as counting Inversions
2. With BIT data structure we can query how many numbers are smaller or larger than self.  

Observation:  
1. Traversing from backward make more sense.
2. Fenwick tree size will be O(max_element) make sure element has index starting from 1 if not normalize.
2. While traversing from backward for counting inversion of x we can query how many elements are from (0, x-1) i.e sum(x-1)
4. we set x = 1 we have encountered number x


<details> 
  <summary>  BIT Tree Solution  </summary> 

```cpp
class Solution {
public:
    vector<int> tree;
    
    // Propogate upwards by going up by value of last set bit
    void update(int i, int val) {
        while ( i < tree.size() ) {
            tree[i] += val;
            i += i & -i;
        }
    }
    
    // Propogate downwards by going down by value of last set bit
    int sum(int i) { 
        int sum = 0;
        while (i > 0) {
            sum += tree[i];
            i -= i & -i;
        }
        return sum;
    }
    
    // that is what fenwick tree is for.
    int range(int i, int j) {
        return sum(j) - sum(i);
    }
    
    
    vector<int> countSmaller(vector<int>& nums) {
        
        // sometimes we need to do cordinate compression
        // [ 5 6 4 -1] -> [3 4 2 1] same effect minimum must be 1 in this implementation.
        normalize(nums);
        int n = nums.size();
        if (n == 0) return {};
        vector<int> ans(n);
        tree.resize(*max_element(nums.begin(), nums.end())+1,0);
        for (int i=n-1; i>=0; i--) {
            ans[i] = sum(nums[i]-1);
            update(nums[i], 1);
        }           
        return ans;
        
    }
    
        void normalize(vector<int>& nums) {
        if (nums.size() == 0) return;
        int minn = *min_element(nums.begin(), nums.end());
        if (minn> 0) return;
        minn = -1*minn; minn++;
        for (int& ele: nums) {
            ele = ele + minn;
            cout << ele << endl;
        }
    }
};
```
</details> 