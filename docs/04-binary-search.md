# 二分：先证明单调

完整整数模板见 [algorithms.hpp](../templates/algorithms.hpp)：first_true、last_true。数组有序查找优先使用 [STL](02-stl.md) 的 lower_bound / upper_bound。

## 什么时候能用

1. 在有序数组中查位置；或
2. 将答案转为可行性判定 ok(x)，且判定值在搜索区间内只能从 false 变成 true 一次（反向单调也可改写）。

“求最小值”不是充分条件。例如 is_prime(x) 会真假交替，不能直接二分下一个质数；见 [质数例题](../problems/next-prime.md)。

## 考前速查：l、r 与中点如何确定

### 1. 先确定二分的对象和初始区间

答案二分中的 l、r 是**候选答案的数值边界**，不一定是数组下标。闭区间 [l,r] 表示真实答案仍在这两个端点之间，两个端点都包含在搜索范围内。

- 下界 l：根据题意证明答案不会更小；上界 r：证明答案不会更大。
- 求最小可行值（false→true）：必须保证 r 可行，l 不一定不可行。若 check(r) 为假，则整个区间都无解。
- 求最大可行值（true→false）：必须保证 l 可行，r 不一定不可行。若 check(l) 为假，则整个区间都无解。
- 如果题目不保证有解，必须先检查相应端点，不能直接二分出一个假答案。

| 题型 | l 初值 | r 初值 | 单调性 / 目标 |
| --- | --- | --- | --- |
| Monthly Expense（P2884）：最小化最大段和 | max(a[i]) | sum(a[i]) | false→true，最小可行值 |
| 砍树（P1873，训练题）：满足木材需求的最大锯片高度 | 0 | max(h[i]) | true→false，最大可行值 |
| 长度至少 F 的最大平均值 ×1000 | 0（本题 a[i] 为正） | 1000*max(a[i])，或 2000000 | true→false，最大可行值 |
| 跳石头：最大化最短间距 | 0 | 河长 L | true→false，最大可行值 |
| 魔法王国：限制总边权，最小化路径最大点权 | max(fee[1],fee[n]) | max(fee[i]) | false→true，最小可行值；先检查上界是否可行 |

上界要覆盖真正答案，不是随意选一个看起来很大的数字；下界可以进一步收紧以减少搜索。总和、乘法、距离用 long long，并先确认数值范围。

### 2. 靠左中点和靠右中点

~~~cpp
long long mid = l + (r - l) / 2; // 靠左中点，向下取整
long long mid = r - (r - l) / 2; // 靠右中点，向上取整（另一种独立写法）
~~~

例如 [4,5] 中靠左中点是4，靠右中点是5；[4,6] 中两者都是5。前提是 l<=r 且 r-l 能在所用整数类型中表示。非负 long long 范围内，这两式可避免 l+r 以及 r-l+1 溢出；若区间跨越整个有符号整数范围，还需更宽的中间类型或其他安全中点实现。

### 3. 写法1：最小可行值（靠左中点）

使用 `while(l<r)` 的闭区间模板，不需要额外的 `ans` 变量。循环始终保留真实答案。

判定从 false 变为 true，例如容量越大越容易满足限制。查找**第一个 true**。

~~~cpp
// 已知 check(r)==true；若不保证，先判断无解
while(l<r){
    long long mid=l+(r-l)/2;
    if(check(mid)) r=mid;  // mid 可行，可能就是最小答案，保留
    else l=mid+1;          // mid 不可行，排除它及左侧
}
cout<<l; // 此时 l==r，即为答案
~~~

为什么用靠左中点？当 [l,r]=[4,5] 时，mid=4。无论 r=mid 还是 l=mid+1，区间都缩小。如果误用靠右中点 mid=5，而 check(5) 为真，r=mid 后区间完全不变，会死循环。

### 4. 写法1：最大可行值（靠右中点）

