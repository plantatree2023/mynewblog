---
title: "LeetCode 51. N-Queens：逐格决定还是逐行决定"
date: 2026-12-22T11:36:14-08:00
lastmod: 2026-12-22T11:36:14-08:00
draft: false
author: "种树者"
description: "从一次超时的N皇后提交出发，看建模方式怎样影响回溯的搜索量"
images: []

tags: ["LeetCode", "算法", "回溯"]
categories: ["算法"]

lightgallery: true
---

在n×n的棋盘上放n个互不攻击的皇后，返回所有摆法，n最大是9。我的提交超时了：9个用例过了8个，卡在n = 9。答案本身是对的，问题出在搜索量上。

题目链接：[51. N-Queens](https://leetcode.com/problems/n-queens/)（Hard）

### 我的做法

从左上角开始找第一个还没决定的格子（标记为`M`），每个格子有两种选择：放皇后（`Q`），或者不放（`.`）。放满n个就记录答案。

```java
class Solution {
    public List<List<String>> solveNQueens(int n) {
        List<List<String>> result = new ArrayList<>();
        solve(result, new ArrayList<>(), n, 0);
        return result;
    }

    private void solve(List<List<String>> result, List<char[]> rows, int n, int allocated) {
        if (allocated == n) {
            List<String> ans = new ArrayList<>();
            for (char[] row : rows) {
                ans.add(new String(row).replace('M', '.')); // 剩余没动的M替换成.
            }
            result.add(ans);
            return;
        }

        for (int i = 0; i < n; i++) {
            if (rows.size() <= i) {
                rows.add(new char[n]);
                Arrays.fill(rows.get(i), 'M');
            }
            for (int j = 0; j < n; j++) {
                if (rows.get(i)[j] == 'M') {    // 只试图填没填的格子
                    boolean isValid = isValid(rows, i, j, n);
                    if (isValid) {
                        rows.get(i)[j] = 'Q';
                        solve(result, rows, n, allocated + 1);  // 填成Q
                    }

                    rows.get(i)[j] = '.';
                    solve(result, rows, n, allocated);  // 不填
                    rows.get(i)[j] = 'M';   // 恢复成原状
                    return;
                }
            }
        }

    }

    private boolean isValid(List<char[]> rows, int i, int j, int n) {
        for (int x = 0; x < n; x++) {
            if (rows.get(i)[x] == 'Q')
                return false;
            if (x < rows.size() && rows.get(x)[j] == 'Q')
                return false;
            if (i - x >= 0 && j - x >= 0 && rows.get(i - x)[j - x] == 'Q')
                return false;
            if (i - x >= 0 && j + x < n && rows.get(i - x)[j + x] == 'Q')
                return false;
            if (i + x < rows.size() && j - x >= 0 && rows.get(i + x)[j - x] == 'Q')
                return false;
            if (i + x < rows.size() && j + x < n && rows.get(i + x)[j + x] == 'Q')
                return false;
        }

        return true;
    }
}
```

时间的粗略上界是O(2^(n²)·n²)：每格两种选择，每次调用还要扫描棋盘。冲突检查会剪掉大部分分支，但剩下的仍然太多。除答案外的空间是O(n²)。

#### 做得好的地方

- 回溯的骨架是对的：做选择、递归、恢复成`M`。处理完一个格子就`return`，所以不会产生重复答案。
- 放之前先检查冲突，而不是摆满之后再验证。

#### 可以提高的地方

1. **没有利用"每行必须恰好有一个皇后"，这是超时的根本原因。** n个皇后放进n行，只要有一行空着就不可能放满。但代码把整行都标成`.`之后，还会继续搜索下面的行，这些分支注定失败。
2. **每次都从头找下一个格子。** `solve`里的两层循环只是为了找第一个`M`，把当前位置作为参数传下去就不用找了。
3. **`isValid`检查了不需要的方向。** 格子是从上到下决定的，下方不可能有皇后，最后两个判断可以删掉。

#### 改进版

只加一行。走到第i行时，前面i行应该各有一个皇后，数量不够就放弃：

```java
for (int i = 0; i < n; i++) {
    if (rows.size() <= i) {
        rows.add(new char[n]);
        Arrays.fill(rows.get(i), 'M');
    }
    if (allocated < i) return; // 前面有一行是空的，不可能放满
    // 其余不变
}
```

本机实测的`solve`调用次数：

| n | 原版 | 加一行剪枝 |
| --- | --- | --- |
| 7 | 133,885 | 5,669 |
| 8 | 1,043,195 | 24,651 |
| 9 | 8,747,577 | 112,936 |

n = 9时调用次数降到约1/77。

### 其他思路

#### 思路一：逐行决定，每行只选一列

剪枝是在事后发现"这一行空了"，更好的办法是让空行根本不会出现。既然每行恰好一个皇后，那就把问题从"这个格子放不放"换成"这一行的皇后放在第几列"。

冲突检查也能降到O(1)：同一条主对角线上`row - col`相等，同一条副对角线上`row + col`相等，用三个布尔数组记录占用情况就够了。

```java
class Solution {
    private final List<List<String>> result = new ArrayList<>();
    private boolean[] cols, diag, anti;
    private int[] queenAt; // queenAt[row] = 该行皇后所在的列

    public List<List<String>> solveNQueens(int n) {
        cols = new boolean[n];
        diag = new boolean[2 * n - 1];
        anti = new boolean[2 * n - 1];
        queenAt = new int[n];
        place(0, n);
        return result;
    }

    private void place(int row, int n) {
        if (row == n) {
            result.add(draw(n));
            return;
        }
        for (int c = 0; c < n; c++) {
            int d = row - c + n - 1, a = row + c;
            if (cols[c] || diag[d] || anti[a]) continue;
            cols[c] = diag[d] = anti[a] = true;
            queenAt[row] = c;
            place(row + 1, n);
            cols[c] = diag[d] = anti[a] = false;
        }
    }

    private List<String> draw(int n) {
        List<String> board = new ArrayList<>();
        for (int c : queenAt) {
            board.add(".".repeat(c) + "Q" + ".".repeat(n - c - 1));
        }
        return board;
    }
}
```

列不能重复，所以搜索的上界是O(n·n!)，除答案外的空间是O(n)。面试里写这个版本最合适。

三个布尔数组还可以压缩成三个整数，用位运算检查。那是同一个思路的常数优化，可以看[Shaun Gunawardane的图解](https://leetcode.com/problems/n-queens/solutions/2107776/explained-with-diagrams-backtracking-and-xq1k/)。

#### 思路二：看成精确覆盖问题（Algorithm X）

换个角度：把每一行、每一列、每条对角线都看成一个"约束"，放一个皇后会同时占用4个约束。行和列必须各被占用一次，对角线最多一次。问题就变成：选出一组格子，恰好覆盖所有的行和列。

这样就不必按行的顺序搜索了。每一步挑**剩余选择最少**的那个行或列，选择越少，越早发现走不通。

```java
class Solution {
    private final List<List<String>> result = new ArrayList<>();
    private final Map<Integer, Set<Integer>> open = new HashMap<>(); // 约束 -> 还能用的格子
    private int n;
    private int[] queenAt;

    // 编号依次是：行、列、副对角线、主对角线
    private int[] constraints(int cell) {
        int r = cell / n, c = cell % n;
        return new int[]{r, n + c, 2 * n + r + c, 4 * n - 1 + r - c + n - 1};
    }

    public List<List<String>> solveNQueens(int n) {
        this.n = n;
        queenAt = new int[n];
        for (int cell = 0; cell < n * n; cell++)
            for (int k : constraints(cell))
                open.computeIfAbsent(k, x -> new HashSet<>()).add(cell);
        search(0);
        return result;
    }

    private void search(int placed) {
        if (placed == n) {
            result.add(draw());
            return;
        }
        int best = -1; // 只有行和列必须被覆盖，所以只在前2n个约束里挑
        for (int k = 0; k < 2 * n; k++)
            if (open.containsKey(k) && (best < 0 || open.get(k).size() < open.get(best).size()))
                best = k;
        for (int cell : new ArrayList<>(open.get(best))) {
            Deque<Map.Entry<Integer, Set<Integer>>> removed = choose(cell);
            queenAt[cell / n] = cell % n;
            search(placed + 1);
            undo(removed);
        }
    }

    // 移除cell占用的约束，以及所有与它冲突的格子
    private Deque<Map.Entry<Integer, Set<Integer>>> choose(int cell) {
        Deque<Map.Entry<Integer, Set<Integer>>> removed = new ArrayDeque<>();
        for (int k : constraints(cell)) {
            Set<Integer> cells = open.remove(k);
            for (int other : cells)
                for (int k2 : constraints(other))
                    if (open.containsKey(k2)) open.get(k2).remove(other);
            removed.push(Map.entry(k, cells));
        }
        return removed;
    }

    // 按相反的顺序恢复
    private void undo(Deque<Map.Entry<Integer, Set<Integer>>> removed) {
        while (!removed.isEmpty()) {
            Map.Entry<Integer, Set<Integer>> e = removed.pop();
            for (int other : e.getValue())
                for (int k2 : constraints(other))
                    if (open.containsKey(k2)) open.get(k2).add(other);
            open.put(e.getKey(), e.getValue());
        }
    }

    private List<String> draw() {
        List<String> board = new ArrayList<>();
        for (int c : queenAt) {
            board.add(".".repeat(c) + "Q" + ".".repeat(n - c - 1));
        }
        return board;
    }
}
```

最坏情况仍是指数级，空间O(n²)。n ≤ 9时维护集合的开销超过了剪枝的收益，本机上比思路一慢。它的价值在于通用：[数独](https://leetcode.com/problems/sudoku-solver/)也能写成精确覆盖，换一组约束即可。

### 对比

耗时是本机跑一次n = 9的结果，没有做严格的基准测试，只看量级。

| 解法 | 核心想法 | 搜索上界 | n = 9耗时 | 什么时候用 |
| --- | --- | --- | --- | --- |
| 我的原版 | 每格放或不放 | 2^(n²) | 659 ms | 线上超时 |
| 加一行剪枝 | 出现空行就放弃 | 仍是逐格搜索 | 105 ms | 想保留原来的结构 |
| 逐行决定 | 每行选一列 | n! | 2.7 ms | 首选 |
| 精确覆盖 | 先处理选择最少的约束 | 指数级 | 11.4 ms | 约束复杂的填充类问题 |

### 下次遇到类似题

- 看到"每行/每组恰好一个"，就让递归的每一层对应一行，而不是一个格子。约束放进建模里，比事后剪枝更有效。
- 回溯超时，先问自己：有没有哪些分支早就注定失败，却还在往下搜？
- 反复扫描棋盘检查冲突时，想想能不能给冲突编号（比如`row - col`），把检查变成O(1)。

### 参考

- [Explained with Diagrams | Backtracking and Bit-manipulation](https://leetcode.com/problems/n-queens/solutions/2107776/explained-with-diagrams-backtracking-and-xq1k/)，作者Shaun Gunawardane
