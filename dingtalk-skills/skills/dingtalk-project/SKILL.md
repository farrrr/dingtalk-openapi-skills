---
name: dingtalk-project
description: >
  DingTalk Teambition project management API — projects, tasks, work hours, members.
  Use when managing projects, creating tasks, or tracking work hours via Teambition.
  Trigger keywords: 項目, project, Teambition, 任務, task, 工時, work hours, 看板.
compatibility:
  - claude-code
metadata:
  auth: openapi
  platform: dingtalk
  version: 2.0.0
  tags: [dingtalk, project, teambition, task, workhours]
---

# 釘釘 Teambition 項目管理

## 概述

釘釘項目（Teambition）是釘釘內建的項目任務協同工具，以「事」為中心而非以「對話」為中心。API 分為**項目任務**（關聯具體項目）和**自由任務**（不關聯項目的個人任務）兩類。

**重要前提：** 所有 API 接口**只適用於新版 Teambition 項目**。若企業使用的是舊版項目，API 調用會失敗。企業默認為新版，可在項目應用左下角「更多 > 回到舊版」切換。

## 操作前先確認

**Teambition 項目 vs 釘釘待辦，哪個場景用哪個？**

| 需求 | 用 Teambition (`/v1.0/projectManager/...`) | 用釘釘待辦 (`/v1.0/todo/...`) |
|---|---|---|
| 多人協作、看板管理、里程碑 | 是 | 否 |
| 工時記錄、資源管理 | 是 | 否 |
| 個人簡單待辦（提醒我做 XXX） | 否 | 是 |
| 關聯審批流程的任務 | 否 | 是 |
| 需要任務分組、工作流狀態機 | 是 | 否 |

**Teambition 的兩種 ID 體系：**

Teambition 有自己的 ID 體系，與釘釘的 `userId`/`corpId` 不同：
- `tbUserId`：Teambition 用戶 ID（需先通過 `userId` 轉換獲取）
- `tbOrgId`：Teambition 企業 ID（需先通過 `corpId` 轉換獲取）

**務必在操作前先完成 ID 轉換：**

```
釘釘 userId → tbUserId（調用「根據userId獲取Teambition項目用戶ID」）
釘釘 corpId → tbOrgId（調用「獲取Teambition項目企業ID」）
```

---

## 1. 項目管理

**所需權限：** Teambition 項目管理讀寫權限（僅支援企業內部應用）

### 獲取 Teambition 企業 ID

```http
GET /v1.0/projectManager/organizations/info?userId={dingUserId}
Host: api.dingtalk.com
x-acs-dingtalk-access-token: {token}
```

返回：`tbOrgId`（後續所有操作都需要）

### 根據 userId 獲取 Teambition 用戶 ID

```http
GET /v1.0/projectManager/users/info?userId={dingUserId}
Host: api.dingtalk.com
```

返回：`tbUserId`

### 創建項目

```http
POST /v1.0/projectManager/organizations/{tbOrgId}/projects
Host: api.dingtalk.com

{
  "name": "項目名稱",
  "userId": "{tbUserId}",    // 創建人的 Teambition userId
  "description": "項目描述",
  "templateId": "模板ID（選填）"
}
```

項目默認為**私有項目**，創建後可添加成員。

### 查詢項目

```http
GET /v1.0/projectManager/organizations/{tbOrgId}/projects?userId={tbUserId}&keyword=xxx&maxResults=20&nextToken=xxx
Host: api.dingtalk.com
```

支援項目名模糊搜索（`keyword`）。

### 獲取用戶加入的項目

```http
GET /v1.0/projectManager/users/{tbUserId}/projects?maxResults=20&nextToken=xxx
Host: api.dingtalk.com
```

### 添加項目成員

```http
POST /v1.0/projectManager/projects/{projectId}/members
Host: api.dingtalk.com

{
  "userId": "{operatorTbUserId}",
  "memberUserIds": ["{tbUserId1}", "{tbUserId2}"]
}
```

**注意：** `memberUserIds` 裡傳的是 Teambition 的 `tbUserId`，不是釘釘 `userId`。

