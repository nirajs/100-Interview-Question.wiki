
Fenwick / BIT Tree Implementation

Applications
1.) Inversions
2.) Find kth smallest number with in logn time.
```C++
class Ftree {
    vector<int> tree;
    public:

    Ftree(int n) {
        tree.resize(n);
    }
    
    void update(int index, int val)  {
        while (index < tree.size()) {
            tree[index] += val;
            index += index & - index;
        }
    }
    
    int preFixSum(int index) {
        int result = 0;
        while (index > 0) {
            result += tree[index];
            index -= index & -index;
        }
        return result;
    }
    
    int rangeSum(int i , int j) { // including [i,j]
        return preFixSum(j) - preFixSum(i-1);
    }
    
};


int main() {
    Ftree tree(10);
    tree.update(2,1);
    tree.update(3,1);
    tree.update(5,1);
    
    cout << tree.preFixSum(2) << endl;
    cout << tree.rangeSum(2,5) << endl;
}
```