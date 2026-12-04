---
title: "競程 C++ Tips：從 C 轉進 STL 的基本功"
description: "從 C 轉 C++ 寫競程的技巧筆記：IO 優化原理、struct 的 operator<、sort 自訂比較、vector/queue/stack/priority_queue、set/map/lower_bound 的正確用法與常見陷阱。"
pubDate: 2023-11-13T18:49:38+08:00
category: programming
tags: ["c++", "stl", "競程", "演算法"]
draft: false
source: "hackmd"
sourceType: "note"
sourceTimestamp: 1699872578
---
本文整理自 2023-11-13 的 HackMD 競程筆記，擴寫於 2026-12；原筆記為當時競程時期所寫，語法以 C++17 為主。

我剛從 C 轉到 C++ 寫競程的時候留了這份筆記，核心只有一件事：把 C 裡要自己動手的活交給 STL 和語法糖，腦袋留給演算法。底下按實際寫一題的順序整理，程式碼都能直接複製進 judge。後來自己架 Online Judge 的時候（過程寫在[這篇](/blog/cms-online-judge-deployment/)）又回頭翻了一次這些基本盤——judge 收到的程式碼，九成就是這些零件拼出來的。

## 1. 萬用標頭檔

```cpp
#include <bits/stdc++.h>
using namespace std;
```

`bits/stdc++.h` 一次引入所有標準庫，比賽時不用記哪個函式在哪個標頭檔。但它不是 C++ 標準的一部分，是 GCC libstdc++ 的私有標頭檔，clang 搭 libc++ 或 MSVC 都編不過，正式專案請乖乖一個一個 include。

## 2. 把 cin/cout 調到最快

```cpp
int main() {
    ios_base::sync_with_stdio(false);
    cin.tie(nullptr);
}
```

這兩行是解題程式的固定開場。預設情況下 C++ 的 stream 會和 C 的 stdio 保持同步，讓 cin 和 scanf 混用也不亂序，代價是每次輸出入都多一層緩衝協調；`sync_with_stdio(false)` 關掉這層同步，cin 就用自己的緩衝直接跑。另外 cin 預設「綁」著 cout，每次讀輸入前會先把 cout 的內容冲出來，這是為互動式問答設計的行為，對解題只有拖慢，`cin.tie(nullptr)` 把綁定解除。副作用是關掉之後不能混用 printf 和 cout，否則輸出順序會亂掉。輸入量大的題目，有沒有這兩行常常就是 AC 和 TLE 的差別。

## 3. cin/cout 基本讀寫

```cpp
int main() {
    int c;
    double d;
    cin >> c >> d;
    cout << c << ' ' << d << '\n';
}
```

`>>` 自動跳過空白和換行，型態跟著變數走，不用像 scanf 寫 `%d %lf` 那樣對格式字串。要注意 cout 不會自動幫你加空格或換行，要自己補 `<< ' '` 和 `'\n'`；而且用 `'\n'` 別用 `endl`，endl 每次都強制冲緩衝，輸出量大時明顯變慢。

## 4. string

```cpp
int main() {
    string s;
    cin >> s;               // 像 scanf("%s")，讀到空白為止
    s.push_back('!');
    s.pop_back();
    s += "def";             // 字串可以直接相加
    sort(s.begin(), s.end());
    cout << s << ' ' << s.size() << '\n';
}
```

string 底層就是字元陣列，但把 C 字串的痛點全補掉了：`s.size()` 是 O(1)，不用 `strlen` 一個字一個字數；`==`、`<` 直接比較字典序，不用 `strcmp`；`s[i]` 一樣可以照下標戳，只是越界就是未定義行為，戳之前先看 `size()`。

## 5. struct：自己定義比較和運算

```cpp
struct Axis {
    double x, y;
    bool operator<(const Axis& b) const {   // 比到原點的距離
        return x * x + y * y < b.x * b.x + b.y * b.y;
    }
    Axis operator+(const Axis& b) const {
        return {x + b.x, y + b.y};
    }
};

int main() {
    Axis a = {3.5, 6.4};
    Axis b = {1.6, -2.9};
    cout << (a < b) << '\n';
    cout << (a + b).x << ' ' << (a + b).y << '\n';
}
```

在 struct 裡寫 `operator<`，等於告訴整個語言「這個型態該怎麼比大小」：sort、set、priority_queue 從此都直接吃這個 struct，不用另外傳比較函數。`operator+` 同理，二維向量的加法寫起來就像內建型態一樣自然。

## 6. pair

```cpp
int main() {
    pair<int, int> p1 = {3, 5};
    pair<int, int> p2 = make_pair(10, 2);
    cout << (p1 < p2) << '\n';   // 先比 first，相同才比 second
    cout << p1.first << ' ' << p1.second << '\n';
}
```

pair 是內建好比較規則的小型 struct：先比 first、再比 second，這個字典序是標準保證的。座標排序、把（權重, 編號）一起丟進 priority_queue，都靠這個內建比較省掉自訂 struct 的工。

