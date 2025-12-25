## 目录
1. 数据结构基础 (1-2页)
2. 搜索算法 (3-5页) 
3. 动态规划 (6-9页)
4. 图论算法 (10-13页)
5. 数论与计算几何 (14-15页)
6. 字符串算法 (16-17页)
7. 常用技巧 (18-20页)
---
## 1. 数据结构基础
### 1.1 并查集 (Union-Find)
```python
class DSU:
    def __init__(self, n):
        self.parent = list(range(n))
        self.rank = [0] * n
    
    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]
    
    def union(self, x, y):
        rx, ry = self.find(x), self.find(y)
        if rx == ry:
            return False
        if self.rank[rx] < self.rank[ry]:
            self.parent[rx] = ry
        elif self.rank[rx] > self.rank[ry]:
            self.parent[ry] = rx
        else:
            self.parent[ry] = rx
            self.rank[rx] += 1
        return True
```
### 1.2 带权并查集
```python
class WeightedDSU:
    def __init__(self, n):
        self.parent = list(range(n))
        self.weight = [0] * n  # 到父节点的权重
    
    def find(self, x):
        if self.parent[x] != x:
            root = self.find(self.parent[x])
            self.weight[x] += self.weight[self.parent[x]]
            self.parent[x] = root
        return self.parent[x]
    
    def union(self, x, y, w):  # w: x比y大w
        rx, ry = self.find(x), self.find(y)
        if rx == ry:
            return
        self.parent[ry] = rx
        self.weight[ry] = self.weight[x] - self.weight[y] - w
```
### 1.3 最小堆/优先队列
```python
import heapq
heap = []  # 最小堆
heapq.heappush(heap, value)
min_val = heapq.heappop(heap)
heapq.heapify(arr)  # 列表转堆
# 最大堆技巧：存入负数
heapq.heappush(heap, -value)
max_val = -heapq.heappop(heap)
```
### 1.4 单调栈
```python
# 下一个更大元素
def next_greater_element(nums):
    n = len(nums)
    res = [-1] * n
    stack = []  # 单调递减栈
    
    for i in range(n):
        while stack and nums[stack[-1]] < nums[i]:
            idx = stack.pop()
            res[idx] = nums[i]
        stack.append(i)
    return res
# 下一个更小元素（单调递增栈）
def next_smaller_element(nums):
    n = len(nums)
    res = [-1] * n
    stack = []  # 单调递增栈
    
    for i in range(n):
        while stack and nums[stack[-1]] > nums[i]:
            idx = stack.pop()
            res[idx] = nums[i]
        stack.append(i)
    return res
```
### 1.5 前缀和
```python
# 一维前缀和
prefix = [0] * (n + 1)
for i in range(n):
    prefix[i + 1] = prefix[i] + nums[i]
# 区间和: prefix[r+1] - prefix[l]
# 二维前缀和
prefix = [[0] * (m + 1) for _ in range(n + 1)]
for i in range(n):
    for j in range(m):
        prefix[i + 1][j + 1] = (prefix[i][j + 1] + 
                               prefix[i + 1][j] - 
                               prefix[i][j] + 
                               matrix[i][j])
# 子矩阵和: 
# prefix[x2+1][y2+1] - prefix[x1][y2+1] - prefix[x2+1][y1] + prefix[x1][y1]
```
### 1.6 差分数组
```python
# 区间增加操作
diff = [0] * (n + 1)
def add(l, r, val):
    diff[l] += val
    diff[r + 1] -= val
# 应用所有操作后得到原数组
arr = [0] * n
arr[0] = diff[0]
for i in range(1, n):
    arr[i] = arr[i - 1] + diff[i]
```
## 2. 搜索算法
### 2.1 DFS (深度优先搜索)
```python
# 递归DFS
def dfs(node, visited):
    visited.add(node)
    # 处理当前节点
    for neighbor in graph[node]:
        if neighbor not in visited:
            dfs(neighbor, visited)
# 迭代DFS
def dfs_iterative(start):
    stack = [start]
    visited = set([start])
    
    while stack:
        node = stack.pop()
        # 处理当前节点
        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                stack.append(neighbor)
```
### 2.2 BFS (广度优先搜索)
```python
from collections import deque
def bfs(start):
    queue = deque([start])
    visited = set([start])
    distance = {start: 0}  # 如果需要距离
    
    while queue:
        node = queue.popleft()
        # 处理当前节点
        
        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                distance[neighbor] = distance[node] + 1
                queue.append(neighbor)
    return distance
# rotate（偏移）
```
### 2.3 回溯法
```python
def backtrack(path, choices):
    if 满足结束条件:
        记录结果
        return
    for 选择 in 选择列表:
        if 选择无效:
            continue
        # 做选择
        path.append(选择)
        修改状态
        backtrack(path, 选择列表)
        # 撤销选择
        path.pop()
        恢复状态
# 排列问题模板
def permute(nums):
    def backtrack(path):
        if len(path) == len(nums):
            res.append(path[:])
            return
        
        for i in range(len(nums)):
            if used[i]:
                continue
            used[i] = True
            path.append(nums[i])
            backtrack(path)
            path.pop()
            used[i] = False
    res = []
    used = [False] * len(nums)
    backtrack([])
    return res
# 组合问题模板
def combine(n, k):
    def backtrack(start, path):
        if len(path) == k:
            res.append(path[:])
            return
        
        for i in range(start, n + 1):
            path.append(i)
            backtrack(i + 1, path)
            path.pop()
    res = []
    backtrack(1, [])
    return res
#八皇后模板
def solve_n_queens():  
    solutions = []  
    def backtrack(row, cols, diag1, diag2, current_solution):  
        if row == 8:  
            solutions.append(current_solution[:])  
            return  
        for col in range(8):  
            if col in cols or (row - col) in diag1 or (row + col) in diag2:  
                continue  
            cols.add(col)  
            diag1.add(row - col)  
            diag2.add(row + col)  
            current_solution.append(col + 1)  
            backtrack(row + 1, cols, diag1, diag2, current_solution)  
            current_solution.pop()  
            cols.remove(col)  
            diag1.remove(row - col)  
            diag2.remove(row + col)  
    backtrack(0, set(), set(), set(), [])  
    solutions.sort()  
    return solutions  
solutions = solve_n_queens()  
n = int(input())  
for _ in range(n):  
    b = int(input().strip()) - 1  
    print(''.join(map(str,solutions[b])))

```
## 3. 动态规划
### 3.1 背包问题
```python
# 0-1背包
def knapsack_01(weights, values, capacity):
    n = len(weights)
    dp = [0] * (capacity + 1)
    
    for i in range(n):
        for w in range(capacity, weights[i] - 1, -1):
            dp[w] = max(dp[w], dp[w - weights[i]] + values[i])
    return dp[capacity]
# 完全背包
def knapsack_complete(weights, values, capacity):
    n = len(weights)
    dp = [0] * (capacity + 1)
    
    for i in range(n):
        for w in range(weights[i], capacity + 1):
            dp[w] = max(dp[w], dp[w - weights[i]] + values[i])
    return dp[capacity]
# 多重背包（二进制优化）
def knapsack_multiple(weights, values, counts, capacity):
    # 二进制拆分
    new_weights, new_values = [], []
    for w, v, c in zip(weights, values, counts):
        k = 1
        while c >= k:
            new_weights.append(w * k)
            new_values.append(v * k)
            c -= k
            k <<= 1
        if c > 0:
            new_weights.append(w * c)
            new_values.append(v * c)
    # 0-1背包
    return knapsack_01(new_weights, new_values, capacity)
```
### 3.2 最长公共子序列 (LCS)
```python
def longest_common_subsequence(text1, text2):
    m, n = len(text1), len(text2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if text1[i - 1] == text2[j - 1]:
                dp[i][j] = dp[i - 1][j - 1] + 1
            else:
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])
    # 回溯构造LCS
    lcs = []
    i, j = m, n
    while i > 0 and j > 0:
        if text1[i - 1] == text2[j - 1]:
            lcs.append(text1[i - 1])
            i -= 1
            j -= 1
        elif dp[i - 1][j] > dp[i][j - 1]:
            i -= 1
        else:
            j -= 1
    return ''.join(reversed(lcs))
```
### 3.3 最长递增子序列 (LIS)
```python
# O(n^2) DP
def length_of_LIS(nums):
    if not nums:
        return 0
    n = len(nums)
    dp = [1] * n
    
    for i in range(n):
        for j in range(i):
            if nums[i] > nums[j]:
                dp[i] = max(dp[i], dp[j] + 1)
    return max(dp)
# O(n log n) 贪心+二分
def length_of_LIS_fast(nums):
    tails = []
    for num in nums:
        # 二分查找第一个 ≥ num 的位置
        left, right = 0, len(tails)
        while left < right:
            mid = (left + right) // 2
            if tails[mid] < num:
                left = mid + 1
            else:
                right = mid
        if left == len(tails):
            tails.append(num)
        else:
            tails[left] = num
    return len(tails)
```
### 3.4 区间DP（合并石子类问题 回文串相关 括号匹配）
```python
def interval_dp(nums):
    n = len(nums)
    dp = [[0] * n for _ in range(n)]
    # 初始化对角线
    for i in range(n):
        dp[i][i] = 初始值
    # 枚举区间长度
    for length in range(2, n + 1):
        for i in range(n - length + 1):
            j = i + length - 1
            # 枚举分割点
            for k in range(i, j):
                dp[i][j] = max/min(dp[i][j], 
                                  dp[i][k] + dp[k + 1][j] + 合并代价)
    return dp[0][n - 1]
```
### 3.5 树形DP
```python
def tree_dp(root):
    # dp[node][0/1]: 0-不选node，1-选node
    def dfs(node, parent):
        dp0, dp1 = 0, weight[node]
        
        for child in tree[node]:
            if child == parent:
                continue
            child0, child1 = dfs(child, node)
            dp0 += max(child0, child1)  # 不选当前节点，子节点可选可不选
            dp1 += child0  # 选当前节点，子节点必须不选
        return dp0, dp1
    return max(dfs(root, -1))
```
### 3.6 状态压缩DP
```python
def tsp(dist):
    n = len(dist)
    # dp[mask][i]: 访问过mask中的城市，当前在城市i的最小花费
    dp = [[float('inf')] * n for _ in range(1 << n)]
    dp[1][0] = 0  # 从城市0出发
    
    for mask in range(1 << n):
        for i in range(n):
            if not (mask >> i) & 1:
                continue
            for j in range(n):
                if (mask >> j) & 1:
                    continue
                new_mask = mask | (1 << j)
                dp[new_mask][j] = min(dp[new_mask][j], 
                                      dp[mask][i] + dist[i][j])
    # 回到起点
    res = float('inf')
    for i in range(1, n):
        res = min(res, dp[(1 << n) - 1][i] + dist[i][0])
    
    return res
```
## 4. 图论算法
### 4.1 Dijkstra算法
```python
import heapq

def dijkstra(graph, start):
    n = len(graph)
    dist = [float('inf')] * n
    dist[start] = 0
    pq = [(0, start)]  # (距离, 节点)
    
    while pq:
        d, u = heapq.heappop(pq)
        if d > dist[u]:
            continue
        
        for v, w in graph[u]:
            new_dist = d + w
            if new_dist < dist[v]:
                dist[v] = new_dist
                heapq.heappush(pq, (new_dist, v))
    return dist
```
### 4.2 Floyd-Warshall算法（多源最短路径 顶点数少（n≤500） 需要传递闭包）
```python
def floyd_warshall(n, edges):
    # 初始化距离矩阵
    dist = [[float('inf')] * n for _ in range(n)]
    for i in range(n):
        dist[i][i] = 0
    # 添加边
    for u, v, w in edges:
        dist[u][v] = min(dist[u][v], w)
    # 三重循环
    for k in range(n):
        for i in range(n):
            for j in range(n):
                if dist[i][k] + dist[k][j] < dist[i][j]:
                    dist[i][j] = dist[i][k] + dist[k][j]
    # 检查负环
    for i in range(n):
        if dist[i][i] < 0:
            return None  # 存在负环
    return dist
```
### 4.3 Bellman-Ford算法（有负权边 判断负环 差分约束系统）
```python
def bellman_ford(n, edges, start):
    dist = [float('inf')] * n
    dist[start] = 0
    # 松弛n-1次
    for _ in range(n - 1):
        updated = False
        for u, v, w in edges:
            if dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
                updated = True
        if not updated:
            break
    # 检查负环
    for u, v, w in edges:
        if dist[u] + w < dist[v]:
            return None  # 存在负环
    return dist
```
### 4.5 拓扑排序（有向无环）
```python
def topological_sort(n, edges):
    graph = [[] for _ in range(n)]
    indegree = [0] * n
    
    for u, v in edges:
        graph[u].append(v)
        indegree[v] += 1
    # BFS拓扑排序
    queue = deque([i for i in range(n) if indegree[i] == 0])
    topo_order = []
    
    while queue:
        u = queue.popleft()
        topo_order.append(u)
        
        for v in graph[u]:
            indegree[v] -= 1
            if indegree[v] == 0:
                queue.append(v)
    
    if len(topo_order) != n:
        return []  # 存在环
    return topo_order
```
### 4.6 最小生成树
```python
import heapq
# Prim(稠密图 边多顶点少)
def prim(n, edges):
    graph = [[] for _ in range(n)]
    for u, v, w in edges:
        graph[u].append((v, w))
        graph[v].append((u, w))
    
    visited = [False] * n
    min_heap = [(0, 0)]  # (权重, 节点)
    total_weight = 0
    
    while min_heap:
        w, u = heapq.heappop(min_heap)
        if visited[u]:
            continue
        
        visited[u] = True
        total_weight += w
        
        for v, weight in graph[u]:
            if not visited[v]:
                heapq.heappush(min_heap, (weight, v))
    return total_weight
# Kruskal(稀疏图 边少顶点多)
def kruskal(n, edges):
    edges.sort(key=lambda x: x[2])  # 按权重排序
    dsu = DSU(n)
    total_weight = 0
    
    for u, v, w in edges:
        if dsu.union(u, v):
            total_weight += w
    return total_weight
```
### 4.7 强连通分量 (Tarjan)
```python
def tarjan_scc(n, edges):
    graph = [[] for _ in range(n)]
    for u, v in edges:
        graph[u].append(v)
    
    index = 0
    stack = []
    indices = [-1] * n
    lowlink = [-1] * n
    on_stack = [False] * n
    sccs = []
    
    def strongconnect(v):
        nonlocal index
        indices[v] = lowlink[v] = index
        index += 1
        stack.append(v)
        on_stack[v] = True
        
        for w in graph[v]:
            if indices[w] == -1:
                strongconnect(w)
                lowlink[v] = min(lowlink[v], lowlink[w])
            elif on_stack[w]:
                lowlink[v] = min(lowlink[v], indices[w])
        
        if lowlink[v] == indices[v]:
            component = []
            while True:
                w = stack.pop()
                on_stack[w] = False
                component.append(w)
                if w == v:
                    break
            sccs.append(component)
    
    for v in range(n):
        if indices[v] == -1:
            strongconnect(v)
    return sccs
```
### 4.9 二分图判定
```python
def is_bipartite(n, edges):
    graph = [[] for _ in range(n)]
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)
    
    colors = [0] * n  # 0-未染色，1-红色，-1-蓝色
    
    def dfs(node, color):
        colors[node] = color
        for neighbor in graph[node]:
            if colors[neighbor] == color:
                return False
            if colors[neighbor] == 0 and not dfs(neighbor, -color):
                return False
        return True
    
    for i in range(n):
        if colors[i] == 0 and not dfs(i, 1):
            return False
    return True
```
### 4.10 网络流 (Dinic)
```python
class Dinic:
    def __init__(self, n):
        self.n = n
        self.graph = [[] for _ in range(n)]
    
    def add_edge(self, u, v, cap):
        self.graph[u].append([v, cap, len(self.graph[v])])
        self.graph[v].append([u, 0, len(self.graph[u]) - 1])
    
    def bfs(self, s, t):
        self.level = [-1] * self.n
        queue = deque([s])
        self.level[s] = 0
        
        while queue:
            u = queue.popleft()
            for v, cap, rev in self.graph[u]:
                if cap > 0 and self.level[v] == -1:
                    self.level[v] = self.level[u] + 1
                    queue.append(v)
        
        return self.level[t] != -1
    
    def dfs(self, u, t, f):
        if u == t:
            return f
        
        for i in range(self.it[u], len(self.graph[u])):
            self.it[u] = i
            v, cap, rev = self.graph[u][i]
            
            if cap > 0 and self.level[u] < self.level[v]:
                d = self.dfs(v, t, min(f, cap))
                if d > 0:
                    self.graph[u][i][1] -= d
                    self.graph[v][rev][1] += d
                    return d
        
        return 0
    
    def max_flow(self, s, t):
        flow = 0
        INF = 10**18
        
        while self.bfs(s, t):
            self.it = [0] * self.n
            while True:
                f = self.dfs(s, t, INF)
                if f == 0:
                    break
                flow += f
        return flow
```
## 5. 数论与计算几何
### 5.1 快速幂
```python
def fast_pow(base, exp, mod=None):
    result = 1
    while exp > 0:
        if exp & 1:  # 指数为奇数
            result = result * base
            if mod:
                result %= mod
        base = base * base
        if mod:
            base %= mod
        exp >>= 1  # 指数右移一位
    return result
```
### 5.2 最大公约数
```python
import math
# 内置
gcd = math.gcd
# 手动实现
def gcd(a, b):
    while b:
        a, b = b, a % b
    return a
# 扩展欧几里得
def ext_gcd(a, b):
    if b == 0:
        return a, 1, 0
    d, x1, y1 = ext_gcd(b, a % b)
    x, y = y1, x1 - (a // b) * y1
    return d, x, y
# 最小公倍数
def lcm(a, b):
    return a * b // gcd(a, b)
```
### 5.3 质数判断与筛法
```python
# 试除法判断质数
def is_prime(n):
    if n < 2:
        return False
    for i in range(2, int(n**0.5) + 1):
        if n % i == 0:
            return False
    return True
# 埃氏筛
def sieve_eratosthenes(n):
    is_prime = [True] * (n + 1)
    is_prime[0] = is_prime[1] = False
    primes = []
    
    for i in range(2, n + 1):
        if is_prime[i]:
            primes.append(i)
            for j in range(i * i, n + 1, i):
                is_prime[j] = False
    return primes
# 线性筛（欧拉筛）
def euler_sieve(n):
    is_prime = [True] * (n + 1)
    primes = []
    
    for i in range(2, n + 1):
        if is_prime[i]:
            primes.append(i)
        for p in primes:
            if i * p > n:
                break
            is_prime[i * p] = False
            if i % p == 0:
                break
    return primes
```
### 5.4 组合数计算
```python
# 预计算阶乘和逆元
def precompute_factorials(n, mod):
    fact = [1] * (n + 1)
    inv_fact = [1] * (n + 1)
    
    for i in range(1, n + 1):
        fact[i] = fact[i - 1] * i % mod
    
    inv_fact[n] = pow(fact[n], mod - 2, mod)  # 费马小定理
    for i in range(n - 1, -1, -1):
        inv_fact[i] = inv_fact[i + 1] * (i + 1) % mod
    return fact, inv_fact

def comb(n, k, fact, inv_fact, mod):
    if k < 0 or k > n:
        return 0
    return fact[n] * inv_fact[k] % mod * inv_fact[n - k] % mod
```
### 5.5 计算几何基础
```python
import math
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y
    
    def __sub__(self, other):
        return Point(self.x - other.x, self.y - other.y)
    def cross(self, other):
        return self.x * other.y - self.y * other.x
    def dot(self, other):
        return self.x * other.x + self.y * other.y
    def dist(self, other):
        return math.sqrt((self.x - other.x)**2 + (self.y - other.y)**2)
# 叉积判断方向
def cross(p1, p2, p3):
    return (p2.x - p1.x) * (p3.y - p1.y) - (p2.y - p1.y) * (p3.x - p1.x)
# 点在线段上
def on_segment(p, a, b):
    return (min(a.x, b.x) <= p.x <= max(a.x, b.x) and
            min(a.y, b.y) <= p.y <= max(a.y, b.y) and
            cross(a, b, p) == 0)
# 线段相交
def segments_intersect(a, b, c, d):
    d1 = cross(a, b, c)
    d2 = cross(a, b, d)
    d3 = cross(c, d, a)
    d4 = cross(c, d, b)
    
    if d1 * d2 < 0 and d3 * d4 < 0:
        return True
    if d1 == 0 and on_segment(c, a, b):
        return True
    if d2 == 0 and on_segment(d, a, b):
        return True
    if d3 == 0 and on_segment(a, c, d):
        return True
    if d4 == 0 and on_segment(b, c, d):
        return True
    return False
```
## 6. 字符串算法
### 6.1 KMP算法
```python
def kmp_search(text, pattern):
    # 构建next数组
    def build_next(p):
        next_arr = [0] * len(p)
        j = 0
        for i in range(1, len(p)):
            while j > 0 and p[i] != p[j]:
                j = next_arr[j - 1]
            if p[i] == p[j]:
                j += 1
            next_arr[i] = j
        return next_arr
    
    next_arr = build_next(pattern)
    j = 0
    positions = []
    
    for i in range(len(text)):
        while j > 0 and text[i] != pattern[j]:
            j = next_arr[j - 1]
        if text[i] == pattern[j]:
            j += 1
        if j == len(pattern):
            positions.append(i - len(pattern) + 1)
            j = next_arr[j - 1]
    return positions
```
### 6.2 Trie树
```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.is_end = False

class Trie:
    def __init__(self):
        self.root = TrieNode()
    
    def insert(self, word):
        node = self.root
        for ch in word:
            if ch not in node.children:
                node.children[ch] = TrieNode()
            node = node.children[ch]
        node.is_end = True
    
    def search(self, word):
        node = self.root
        for ch in word:
            if ch not in node.children:
                return False
            node = node.children[ch]
        return node.is_end
    
    def starts_with(self, prefix):
        node = self.root
        for ch in prefix:
            if ch not in node.children:
                return False
            node = node.children[ch]
        return True
```
### 6.3 字符串哈希
```python
class StringHash:
    def __init__(self, s, base=131, mod=10**9+7):
        n = len(s)
        self.mod = mod
        self.prefix = [0] * (n + 1)
        self.power = [1] * (n + 1)
        
        for i in range(n):
            self.prefix[i + 1] = (self.prefix[i] * base + ord(s[i])) % mod
            self.power[i + 1] = self.power[i] * base % mod
    
    def get_hash(self, l, r):  # [l, r)
        return (self.prefix[r] - self.prefix[l] * self.power[r - l]) % self.mod
```
### 6.4 马拉车算法 (Manacher)
```python
def manacher(s):
    # 预处理字符串，插入特殊字符
    t = '#' + '#'.join(s) + '#'
    n = len(t)
    p = [0] * n
    center = right = 0
    
    for i in range(n):
        mirror = 2 * center - i
        
        if i < right:
            p[i] = min(right - i, p[mirror])
        
        # 尝试扩展
        a = i + p[i] + 1
        b = i - p[i] - 1
        while a < n and b >= 0 and t[a] == t[b]:
            p[i] += 1
            a += 1
            b -= 1
        
        # 更新中心和右边界
        if i + p[i] > right:
            center = i
            right = i + p[i]
    
    max_len = max(p)
    center_index = p.index(max_len)
    start = (center_index - max_len) // 2
    return s[start:start + max_len]
```
## 7. 常用技巧

