---
title: "基本資料結構：queue、stack 與那節沒寫完的 linked list"
description: "從 2023 年高二寫到一半的 HackMD 資料結構筆記擴寫：queue 與 stack 的概念對應到 C++ 容器轉接器與 deque 底盤、單調棧與循環佇列實戰、pop 回傳 void 與 queue 沒有 iterator 的設計理由，以及鏈結串列對 vector 的 cache locality 取捨。"
pubDate: 2023-11-13 19:29:42 +0800
category: programming
tags: ["資料結構", "演算法", "C++", "教學"]
draft: false
source: "hackmd"
sourceType: "note"
sourceTimestamp: 1699874982
---

> 這篇擴寫於 2026 年，底稿是我高二（2023 年 11 月）寫在 HackMD 上的演算法教學筆記第 2 章，當時寫給社團學弟妹看。原稿的 queue 和 stack 各只有半頁，鏈結串列停在「雙向鏈結串列」六個字就斷了，這次補齊，也加上這幾年用 C++ 標準庫踩過的坑。

## 三個結構，一條主線

queue、stack、linked list 是所有線性資料結構的地基：queue 只准從尾進、從頭出；stack 只准從同一端進出；linked list 則把「下一個元素是誰」交給每個節點自己記。接下來按當年筆記的順序走一遍概念，再對應到 C++ 的 std::queue、std::stack、std::list，最後談什麼時候該選哪個。

## 1. 佇列：先進先出

排隊結帳是最直觀的比喻：先排進隊伍的人，櫃台一空就先結帳。queue 只提供兩個操作——enqueue 把資料加到隊伍最後，dequeue 把最前面的資料移走，不允許插隊，也不允許從中間離開。這種先進先出（FIFO）的紀律看起來死板，但圖論的 BFS、作業系統的排程、訊息佇列，要的正是「先來先服務」。

C++ 的 std::queue 把這組介面包好了：

```cpp
#include <iostream>
#include <queue>

int main() {
    std::queue<int> q;
    q.push(1); q.push(2); q.push(3);  // enqueue
    while (!q.empty()) {
        std::cout << q.front() << ' ';  // 只能看最前面
        q.pop();                        // dequeue
    }
    // 輸出：1 2 3
}
```

## 2. 堆疊：後進先出

stack 像把牛排一片一片疊起來，每次只能拿最上面那片：push 疊上去，pop 拿走最上面，其他位置的資料碰不到。後進先出（LIFO）最經典的例子就是函數呼叫——每呼叫一個函數，它的區域變數和返回地址就被 push 進呼叫堆疊，返回時 pop 掉，巢狀呼叫一層層展開、又一層層收回，順序剛好反轉。遞迴寫太深把 stack 空間吃光，就是 stack overflow。

```cpp
#include <iostream>
#include <stack>

int main() {
    std::stack<int> s;
    s.push(1); s.push(2); s.push(3);
    while (!s.empty()) {
        std::cout << s.top() << ' ';
        s.pop();
    }
    // 輸出：3 2 1，和進去的順序相反
}
```

## 3. queue 和 stack 都只是「殼」

標準庫裡 std::queue 和 std::stack 屬於容器轉接器（container adapter）：它們自己不存資料，只是包著另一個容器，把介面限縮到該有的操作。預設底盤是 std::deque（雙端佇列），兩端插入移除都是常數時間，拿來當 queue（尾進頭出）或 stack（同一端進出）都很合適：

```cpp
#include <deque>
#include <iostream>

int main() {
    std::deque<int> dq;
    dq.push_back(1);   // 尾端 O(1)
    dq.push_front(0);  // 頭端也是 O(1)
    std::cout << dq.front() << dq.back() << '\n';
    // 輸出：01
}
```

底盤可以換，std::stack<std::vector<int>> 也合法，只是要自己承擔 vector 擴容搬家的代價。介面越窄，能用錯的地方就越少，這層殼的設計我覺得很聰明。

## 4. 實戰：單調棧與循環佇列

當年筆記停在定義，這裡補兩個我後來真用過的招。第一個是單調棧：維護一個內部由底到頂遞增的 stack，每個索引最多進出各一次，就能在 O(n) 內求出每個位置右邊第一個比它大的值：

