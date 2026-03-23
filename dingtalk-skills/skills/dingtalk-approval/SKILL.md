---
name: dingtalk-approval
description: >
  DingTalk OA approval workflow — create templates, start instances, query status, execute tasks (approve/reject/redirect).
  This is the native DingTalk OA approval, NOT Yida approval. Use when integrating with DingTalk's built-in workflow engine.
  Trigger keywords: OA審批, approval, 審批, workflow, 流程, 同意, 拒絕, 轉交, processCode, 模板.
compatibility:
  - claude-code
metadata:
  auth: openapi
  platform: dingtalk
  version: 1.0.0
  tags: [dingtalk, oa-approval, workflow, process]
---

# 釘釘 OA 審批

## 概述

釘釘原生 OA 審批（智能工作流）服務端 API，涵蓋審批模板管理、發起實例、查詢實例、執行任務（同意/拒絕/轉交）及事件回調。

Base URL：`https://api.dingtalk.com`（新版 API）

## 操作前先確認

1. **是釘釘原生 OA 審批還是宜搭審批？** — 宜搭審批用 yida-process-api，OA 審批用本技能。兩套系統的 processCode 和 API 完全不同，不可混用
2. **官方 OA 審批 vs 自有 OA 審批？** — 官方審批用釘釘流程引擎和頁面；自有審批用三方流程 + 釘釘流程中心展示。選錯方案會影響整體架構
3. **是否需要指定審批人？** — 不指定 approvers 則複用 OA 後台設定的審批流（支援或簽、會簽、條件分支）；指定 approvers 則覆蓋後台設定，但不支援高級設定（手寫簽名、表單權限等）
4. **有自選節點嗎？** — 先呼叫「獲取審批單流程中的節點信息」確認 isTargetSelect，有自選節點需帶 targetSelectActioners
5. **需要附件嗎？** — 附件需先上傳到審批釘盤空間取得 spaceId/fileId，無法直接用 URL

## 章節 1：創建/管理審批模板

### 官方 OA 審批模板

| 操作 | Method | Path | 關鍵參數 |
|------|--------|------|---------|
| 創建或更新模板 | POST | `/v1.0/workflow/forms` | name, formComponents, processCode（更新時必填） |
| 獲取表單 schema | GET | `/v1.0/workflow/forms/schemas/processCodes/{processCode}` | processCode |
| 獲取審批流程節點信息 | POST | `/v1.0/workflow/processes/forecast` | processCode, deptId, userId, formComponentValues |
| 獲取用戶可見審批表單列表 | GET | `/v1.0/workflow/processes/managements/templates` | userId |
| 獲取企業所有可管理表單 | GET | `/v1.0/workflow/processes/managements/templates` | — |

限制：每企業最多 200 個官方審批模板。

formComponents 支援的控件類型：TextField, TextareaField, NumberField, DDSelectField, DDMultiSelectField, DDDateField, DDDateRangeField, TextNote, DDPhotoField, MoneyField, TableField（明細）, DDAttachment, InnerContactField, DepartmentField, RelateField, AddressField, StarRatingField, TimeAndLocationField。

### 自有 OA 審批模板

| 操作 | Method | Path | 關鍵參數 |
|------|--------|------|---------|
| 創建或更新模板 | POST | `/v1.0/workflow/templateManage/templates` | name, processCode（更新時） |
| 獲取模板 code | POST | `/v1.0/workflow/processes/templateNames` | name |
| 刪除模板 | DELETE | `/v1.0/workflow/templateManage/templates` | processCode |

## 章節 2：發起審批實例

| 操作 | Method | Path | 關鍵參數 |
|------|--------|------|---------|
| 發起審批實例 | POST | `/v1.0/workflow/processInstances` | originatorUserId, processCode, formComponentValues |

關鍵決策點：

- **不指定審批人**（推薦）：不傳 approvers，複用後台審批流。需傳 deptId（根部門傳 -1）
- **指定審批人**：傳 approvers 陣列，actionType 可選 AND（會簽）、OR（或簽）、NONE（單人）