### 7.1 二分查找
```python
def binary_search_left(arr, target):
    left, right = 0, len(arr)
    while left < right:
        mid = (left + right) // 2
        if arr[mid] < target:
            left = mid + 1
        else:
            right = mid
    return left  # 第一个≥target的位置

def binary_search_right(arr, target):
    left, right = 0, len(arr)
    while left < right:
        mid = (left + right) // 2
        if arr[mid] <= target:
            left = mid + 1
        else:
            right = mid
    return left  # 第一个>target的位置

# 二分答案模板
def binary_answer():
    def check(mid):
        # 检查mid是否满足条件
        return True
    
    left, right = 下界, 上界
    while left < right:
        mid = (left + right + 1) // 2  # 求最大值用上取整
        if check(mid):
            left = mid
        else:
            right = mid - 1
    return left
```
### 7.2 滑动窗口
```python
def sliding_window(nums, k):
    n = len(nums)
    if n < k:
        return []
    
    window_sum = sum(nums[:k])
    result = [window_sum]
    
    for i in range(k, n):
        window_sum += nums[i] - nums[i - k]
        result.append(window_sum)
    
    return result

# 不定长滑动窗口
def variable_sliding_window(nums, target):
    left = 0
    current_sum = 0
    min_length = float('inf')
    
    for right in range(len(nums)):
        current_sum += nums[right]
        
        while current_sum >= target:
            min_length = min(min_length, right - left + 1)
            current_sum -= nums[left]
            left += 1
    
    return min_length if min_length != float('inf') else 0
```
### 7.6 常用常数
```python
INF = float('inf')
MOD = 10**9 + 7
EPS = 1e-9  # 浮点数比较精度
```
# From yhf
### Enumerate (带索引遍历)
在遍历列表时同时获取索引和值，比 `range(len(lst))` 更 Pythonic。
```python
items = ['a', 'b', 'c']

# 基础用法
for index, value in enumerate(items):
    print(f"{index}: {value}")

# start 参数：索引从 1 开始计数（常用）
for index, value in enumerate(items, start=1):
    print(f"第 {index} 个是 {value}")
```
### Zip (并行遍历)
同时遍历多个序列。
```python
names = ['Alice', 'Bob']
scores = [95, 88]

# 组合遍历
for name, score in zip(names, scores):
    print(f"{name}: {score}")

# 解压缩 (Unzip)
zipped = [(1, 'a'), (2, 'b')]
nums, chars = zip(*zipped)  # nums=(1, 2), chars=('a', 'b')
```
### 列表推导式 (List Comprehension)
考试中快速生成列表的神器。
```python
# [表达式 for 变量 in 列表 if 条件]
nums = [1, 2, 3, 4, 5]
squares = [x**2 for x in nums if x % 2 == 0] # [4, 16]

# 二维数组初始化 (避免浅拷贝陷阱！)
# 创建 m 行 n 列的 0 矩阵
matrix = [[0] * n for _ in range(m)] 
```
## 2. 核心数据结构模块
### Heapq (堆/优先队列)
注意：Python 的 heapq 默认是小顶堆 (Min-Heap)。
如果要用大顶堆，通常存入负数 (-value, item)。