### 獲取項目成員

```http
GET /v1.0/projectManager/projects/{projectId}/members?userId={tbUserId}&maxResults=50&nextToken=xxx
Host: api.dingtalk.com
```

### 歸檔與恢復項目

```http
POST /v1.0/projectManager/projects/{projectId}/archive?userId={tbUserId}
DELETE /v1.0/projectManager/projects/{projectId}/archive?userId={tbUserId}
```

### 搜索企業項目模板

```http
GET /v1.0/projectManager/organizations/{tbOrgId}/templates?keyword=xxx&userId={tbUserId}
Host: api.dingtalk.com
```

### 根據模板創建項目

```http
POST /v1.0/projectManager/organizations/{tbOrgId}/templates/{templateId}/projects
Host: api.dingtalk.com

{
  "userId": "{tbUserId}",
  "name": "從模板創建的項目名稱"
}
```

---

## 2. 任務管理

任務分為兩類，API 路徑不同：

- **項目任務**：關聯具體項目，有工作流狀態（看板列），`/v1.0/projectManager/projects/{projectId}/tasks`
- **自由任務**：不關聯項目，`/v1.0/projectManager/tasks/free`

### 創建項目任務

```http
POST /v1.0/projectManager/projects/{projectId}/tasks
Host: api.dingtalk.com

{
  "userId": "{tbUserId}",     // 操作人
  "content": "任務標題",
  "executorId": "{tbUserId}", // 執行者
  "startDate": "2024-03-01T00:00:00.000Z",
  "dueDate": "2024-03-31T23:59:59.000Z",
  "priority": 1,              // -10=較低, 0=普通, 1=緊急, 2=非常緊急
  "note": "備注"
}
```

### 獲取任務詳情

```http
GET /v1.0/projectManager/tasks/{taskId}?userId={tbUserId}
Host: api.dingtalk.com
```

### 獲取任務列表

```http
GET /v1.0/projectManager/projects/{projectId}/tasks?userId={tbUserId}&maxResults=50&nextToken=xxx
Host: api.dingtalk.com
```

### 查詢任務工作流（看板列）

```http
GET /v1.0/projectManager/projects/{projectId}/taskflows?userId={tbUserId}
Host: api.dingtalk.com
```

返回看板中所有的工作流狀態（如「待開始」「進行中」「已完成」），每個狀態有 `stageId`。

### 更新任務工作流狀態（移動看板列）

```http
PUT /v1.0/projectManager/tasks/{taskId}/taskflowstatus
Host: api.dingtalk.com

{
  "userId": "{tbUserId}",
  "stageId": "目標狀態的stageId"
}
```

### 更新任務標題

```http
PUT /v1.0/projectManager/tasks/{taskId}/content?userId={tbUserId}
Host: api.dingtalk.com

{
  "content": "新標題"
}
```

### 更新任務執行者

```http
PUT /v1.0/projectManager/tasks/{taskId}/executor?userId={tbUserId}
Host: api.dingtalk.com

{
  "executorId": "{newTbUserId}"
}
```

### 更新任務截止時間

```http
PUT /v1.0/projectManager/tasks/{taskId}/dueDate?userId={tbUserId}
Host: api.dingtalk.com

{
  "dueDate": "2024-04-30T23:59:59.000Z"
}
```

### 更新任務優先級

```http
PUT /v1.0/projectManager/tasks/{taskId}/priority?userId={tbUserId}
Host: api.dingtalk.com

{
  "priority": 2
}
```

優先級值：`-10`（較低）、`0`（普通）、`1`（緊急）、`2`（非常緊急）

### 刪除任務（永久刪除）

```http
DELETE /v1.0/projectManager/tasks/{taskId}?userId={tbUserId}
Host: api.dingtalk.com
```

**注意：** 刪除操作**永久不可恢復**，僅任務創建者和執行者可以操作。

### 創建自由任務

```http
POST /v1.0/projectManager/tasks/free
Host: api.dingtalk.com

{
  "userId": "{tbUserId}",
  "content": "自由任務標題",
  "executorId": "{tbUserId}",
  "dueDate": "2024-03-31T23:59:59.000Z"
}
```