## 7. sort 與自訂比較函數

```cpp
bool cmp(int a, int b) {
    return a > b;   // a 該排在 b 前面 => 由大到小
}

int main() {
    int a[5] = {1, 5, 4, 2, 3};
    sort(a, a + 5);       // 由小到大
    sort(a, a + 5, cmp);  // 自訂順序
    sort(a + 1, a + 4);   // 只排 a[1] 到 a[3]
    for (int i = 0; i < 5; i++) cout << a[i] << ' ';
    cout << '\n';
}
```

C 的 `qsort` 要寫回傳 int 的 compare 函數，而且不保證複雜度；`sort` 保證 O(N log N)，比較函數只要回傳 bool「a 是否該排在 b 前面」。對 struct 排序：

```cpp
struct Point { int x, y; };

bool cmp(const Point& a, const Point& b) {
    if (a.x == b.x) return a.y < b.y;   // x 相同比 y
    return a.x < b.x;
}

int main() {
    vector<Point> pts(5);
    for (auto& p : pts) cin >> p.x >> p.y;
    sort(pts.begin(), pts.end(), cmp);
    for (auto& p : pts) cout << p.x << ' ' << p.y << '\n';
}
```

比較函數的參數用 const 參照，可以少一次 copy。

## 8. vector

```cpp
int main() {
    vector<int> v;      // 空的，這時戳 v[0] 是未定義行為
    v.push_back(1);
    v.push_back(3);
    v.push_back(2);
    v.pop_back();       // 括號裡不傳東西
    cout << v.size() << ' ' << v.back() << '\n';
    sort(v.begin(), v.end());
    reverse(v.begin(), v.end());
    for (int i : v) cout << i << ' ';
    cout << '\n';
}
```

宣告方式有幾種，初學最容易踩的是最後一種的語感：

```cpp
vector<int> a;        // 長度 0
vector<int> b(10);    // 長度 10，值全為 0
vector<int> c(10, 1); // 長度 10，值全為 1
vector<int> d[10];    // 這是「10 個空的 vector」，不是長度 10 的 vector
```

`push_back` 是攤還 O(1)，空間不夠時 vector 會整個搬去更大的記憶體。存圖的 adjacency list 幾乎都靠它：每個點有幾個鄰居事先不知道，開 `int g[N][N]` 直接爆記憶體，開 vector 陣列就沒這個問題。

```cpp
vector<int> g[100005];

int main() {
    int m;
    cin >> m;
    while (m--) {
        int u, w;
        cin >> u >> w;
        g[u].push_back(w);   // w 在 u 的 adjacency list 裡
        g[w].push_back(u);   // 無向圖兩邊都要加
    }
}
```

## 9. queue、stack、priority_queue

這三個容器的介面刻意長得一樣：只有 `push` 和 `pop`，而且 `pop` 不回傳值——要先取值再 pop，取值前先檢查 `empty()`。

```cpp
int main() {
    queue<int> q;
    q.push(3);
    q.push(5);
    if (!q.empty()) cout << q.front() << '\n';  // queue 從 front 取值
    q.pop();
    cout << q.size() << ' ' << q.empty() << '\n';
}
```

stack 取值的介面叫 `top()`，沒有 `front()`：

```cpp
int main() {
    stack<int> st;
    st.push(3);
    st.push(5);
    cout << st.top() << '\n';  // 最上面的
    st.pop();
    cout << st.size() << '\n';
}
```

priority_queue 就是 heap，預設最大的在上，塞個 `greater<>` 換成最小的在上：

```cpp
int main() {
    priority_queue<int> pq;                              // max-heap
    priority_queue<int, vector<int>, greater<int>> pq2;  // min-heap
    pq.push(1);
    pq.push(3);
    pq.push(2);
    cout << pq.top() << '\n';  // 3
    pq.pop();
}
```

