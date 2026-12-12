---
title: "宣告搬遷半年後，dotfiles 還留在 GNU Stow：stow vs chezmoi 的實測與取捨"
description: "2026-06 一句話貼文宣告要從 stow 換 chezmoi，半年後 repo 從頭到尾停在 GNU Stow——攤出可查證的 repo/系統事實，對照 stow（--no-folding、--target、.stow-local-ignore 實測）與 chezmoi（templating、age 加密、單向 apply）的官方文件，交代為什麼留下來的是輕量的 symlink farm。"
pubDate: 2026-06-23T10:20:53+08:00
category: linux
tags: ["dotfiles", "gnu-stow", "chezmoi", "symlink", "linux"]
draft: false
source: "facebook"
sourceType: "貼文"
sourceTimestamp: 1782181253
---

> 這篇寫於 2026 年 12 月，擴寫自 2026 年 6 月 23 日的一句話 Facebook 貼文：原始草稿只有一行「switch from stow to chezmoi」。半年過去，我把貼文宣告的搬遷計畫、dotfiles repo 的實際狀態、兩個工具的官方文件與我自己在 VM 裡的實測放在一起對照，寫成這篇比較與取捨。

2026 年 6 月我在 Facebook 上發了一張貼文，內容只有一行：switch from stow to chezmoi。當時的意圖很直白——chezmoi 的 templating 與加密看起來能解決我 dotfiles 裡幾個繞不開的痛點，於是我宣布要搬。結果是半年後的今天，dotfiles repo 依舊是一個 GNU Stow 佈局，連一個 chezmoi 相關的 commit 都沒有。這篇先攤出可以查證的事實，再談 stow 與 chezmoi 實質差在哪，最後交代為什麼最後留下來的是 stow。

先把可以照著驗證的部分記清楚，這些是今天（2026-12-12）跑 git 與系統指令得到的結果：dotfiles repo（github.com/G36maid/dotfiles）的 main、g36archpc、headless、magpie-gateway 四個 branch 的完整歷史裡，沒有任何一個 commit 提到 chezmoi；最早與 dotfiles 管理相關的 commit 是 64bb823「Migrate to GNU Stow layout + integrate all configs」，從那之後所有調整都在 Stow 框架內進行，最近的收尾還是 1d0c611「Ignore node_modules when stowing」。本機 Arch VM 上沒有 chezmoi binary，GNU Stow 是 2.4.1。除此之外的判斷——輕量偏好、對 templating 的觀感——屬於個人取捨，我會在正文中明白標示。

GNU Stow 的自我定位是 symlink farm manager：每個 package 目錄複製出它想要的 $HOME 佈局，stow 一次就是在 target 目錄建出指向 package 內容的符號連結。我的用法核心就一行：`stow --no-folding --target="$HOME" */`。`--target` 是必要的，因為 repo 不在 $HOME 底下，stow 的預設 target 是 repo 的父目錄，直接跑會把連結建到 ~/Code/github 去；這點我連 README 裡都特別寫了註解（9e5f413「Document --target=$HOME for stow in README」）。`--no-folding` 則是踩過坑學來的：stow 預設會做 tree folding，當 target 端目錄不存在時直接建一顆目錄級連結，例如 `~/.pi → dotfiles/pi/.pi`；pi 和 opencode 的 runtime state（session、npm package、opencode.db）會順著這顆連結一路寫進 repo working tree，git status 於是永遠髒的，2528de9 那個 commit 就是為此補上這個旗標。強制檔案級連結之後，只有設定檔被連結，runtime state 落在真實目錄，兩邊乾乾淨淨。

排除機制用 `.stow-local-ignore`，格式是 Perl regex 一行一條，我目前只有 node_modules 一條。實測時發現一個容易忽略的語意：package-local ignore 檔會**整份取代**內建預設清單（內建會擋掉 README、LICENSE 這類檔案）。我在 VM 裡試過——package 放一個只寫 `bar` 的 .stow-local-ignore，結果 README.md 照樣被 stow 進 target。所以想要「預設規則加上自己的規則」，得把預設整份抄進來，官方手冊第 4.2 節寫的正是這套優先序。其他日常動作：`-D` unstow、`-R` 先刪再建、`-n` 模擬跑 dry run；碰到 target 端已有同名真實檔，`--adopt` 會把該檔搬進 package 再補連結，收編既有設定很好用，但手冊對它的警告寫得很大聲，它是動 stow 目錄的選項。

