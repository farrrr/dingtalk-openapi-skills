---
name: dingtalk-todo
description: >
  DingTalk todo task API — create, update, delete tasks, manage executor status, query org todo list.
  Covers both work todos (third-party with detailUrl) and personal todos.
  Trigger keywords: 待辦, todo, 任務, task, 執行者, executor, 待處理, pending.
compatibility:
  - claude-code
metadata:
  auth: openapi
  platform: dingtalk
  version: 1.0.0
  tags: [dingtalk, todo, task]
---

# 釘釘待辦任務

## 概述

釘釘待辦任務服務端 API，涵蓋工作待辦（第三方待辦）和個人待辦的 CRUD、執行者狀態管理、企業待辦列表查詢。

Base URL：`https://api.dingtalk.com`

## 操作前先確認

1. **工作待辦還是個人待辦？** — 工作待辦需帶 detailUrl（跳轉三方應用詳情頁），用 `CreateTodoTask` API；個人待辦（與用戶手動建立的相同）用 `CreatePersonalTodoTask` API，需要用戶 token 而非應用 token
2. **用 userId 還是 unionId？** — 待辦 API 全部使用 **unionId**，不是 userId。這和多數其他釘釘 API 不同
3. **需要 DING 通知嗎？** — 需在 notifyConfigs 中設 `dingNotify: "1"`；注意 creatorId 和 executorIds 相同時收不到 DING 通知
4. **是純通知還是業務自閉環？** — 純通知場景不傳 detailUrl，用戶可在待辦列表直接完成；業務自閉環需傳 detailUrl，用戶需跳轉三方頁面操作

## 工作待辦 vs 個人待辦

| | 工作待辦 | 個人待辦 |
|---|---|---|
| API | `POST /v1.0/todo/users/{unionId}/tasks` | `POST /v1.0/todo/users/me/personalTasks` |
| detailUrl | **必填**（2024/2/1 起） | 不需要 |
| 認證方式 | 應用 accessToken | 用戶 token（個人身份） |
| 列表完成 | 不可直接完成，需跳轉詳情頁 | 可在列表直接完成 |
| sourceId | 必填且唯一 | 不需要 |
| 查詢方式 | `QueryOrgTodoTasks` 可查 | `QueryOrgTodoTasks` 查不到 |

## 章節 1：創建待辦

### 創建工作待辦

```
POST /v1.0/todo/users/{unionId}/tasks?operatorId={operatorUnionId}
```

關鍵參數：
- `subject`（必填）：標題，最大 1024 字元
- `sourceId`：業務系統唯一 ID，**一個待辦對應一個 sourceId**，重複會報 `task exist`
- `detailUrl`：`{ appUrl, pcUrl }` — 2024/2/1 起為必填
- `executorIds`：執行者 unionId 陣列，建議不超過 100 人
- `participantIds`：參與者 unionId 陣列
- `dueTime`：截止時間，Unix 毫秒時間戳
- `priority`：10（較低）、20（普通）、30（較高）、40（緊急）
- `isOnlyShowExecutor`：true 時只在執行者的待辦列表顯示
- `notifyConfigs.dingNotify`：`"1"` 發送 DING 通知
- `todoType`：`TODO`（待辦，預設）或 `READ`（待閱）

### 創建個人待辦

```
POST /v1.0/todo/users/me/personalTasks
```

需要**用戶 token**（非應用 token），透過「獲取用戶 token」API 取得。

## 章節 2：更新待辦

```
PUT /v1.0/todo/users/{unionId}/tasks/{taskId}?operatorId={operatorUnionId}
```

可更新欄位：subject, description, dueTime, done, executorIds, participantIds。

設 `done: true` 將待辦標記為已完成（所有執行者一併完成）。

## 章節 3：更新執行者狀態

當待辦有多個執行者，需個別更新完成狀態時：

```
PUT /v1.0/todo/users/{unionId}/tasks/{taskId}/executorStatus?operatorId={operatorUnionId}
```

Body：
```json
{
  "executorStatusList": [
    { "id": "executorUnionId1", "isDone": true },
    { "id": "executorUnionId2", "isDone": false }
  ]
}
```

最多支援 1000 個執行者。

## 章節 4：刪除待辦

```
DELETE /v1.0/todo/users/{unionId}/tasks/{taskId}?operatorId={operatorUnionId}
```

