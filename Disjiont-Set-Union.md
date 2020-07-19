
Welcome to Advance Data Theory :)

[**737. Sentence Similarity II**](https://leetcode.com/problems/sentence-similarity-ii/)     
Disjoint set union.

Intuition:    
1. As similarity is transitive we can use DSU to group similar words.    
2. for each word we have representation leader of word for all similar word.  

Observation:     
1.) Note here we have used string as node in DSU with help of unordered map  

<details> 
  <summary>  Disjoint Set Union  </summary>   

```C++

class DSU {
  unordered_map<string, string> mp;
  public:
  DSU(vector<vector<string>>& pairs) {
      for (auto ele: pairs) {
          mp[ele[0]] = ele[0];
          mp[ele[1]] = ele[1];
      }
      
      for (auto ele: pairs) {
          merge(ele[0], ele[1]);
      }
  }
             
  string find(string s) {
      if (mp[s] == s) return s;
      return mp[s] = find(mp[s]);
  }
             
  void merge(string a, string b) {
      string pa = find(a);
      string pb = find(b);
      
      if (pa == pb) return;
      // fill in your rank logic here.
      mp[pa] = pb;
      return ;
  }
    
};

class Solution {
public:
    bool areSentencesSimilarTwo(vector<string>& words1, vector<string>& words2, vector<vector<string>>& pairs) {
        DSU graph(pairs);
        if (words1.size() != words2.size()) return false;
        
        for (int i=0; i<words1.size(); i++) {
            if (graph.find(words1[i]) != graph.find(words2[i])) return false;
        }
        
        return true;
   
    }
};
```

</details>   