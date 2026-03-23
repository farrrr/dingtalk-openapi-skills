---
name: yida-process-api
description: >
  Yida process and task server-side API — start/terminate processes, approve/reject/transfer tasks, operation records.
  Use when managing approval workflows, executing approval tasks, or querying process instances.
  Trigger keywords: 流程, process, 審批, approval, 任務, task, 發起, 終止, 同意, 拒絕, 轉交.
compatibility:
  - claude-code
metadata:
  auth: openapi
  platform: yida
  version: 2.0.0
  tags: [yida, process, task, approval, workflow]
---

# 宜搭流程與任務 API

## 概述

宜搭流程服務端 API，涵蓋發起/終止流程、審批任務執行（同意/拒絕）、任務轉交、流程查詢。

Base URL：`https://api.dingtalk.com`

## 操作前先確認

1. **是要「發起流程」還是「新增表單數據」？** — 發起流程（startInstance）會啟動審批工作流，新增表單（saveFormData）只是存數據不走審批
2. **審批時需要更新表單數據嗎？** — executeTask 支持同時傳 formDataJson，審批的同時更新欄位值
3. **是單筆審批還是批量？** — 批量審批需要組裝 taskInformationList，包含每筆的 taskId 和 formInstId
4. **轉交任務時操作人是誰？** — `byManager=false` 表示當前執行人操作，`byManager=true` 表示管理員代為轉交
5. **需要指定可選審批人嗎？** — 用 processData 參數傳入節點對應的審批人 userId

## API 端點速查

| 操作 | Method | Path | 關鍵參數 |
|------|--------|------|---------|
| 發起流程 | POST | `/v2.0/yida/processes/instances/start` | formUuid, formDataJson, processCode |
| 刪除流程 | DELETE | `/v2.0/yida/processes/instances/{id}` | — |
| 終止流程 | POST | `/v2.0/yida/processes/instances/{id}/terminate` | — |
| 查詢流程列表 | POST | `/v1.0/yida/processes/instances` | formUuid, instanceStatus, approvedResult |
| 查詢單個流程 | GET | `/v2.0/yida/processes/instancesInfos/{id}` | — |
| 審批任務 | POST | `/v1.0/yida/tasks/execute` | taskId, processInstanceId, outResult, remark |
| 批量審批 | POST | `/v1.0/yida/tasks/batches/execute` | taskInformationList, outResult |
| 轉交任務 | POST | `/v1.0/yida/tasks/redirect` | taskId, processInstanceId, nowActionExecutorId, byManager |
| 查詢運行中任務 | GET | `/v1.0/yida/processes/tasks/getRunningTasks` | processInstanceId |
| 組織任務列表 | GET | `/v1.0/yida/corpTasks` | corpId, userId, token(md5) |

## 枚舉值

### instanceStatus（流程狀態）

| 值 | 說明 |
|----|------|
| `RUNNING` | 進行中 |
| `TERMINATED` | 已終止 |
| `COMPLETED` | 已完成 |
| `ERROR` | 異常 |

### outResult（審批結果）

| 值 | 說明 |
|----|------|
| `AGREE` | 同意 |
| `DISAGREE` | 拒絕 |

只有這兩個值，不支持其他操作（如跳轉節點）。

## 發起流程範例

```json
{
  "appType": "APP_XXX",
  "systemToken": "xxx",
  "userId": "發起人userId",
  "formUuid": "FORM_XXX",
  "formDataJson": "{\"textField_xxx\":\"value\"}",
  "processCode": "TPROC--XXXXXXXX"
}
```

`processCode` 可在宜搭流程設計頁面找到，格式為 `TPROC--` 開頭。

## 審批任務範例

```json
{
  "appType": "APP_XXX",
  "systemToken": "xxx",
  "userId": "審批人userId",
  "taskId": 12345678,
  "processInstanceId": "流程實例ID",
  "outResult": "AGREE",
  "remark": "同意，資料無誤"
}
```

## processData 格式（指定可選審批人）

當流程節點設定了「可選審批人」時，發起流程需指定：

```json
{
  "processData": "[{\"key\":\"__optionalApproval_node_xxx\",\"value\":[\"userId1\"]}]"
}
```

- key 格式：`__optionalApproval_` + 節點 ID
- value：userId 陣列
- processData 本身是 JSON 字串

## taskInformationList 格式（批量審批）

```json
{
  "taskInformationList": [
    { "taskId": "123456", "formInstId": "FINST-XXX" },
    { "taskId": "789012", "formInstId": "FINST-YYY" }
  ],
  "outResult": "AGREE",
  "remark": "批量同意"
}
```

## 組織維度任務查詢

`GET /v1.0/yida/corpTasks` 的 token 參數計算方式：

```javascript
const crypto = require('crypto')
// code 為固定值，從釘釘應用後台取得
const token = crypto.createHash('md5')
  .update(corpId + userId + code)
  .digest('hex')
```

## 絕對不要

- **NEVER** 用 saveFormData 來發起流程 — 那只會存數據，不會啟動審批工作流。必須用 startInstance
- **NEVER** 假設 outResult 支持其他值 — 只有 `AGREE` 和 `DISAGREE`，不支持跳轉、加簽等複雜操作
- **NEVER** 忽略 remark 參數 — 審批意見是必填的，不傳會報錯
- **NEVER** 在批量審批時跳過 taskInformationList — 需要同時提供 taskId 和 formInstId，缺一不可
- **NEVER** 假設 taskId 類型一致 — 執行審批時是 Long（數字），查詢任務列表時可能返回 String，做比對時注意型別轉換

## 常見錯誤

| 錯誤碼/訊息 | 原因 | 解法 |
|-------------|------|------|
| `processInstance.notExist` | 流程實例不存在 | 確認 processInstanceId 正確，注意和 formInstanceId 是不同的 ID |
| `task.notExist` | 任務不存在或已處理 | 先用 getRunningTasks 確認任務狀態 |
| `InvalidParameter.OutResult` | outResult 值不對 | 只能是 `AGREE` 或 `DISAGREE`（大寫） |
| `permission.denied` | userId 不是當前審批人 | 確認 userId 是該任務的 actionExecutor |
| `processCode.notExist` | processCode 不存在 | 確認流程編碼正確，格式為 `TPROC--XXXXXXXX` |
| `formDataJson.invalid` | 發起流程時表單數據格式錯 | 確認 formDataJson 是 JSON 字串且組件格式正確 |

## 相關參考

- **MANDATORY**（發起流程需組裝 formDataJson 時）：讀取 `../../reference/component-format.md` 確認組件值格式
- **MANDATORY**（查詢流程列表需篩選條件時）：讀取 `../../reference/filter-syntax.md` 確認篩選語法
- **MANDATORY**（批量審批或高頻操作時）：讀取 `../../reference/rate-limits.md` 確認配額限制
- **Do NOT load** `../../reference/auth.md`（除非需要處理認證問題）