```python
import heapq

nums = [3, 1, 4, 1, 5]
heapq.heapify(nums)  # O(n) 建堆，原地修改

# 常用操作 O(log n)
min_val = heapq.heappop(nums)  # 弹出最小值 (1)
heapq.heappush(nums, 2)        # 插入新值

# 访问堆顶 (不弹出)
top = nums[0]

# 获取最大的 n 个元素 / 最小的 n 个元素
largest_3 = heapq.nlargest(3, [3, 1, 4, 1, 5]) # [5, 4, 3]
smallest_3 = heapq.nsmallest(3, [3, 1, 4, 1, 5])
```
### Counter (词频统计)
快速统计元素出现次数。
```python
from collections import Counter

s = "abracadabra"
cnt = Counter(s) 
# Counter({'a': 5, 'b': 2, 'r': 2, 'c': 1, 'd': 1})

# 获取出现频率最高的 n 个元素
print(cnt.most_common(2)) # [('a', 5), ('b', 2)]

# 计数器相减
c1 = Counter(a=3, b=1)
c2 = Counter(a=1, b=2)
print(c1 - c2) # Counter({'a': 2}) -> b消失因为 1-2 < 0
```
### Defaultdict (默认字典)
处理字典键不存在的情况（图论建图常用）。
```python
from collections import defaultdict

# 默认值为 int 的 0
freq = defaultdict(int)
freq['apple'] += 1 

# 默认值为列表 (构建邻接表)
graph = defaultdict(list)
edges = [(1, 2), (1, 3), (2, 4)]
for u, v in edges:
    graph[u].append(v)
    graph[v].append(u) # 无向图
```
## 3. 排序与 Lambda (Sorting)
### 自定义排序
`sort()` 是原地排序，`sorted()` 返回新列表。
```python
data = [(1, 'apple'), (3, 'banana'), (2, 'cherry')]

# 基础排序
data.sort() 

# Lambda 排序：按第二个元素长度排序
data.sort(key=lambda x: len(x[1]))

# 多重排序：先按分数降序，分数相同按名字升序
students = [('Alice', 90), ('Bob', 80), ('Charlie', 90)]
#技巧：数值加负号实现降序
students.sort(key=lambda x: (-x[1], x[0])) 
```
## 4. 字符串与常用函数
### 字符串魔法
```python
text = " Hello World "

# 去除首尾空白
clean = text.strip()

# 拆分与合并
parts = clean.split()  # 默认按空白字符切分
joined = "-".join(parts) # "Hello-World"

# 字符判断
"123".isdigit() # True
"abc".isalpha() # True
"a12".isalnum() # True (字母或数字)

# 格式化填充 (例如：输出固定宽度数字)
x = 5
print(f"{x:03d}") # "005"
```
### 数学与进制
```python
# 进制转换
bin(10)  # '0b1010'
hex(15)  # '0xf'
int('1010', 2) # 二进制转十进制 -> 10

# 除法
q, r = divmod(10, 3) # 商3，余1

# 快速幂 (计算 base^exp % mod)
res = pow(base, exp, mod) 

# 绝对值与最值
abs(-5)
max(1, 2, key=abs) # 按绝对值比较
```
## 5. 考试常用技巧 (Tips)
### 递归深度
```python
import sys
sys.setrecursionlimit(20000) # 调大限制
```
### 常用常量
```python
float('inf')  # 正无穷 (用于找最小值初始值)
float('-inf') # 负无穷
```
## ASCII 编码与字符处理