```cpp
#include <iostream>
#include <stack>
#include <vector>

int main() {
    std::vector<int> a = {3, 1, 4, 1, 5, 9, 2, 6};
    std::vector<int> ans(a.size(), -1);
    std::stack<size_t> st;  // 存索引
    for (size_t i = 0; i < a.size(); ++i) {
        while (!st.empty() && a[st.top()] < a[i]) {
            ans[st.top()] = a[i];  // i 是 top 右邊第一個更大值
            st.pop();
        }
        st.push(i);
    }
    for (int x : ans) std::cout << x << ' ';
    // 輸出：4 4 5 5 9 -1 6 -1
}
```

每個索引最多 push、pop 各一次，總量 O(n)，均攤每個位置 O(1)——上一章談的均攤分析在這裡就派上用場。第二個是循環佇列：用陣列實作 queue 時，dequeue 之後 head 一直前進，陣列前段就浪費了；把 head 和 tail 對陣列大小取模繞回去，同一塊空間就能重複使用，嵌入式系統的 ring buffer 就是這個思路。

## 5. 補完當年斷掉的鏈結串列

原稿那一節寫到「每個人記錄自己下一個元素是誰」就斷了。補完的話：單向鏈結串列的每個節點記著指向下一個節點的指標；雙向鏈結串列再多記一個指回前一個的指標，可以倒著走：

```cpp
struct Node {
    int value;
    Node* prev;
    Node* next;
};
```

std::list 就是雙向鏈結串列：任意位置插入移除 O(1)，而且疊代器在其他位置增刪之後不會失效，這是它相對 vector 少數的硬保證。代價是隨機存取 O(n)，節點又散落在 heap 各處。這個代價比直覺大得多：vector 的元素在記憶體裡連續排列，CPU cache 一次載一整段，走訪時幾乎筆筆命中；linked list 跳著走，幾乎每步都 miss。Stroustrup 在 Going Native 2012 的 keynote 秀過實測，即使在理論上 list 占優的排序插入場景，vector 也經常比較快。所以我的預設是 vector，只有真的需要已知位置的 O(1) 插入移除、或疊代器永不失效時，才考慮 list。

## 6. 踩雷筆記

三個我或身邊的人真踩過的坑。第一，std::queue::pop 和 std::stack::pop 都回傳 void，想拿值得先 front() 或 top() 再 pop——ISO C++ 委員會的提案文件 P3182R1 講得很清楚：如果 pop 邊移除邊回傳拷貝，拷貝半路擲出例外時元素已經離開容器卻沒人收到，值就憑空消失，所以標準庫選擇把兩件事拆開。代價是新手很容易寫出 int x = q.pop() 編譯不過。第二，queue 和 stack 刻意不提供 iterator：走訪中間元素等於破壞資料結構自己的紀律，要掃一遍就該用 vector 或把元素逐一搬出來。第三，若拿 std::deque 自己寫 stack，記住擴容規則——在兩端插入會讓所有 iterator 失效，但元素的參照和指標仍然有效；在中段插入則連參照一起失效；vector 更嚴格，擴容時連參照都可能全部失效。

## 我的評價

回頭看，queue 和 stack 的定義當年寫得沒什麼問題，缺的是定義之後的一切：標準庫的對應、實戰用法、效能取捨，這些都是後來寫題目、翻文件慢慢補出來的。這三個結構本身不難，難的是選擇——什麼時候 vector 就夠、什麼時候真需要 deque 或 list，光背定義學不會，只能靠踩坑。

要挑缺點的話：這類入門教學很容易停在概念加範例程式，但 cache locality 這種真正影響選型的東西，教科書往往一筆帶過，我當年的筆記更是連寫完都沒有。另外單調棧只看程式碼很難看出為什麼是 O(n)，建議拿紙把元素的進出順序畫一遍，比盯著程式碼看十遍有用。

## 參考

- [std::queue – cppreference](https://en.cppreference.com/w/cpp/container/queue)：容器轉接器介面與預設底層容器 deque。
- [std::stack – cppreference](https://en.cppreference.com/w/cpp/container/stack)。
- [std::deque – cppreference](https://en.cppreference.com/w/cpp/container/deque)：兩端操作複雜度與 iterator 失效規則。
- [std::list – cppreference](https://en.cppreference.com/w/cpp/container/list)：雙向鏈結串列的保證與限制。
- [Should std::list be deprecated? – Stack Overflow](https://stackoverflow.com/questions/13779719/should-stdlist-be-deprecated)：收錄 Stroustrup 在 Going Native 2012 keynote 的 vector、list 實測與討論。
- [P3182R1: Add container pop methods that return the popped value – open-std.org](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3182r1.html)：ISO C++ 提案，詳述 pop 回傳 void 的例外安全考量。