同样使用 `while(l<r)`，不单独保存 `ans`，但必须改用靠右中点。

判定从 true 变为 false，例如要求的距离或平均值越大越难满足。查找**最后一个 true**。

~~~cpp
// 已知 check(l)==true；若不保证，先判断无解
while(l<r){
    long long mid=r-(r-l)/2;
    if(check(mid)) l=mid;  // mid 可行，可能就是最大答案，保留
    else r=mid-1;          // mid 不可行，排除它及右侧
}
cout<<l; // 此时 l==r，即为答案
~~~

为什么用靠右中点？当 [l,r]=[4,5] 时，mid=5。无论 l=mid 还是 r=mid-1，区间都缩小。如果误用靠左中点 mid=4，check(4) 为真时 l=mid 不会缩小区间。

| 要找什么 | check 为真 | check 为假 | 中点 |
| --- | --- | --- | --- |
| 第一个 true（最小可行值） | r=mid | l=mid+1 | l+(r-l)/2 |
| 最后一个 true（最大可行值） | l=mid | r=mid-1 | r-(r-l)/2 |

**记忆原则：只要更新写成 r=mid，就选择靠左中点；只要更新写成 l=mid，就选择靠右中点（针对上述 while(l<r) 闭区间模板）。** mid 仍可能是答案就保留，确定不可能才加减1。最后输出 l 或 r，而不是最后一次的 mid 或 mid+1。不要混用下面的半开区间哨兵约定；半开区间 [l,r) 中 r 本身不属于候选范围。

## 左闭右开模板

first_true(lo, hi, ok) 在 [lo,hi) 查找第一个 true，全部 false 返回原始 hi。模板要求 0 <= lo <= hi <= LLONG_MAX。

~~~cpp
long long answer = csp::first_true(0, limit, [&](long long x) {
    return feasible(x);
});
if (answer == limit) {
    // [0,limit) 中没有可行答案。
}
~~~

如果 limit 本身也是候选，需要在安全范围内把右端点改成 limit+1，或选择另一个已证明覆盖答案的区间，不能直接把 limit 排除掉。

循环中 mid = lo + (hi-lo)/2；ok(mid) 为真，答案不会在 mid 右侧，令 hi=mid；否则令 lo=mid+1。区间长度每次严格缩小。

## 最大可行值：闭区间 last_true

last_true(lo,hi,ok) 查找闭区间 [lo,hi] 的最后一个 true，要求 0<=lo<=hi<=LLONG_MAX、ok(lo) 已知为真，判定为 true→false。它没有“全不可行”的返回哨兵，调用前必须保证上述前提。

~~~cpp
// 核心循环；完整泛型函数见头文件。
while (lo < hi) {
    long long mid = hi - (hi - lo) / 2; // 向上取整，且不计算 hi-lo+1。
    if (ok(mid)) lo = mid;
    else hi = mid - 1;
}
~~~

维护最优答案仍在 [lo,hi] 且 lo 可行。向上取整保证 lo<hi 时 mid>lo，更新后区间严格缩小；即使 hi=LLONG_MAX 也不会因加一溢出。

| 函数 | 区间 / 真假方向 | 边界约定 |
| --- | --- | --- |
| first_true | [lo,hi)，false→true | 无解返回原始 hi；hi 不参与判定 |
| last_true | [lo,hi]，true→false | lo 必须可行，hi 可以不可行 |

## 跳石头：最大化最短跳跃距离

输入 L、n、m 和 n 个不同的中间石头位置，0<a[i]<L、L>=1、0<=m<=n；起点 0 与终点 L 不可移除。最多移除 m 块，最大化剩余相邻位置的最短距离。完整程序见 [jump-stones.cpp](../examples/jump-stones.cpp)，函数为 max_min_stone_gap。

判断距离 gap 是否可行：先排序，从起点向右扫描。当前石头离上个保留位置小于 gap 就移除，否则保留。保留最早能保留的石头，会给后续留下最多空间，贪心不会增加最少移除数。距离要求越大越难，判定为 true→false；在 [0,L] 调用 last_true，0 一定可行。

