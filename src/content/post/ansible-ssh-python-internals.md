---
title: "原來 Ansible 本質上只是 ssh + python"
description: "從一句話頓悟「Ansible 本質上只是 ssh + python」拆解執行流程：inventory 名單、被包起來的 OpenSSH 連線與 pipelining、Ansiballz 把 module 打包成 zip 從 stdin 灌進遠端 Python、JSON 回傳，以及 agentless 設計的速度代價與 mitogen 的 2025–2026 復活。"
pubDate: 2025-10-26T16:00:08+08:00
category: linux
tags: ["ansible", "ssh", "python", "automation", "devops"]
draft: false
source: "facebook"
sourceType: "貼文"
sourceTimestamp: 1761465608
---

> 本文擴寫自 2025-10-26 的 Facebook 貼文——當時只寫了一句話：「原來 Ansible 本質上只是 ssh + python ...」。2026 年 12 月擴寫成完整文章，原理與版本資訊以撰寫當下的官方文件為準。

第一次真正去看 Ansible 的執行流程時，那句話就從段子變成了事實：控制節點上一支 Python 程式，透過 SSH 把另一小段 Python 程式送到目標機器上執行，再把結果收回來。沒有 daemon、沒有資料庫、沒有 agent。官方文件[對控制節點的需求](https://docs.ansible.com/projects/ansible/latest/installation_guide/intro_installation.html)就寫著「幾乎任何裝了 Python 的 UNIX-like 機器」，而受管節點甚至不用裝 Ansible，只要能 SSH 進去、有互動式 POSIX shell、有 Python 可用。看懂這一層之後，很多以前背起來的「特性」都變成可以推導的結論。

整個架構可以用一句話概括：**inventory 說要連哪些機器，SSH 是傳輸層，module 是被推過去執行的程式，JSON 是溝通語言。** 下面照一次 playbook 執行的連線流程拆開來看。

## 1. inventory：連線名單

Ansible 的世界觀從一份 inventory 開始。最簡單的形式就是 INI 檔：

```ini
[web]
server1.example.com
server2.example.com ansible_python_interpreter=/usr/bin/python3

[db]
db1.example.com
```

之後所有操作都對這份名單做。想先驗證連線，跑 ad-hoc 指令就好：

```console
$ ansible web -i inventory -m ping
```

這裡的 `ping` module 不是 ICMP，它就是登入遠端後執行一段回傳 `pong` 的程式碼——一個「SSH 通了、Python 能跑」的最小證明。`ansible_python_interpreter` 這類變數可以直接寫在 inventory 裡，或者統一放在 `ansible.cfg` 的 `[defaults]`；這支設定檔 Ansible 會依序找環境變數 `ANSIBLE_CONFIG`、當前目錄、`~/.ansible.cfg`、`/etc/ansible/ansible.cfg`，先找到的優先。

## 2. SSH 連線：被包起來的 OpenSSH

預設的 connection plugin 叫 `ansible.builtin.ssh`，做的事就是[呼叫系統上的 ssh 執行檔](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/ssh_connection.html)。所以你放在 `~/.ssh/config` 裡的 ProxyJump、金鑰、alias 全都直接生效——Ansible 沒有另外發明一套 SSH，這是它裝完就能動的主要原因。密碼認證它插不上手（預設 plugin 不會跟使用者互動要密碼），官方也因此建議用 `ssh-agent`。

SSH 這個通道能送的東西比互動式 shell 多得多，這點我之前寫過兩個例子：[$TERM 是怎麼被帶過去的](/blog/ssh-term-environment/)，以及[有人在 SSH 裡開了一間咖啡店](/blog/ssh-terminal-shop-tui/)。Ansible 用的則是第三種：把整支程式從 stdin 灌進去。

預設情況下 Ansible 會把 module 先寫到遠端的暫存檔再用第二條連線執行，之後清掉。這樣來回好幾趟，於是有個關鍵開關 `pipelining`：

```ini
[ssh_connection]
pipelining = True
```

打開之後 module 直接被 pipe 進遠端 Python 的 stdin，省掉落盤與額外連線，[文件說這能帶來「非常顯著」的加速](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/ssh_connection.html)。它預設是關的，因為跟 `sudo` 的 privilege escalation 有歷史包袱（sudoers 得先關 `requiretty`）。我自己機器少、又都跑在同一個使用者下，第一件事就是把它打開。

## 3. module 推送：一個 zip 塞進 stdin

接著是整個系統最有趣的部分。官方文件的[module 架構說明](https://docs.ansible.com/projects/ansible/latest/dev_guide/developing_program_flow_modules.html)寫得很清楚：以 Python module 為例，Ansiballz 框架會把 module 本身連同它 import 的 `module_utils` 打包成一個 zipfile，Base64 編碼後包進一支小 Python script——任務參數就以 JSON 字串的形式嵌在這支 script 裡。遠端把這支 script 餵給 Python，wrapper 解出 zipfile、把參數塞進 `basic.py` 的私有變數，再把 module 當成 `__main__` import 進來執行。

換句話說，你在 playbook 裡寫的：

```yaml
- name: 確認 nginx 在跑
  ansible.builtin.service:
    name: nginx
    state: started
```

到頭來就是「name: nginx、state: started 這兩個參數的 JSON」被送過去，module 開頭的 `AnsibleModule` 物件解析它、做事、把結果印成 JSON。受管節點上需要哪個 Python 直譯器，Ansible 第一次執行 Python module 時會自動偵測（`auto` 模式），也可以用 `ansible_python_interpreter` 指定路徑；[文件還特別提醒](https://docs.ansible.com/projects/ansible/latest/reference_appendices/interpreter_discovery.html)舊的 `auto_legacy` 選項在 ansible-core 2.21 已被移除。沒有 Python 的設備也不是完全沒救——`raw`、`script` 這類不靠 Python 的 module 就是為網路設備準備的逃生口。

整段流程畫出來是：

```mermaid
sequenceDiagram
    participant C as 控制節點
    participant S as sshd
    participant P as 受管節點
    C->>S: ssh 連線（inventory 帳號）
    C->>P: 送出 wrapper script（zip + JSON 參數）
    P->>P: 解 zip、以 __main__ 執行 module
    P-->>C: stdout 印出一個 JSON 物件
```

## 4. 結果回傳：一個 JSON 收工

module 結束前把結果字典印到 stdout，控制節點的 `normal` action plugin 解析成 dict 交回 executor。所以 `ansible -m command` 之類的輸出裡那層 `{"changed": true, "rc": 0, ...}` 不是裝飾，就是遠端那支程式的完整回傳值。順帶一提，回傳的字串會被標記成 `Unsafe`——遠端機器傳回來的內容若直接被 Jinja2 展開，等於讓受管節點對控制節點注入程式碼，這個防禦是歷史教訓換來的。

## 5. 這個設計貴在哪

Agentless 的好處顯而易見：受管節點零安裝、零常駐行程、不用管 agent 升級與版本漂移，SSH 金鑰發好就管控到哪。代價同樣明顯——每個 task 都要重新走一次「打包 module、建立 SSH 執行、啟動直譯器、收 JSON」的循環，而預設並發只有 `forks = 5`。幾百台機器跑長 playbook 時，這些固定成本會一個 task 一個 task 疊起來。

社群的解法是 [mitogen](https://github.com/mitogen-hq/mitogen)：把 module 直接送進遠端常駐的 Python 直譯器裡以 RPC 執行，省掉每次 fork 與重新打包。這個專案有段時間幾乎停擺——2022 年中釋出 0.3.3 之後沉默了數年，2025 年起在新維護者手上復活，[最近一次 release 是 2026 年 11 月的 v0.3.55](https://mitogen.networkgenomics.com/changelog.html)，支援到 Ansible 15。不過它有個結構性的尷尬：mitogen 是以第三方 strategy plugin 的方式接進 Ansible 的，而 Ansible 12（2025 年，原貼文發布時的最新版）[已經開始警告第三方 strategy plugin 會在未來被移除](https://github.com/mitogen-hq/mitogen/issues/1278)，官方整合方案還在討論。要拿它救效能，得先接受這層不確定性。

## 我的評價

「ssh + python」這個本質對我來說是加分項。它表示 Ansible 的行為永遠可以降級除錯：開 `ANSIBLE_KEEP_REMOTE_FILES` 留下遠端的 module 檔、直接 `ssh` 進去手跑一遍，沒有黑盒。缺點也都源自同一個設計——慢（每 task 全套流程重來）、YAML playbook 寫複雜邏輯很彆扭、出錯時的輸出又長又難讀，大量參數與動態行為被塞進 YAML 之後，除錯體驗遠不如直接讀一段 Python。

所以我的界線是：機器少、流程固定，shell script 或一個 Makefile 常常夠用；一旦要跨多台機器維持「宣告式的一致狀態」——裝什麼、開什麼服務、組態檔長怎樣——Ansible 用一點速度換取可重放性，還是划算的。有趣的是，「把一小段程式碼推到遠處執行、只回傳結構化結果」這個模式最近在別的領域又出現一次：Anthropic 談 agent 呼叫 MCP 時主張[讓 agent 寫程式呼叫 API 而不是逐個 tool call](/blog/mcp-code-execution-mode/)，我在那篇文章裡比較過兩者——省的都是同樣的東西：來回的固定成本。

### References

- [Ansible Installation Guide — control/managed node requirements](https://docs.ansible.com/projects/ansible/latest/installation_guide/intro_installation.html)
- [Ansible module architecture（Ansiballz、action plugin、pipelining）](https://docs.ansible.com/projects/ansible/latest/dev_guide/developing_program_flow_modules.html)
- [Interpreter Discovery（ansible_python_interpreter / auto 模式）](https://docs.ansible.com/projects/ansible/latest/reference_appendices/interpreter_discovery.html)
- [ssh connection plugin（pipelining 預設值與設定）](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/ssh_connection.html)
- [Ansible Configuration Settings（ansible.cfg 搜尋順序、forks）](https://docs.ansible.com/projects/ansible/latest/reference_appendices/config.html)
- [mitogen-hq/mitogen（GitHub）](https://github.com/mitogen-hq/mitogen)
- [Mitogen Release Notes（v0.3.55，2026-11-17）](https://mitogen.networkgenomics.com/changelog.html)
- [mitogen issue #1278 — 第三方 strategy plugin 未來方向](https://github.com/mitogen-hq/mitogen/issues/1278)
