---
title: "25 個 container 的自架 compose 服務總覽，與一次 JWT groupUuid 空 claim 的 401 除錯實錄"
description: "以一套自架 Docker Compose 多服務系統為主體：25 個 container 的角色分類（traefik/nginx 邊界、backend/postgres、MQTT 與 localstack 佇列、Headscale 多實例、loki+promtail+grafana 觀測）、單一 network 與 volume 交接介面的互連約定、log 的兩層看法；再以 2025-11 的實戰案例收尾——登入回 200 但下游 401，全新 DB 重跑重現後 decode JWT 發現 groupUuid 空字串，讀碼定位到 users.controller 的 DISABLE_MFA 分支沒有查 groups、只有 OTP 分支有填。"
pubDate: 2026-04-28 03:51:12 +0800
category: self-hosting
tags: ["docker", "docker-compose", "jwt", "mfa", "postgres", "traefik", "nginx", "loki", "self-hosting", "debugging"]
draft: false
source: "hackmd"
sourceType: "note"
sourceTimestamp: 1777319472
---

> 本文由 2026-04-28 匯出的 AI agent 除錯對話紀錄擴寫而成（案例本身發生在 2025 年 11 月），記錄一套自架 Docker Compose 多服務系統的服務拓樸，以及一次「登入回 200、下一個請求卻 401」的除碼實錄。公司內部細節已改寫成通用架構。

## 一套 compose 拉起來是什麼樣子

整套系統用一份 compose 檔管理，`docker compose up -d` 一次拉起 25 個 container。第一次看到那串啟動輸出會以為自己開了什麼資料中心，其實拆開看每個角色都很單純：

| 分類 | 服務 | 角色 |
|---|---|---|
| 進出流量 | `traefik-edge` | 唯一的邊界路由，終結 TLS、按 hostname 分流 |
| | `nginx-web`、`nginx-mqtt`、`nginx-vpn` | 各自負責 web、MQTT、VPN 流量的反向代理 |
| 應用 | `frontend`、`backend` | 前端靜態頁與 Express API |
| | `cronjob` | 定時排程任務 |
| 資料 | `postgres` | 唯一的有狀態服務，帳號、群組、授權都在這 |
| 訊息 | `mqtt-service`、`mqtt-service-handler`、`mqtt-publish-handler` | MQTT broker 加兩個 worker |
| | `sqs-handler`、`localstack` | SQS consumer 對上 localstack 模擬的 AWS（寄信走 SES） |
| VPN | `headscale-1`、`headscale-2`、`headscale-handler` | 兩個 Headscale 控制實例加一個同步 handler |
| 觀測 | `loki`、`promtail`、`grafana` | 容器 log 收進 Loki、Grafana 查詢 |
| | `renderer` | 圖表/報表渲染 |
| 一次性 | `cert-generator`、`ca-generator`、`config-generator` | 產憑證、產 nginx 設定，做完就退場 |

這套服務清單的維護經驗後來直接餵給了 [Headscale v0.23 升級](/blog/headscale-v023-upgrade/)——compose 裡那兩顆 `headscale-1`、`headscale-2` 就是同一個 fork 的多實例部署。

## 服務怎麼互連

三個約定撐起整個拓樸：

1. **單一 network**。所有 container 掛在同一個 `app-net`，compose 的 service name 就是 DNS 名稱，backend 連資料庫寫 `postgres:5432`，不需要知道 IP。
2. **volume 當交接介面**。`traefik-edge` 和三顆 nginx 共用一個 `shared-ssl` volume 放憑證；`nginx-configs` volume 由 `config-generator` 寫入後 nginx 再讀；`cert-generator` 和 `ca-generator` 把證書塞進 volume 之後 `Exited (0)` 走人。所以 `docker compose ps` 裡偶爾看到掛掉的 generator 不用緊張，那是任務型 container 的正常狀態。
3. **log 兩層看**。臨場除錯用 `docker compose logs backend --tail 30` 直接看 stdout；長期查詢走 promtail 抓容器 log 進 Loki、Grafana 下查詢。這次案例的所有證據都來自前者。

## 實戰案例：登入 200，下一個請求 401

症狀很怪：`POST /api/v2/login` 回 200 拿到 token，但帶著 token 打 `GET /api/v2/groups/status` 得到 401 Unauthorized。直覺會懷疑資料庫狀態爛掉，於是我請當時正在用的 Zed agent（那套工作流的筆記在[遠端 Zed 架構](/blog/zed-remote-architecture/)）把整組服務砍掉重來，用全新資料庫驗證一次：