struct 有定義 `operator<` 就能直接丟進 priority_queue，Dijkstra 和一堆貪心題的標準配備。BFS 之前先用 queue 熟操作：[NEOJ 37](https://neoj.sprout.tw/problem/37/)、[ZeroJudge a982](https://zerojudge.tw/ShowProblem?problemid=a982)；stack 練習：[NEOJ 36](https://neoj.sprout.tw/problem/36/)、[ZeroJudge c123](https://zerojudge.tw/ShowProblem?problemid=c123)；priority_queue 練習：[NEOJ 59](https://neoj.sprout.tw/problem/59/)、[ZeroJudge b151](https://zerojudge.tw/ShowProblem?problemid=b151)。

## 10. iterator 與 auto

STL 容器不像陣列是連續一塊記憶體，需要 iterator 這種「通用化的指標」才能走訪、指定範圍。`begin()` 指向第一個元素，`end()` 指向最後一個元素的下一格（那格沒有值），所以所有範圍都是左閉右開，跟 sort 傳 `a` 和 `a+n` 是同一套邏輯。

```cpp
int main() {
    vector<int> v = {1, 3, 2};
    for (vector<int>::iterator it = v.begin(); it != v.end(); ++it)
        cout << *it << '\n';
    auto last = v.end();
    --last;                 // 退一格才是最後一個元素
    cout << *last << '\n';
}
```

iterator 的型別名稱很長，C++11 的 `auto` 讓編譯器自己推導：

```cpp
for (auto it = v.begin(); it != v.end(); ++it) cout << *it << '\n';
```

## 11. set、multiset、map

set 是集合，insert、erase、find 都是 O(log N)：

```cpp
int main() {
    set<int> s;
    s.insert(3);
    s.insert(2);
    s.insert(3);                     // 重複 insert 不會多一個
    s.erase(3);
    if (s.find(4) == s.end()) cout << "Not Found\n";
    for (int o : s) cout << o << ' ';  // 走訪時自動由小到大
    cout << '\n';
}
```

`find` 找到回傳指向該元素的 iterator，找不到回傳 `end()`。要存重複的東西用 multiset，但它的 `erase(值)` 會把所有相同的元素刪光，只刪一個要傳 iterator：`s.erase(s.find(3))`。

map 存 key 到 value 的對應，key 可以是任何能比較的型別，操作都是 O(log N)：

```cpp
int main() {
    map<string, int> cnt;
    string w;
    while (cin >> w) cnt[w]++;   // key 不存在會自動建立、值為 0
    cnt.erase("cat");            // 從 map 消失；只設 0 的話 key 還在
    for (auto& [key, val] : cnt)
        cout << key << ':' << val << '\n';
}
```

`cnt[w]++` 很方便，但有個陷阱：光是「讀」`cnt[w]` 也會把不存在的 key 插進去。計數類的題目 map 好用，只是底層紅黑樹常數比裸陣列大，值域小到開得下陣列時就用陣列，同樣的複雜度，map 比較容易 TLE。

## 12. lower_bound 與 upper_bound

`lower_bound` 在已排序的資料裡二分搜，回傳指向第一個「不小於 val」的元素的 iterator，全部都比 val 小則回傳 `end()`；`upper_bound` 則是第一個「大於 val」的，兩者剛好差一個等號。

```cpp
int main() {
    vector<int> v = {1, 3, 6, 8, 9};
    auto it = lower_bound(v.begin(), v.end(), 5);    // 指向 6
    cout << *it << ' ' << it - v.begin() << '\n';    // 減 begin 得到下標
    auto it2 = upper_bound(v.begin(), v.end(), 6);   // 大於 6 最小 = 8
    cout << *it2 << '\n';
}
```

set 和 map 的版本是成員函數，寫法不一樣：

```cpp
int main() {
    set<int> s = {1, 3, 6, 8, 9};
    auto it = s.lower_bound(6);      // 指向 6
    cout << *prev(it) << '\n';       // 小於 6 的最大值 = 3

    map<int, int> m = {{1, 9}, {-2, 5}, {3, -7}, {6, 8}};
    auto mit = m.lower_bound(2);     // 對 key 二分搜，得到 key=3
    cout << mit->first << ' ' << mit->second << '\n';
}
```

兩種寫法不可混用：把 set 的 iterator 丟給 `std::lower_bound(begin, end, val)`，編譯不會報錯，但它只能一格一格往前找，複雜度從 O(log N) 退化成 O(N)，是當年親身踩過的隱性 bug。

## 13. 參照與 range-based for

參照是變數的別名，函數參數加 `&` 就是直接操作原物件，不用再繞指標：

```cpp
void my_swap(int& a, int& b) {
    int t = a;
    a = b;
    b = t;
}

int main() {
    int a = 3, b = 5;
    my_swap(a, b);
    cout << a << ' ' << b << '\n';  // 5 3
}
```

更實際的用途是省 copy：把 vector 用傳值的方式傳進函數，會整個 O(N) 複製一遍，加個 `&` 就變 O(1)：

```cpp
long long total(vector<int>& a) {   // 只讀的話可以再加 const
    long long s = 0;
    for (int x : a) s += x;
    return s;
}
```

range-based for 配 structured bindings（C++17）讀寫都方便，要修改元素或避免 copy 就加 `&`：

```cpp
int main() {
    vector<pair<int, int>> pts(5);
    for (auto& [u, v] : pts) cin >> u >> v;   // 沒有 & 輸不進去
    for (auto& [u, v] : pts) cout << u << ' ' << v << '\n';
}
```

## 2026-12 update

這些技巧今天全部還能用，C++20/23 只是讓幾個地方更順手：排序可以換 `std::ranges::sort`，直接指定 struct 成員當投影（projection）來排，不用再寫比較函數；C++23 的 `std::print("{} {}", a, b)` 取代 cout 的串接輸出，格式化寫法接近 Python；structured bindings 在當年已是 C++17 標配，現在是日常語法。`bits/stdc++.h` 到今天仍不是標準，有些平台能過純粹是因為背後用 GCC。至於 `endl` 換 `'\n'`、IO 優化那兩行，在 2026 年的賽場上依然值回票價。
