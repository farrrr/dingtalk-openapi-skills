---
name: dingtalk-message
description: >
  DingTalk messaging API — work notifications, bot messages, group chat, interactive cards.
  Use when sending notifications, building bots, or managing group communications.
  Trigger keywords: 消息, message, 通知, notification, 機器人, bot, 群, group, 卡片, card, 推送.
compatibility:
  - claude-code
metadata:
  auth: openapi
  platform: dingtalk
  version: 2.0.0
  tags: [dingtalk, message, bot, notification, im]
---

# 釘釘消息推送 API

## 概述

釘釘消息推送涵蓋三大場景：工作通知（應用推送到個人）、機器人消息（單聊/群聊）、互動卡片。每個場景的端點、限流規則、消息格式各不同。

## 操作前先確認

選錯消息通道是最常見的錯誤。用以下決策框架：

| 我要做什麼 | 用哪個 | 關鍵差異 |
|-----------|--------|---------|
| 以應用名義推送通知給員工（生日、入職、系統告警） | **工作通知** | 出現在「工作通知」會話，一次最多推 5000 人 |
| 機器人主動推送消息到個人（單聊） | **機器人單聊消息** | 出現在機器人單聊會話，一次最多 20 人 |
| 機器人推送消息到群 | **機器人群聊消息** | 需要 `openConversationId`，機器人須已在群內 |
| 不需要應用，快速 Webhook 推送到群 | **自定義機器人** | 最簡單，但每分鐘上限 20 條 |
| 發送可互動的動態卡片 | **互動卡片** | 支持按鈕回調、動態更新 |
| 發送 DING 消息（電話/簡訊提醒） | **DING 消息** | 高優先級提醒，有次數限制 |

> **核心區別**：工作通知用舊版 API（`oapi.dingtalk.com`），機器人消息用新版 API（`api.dingtalk.com`），自定義機器人用 Webhook。三者不可混用。

## 1. 工作通知

以應用名義推送到員工的「工作通知」會話。適合系統通知、審批提醒等不需要互動的場景。

### 發送工作通知

```
POST https://oapi.dingtalk.com/topapi/message/corpconversation/asyncsend_v2?access_token={token}

{
  "agent_id": 123456789,
  "userid_list": "user001,user002",
  "to_all_user": false,
  "msg": {
    "msgtype": "text",
    "text": {
      "content": "請提交本週日報。"
    }
  }
}
```

**關鍵參數**：

| 參數 | 必填 | 說明 |
|------|------|------|
| agent_id | 是 | 應用的 AgentID，開發者後台查看 |
| userid_list | 否 | 接收者 userId，逗號分隔，最多 100 人（企業 5000、ISV 1000 的限制是每次呼叫） |
| dept_id_list | 否 | 接收部門 ID，最多 20 個，含子部門所有用戶 |
| to_all_user | 否 | 是否全員推送（true 時忽略 userid_list/dept_id_list） |
| msg | 是 | 消息體（見消息類型速查表） |

**回傳**：`task_id`（異步任務 ID），用於查詢發送進度和結果。

### 工作通知限流

這是釘釘最嚴格的限流之一，**超限後接口返回成功但用戶收不到**：

- 單次推送：企業內部應用 ≤ 5000 人，ISV ≤ 1000 人
- 每分鐘可接收人數：5000 人（所有應用共用）
- 每天每員工：企業 ≤ 500 條，ISV ≤ 100 條
- **相同內容同一天只能給同一員工發 1 條**

### 查詢發送結果

```
POST https://oapi.dingtalk.com/topapi/message/corpconversation/getsendresult?access_token={token}

{
  "agent_id": 123456789,
  "task_id": 256271667526
}
```

回傳 `send_result` 含：`read_user_id_list`, `unread_user_id_list`, `invalid_user_id_list`, `failed_user_id_list`。

### 撤回工作通知

```
POST https://oapi.dingtalk.com/topapi/message/corpconversation/recall?access_token={token}

{
  "agent_id": 123456789,
  "msg_task_id": 256271667526
}
```

## 2. 機器人消息

機器人消息使用**新版 API**，認證方式為 Header。需要先在開發者後台為應用開啟機器人能力。

### 批量發送單聊消息（企業機器人）