> [!NOTE] **转换双雄**
> 
> - `ord(char)`：将**字符**转换为对应的 **ASCII/Unicode 数值**。
>     
> - `chr(int)`：将 **ASCII/Unicode 数值**转换为对应的**字符**。
>     
### 3. 必背常用 ASCII 码段

|**字符范围**|**数值范围**|**跨度**|**备注**|
|---|---|---|---|
|**`0 - 9`**|`48 - 57`|10个|记住 0 是 48|
|**`A - Z`**|`65 - 90`|26个|记住 A 是 65|
|**`a - z`**|`97 - 122`|26个|记住 a 是 97|
|**空格**|`32`|-|最小的可打印字符|

> [!TIP] 大小写转换逻辑
> 
> 同一字母的小写 ASCII 值比大写 大 32。
> 
> chr(ord('A') + 32) $\rightarrow$ 'a'
### 4. 转义字符 (Escape Characters)
在 Python 字符串处理中，这些 ASCII 字符经常作为分界符出现：

|**转义符**|**描述**|**ASCII 值**|
|---|---|---|
|`\n`|换行符 (Line Feed)|10|
|`\r`|回车符 (Carriage Return)|13|
|`\t`|制表符 (Tab)|9|
|`\\`|反斜杠本身|92|
|`\'` / `\"`|单/双引号|39 / 34|

