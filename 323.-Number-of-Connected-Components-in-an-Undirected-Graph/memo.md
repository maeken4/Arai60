# step1
無向グラフの連結成分を求める問題。エッジが引数で与えられる。
隣接リストに持ち替え、発見済みのノードを管理しつつBFSで探索した。
nodeの数をn, edgeの数をeとすると、隣接リスト構築で、
時間計算量: O(n+e) 
空間計算量: O(n+e)

```cpp
class Solution {
public:
    int countComponents(int n, const std::vector<std::vector<int>>& edges) {
        if (n == 0) {
            return 0;
        }

        std::vector<std::vector<int>> graph(n);
        for (const auto& edge: edges) {
            graph[edge[0]].push_back(edge[1]);
            graph[edge[1]].push_back(edge[0]);
        }

        int connected_component = 0;
        std::set<int> seen_nodes;

        for (int i = 0; i < n; ++i) {
            if (seen_nodes.contains(i)) {
                continue;
            }

            ++connected_component;
            std::queue<int> nodes;
            seen_nodes.insert(i);
            nodes.push(i);

            while (!nodes.empty()) {
                int node = nodes.front();
                nodes.pop();

                for (const int next_node : graph[node]) {
                    if (seen_nodes.contains(next_node)) {
                        continue;
                    }

                    seen_nodes.insert(next_node);
                    nodes.push(next_node);
                }
            }
        }

        return connected_component;
    }
};
```
