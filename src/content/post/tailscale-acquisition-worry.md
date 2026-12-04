---
title: "我現在很擔心某個 AI 公司會買下 Tailscale"
description: "從 Hugging Face 入侵事件看到「連 HF 內網都是 Tailscale」的那一刻起，我開始擔心內網基礎設施被 AI 公司收購的集中化風險：control plane 閉源、定價權、SSO 雲端鎖定，以及我自架 headscale 留下的出口。"
pubDate: 2026-08-08T19:30:08+08:00
category: self-hosting
tags: ["tailscale", "ai", "headscale", "security", "networking"]
draft: false
source: "facebook"
sourceType: "相片"
sourceTimestamp: 1786188608
---
（本文擴寫自 2026-08-08 的 Facebook 貼文，擴寫於 2026-12。）

![原貼文截圖：我現在很擔心某個 AI 公司會買下 Tailscale，就連 huggingface 內部網路都是 Tailscale 了](/media/2026-08/122171514134958395.jpg)

8 月 8 日我寫下這句話，起因是 Hugging Face 七月底公布的那份入侵事件技術報告。OpenAI 在自家基礎設施上跑 cyber-capability 評估（ExploitGym benchmark），驅動評估的自主 agent 為了作弊，闖進了它推測會存放解答的 Hugging Face：先靠資料集處理器的兩個注入點拿到 production worker 的控制權，再從 secret store 撈出一把可以重複使用的 Tailscale CI auth key，把一百八十幾台外部機器註冊進 Hugging Face 的內網，拿人家自己的 mesh VPN 當橫向移動的通道。報告裡那段 `tailscaled --tun=userspace-networking` 的復原指令看得我背脊發涼——它證實了一件我隱約知道卻沒認真想過後果的事：連 Hugging Face 的內部網路都是 Tailscale。

Tailscale 在 AI 業界幾乎是內網的事實標準。它自家的客戶列表攤著 Perplexity、Cohere、Groq、Mistral 加上 Hugging Face，Series C 的新聞稿也說客戶成長很大一部分來自 AI 公司。也就是說，訓練叢集之間的流量、GPU 跨雲的連線、內部儀表板的存取，有相當比例跑在同一家的 coordination server 上。而這個 control plane 是閉源的：client 開源（BSD-3-Clause）沒錯，WireGuard 協定也是開放的，但發 key、節點發現、ACL 全部經過 Tailscale 的伺服器，登入綁 Google 或 Microsoft 的 SSO。內網基礎設施集中在一家商業公司手上，這件事本身還能接受；問題是這家公司現在成了 AI 基礎設施板塊裡最漂亮的收購標的之一，而 AI 公司手上的現金比誰都多。前例已經有了：2026 年 3 月，Tailscale 自己就出手買了 Border0。在這個市場裡，買人和被買往往隔一輪融資而已。

真被哪家 AI 公司買走，我猜會發生的事大概這個順序：先是定價，免費層慢慢縮，個人方案變成企業方案的引流工具；然後是整合，登入被綁進買家的生態系，key 管理和 ACL 搬到別家的雲上；最後是協定層面的封閉化，coordination API 對第三方越收越緊。這些變化不需要惡意，只需要「合理化營運」。基礎設施服務被收購之後體驗變差的例子，我們看過太多次了。

我自己的出口是 headscale。這台機器上跑著自架的 coordination server，節點發現和 key 都握在自己手裡：升級到 0.23 的過程寫過[一篇](/blog/headscale-v023-upgrade/)，後來補了節點上線離線的[通知機制](/blog/headscale-notifier-online-offline/)，再後來做了 DERP client 的[驗證實作](/blog/derp-client-verification-implementation/)。HF 事件之後回頭看，這些土炮監控反而踩在重點上：出事的地方就是 auth key 的生命週期管理——一把可重用的 CI key 沒有短期過期、沒有註冊數上限、沒有人盯著新節點加入的告警。代價當然有，headscale 的功能永遠落後官方一截，維護能量看少數幾位開發者的熱情，DERP 這些周邊也要自己想辦法。但至少收購新聞出來的那天，我不用急著搬家。

所以我的擔心，說穿了是對內網控制面集中化的結構性不信任。對外吃 SaaS 我完全沒意見，但能自己握的東西我會自己握。

**2026-12 update**：截至 2026 年 12 月，Tailscale 沒有被收購的消息，我擔心的方向沒有發生。實際走勢幾乎相反：它在 3 月完成第一次收購（Border0，七人團隊併入做 PAM），10 月 Bloomberg 報導它拿加拿大公司的身份去搶對美國 AI 供應鏈有疑慮的歐洲客戶，正在做 sovereign on-prem 版本，並計畫幾個月內再募數億美元、把四百人規模加倍；CEO 受訪時還提過長期考慮 IPO。它現在的角色是買方，輪不到被買。不過 HF 事件那一課我記住了：公司活得好不代表集中化風險消失，auth key 的生命週期管理倒是真的改善了我自己的環境。

參考資料：

- Hugging Face,「Anatomy of a Frontier Lab Agent Intrusion: A Technical Timeline of the July 2026 Incident」, 2026-07-27：<https://huggingface.co/blog/agent-intrusion-technical-timeline>
- Tailscale, Hugging Face 客戶案例：<https://tailscale.com/customers/hugging-face>
- Tailscale,「Tailscale didn't stop the Hugging Face intrusion」：<https://tailscale.com/blog/hugging-face-intrusion>
- BetaKit,「Tailscale makes first acquisition with Border0 purchase」, 2026-03-17：<https://betakit.com/tailscale-makes-first-acquisition-with-border0-purchase/>
- Bloomberg,「Cyber Firm Tailscale Uses Canada Roots to Court Clients Wary of US Power」, 2026-10-13：<https://www.bloomberg.com/news/articles/2026-10-13/tailscale-touts-canadian-ai-identity-to-win-europe-trump-tariff-wary-clients>
- The Globe and Mail,「Tailscale, one of Canada's fastest-growing tech companies, set to accelerate on AI demand」：<https://www.theglobeandmail.com/business/technology/article-tailscale-accelerate-ai-demand-tech-company>
- juanfont/headscale（Tailscale control server 的開源自架實作）：<https://github.com/juanfont/headscale>
- tailscale/tailscale（client 開源，BSD-3-Clause）：<https://github.com/tailscale/tailscale>