```
POST https://api.dingtalk.com/v1.0/robot/oToMessages/batchSend
x-acs-dingtalk-access-token: {token}
Content-Type: application/json

{
  "robotCode": "dingXXXXXXXXXX",
  "userIds": ["user001", "user002"],
  "msgKey": "sampleMarkdown",
  "msgParam": "{\"title\":\"系統通知\",\"text\":\"伺服器 CPU 使用率超過 90%\"}"
}
```

| 參數 | 說明 |
|------|------|
| robotCode | 機器人編碼，開發者後台 → 應用 → 機器人 → robotCode |
| userIds | 接收者 userId 列表，**每次最多 20 個** |
| msgKey | 消息模板 key（見消息類型速查表） |
| msgParam | 消息模板參數，JSON 字串 |

**回傳**：`processQueryKey`（用於查詢已讀和撤回）、`invalidStaffIdList`、`flowControlledStaffIdList`。

> `flowControlledStaffIdList` 非空表示部分用戶被限流 — 需要稍後重試這些用戶。

### 機器人發送群聊消息

```
POST https://api.dingtalk.com/v1.0/robot/groupMessages/send
x-acs-dingtalk-access-token: {token}
Content-Type: application/json

{
  "robotCode": "dingXXXXXXXXXX",
  "openConversationId": "cidXXXXXXXXXX",
  "msgKey": "sampleText",
  "msgParam": "{\"content\":\"Hello, group!\"}"
}
```

> `openConversationId` 是群的唯一標識。從「創建群」API 返回，或透過 `/v1.0/im/chat/id` 從舊的 chatId 轉換。

### 自定義機器人 Webhook

最輕量的消息推送方式，不需要 accessToken，直接用 Webhook URL。

```
POST https://oapi.dingtalk.com/robot/send?access_token={webhookToken}
Content-Type: application/json

{
  "msgtype": "text",
  "text": {
    "content": "監控告警：服務 X 連接逾時"
  },
  "at": {
    "atMobiles": ["13800138000"],
    "isAtAll": false
  }
}
```

**安全設定**（三選一）：
1. 自定義關鍵詞 — 消息內容必須包含設定的關鍵詞
2. 加簽 — URL 加上 `timestamp` + `sign` 參數
3. IP 白名單 — 僅允許指定 IP 呼叫

**限流**：每個機器人每分鐘最多 **20 條**，超過則限流 **10 分鐘**。

### DING 消息

```
POST https://api.dingtalk.com/v1.0/robot/dingMessages/send
x-acs-dingtalk-access-token: {token}

{
  "robotCode": "dingXXXXXXXXXX",
  "receiverUserIds": ["user001"],
  "content": "請盡快處理工單 #1234"
}
```

## 3. 群消息管理

### 會話 1.0 vs 2.0

- **會話 1.0**：基本群管理（創建、修改、查詢），返回 `chatid`
- **會話 2.0**（場景群）：進階功能（吊頂、群模板、機器人管理），返回 `openConversationId`

新應用推薦使用會話 2.0。

### 創建群（會話 2.0）

```
POST https://api.dingtalk.com/v1.0/im/sceneGroups
x-acs-dingtalk-access-token: {token}

{
  "templateId": "xxxx",
  "ownerUserId": "user001",
  "userIds": ["user001", "user002"],
  "title": "專案 Alpha 群"
}
```

### 查詢群成員

```
POST https://api.dingtalk.com/v1.0/im/sceneGroups/members/query
x-acs-dingtalk-access-token: {token}

{
  "openConversationId": "cidXXXX",
  "cursor": "0",
  "size": 100
}
```

## 4. 互動卡片

互動卡片支持按鈕點擊回調、動態更新內容，適合審批通知、任務分配等需要即時互動的場景。

### 創建並投放卡片

```
POST https://api.dingtalk.com/v1.0/card/instances/createAndDeliver
x-acs-dingtalk-access-token: {token}

{
  "cardTemplateId": "xxx.xxx",
  "outTrackId": "unique-id-001",
  "cardData": { "cardParamMap": { "title": "審批通知", "content": "張三提交了請假申請" } },
  "imGroupOpenDeliverModel": { "robotCode": "dingXXX" },
  "openSpaceId": "dtv1.card//IM_GROUP.cidXXX"
}
```

### 更新卡片

```
PUT https://api.dingtalk.com/v1.0/card/instances
x-acs-dingtalk-access-token: {token}

{
  "outTrackId": "unique-id-001",
  "cardData": { "cardParamMap": { "status": "已通過" } }
}
```

> 互動卡片的模板在開發者後台 → 卡片平台中配置。`cardTemplateId` 格式為 `開發者帳號.模板名`。