---

## 3. 工時記錄

工時分「計劃工時」和「實際工時」兩種，都關聯到具體任務。

**所需權限：** Teambition 項目管理讀寫權限

### 創建計劃工時

```http
POST /v1.0/projectManager/tasks/{taskId}/planworkhours
Host: api.dingtalk.com

{
  "userId": "{tbUserId}",
  "hours": 8.5,              // 計劃工時（小時）
  "startDate": "2024-03-01",
  "endDate": "2024-03-02"
}
```

### 創建實際工時

```http
POST /v1.0/projectManager/tasks/{taskId}/workhours
Host: api.dingtalk.com

{
  "userId": "{tbUserId}",    // 操作人
  "memberId": "{tbUserId}",  // 填寫工時的成員（可以不是自己）
  "hours": 6.0,              // 實際工時（小時）
  "startDate": "2024-03-01"
}
```

---

## 常用端點速查表

| 操作 | 方法 | 路徑 |
|---|---|---|
| 獲取 tbOrgId | GET | `/v1.0/projectManager/organizations/info` |
| 獲取 tbUserId | GET | `/v1.0/projectManager/users/info` |
| 創建項目 | POST | `/v1.0/projectManager/organizations/{tbOrgId}/projects` |
| 查詢項目 | GET | `/v1.0/projectManager/organizations/{tbOrgId}/projects` |
| 添加項目成員 | POST | `/v1.0/projectManager/projects/{projectId}/members` |
| 創建項目任務 | POST | `/v1.0/projectManager/projects/{projectId}/tasks` |
| 獲取任務列表 | GET | `/v1.0/projectManager/projects/{projectId}/tasks` |
| 查詢看板工作流 | GET | `/v1.0/projectManager/projects/{projectId}/taskflows` |
| 更新工作流狀態 | PUT | `/v1.0/projectManager/tasks/{taskId}/taskflowstatus` |
| 創建計劃工時 | POST | `/v1.0/projectManager/tasks/{taskId}/planworkhours` |
| 創建實際工時 | POST | `/v1.0/projectManager/tasks/{taskId}/workhours` |

---

## 絕對不要

- **NEVER** 直接用釘釘 `userId` 呼叫 Teambition API — Teambition 有獨立的 `tbUserId`，必須先轉換，否則返回空結果或報錯
- **NEVER** 在舊版項目中調用這些 API — 所有接口僅適用新版 Teambition，舊版項目調用會失敗
- **NEVER** 在第三方企業應用中呼叫項目管理 API — 所有接口**僅支援企業內部應用**
- **NEVER** 直接刪除任務而不確認 — 刪除操作永久不可恢復，操作前應確認用戶意圖
- **NEVER** 移動任務到工作流狀態時跳過查詢步驟 — 先調「查詢任務工作流」獲取 `stageId`，不要硬編碼

---

## 常見錯誤

| 錯誤碼 | 說明 | 解法 |
|---|---|---|
| `memberNotFound` | 成員不存在 | 確認 `tbUserId` 是通過接口轉換的，而非直接使用釘釘 `userId` |
| `projectNotFound` | 項目不存在 | 確認 `projectId` 有效，或該用戶有訪問該項目的權限 |
| `taskNotFound` | 任務不存在 | 確認 `taskId` 有效，且任務未被刪除 |
| `noPermission` | 無操作權限 | 申請「Teambition 項目管理讀寫權限」 |
| `stageNotFound` | 工作流狀態不存在 | 先調查詢工作流接口確認 `stageId` |
| 接口返回空數據 | 可能使用舊版項目 | 確認企業使用的是新版 Teambition |

---

## 相關參考

- **MANDATORY**（所有 API 調用前）：讀取 `../../reference/auth.md` 確認 token 格式（Teambition API 使用新版 `x-acs-dingtalk-access-token`）
- **MANDATORY**（遇到非預期錯誤時）：讀取 `../../reference/error-codes.md` 查閱通用錯誤碼含義