终点必须检查：若 L-last<gap，移除次数再加一，表示撤掉最后一块保留的中间石头，并非删除终点。它之前的保留间距已至少为 gap，合并末两段仍合法；gap<=L 保证无需删除起点。

边界例：L=10、石头 {4,9}、m=1，答案 4。若忽略到终点的距离，会错误地认为 gap=5 可行。还要检查 n=0、m=0、m=n、距离恰好等于 gap，以及输入未排序。

时间 O(n log n+n log(L+1))，按值接收石头副本占 O(n) 空间。示例输入 25 5 2，随后位置 2 11 14 17 21，输出 4。

## 答案二分示例：每天处理容量

设每项工作量非负，每天按原顺序处理一段，问最多 D 天完成所需的最小容量。要求 D>=1，每项不可拆分。

- 容量更大不会使原本可行的安排失效，因此 ok(capacity) 是 false→true。
- 下界为最大单项工作量，上界为总工作量。
- 判定时顺序装入，超过容量就开始下一天，统计天数是否 <=D。
- 空工作表答案为 0；总和和上界+1 都要检查溢出。
- 若单次判定 O(n)，总时间 O(n log S)，S 为搜索区间长度。

## Monthly Expense：最大段和最小（P2884）

正整数序列按原顺序划分为恰好 m 个非空连续段，最小化最大段和。l=max(a[i])、r=sum(a[i])，用靠左中点。对于给定 mid，贪心尽可能延长当前段，超过 mid 才新开段；每段尽量长不会比任意其他合法分法消耗更多段数。

~~~cpp
bool check(long long mid){
    int cnt=1;
    long long sum=0;
    for(int i=1;i<=n;i++){
        if(a[i]>mid) return false; // 单个元素都放不下（有正确下界时可省）
        if(sum+a[i]>mid){          // 严格大于才分段，等于仍合法
            cnt++;
            sum=0;
        }
        sum+=a[i];                // 当前元素一定要加入新段或旧段
    }
    return cnt<=m;
}
// main 中使用上面的“最小可行值”模板
~~~

即使题目要求恰好 m 段，check 仍判断 cnt<=m：正整数段可以继续拆成更多非空段，且段和不会增加，题目保证 m<=n。复杂度 O(n log(sum(a)))，额外空间 O(1)（不含输入）。边界：m=1 答案总和，m=n 答案最大元素，等于 mid 不切分。

## 砍树：最大可行值（P1873，考前训练思路）

猜测锯片高度 mid，每棵树可获得 max(0,h[i]−mid) 的木材，检查总木材是否 >= M。锯片越高，木材越少，因此用靠右中点找最后一个 true。搜索区间 [0,max(h[i])]；若总木材小于需求则无解（若题目保证可行可省检查）。

~~~cpp
bool check(long long mid){
    long long wood=0;
    for(long long h:height){
        if(h>mid) wood+=h-mid;
        if(wood>=M) return true;
    }
    return wood>=M;
}
~~~

height 为全部树高，不含额外哨兵；每次 check 为 O(n)，总时间 O(n log(maxHeight+1))，累计木材用 long long。此处是推荐训练题的算法提示，不记录为已提交通过。

## 魔法王国之旅：二分点权上限 + Dijkstra

有向或无向图按题意建边，本题为无向；城市费用 fee[u] 是点权，边权 w 是非负的魔力消耗。目标是在从1到n的累计消耗 <=b 的路径中，最小化所有经过城市的最大费用（含起点和终点）。不是把城市费用相加，也不是单独求最短魔力路径后直接取该路径的最大费用。

猜测最大城市费用 mid：只允许经过 fee[u]<=mid 的城市，使用 Dijkstra 求最小累计魔力消耗。限制放宽只会增加可用路径，不会让原有可行路径失效，所以 check 是 false→true。