### 5. 考试高频应用场景
#### A. 判断字符类型 (不调包做法)
虽然常用 `char.isdigit()` 或 `char.isalpha()`，但有时考试会限制：
```
# 判断是否为大写字母
if 'A' <= char <= 'Z':
    print("Is Uppercase")

# 判断是否为数字字符
if 48 <= ord(char) <= 57:
    print("Is Digit")
```
#### B. 简单位移加密 (凯撒密码)
Python
```
# 将字符向后移动 3 位
original = 'A'
cipher = chr(ord(original) + 3) # 'D'
```
## 快速解题流程指南

### 看到题目先判断类型：
1. **问"能否"、"是否存在"**
    - 考虑：搜索(DFS/BFS)、并查集、图论
2. **问"最大值/最小值"**
    - 考虑：贪心、DP、二分答案、最短路
3. **问"方案数"**
    - 考虑：DP、组合数学、DFS+记忆化
4. **问"第k大/小"**
    - 考虑：二分答案、快速选择、堆
5. **有"区间操作"**
    - 考虑：前缀和、差分、线段树、树状数组
### 数据范围提示算法：
1. **n≤20**
    - 状压DP、暴力搜索
2. **n≤100**
    - O(n³)可过，考虑区间DP、Floyd
3. **n≤1000**
    - O(n²)可过，考虑普通DP、稠密图算法
4. **n≤10⁵**
    - O(n log n)可过，考虑排序、二分、堆
5. **n≤10⁶**
    - O(n)可过，考虑线性算法、双指针