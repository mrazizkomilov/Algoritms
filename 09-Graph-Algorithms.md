# Graph Algorithms (Graf Algoritmlari)

## Kirish

Graph (Graf) - bu node (vertex) lar va ular orasidagi aloqalar (edge) dan iborat ma'lumotlar tuzilmasi. Graf algoritmlari ko'plab masalalarni hal qilishda ishlatiladi.

## Asosiy Kontseptsiyalar

### Graph Turlari:
1. **Directed Graph**: Yo'naltirilgan (edge bir tomonlama)
2. **Undirected Graph**: Yo'naltirilmagan (edge ikki tomonlama)
3. **Weighted Graph**: Og'irliklarga ega edge lar
4. **Unweighted Graph**: Og'irliksiz edge lar

### Graph Representation (Ko'rinish):

#### 1. Adjacency List (Qo'shni ro'yxat)
```java
// List of lists
List<List<Integer>> graph = new ArrayList<>();

// Map
Map<Integer, List<Integer>> graph = new HashMap<>();
```

#### 2. Adjacency Matrix (Qo'shni matritsa)
```java
int[][] graph = new int[n][n];
```

## Graph Traversal (Grafni ko'rib chiqish)

### 1. Depth-First Search (DFS)

#### Recursive DFS:
```java
public void dfs(int node, List<List<Integer>> graph, boolean[] visited) {
    visited[node] = true;
    System.out.print(node + " ");
    
    for (int neighbor : graph.get(node)) {
        if (!visited[neighbor]) {
            dfs(neighbor, graph, visited);
        }
    }
}
```

#### Iterative DFS (Stack):
```java
import java.util.*;

public void dfsIterative(int start, List<List<Integer>> graph) {
    Stack<Integer> stack = new Stack<>();
    boolean[] visited = new boolean[graph.size()];
    
    stack.push(start);
    
    while (!stack.isEmpty()) {
        int node = stack.pop();
        
        if (visited[node]) continue;
        
        visited[node] = true;
        System.out.print(node + " ");
        
        for (int neighbor : graph.get(node)) {
            if (!visited[neighbor]) {
                stack.push(neighbor);
            }
        }
    }
}
```

### 2. Breadth-First Search (BFS)

```java
import java.util.*;

public void bfs(int start, List<List<Integer>> graph) {
    Queue<Integer> queue = new LinkedList<>();
    boolean[] visited = new boolean[graph.size()];
    
    queue.offer(start);
    visited[start] = true;
    
    while (!queue.isEmpty()) {
        int node = queue.poll();
        System.out.print(node + " ");
        
        for (int neighbor : graph.get(node)) {
            if (!visited[neighbor]) {
                visited[neighbor] = true;
                queue.offer(neighbor);
            }
        }
    }
}
```

## LeetCode Masalalari

### Masala 1: Number of Islands (Medium)
**Muammo**: Grid da nechta orol bor?

```java
class Solution {
    public int numIslands(char[][] grid) {
        if (grid == null || grid.length == 0) {
            return 0;
        }
        
        int count = 0;
        int rows = grid.length;
        int cols = grid[0].length;
        
        for (int i = 0; i < rows; i++) {
            for (int j = 0; j < cols; j++) {
                if (grid[i][j] == '1') {
                    count++;
                    dfs(grid, i, j);
                }
            }
        }
        
        return count;
    }
    
    private void dfs(char[][] grid, int row, int col) {
        int rows = grid.length;
        int cols = grid[0].length;
        
        if (row < 0 || row >= rows || col < 0 || col >= cols || 
            grid[row][col] == '0') {
            return;
        }
        
        grid[row][col] = '0'; // Visited sifatida belgilash
        
        // 4 yo'nalishda qidirish
        dfs(grid, row + 1, col);
        dfs(grid, row - 1, col);
        dfs(grid, row, col + 1);
        dfs(grid, row, col - 1);
    }
}
```

**Murakkablik**: 
- Time: O(m * n)
- Space: O(m * n) - rekursiya stack

---

### Masala 2: Clone Graph (Medium)
**Muammo**: Graph ni klonlang.

```java
import java.util.*;

class Solution {
    private Map<Node, Node> visited = new HashMap<>();
    
    public Node cloneGraph(Node node) {
        if (node == null) {
            return null;
        }
        
        if (visited.containsKey(node)) {
            return visited.get(node);
        }
        
        Node cloneNode = new Node(node.val);
        visited.put(node, cloneNode);
        
        for (Node neighbor : node.neighbors) {
            cloneNode.neighbors.add(cloneGraph(neighbor));
        }
        
        return cloneNode;
    }
}
```

