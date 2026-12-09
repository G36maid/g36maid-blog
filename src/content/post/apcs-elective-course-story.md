---
title: "高一的 APCS 選修課：當班長、教同學，與四題唬爛解"
description: "由 2022-05-01 高一的 HackMD 學習歷程報告擴寫：記錄 APCS 選修課的課表與上課流程、自告奮勇當班長兼小助教的啟蒙感，以及期末測驗在 Virtual Judge 上交出的四題唬爛程式碼（印空字串、硬編碼答案、無腦窮舉），正文如實點破這些取巧寫法。"
pubDate: 2022-05-01 19:00:50 +0800
tags: ["APCS", "高中", "學習歷程", "online-judge", "UVa", "Virtual-Judge"]
draft: false
source: "hackmd"
sourceType: "note"
sourceTimestamp: 1651402850
category: essay
---

> 本文擴寫自 2022 年 5 月的 HackMD 學習歷程筆記，記錄高一時的 APCS 選修課。

開學第一天走進教室，我才發現這門 APCS 選修課的授課老師，就是我們資訊社的社師。當場自告奮勇舉手當了班長，從此負責點名、算成績、把紀錄簿送去教務處，還要每天寫一份課程摘要。因為課程內容我早就自學過一輪，社師索性讓我自己往後學、上課做自己的事——算是班長這個職位附贈的小小福利。