formComponentValues 格式：

```json
{
  "name": "控件標題（需與模板 label 完全一致）",
  "value": "控件值（字串格式，JSON 也需 stringify）"
}
```

明細控件值範例：
```json
{
  "name": "表格",
  "value": "[[{\"name\":\"項目名稱\",\"value\":\"A\"},{\"name\":\"金額（元）\",\"value\":\"100\"}]]"
}
```

> 假勤（請假/加班/出差）、人事、財稅等套件審批不支援直接通過本接口發起。

## 章節 3：查詢審批實例

| 操作 | Method | Path | 關鍵參數 |
|------|--------|------|---------|
| 獲取審批實例 ID 列表 | POST | `/v1.0/workflow/processes/instanceIds/query` | processCode, startTime(ms), maxResults(≤20), nextToken |
| 獲取單個審批實例詳情 | GET | `/v1.0/workflow/processInstances?processInstanceId={id}` | processInstanceId |
| 撤銷審批實例 | POST | `/v1.0/workflow/processInstances/terminate` | processInstanceId, operatingUserId |
| 添加審批評論 | POST | `/v1.0/workflow/processInstances/comments` | processInstanceId, text, commentUserId |

實例 ID 列表查詢限制：
- 僅傳 startTime 時，距今不超過 120 天
- 同時傳 startTime + endTime 時，範圍不超過 120 天且 startTime 距今不超過 365 天（高級版可查 5 年）
- 累計最多獲取 10,000 筆實例 ID
- 每頁最多 20 筆（maxResults ≤ 20）

實例狀態值：`RUNNING`（審批中）、`TERMINATED`（已撤銷）、`COMPLETED`（審批完成）

審批結果值：`agree`（同意）、`refuse`（拒絕）— 需 status=COMPLETED 且 result=agree 才算審批通過

## 章節 4：執行審批任務

| 操作 | Method | Path | 關鍵參數 |
|------|--------|------|---------|
| 同意或拒絕 | POST | `/v1.0/workflow/processInstances/execute` | processInstanceId, taskId, actionerUserId, result(agree/refuse) |
| 轉交任務 | POST | `/v1.0/workflow/tasks/redirect` | taskId, operateUserId, toUserId |
| 獲取用戶待審批數量 | GET | `/v1.0/workflow/processes/todoTasks/numbers?userId={userId}` | userId |

執行審批任務的 taskId 和 actionerUserId 需從「獲取單個審批實例詳情」的 tasks 陣列取得。

轉交任務注意：operateUserId 必須是當前任務執行人，否則校驗失敗；僅支援官方審批發起的任務，不支援自有審批。

### 自有 OA 審批的任務操作

| 操作 | Method | Path |
|------|--------|------|
| 創建流程中心待處理任務 | POST | `/v1.0/workflow/processCenter/tasks` |
| 查詢流程中心 OA 審批任務 | POST | `/v1.0/workflow/processCenter/tasks/query` |
| 更新流程中心任務狀態 | PUT | `/v1.0/workflow/processCenter/tasks` |
| 批量取消待處理任務 | POST | `/v1.0/workflow/processCenter/tasks/cancel` |
| 創建實例（無流程） | POST | `/v1.0/workflow/processCenter/instances` |
| 更新實例狀態 | PUT | `/v1.0/workflow/processCenter/instances` |
| 批量更新實例狀態 | PUT | `/v1.0/workflow/processCenter/instances/batch` |

## 章節 5：審批回調/事件

企業內部應用事件：
- `bpms_instance_change` — 審批實例開始、結束、終止、刪除
- `bpms_task_change` — 審批任務開始、結束、取消

第三方企業應用事件（支援廣播和定向兩種模式）：
- `workflow_instance_change` — 審批實例狀態變更
- `workflow_task_change` — 審批任務狀態變更

高級版專享事件：
- `workflow_form_change` — 審批模板狀態變更
- `oa_timeout_plugin_task_msg` — 限時審批事件變更