**Murakkablik**: 
- Time: O(V + E)
- Space: O(V)

---

### Masala 3: Course Schedule (Medium)
**Muammo**: Kurslarni o'qish mumkinmi? (Cycle detection)

```java
import java.util.*;

class Solution {
    public boolean canFinish(int numCourses, int[][] prerequisites) {
        List<List<Integer>> graph = new ArrayList<>();
        for (int i = 0; i < numCourses; i++) {
            graph.add(new ArrayList<>());
        }
        
        for (int[] prereq : prerequisites) {
            graph.get(prereq[1]).add(prereq[0]);
        }
        
        // 0 = unvisited, 1 = visiting, 2 = visited
        int[] state = new int[numCourses];
        
        for (int i = 0; i < numCourses; i++) {
            if (state[i] == 0 && hasCycle(graph, i, state)) {
                return false;
            }
        }
        
        return true;
    }
    
    private boolean hasCycle(List<List<Integer>> graph, int node, int[] state) {
        if (state[node] == 1) { // Cycle topildi
            return true;
        }
        if (state[node] == 2) { // Allaqachon ko'rib chiqilgan
            return false;
        }
        
        state[node] = 1; // Visiting
        
        for (int neighbor : graph.get(node)) {
            if (hasCycle(graph, neighbor, state)) {
                return true;
            }
        }
        
        state[node] = 2; // Visited
        return false;
    }
}
```

**Murakkablik**: 
- Time: O(V + E)
- Space: O(V + E)

---

### Masala 4: Word Ladder (Hard)
**Muammo**: Bir so'zdan ikkinchi so'zgacha eng qisqa yo'lni toping.

```java
import java.util.*;

class Solution {
    public int ladderLength(String beginWord, String endWord, List<String> wordList) {
        Set<String> wordSet = new HashSet<>(wordList);
        if (!wordSet.contains(endWord)) {
            return 0;
        }
        
        Queue<String> queue = new LinkedList<>();
        queue.offer(beginWord);
        int level = 1;
        
        while (!queue.isEmpty()) {
            int size = queue.size();
            
            for (int i = 0; i < size; i++) {
                String current = queue.poll();
                
                if (current.equals(endWord)) {
                    return level;
                }
                
                char[] chars = current.toCharArray();
                for (int j = 0; j < chars.length; j++) {
                    char original = chars[j];
                    
                    for (char c = 'a'; c <= 'z'; c++) {
                        if (c == original) continue;
                        
                        chars[j] = c;
                        String newWord = new String(chars);
                        
                        if (wordSet.contains(newWord)) {
                            queue.offer(newWord);
                            wordSet.remove(newWord);
                        }
                    }
                    
                    chars[j] = original;
                }
            }
            
            level++;
        }
        
        return 0;
    }
}
```

**Murakkablik**: 
- Time: O(M * N * 26) - M so'z uzunligi, N so'zlar soni
- Space: O(N)

---

### Masala 5: Pacific Atlantic Water Flow (Medium)
**Muammo**: Qaysi hujayralardan okeanga suv oqishi mumkin?

```java
class Solution {
    public List<List<Integer>> pacificAtlantic(int[][] heights) {
        List<List<Integer>> result = new ArrayList<>();
        int rows = heights.length;
        int cols = heights[0].length;
        
        boolean[][] pacific = new boolean[rows][cols];
        boolean[][] atlantic = new boolean[rows][cols];
        
        // Pacific (yuqori va chap) dan boshlash
        for (int i = 0; i < rows; i++) {
            dfs(heights, pacific, i, 0, Integer.MIN_VALUE);
        }
        for (int j = 0; j < cols; j++) {
            dfs(heights, pacific, 0, j, Integer.MIN_VALUE);
        }
        
        // Atlantic (past va o'ng) dan boshlash
        for (int i = 0; i < rows; i++) {
            dfs(heights, atlantic, i, cols - 1, Integer.MIN_VALUE);
        }
        for (int j = 0; j < cols; j++) {
            dfs(heights, atlantic, rows - 1, j, Integer.MIN_VALUE);
        }
        
        // Ikkalasiga ham yetib boradigan hujayralarni topish
        for (int i = 0; i < rows; i++) {
            for (int j = 0; j < cols; j++) {
                if (pacific[i][j] && atlantic[i][j]) {
                    result.add(Arrays.asList(i, j));
                }
            }
        }
        
        return result;
    }
    
    private void dfs(int[][] heights, boolean[][] visited, 
                    int row, int col, int prevHeight) {
        int rows = heights.length;
        int cols = heights[0].length;
        
        if (row < 0 || row >= rows || col < 0 || col >= cols || 
            visited[row][col] || heights[row][col] < prevHeight) {
            return;
        }
        
        visited[row][col] = true;
        
        dfs(heights, visited, row + 1, col, heights[row][col]);
        dfs(heights, visited, row - 1, col, heights[row][col]);
        dfs(heights, visited, row, col + 1, heights[row][col]);
        dfs(heights, visited, row, col - 1, heights[row][col]);
    }
}
```