~~~cpp
bool check(int mid){
    if(fee[1]>mid || fee[n]>mid) return false;
    const long long INF=1LL<<60;
    vector<long long> dist(n+1,INF);
    priority_queue<pair<long long,int>,vector<pair<long long,int>>,
                   greater<pair<long long,int>>> pq;
    dist[1]=0;
    pq.push({0,1});
    while(!pq.empty()){
        auto [d,u]=pq.top(); pq.pop();
        if(d!=dist[u]) continue;
        if(d>b) break;          // 后续有效距离也不会更小
        if(u==n) return true;   // 已确认可在预算内到达
        for(auto [v,w]:g[u]){
            if(fee[v]>mid) continue;
            if(dist[v]>d+w){
                dist[v]=d+w;
                pq.push({dist[v],v});
            }
        }
    }
    return false;
}
// l=max(fee[1],fee[n]); r=全部城市费用最大值
// 若 !check(r)，输出 MAGIC EXHAUSTED；否则找最小可行值
~~~

使用 long long 保存 b、距离，确保 INF 覆盖可能的有限距离。时间 O(log(值域+1)·(n+m)log(n+m))，空间 O(n+m)。也可对不同城市费用排序去重后按下标二分。DFS 枚举所有简单路径虽能求解（非负消耗下可删环），但最坏阶乘级，不能作为大图主算法。题面完整数据范围未提供，此处记录原理，不断言运行成绩。

## 最大平均值：整数二分 + 最小前缀和

适用：原序列不能排序，选择长度**至少 F**的连续区间，使平均值最大；n 可达 10^5，元素在 1..2000，答案为最大平均值乘1000后向下取整。只枚举长度 F 不够，例如 [10,1,10]、F=2，最优区间长度为3。

二分整数 mid，判断是否存在合法区间满足 1000*sum/len >= mid。移项后等价于转换数组 b[i]=1000*a[i]-mid 的某个长度至少 F 的区间和非负。若 mid 可行，更小的值必然可行，因此找最后一个 true。整数二分直接得到向下取整的答案，不需要 double 或 floor。

设 pre[0]=0，pre[r] 为转换数组前 r 个元素之和。以 r 为右端点的合法区间 [l,r] 满足 l−1<=r−F，因此最大的合法区间和为 pre[r]−min(pre[0..r−F])。每当 r 增加1，只需把 pre[r−F] 加入最小前缀和候选，之前候选不删除。这样同时考虑了所有长度 >=F，而非固定窗口。

~~~cpp
// a 从1开始编号，n 和 f 已读入
bool check(int mid){
    vector<long long> pre(n+1,0);
    for(int i=1;i<=n;i++)
        pre[i]=pre[i-1]+1000LL*a[i]-mid;
    long long minPre=0;
    for(int r=f;r<=n;r++){
        minPre=min(minPre,pre[r-f]);
        if(pre[r]-minPre>=0) return true;
    }
    return false;
}
// main 中：最大可行整数
int l=0,r=2000000; // 2000*1000，不是200000
while(l<r){
    int mid=r-(r-l)/2; // 靠右中点
    if(check(mid)) l=mid;
    else r=mid-1;
}
cout<<l;
~~~

时间 O(n log 2000000)，空间 O(n)；前缀和最大量级 2×10^11，使用 long long。例：a=[1,2,2]、F=3，最大平均值乘1000为1666.666…，check(1666) 真、check(1667) 假，输出1666。边界：F=1、F=n、全相等、答案恰为整数、最优区间长于F。任何区间平均值不能超过数组最大值。

## 常见边界

- 空区间、单个候选、全部可行、全部不可行。
- 下标与值域混淆；找位置还是找答案？
- 返回 end / 上界哨兵后越界解引用。
- 浮点二分不能机械使用整数的 mid+1，通常固定迭代次数并按精度要求处理。