業務系統側刪除待辦後，需呼叫此 API 同步刪除釘釘側待辦。

## 章節 5：查詢企業待辦列表

```
POST /v1.0/todo/users/{unionId}/org/tasks/query
```

Body：
```json
{
  "nextToken": "0",
  "isDone": false,
  "roleTypes": [["executor"], ["creator"]],
  "todoType": "TODO"
}
```

限制：
- 僅能查詢透過 `CreateTodoTask` API 且 detailUrl 不為空的工作待辦
- 已完成待辦最多查 180 天內的
- 手動創建的個人待辦查不到
- roleTypes 外層 list 為 OR，內層 list 為 AND

## 常用端點速查表

| 操作 | Method | Path |
|------|--------|------|
| 創建工作待辦 | POST | `/v1.0/todo/users/{unionId}/tasks` |
| 創建個人待辦 | POST | `/v1.0/todo/users/me/personalTasks` |
| 更新待辦 | PUT | `/v1.0/todo/users/{unionId}/tasks/{taskId}` |
| 更新執行者狀態 | PUT | `/v1.0/todo/users/{unionId}/tasks/{taskId}/executorStatus` |
| 刪除待辦 | DELETE | `/v1.0/todo/users/{unionId}/tasks/{taskId}` |
| 查詢企業待辦列表 | POST | `/v1.0/todo/users/{unionId}/org/tasks/query` |

## 待辦紅點規則

待辦入口的紅數字 = 已逾期待辦數量 + 當天待辦數量。

- 工作待辦紅點：未完成待辦數量
- 個人待辦紅點：已逾期待辦數量
- 釘釘待辦紅點總數 = 工作待辦紅點 + 個人待辦紅點

建立待辦時需設定 dueTime 為當天或之前，才會觸發紅點。

## 絕對不要

- **NEVER** 混用 userId 和 unionId — 待辦 API 全部使用 **unionId**，傳 userId 會報參數錯誤或找不到用戶
- **NEVER** 重複使用 sourceId — 一個 sourceId 對應一個待辦，重複會報 `task exist`。更新待辦後不需要換 sourceId，建立新待辦才需要
- **NEVER** 用應用 token 呼叫個人待辦 API — `CreatePersonalTodoTask` 需要用戶 token（透過「獲取用戶 token」取得），用應用 token 會報 `tokenTypeError`
- **NEVER** 假設工作待辦可以在列表直接完成 — 帶 detailUrl 的工作待辦只能跳轉三方頁面操作，需業務系統完成後呼叫 UpdateTodoTask 同步狀態
- **NEVER** 期望 QueryOrgTodoTasks 查到個人待辦 — 此 API 僅查詢工作待辦（detailUrl 非空），個人待辦不在查詢範圍
- **NEVER** 忽略 creatorId = executorId 時不發 DING 通知的行為 — 這是系統設計，需用不同用戶當 creator

## 常見錯誤

| 錯誤碼/訊息 | 原因 | 解法 |
|-------------|------|------|
| `todo.taskCreate.paramError: task exist` | sourceId 重複 | 每個新待辦使用唯一 sourceId |
| `todo.taskCreate.paramError: subject is oversize` | 標題超過 1024 字元 | 縮短標題 |
| `todo.taskCreate.flowControlError` | 對同一執行者或企業建立待辦頻率過高 | 降低呼叫頻率，加入延遲 |
| `todo.taskCreate.tokenTypeError` | 個人待辦用了應用 token | 改用用戶 token |
| `todo.taskUpdate.paramError: task not belong to bizTag` | 待辦不屬於該應用 | 確認 taskId 和 unionId 對應正確的應用建立的待辦 |
| `todo.taskDelete.paramError: task not exist` | 待辦 ID 不存在 | 確認 taskId 正確 |
| `todo.orgTaskQuery.paramError: nextToken is invalid` | 分頁游標格式錯 | 首次傳 `"0"`，後續用上次回傳的 nextToken |

## 相關參考

- **MANDATORY**（處理認證問題時）：讀取 `../../reference/auth.md` 確認 accessToken 和用戶 token 取得方式
- **MANDATORY**（遇到錯誤碼時）：讀取 `../../reference/error-codes.md` 確認通用錯誤處理