## 消息類型速查表

### 機器人消息（新版 API — msgKey/msgParam）

| 類型 | msgKey | msgParam 格式 |
|------|--------|---------------|
| 文本 | `sampleText` | `{"content": "xxx"}` |
| Markdown | `sampleMarkdown` | `{"title": "xxx", "text": "xxx"}` |
| 圖片 | `sampleImageMsg` | `{"photoURL": "xxx"}` |
| 連結 | `sampleLink` | `{"title": "xxx", "text": "xxx", "messageUrl": "xxx", "picUrl": "xxx"}` |
| 卡片（1 按鈕） | `sampleActionCard` | `{"title": "xxx", "text": "xxx", "singleTitle": "xxx", "singleURL": "xxx"}` |
| 卡片（2 按鈕橫向） | `sampleActionCard6` | `{"title": "xxx", "text": "xxx", "buttonTitle1": "xxx", "buttonUrl1": "xxx", "buttonTitle2": "xxx", "buttonUrl2": "xxx"}` |
| 語音 | `sampleAudio` | `{"mediaId": "xxx", "duration": "毫秒"}` |
| 檔案 | `sampleFile` | `{"mediaId": "xxx", "fileName": "xxx", "fileType": "xlsx"}` |

### 工作通知消息（舊版 API — msg.msgtype）

| 類型 | msgtype | 必要欄位 |
|------|---------|---------|
| 文本 | `text` | `text.content` |
| 圖片 | `image` | `image.media_id` |
| 語音 | `voice` | `voice.media_id`, `voice.duration` |
| 檔案 | `file` | `file.media_id` |
| 連結 | `link` | `link.title`, `link.text`, `link.messageUrl` |
| OA | `oa` | `oa.head`, `oa.body`（支持 status_bar） |
| Markdown | `markdown` | `markdown.title`, `markdown.text` |
| 卡片 | `action_card` | `action_card.title`, `action_card.markdown`, `action_card.single_title`, `action_card.single_url` |

### Webhook 消息（自定義機器人）

| 類型 | msgtype | 說明 |
|------|---------|------|
| 文本 | `text` | 支持 @成員 |
| Markdown | `markdown` | 支持 Markdown 子集（h1-h6、引用、粗體/斜體、連結、圖片） |
| 連結 | `link` | 圖文連結 |
| 整體跳轉卡片 | `actionCard` | 單按鈕跳轉 |
| 獨立跳轉卡片 | `actionCard` | 多按鈕，每個按鈕不同 URL |
| FeedCard | `feedCard` | 多條圖文列表 |

> Webhook 不支持圖片、語音、檔案類型消息。需要這些類型請用機器人 API。

## NEVER

- **不要把工作通知和機器人消息搞混** — 工作通知用 `oapi.dingtalk.com` + `agent_id`，機器人用 `api.dingtalk.com` + `robotCode`
- **不要忽略工作通知「相同內容限制」** — 同一天、同一員工、相同內容只能收到 1 條（接口返回成功但不送達）
- **不要在自定義機器人上做高頻推送** — 每分鐘 20 條上限，超過會被禁 10 分鐘
- **不要假設 msgParam 是 Object** — 它是 **JSON 字串**，需要 `JSON.stringify()`
- **不要忘記 agent_id** — 工作通知必帶，在開發者後台查看，不是 appKey
- **不要直接拼接 Webhook URL 裡的 sign** — 加簽有嚴格的時間戳和 HmacSHA256 規範
- **不要用 chatId 呼叫會話 2.0 的 API** — 2.0 使用 `openConversationId`

## 常見錯誤

| 錯誤碼 | 說明 | 解法 |
|--------|------|------|
| `invalidParameter.messageType` | 消息類型不對 | 檢查 msgKey/msgtype 拼寫和對應的 msgParam/msg 結構 |
| `Forbidden.Robot.NotExist` | 機器人不存在 | 確認 robotCode 正確、應用已開啟機器人能力 |
| `invalidParameter.openConversationId` | 群 ID 無效 | 確認群存在、機器人已加入群 |
| 90018（舊版） | agent_id 不正確 | 從開發者後台重新取得 AgentID |
| 90028（舊版） | 接收人數超過上限 | 分批發送（每批 ≤ 100 人） |

## 相關參考

- 認證：`../../reference/auth.md`
- 通用錯誤碼：`../../reference/error-codes.md`
- 入口技能：`../../SKILL.md`