## 常用端點速查表

| 操作 | Method | Path |
|------|--------|------|
| 創建/更新審批模板 | POST | `/v1.0/workflow/forms` |
| 獲取表單 schema | GET | `/v1.0/workflow/forms/schemas/processCodes/{processCode}` |
| 發起審批實例 | POST | `/v1.0/workflow/processInstances` |
| 獲取實例 ID 列表 | POST | `/v1.0/workflow/processes/instanceIds/query` |
| 獲取實例詳情 | GET | `/v1.0/workflow/processInstances?processInstanceId={id}` |
| 撤銷實例 | POST | `/v1.0/workflow/processInstances/terminate` |
| 同意/拒絕 | POST | `/v1.0/workflow/processInstances/execute` |
| 轉交任務 | POST | `/v1.0/workflow/tasks/redirect` |
| 待審批數量 | GET | `/v1.0/workflow/processes/todoTasks/numbers?userId={id}` |
| 獲取審批釘盤空間 | POST | `/v1.0/workflow/processInstances/spaces/infos` |

## 絕對不要

- **NEVER** 混淆 OA 審批和宜搭審批 — OA 審批的 processCode 格式為 `PROC-xxx`，宜搭審批用 formUuid `FORM-xxx`，API 路徑和參數完全不同
- **NEVER** 用 formComponentValues 的 name 與模板 label 不完全一致的值 — name 必須和創建模板時的 label 逐字一致，包含括號等符號，否則靜默忽略該欄位
- **NEVER** 假設發起審批後可修改實例 — 審批實例一旦發起，無法通過 API 修改表單內容，只能撤銷後重新發起
- **NEVER** 忽略 startTime 是 Unix 毫秒時間戳 — 查詢實例 ID 列表的 startTime/endTime 是 Long 毫秒，不是日期字串
- **NEVER** 對自有審批的實例呼叫官方審批的同意/拒絕 API — 自有審批需透過流程中心任務 API 操作
- **NEVER** 假設 approvers 和後台審批流可以共存 — 傳了 approvers 就完全覆蓋後台設定
- **NEVER** 在明細控件內使用不支援的子控件類型 — 明細控件僅支援 TextField、TextareaField、NumberField、DDPhotoField

## 常見錯誤

| 錯誤碼/訊息 | 原因 | 解法 |
|-------------|------|------|
| `processCodeError` | processCode 不存在或模板已刪除 | 確認 processCode 正確且模板為啟用狀態 |
| `invalidParameter` | 發起參數錯誤（企業 ID、processCode、發起人已離職等） | 逐一檢查 originatorUserId、processCode、deptId |
| `formConverterError` | 表單控件值格式錯誤 | 確認 name 與模板 label 完全一致、value 格式正確（選項值需在列表中） |
| `processGetFailed` | 審批流獲取失敗或模板為停用狀態 | 在 OA 後台確認模板為啟用狀態 |
| `targetSelectApproverMissing` | 自選審批人缺失 | 先呼叫節點信息 API，帶上 targetSelectActioners |
| `aflowProcessInstCanNotBeExecuted` | 審批狀態異常，無法執行 | 確認實例狀態為 RUNNING 且 taskId 對應的任務為 RUNNING |
| `task.status.error` | 轉交時任務不是運行中 | 確認 taskId 對應的任務 status 為 RUNNING |
| `formschema.error` | 更新模板時修改了條件分支使用的控件 | 不要修改或刪除已用於流程條件分支的控件 |
| `formName.error` | 已有相同名稱表單 | 換一個模板名稱或更新現有模板 |

## 相關參考

- **MANDATORY**（組裝 formComponentValues 時）：讀取本技能「章節 2」的控件值格式說明
- **MANDATORY**（處理認證問題時）：讀取 `../../reference/auth.md` 確認 accessToken 取得方式
- **MANDATORY**（遇到錯誤碼時）：讀取 `../../reference/error-codes.md` 確認通用錯誤處理
