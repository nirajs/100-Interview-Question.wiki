Welcome to Tree Traversal problems

[**1110. Delete Nodes And Return Forest**](https://leetcode.com/problems/delete-nodes-and-return-forest/)  
Update tree, post order traversal

Intuition
1. Post Order Traversal make most sense
2. Ask a Question if I am at node coming from bottom up manner when should I be deleting this one.

Observation
1. Always remember because we want to modify the tree we have to **return TreeNode** something so that we can adjust left and right pointer of nodes.
2. Think which of the traversal order of tree will work here.
3. When I am a node I have the answer for left and right subtree. this is the base of postorder.

<details>
<summary> Using PostOrder traversal</summary>

```cpp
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
    TreeNode* helper(TreeNode* root, set<int>& st, vector<TreeNode*>& res) {
        if (!root) return root;
        
        root->left = helper(root->left, st, res);
        root->right = helper(root->right, st, res);
        
        if (st.find(root->val) != st.end()) {
            if (root->left) res.push_back(root->left);
            if (root->right) res.push_back(root->right);
            return NULL;
        }
        return root;
    }
    vector<TreeNode*> delNodes(TreeNode* root, vector<int>& to_delete) {
        
        set<int> st(to_delete.begin(), to_delete.end());
        vector<TreeNode*> res;
        if (root == NULL) return res;
        helper(root, st, res);
        
        if (st.find(root->val) == st.end()) // add root if not in deleted list
        res.push_back(root);
        return res;
        
    }
};
```