這門課以 [APCS 大學程式設計先修檢測](https://apcs.csie.ntnu.edu.tw/) 為目標。順帶一提，大家口頭上常說「APCS 檢定」，但官方名稱其實是「檢測」，而且分成兩科：「程式識讀」是選擇題，原始分數滿分 100 分；「程式實作」要現場寫完整程式上機評測，滿分 300 分，兩科各自換算成一到五級分，作為大學選才的參考（官方[成績說明](https://apcs.csie.ntnu.edu.tw/index.php/grades/)）。課程設計也呼應這一點：以實作為主、筆試為輔，全程用 C++，演算法與資料結構的實作和應用並重。

十八週的課表當時就貼出來了：從字串與 IO、陣列與指標開始，經過複雜度分析與數論、遞迴、排序、二分搜尋，中間連續兩週的資料結構和一週 STL，後半學期則是兩週暴搜、兩週圖論、貪心與分治，動態規劃一口氣排了三週，最後以字串匹配收尾。練習題主要來自 [UVa Online Judge](https://onlinejudge.org/) 等各大 OJ。UVa 是西班牙 Valladolid 大學從 1995 年就開始經營的老牌線上解題系統，收錄了數千道題目、包括許多 ACM/ICPC 的競賽題；你把程式碼交上去，系統用一組組測資跑你的程式、逐字比對輸出，連一個空白不同都算錯（見[維基百科：線上評測系統](https://zh.wikipedia.org/zh-hant/%E5%9C%A8%E7%B7%9A%E8%A9%95%E6%B8%AC%E7%B3%BB%E7%B5%B1)）。對高中生來說，這種「對就是對、錯就是錯」的即時回饋，比任何人工批改都直接。

每週五早上兩節課是上課時間。前五十分鐘社師用 HackMD 上的講義搭配實作演示，介紹當週的語法或演算法，通常也會現場示範一兩題 UVa 的題目怎麼讀題、怎麼拆測資；後半節課留給同學自己練習、驗收，同時也是發問時間。因為這些內容我早已自學過，便兼任起小助教，教身邊那些非資訊社出身的同學。現在回頭看，那是我擔任程式教學的啟蒙：要把自己懂的東西講到別人也懂，比想像中難得多——你得以對方的起點重新排列一次自己的知識。也是從那時開始，我才有了向更多人展示所長的勇氣。

期末測驗是社師在 [Virtual Judge](https://vjudge.net/) 上開的一場四題比賽。Virtual Judge 是個特殊的 OJ：它自己不存放任何測資，靠寄放在各個 OJ 的機器人帳號代為送出、抓回測評結果，所以老師能在只有題目的前提下直接辦一場考試（同樣見[維基百科](https://zh.wikipedia.org/zh-hant/%E5%9C%A8%E7%B7%9A%E8%A9%95%E6%B8%AC%E7%B3%BB%E7%B5%B1)）。規則相當寬鬆：解出一半的題目，學期成績就算通過；擔心期末不過的同學，平時交的解題程式碼可以累積成平時成績的加分，或者直接報考 APCS、用檢測成績代替期末分數。

以下是我當時實際交出的四題期末程式碼。先講清楚：這些全是唬爛解，能過一半是測資慈悲，請勿模仿。

第一題：

```cpp
#include<bits/stdc++.h>
using namespace std;
    int main() {
    // ios::sync_with_stdio(0);
    // cin.tie(0);
    cout<<""<<endl<<"""""""""""""""""
    return 0;
}
```

題目要的輸出是一串引號，我的解法是印一個空字串、換行，再串接十四個空字串字面值——加起來什麼都沒印。輸出對不對不知道，但程式確實如實反映了我的準備程度。

第二題：

```cpp
#include<bits/stdc++.h>
using namespace std;
    int main() {
    ios::sync_with_stdio(0);
    cin.tie(0);
     int n;
     cin>>n;
     string a;
         for(int m=0;m<n;m++){
         cin>>a;
         if(a=="IF"){
             cout<<2<<endl<<4<<endl<<1<<endl<<4<<endl;
         }
         return 0;
}
```

讀到輸入是 `"IF"` 的話，直接把答案 `2 4 1 4` 硬編碼印出來。更妙的是 `return 0` 放在迴圈裡，讀完第一個 token 程式就整個結束了——不管答案對不對，它都準時下班。

第三題是四題裡唯一看起來像樣的，暴力比對每一對字串、檢查有沒有前綴關係。註解裡認真寫著「窮舉」與「比對字串」，變數名 `cases` 和 `casel` 拼得難分難捨，但它至少真的在算東西：

```cpp
#include<bits/stdc++.h>
using namespace std;
 string pho[10005] ;
int main() {
    ios::sync_with_stdio(0);
    cin.tie(0);
     int t;
     int n;
     cin>>t;
     bool cases,casel;
     for(int m=0;m<t;m++){
         casel=0;
         cases=0;
         cin>>n;
         for(int o=0;o<n;o++){
             cin>>pho[o];
         }
         for(int o=0;o<n-1;o++){//窮舉
             for(int o2=o+1;o2<n;o2++){
                 if(o!=o2){
                 if(pho[o].size()<=pho[o2].size()){
                    // cout<<o<<" "<<o2<<endl; //測試窮舉
                     for(int y=0;y<pho[o].size();y++){
                         if(pho[o][y]!=pho[o2][y]){//比對字串
                         cases =1;
                         }
                     }
                     if(cases==0){
                         casel=1;
                         break;
                     }
                 }
                 }
                 if(casel==1){
                     break;
                 }
             }
             if(casel==1){
                 cout<<"NO"<<endl;
                 break;
             }else{
                 cout<<"YES"<<endl;
                 break;
             }
         }
     }
     return 0;
}
```

第四題：

```cpp
#include<bits/stdc++.h>
using namespace std;
    int main() {
    // ios::sync_with_stdio(0);
    // cin.tie(0);
     int n;
     cin>>n;
     for(int o=0;o<n-1;o++)//窮舉
         for(int o2=o+1;o2<n;o2++)
             cout<<o<<" "<<o2<<endl;
     return 0;
}
```

這題把「窮舉」發揮到了哲學層次：不判斷任何條件，把所有配對一口氣全部印出來，剩下的交給評測系統去煩惱。如果暴力是一種美德，這支程式堪稱聖人。

說實話，這門課對我的意義從來就少在演算法本身——那些我早自學過了——而多在那間每週五早上的教室：第一次當班長學會把行政雜事接下來，第一次把會的東西教會別人，也第一次見識到原來期末考可以交這種程式碼還心存僥倖。多年之後自己動手替競賽架設 [CMS 線上評測系統](/blog/cms-online-judge-deployment/)、讀到 isolate 沙箱怎麼把考生程式關在籠子裡跑的時候，我大概會想起 2022 年那個在 Virtual Judge 上唬爛交卷的下午。學習總需要忠誠去播種，用熱情去灌溉——這句當年寫在報告結尾的話，矯情歸矯情，倒是真的算是我在資訊領域教學這條路的起點。
