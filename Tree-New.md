[** 958. Check Completeness of a Binary Tree**] (https://leetcode.com/problems/check-completeness-of-a-binary-tree/)

Observation
1. check llh lrh rlh rrh and work with example
<details>   
<summary> linear time solution with going left subtree or right subtree </summary>   

```C++
/**
 * Definition for a binary tree node.
 * struct TreeNode {
 *     int val;
 *     TreeNode *left;
 *     TreeNode *right;
 *     TreeNode() : val(0), left(nullptr), right(nullptr) {}
 *     TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
 *     TreeNode(int x, TreeNode *left, TreeNode *right) : val(x), left(left), right(right) {}
 * };
 */
class Solution {
public:
    
    int getLeftHeight(TreeNode *root) {
        int length = 0;
        if (!root) return 0;
        while (root->left) {
            length ++;
            root = root->left;
        }
        return length;
    }
    
    int getRightHeight(TreeNode *root) {
        int length = 0;
        if (!root) return 0;
        while (root->right) {
            length ++;
            root = root->right;
        }
        return length;
    }

    bool isCompleteTree(TreeNode* root) {
        if (!root) return true;
        
        int llh = getLeftHeight(root->left);
        int lrh = getRightHeight(root->left);
        int rlh = getLeftHeight(root->right);
        int rrh = getRightHeight(root->right);
        
        if (abs(llh - rrh) > 1 || rrh > rlh || llh < lrh || lrh < rlh ) return false;
        
        if (root->left == NULL && root->right != NULL) return false;
        
        return isCompleteTree(root->left) && isCompleteTree(root->right);
    }
};
```   

</details>