```console
$ docker compose -f docker-compose.yml ps          # 全空，服務確實停了
$ docker volume ls | grep postgres                 # 沒有持久 volume，重開就是全新 DB
$ docker compose -f docker-compose.yml up -d       # 25 個 container 重新拉起
```

然後逐一檢查 DB。使用者 `admin` 存在、群組 `default-group` 存在，`GroupUsers` 關聯表裡也有一筆把它們接起來的紀錄——資料完全正確。用正確密碼登入：

```console
$ curl -s -X POST http://localhost/api/v2/login \
    -H "Content-Type: application/json" \
    -d '{"username":"admin","password":"..."}' | jq .
{
  "accessToken": "eyJ0eX...",
  "uuid": "22222222-...",
  "role": 0,
  "status": 1
}
```

注意回應裡**沒有 `groupUuids` 欄位**。把 token 的第二段 base64 decode：

```json
{
  "userUuid": "22222222-...",
  "supervisorUuid": "22222222-...",
  "groupUuid": "",
  "createdAt": 1762149510080,
  "expiredAt": 1762235910080
}
```

`groupUuid` 是空字串。DB 明明有群組關聯，token 裡卻沒有，帶著空 claim 打需要 group 的 endpoint 自然 401。全新資料庫重跑一遍症狀原樣重現，環境因素排除，剩下唯一嫌疑人就是登入流程的程式碼。

## 讀碼：兩個分支的差別

`users.controller.js` 的 login handler 驗完密碼後，先組好 token 明文，再依 `mfaType` 分支：

```js
const accessTokenClearText = {
    userUuid: user.uuid,
    supervisorUuid: user.supervisorUuid,
    groupUuid: '',   // 寫死空字串
    createdAt: moment().valueOf(),
    expiredAt: moment().valueOf() + (jwtConst.EXPIRATION_TIME * 1000),
};

switch (user.mfaType) {
    case MfaType.DISABLE_MFA:            // 值 0，最常見的分支
        var accessToken = jwt.encode(accessTokenClearText, jwtConst.TOKEN_SECRET);
        user.dataValues.accessToken = accessToken;
        user.dataValues.mfaFlag = false;
        deferred.resolve(user);          // 沒查 groups，直接簽發
        break;
    case MfaType.SEND_OTP_VIA_MAIL:
        if (user.dataValues.status == 1) {
            user.dataValues.mfaFlag = true;    // 走 OTP 信件驗證流程
            deferred.resolve(user);
        } else {
            // 這裡才查了 groups
        }
        break;
}
```

OTP 分支裡有查：

```js
User.findOne({
    attributes: ['uuid'],
    where: { uuid: user.uuid, deleted: false },
    include: [{ model: Group, attributes: ['uuid'], required: true }],
}).then(function (model) {
    user.dataValues.groupUuids = model
        ? model.Groups.map(group => group.uuid)
        : [];
    deferred.resolve(user);
});
```

也就是說：**關掉 MFA 的帳號（`mfaType = 0`，預設值、也是絕大多數帳號）拿到的是一個沒填 group claim 的 token；只有走 OTP 流的特定 status 分支才會把 `groupUuids` 查出來塞進去。** backend log 印的 `Log User MFA type ------- 0` 直接坐實了走的是哪條路——順帶一提，這段 debug 程式碼把明文密碼也一起 `console.log` 出來了，修 bug 之外這是另一個該修的項目。

## 修法與心得

修法很直接：在 `DISABLE_MFA` 分支 encode token 之前，補上和 OTP 分支同一段的 Group 查詢，把 `groupUuid` / `groupUuids` 填進 payload。所有成功登入的路徑都該帶 group 資訊，不該只出現在非主流分支。

這次學到的模式值得記下來：

- 「單一 endpoint 200、下游 endpoint 401、DB 資料一切正常」這個組合，八成是 token payload 少了 claim，先 decode JWT 再說。
- 「全新 DB 重跑一次」是排除環境因素最快的手法，compose 架構下成本就是一分鐘；重現成功代表 bug 穩定存在，不是資料爛掉。
- 授權 middleware 需要的 claim，簽發端必須在**每一條**簽發路徑都填。多分支 switch 裡只在一條路徑做查詢，就是這種 bug 的溫床。

另外這整套 stack 跑在我的 homelab 上，同機的其他服務（照片去重的 [fclones 實錄](/blog/fclones-photo-dedup-homelab/)、NAS 網路那篇[暗管拉線](/blog/rental-ethernet-concealed-wiring/)）是同一台機器的鄰居。