**Murakkablik**: 
- Time: O(m * n)
- Space: O(m * n)

---

### Masala 6: Network Delay Time (Medium)
**Muammo**: Barcha node larga signal yetib borish vaqtini toping.

```java
import java.util.*;

class Solution {
    public int networkDelayTime(int[][] times, int n, int k) {
        // Graph yaratish
        Map<Integer, List<int[]>> graph = new HashMap<>();
        for (int[] time : times) {
            graph.putIfAbsent(time[0], new ArrayList<>());
            graph.get(time[0]).add(new int[]{time[1], time[2]});
        }
        
        // Dijkstra's algorithm
        PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[1] - b[1]);
        pq.offer(new int[]{k, 0});
        
        Map<Integer, Integer> dist = new HashMap<>();
        
        while (!pq.isEmpty()) {
            int[] current = pq.poll();
            int node = current[0];
            int time = current[1];
            
            if (dist.containsKey(node)) continue;
            dist.put(node, time);
            
            if (graph.containsKey(node)) {
                for (int[] edge : graph.get(node)) {
                    int neighbor = edge[0];
                    int weight = edge[1];
                    
                    if (!dist.containsKey(neighbor)) {
                        pq.offer(new int[]{neighbor, time + weight});
                    }
                }
            }
        }
        
        if (dist.size() != n) {
            return -1;
        }
        
        return Collections.max(dist.values());
    }
}
```

**Murakkablik**: 
- Time: O(E log V)
- Space: O(V + E)

---

### Masala 7: Redundant Connection (Medium)
**Muammo**: Cycle yaratuvchi edge ni toping.

```java
class Solution {
    public int[] findRedundantConnection(int[][] edges) {
        int n = edges.length;
        int[] parent = new int[n + 1];
        
        for (int i = 1; i <= n; i++) {
            parent[i] = i;
        }
        
        for (int[] edge : edges) {
            int u = edge[0];
            int v = edge[1];
            
            if (find(parent, u) == find(parent, v)) {
                return edge;
            }
            
            union(parent, u, v);
        }
        
        return new int[]{};
    }
    
    private int find(int[] parent, int x) {
        if (parent[x] != x) {
            parent[x] = find(parent, parent[x]); // Path compression
        }
        return parent[x];
    }
    
    private void union(int[] parent, int x, int y) {
        parent[find(parent, x)] = find(parent, y);
    }
}
```

**Murakkablik**: 
- Time: O(n * α(n)) - α inverse Ackermann
- Space: O(n)

---

## Graph Algorithm Pattern'lari

### Pattern 1: DFS Traversal
```java
public void dfs(int node, boolean[] visited) {
    visited[node] = true;
    // Process node
    for (int neighbor : graph.get(node)) {
        if (!visited[neighbor]) {
            dfs(neighbor, visited);
        }
    }
}
```

### Pattern 2: BFS Traversal
```java
Queue<Integer> queue = new LinkedList<>();
queue.offer(start);
visited[start] = true;

while (!queue.isEmpty()) {
    int node = queue.poll();
    // Process node
    for (int neighbor : graph.get(node)) {
        if (!visited[neighbor]) {
            visited[neighbor] = true;
            queue.offer(neighbor);
        }
    }
}
```

### Pattern 3: Cycle Detection
```java
// 0 = unvisited, 1 = visiting, 2 = visited
int[] state = new int[n];
if (state[node] == 1) return true; // Cycle
```

## Amaliy Maslahatlar

1. **DFS vs BFS**: Qisqa yo'l - BFS, barcha yo'llar - DFS
2. **Visited Array**: Cycle dan saqlanish
3. **Graph Representation**: Masalaga qarab tanlash
4. **Union-Find**: Cycle detection va connectivity
5. **Topological Sort**: Directed graph da tartiblash

## Qo'shimcha Masalalar

- Max Area of Island (Medium)
- Surrounded Regions (Medium)
- Rotting Oranges (Medium)
- Shortest Path in Binary Matrix (Medium)
- Cheapest Flights Within K Stops (Medium)
- Reconstruct Itinerary (Hard)
- Critical Connections (Hard)