chezmoi 這邊我是讀官方文件加上 repo 比較，沒有實機安裝。它是 Go 寫的單體工具（twpayne/chezmoi，2026-12-12 用 GitHub API 實算 22,536 stars；GNU Stow 官方 repo aspiers/stow 是 1,168）。它的模型是 source state → target state 的單向套用：`chezmoi add` 把 $HOME 的檔案收進 source directory，`chezmoi diff` 預覽、`chezmoi apply` 套用、`chezmoi update` 拉 repo 再套用。差異能力確實強：templating 用 Go text/template 加 sprig，`.tmpl` 後綴或 `.chezmoitemplates` 目錄裡的檔案會被當模板處理，`chezmoi data` 列出所有可用變數，`.chezmoidata.yaml` 可以塞自訂資料，`execute-template` 能單測模板片段；機器差異寫成 `{{ if eq .chezmoi.hostname "..." }}` 就能一份檔案吃多台機器。加密是內建一等公民：`chezmoi add --encrypt ~/.ssh/id_rsa`，官方支援 age、git-crypt、gpg、transcrypt，source state 存成 ASCII-armored 的 encrypted_ 檔，edit 時透明解密。單向套用下也有對策：`create_` 屬性只建不覆蓋，`readonly_` 拿走 target 的寫入權限，`modify_` 腳本可以做部分修改。

那為什麼半年沒搬？攤開來說是三件事的加總。第一，我對 dotfiles 管理器的需求窗口很小。機器差異我已經用另一層解掉了——Hyprland 設定是 Lua，`modules/machine.lua` 放 per-host profile，同一份 tree 在各機器共用；chezmoi templating 提供的正是這種能力，但我已經有了，而且 Lua profile 是普通程式碼，可以 if、可以 require，合我對組合式工具的胃口。第二，symlink 模型天然雙向：透過連結編輯檔案，改的就是 repo 裡那份，git diff 立即反映，不用養「改了 target 忘記 chezmoi add」的紀律負擔；chezmoi 的單向 apply 要靠 diff/status 的操作習慣去閉環，這是它多出來的工作，也算不上缺陷。第三，輕量：stow 是 Perl 腳本加模組，只做連結這一件事；chezmoi 是一顆 Go binary 外加 template engine、加密、外部工具整合。stow 那種「cp -rs 的語意糖」設計我很喜歡，缺什麼就自己拿 git、shell 補，這種組合取向在 chezmoi 的整合式設計裡反而得逆著走。

chezmoi 裡我真心認為值得收編的功能是 age 加密：我的 auth.json 目前是 stowed 但 gitignored（連結懸空，各機自建），chezmoi 的 encrypted_ 檔能把秘密直接收進 repo。哪天機器多到 per-host 檔案管理不來，或秘密檔真的需要版本控制，再搬不遲。整個 dotfiles 的來龍去脈（從 2025 年的重灌筆記到 agent 設定怎麼住進 repo，見 [2025 Arch 重灌筆記](/blog/arch-install-notes-2025/)、[system prompt 演進](/blog/system-prompt-evolution/)）都在站上有記錄。貼文裡那句 switch，半年後的答案變成 stay——兩邊的理由都留在這篇裡，供半年後的自己與讀者對照。

References:

- GNU Stow 官方手冊（symlink farm、--target、ignore lists）：<https://www.gnu.org/software/stow/manual/stow.html>
- GNU Stow 官方 repo（aspiers/stow）：<https://github.com/aspiers/stow>
- chezmoi 官方網站與文件首頁：<https://www.chezmoi.io/>
- chezmoi Command overview（add/diff/apply/update/init）：<https://www.chezmoi.io/user-guide/command-overview/>
- chezmoi Templating（.tmpl、execute-template、.chezmoidata）：<https://www.chezmoi.io/user-guide/templating/>
- chezmoi Encryption（age/gpg/git-crypt/transcrypt）：<https://www.chezmoi.io/user-guide/encryption/>
- chezmoi Source state attributes（create_/readonly_/modify_/encrypted_）：<https://chezmoi.io/reference/source-state-attributes>
- stow(8) man page（Arch Linux）：<https://man.archlinux.org/man/stow.8>
- age 加密工具：<https://age-encryption.org/>
- star 數實算：GitHub REST API（repos/aspiers/stow 與 repos/twpayne/chezmoi 的 stargazers_count），2026-12-12 查詢

