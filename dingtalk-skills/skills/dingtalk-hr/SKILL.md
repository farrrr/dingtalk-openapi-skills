---
name: dingtalk-hr
description: >
  DingTalk Smart HR API — employee roster, positions, employment relationships, onboarding/offboarding.
  Use when managing HR data, employee records, or organizational positions.
  Trigger keywords: 人事, HR, 花名冊, roster, 職位, position, 員工, employee, 入職, 離職.
compatibility:
  - claude-code
metadata:
  auth: openapi
  platform: dingtalk
  version: 2.0.0
  tags: [dingtalk, hr, employee, roster, position]
---

# 釘釘智能人事

## 概述

釘釘智能人事是獨立於通訊錄的 HR 系統，提供員工花名冊、職位管理、入職/離職/調崗流程等完整 HR 生命週期管理。智能人事是釘釘默認安裝的官方應用，企業開箱即用，但相關 API 需要獨立申請權限。

## 操作前先確認

**通訊錄 vs 智能人事，選哪個？**

這是使用釘釘 HR API 最常見的決策困惑：

| 場景 | 用通訊錄 (`/v2.0/user/...`) | 用智能人事 (`/v1.0/hrm/...`) |
|---|---|---|
| 取得 userId、部門、手機號 | 是 | 否 |
| 取得入職日期、試用期、合同類型 | 否 | 是（花名冊） |
| 修改員工部門或職位 | **不能用**（已升級職位管理後報錯） | 是（調崗接口） |
| 辦理離職流程 | 否 | 是 |
| 新增待入職員工 | 否 | 是 |

**關鍵判斷原則：**
- 只需要「人在哪個部門、叫什麼名字」→ 通訊錄
- 需要「這個人的 HR 檔案資訊、入離職狀態、職位職級」→ 智能人事
- 如果企業已啟用**職位管理升級**，必須用智能人事調崗接口更新部門和職位，通訊錄接口會報錯

**升級職位管理後的限制：** 呼叫通訊錄「更新用戶信息」接口修改部門或職位時，會收到 `positionManagementConflict` 錯誤。此時必須改用 `POST /v1.0/hrm/processes/transfer`。

---

## 1. 花名冊

花名冊是員工的完整 HR 檔案，按「字段組（group）」分類儲存字段，每個字段有唯一的 `fieldCode`。

**所需權限：**
- 讀取：智能人事個人信息讀權限
- 更新：智能人事個人信息讀寫權限

### 查詢員工花名冊字段信息（新版）

```http
POST /v1.0/hrm/rosters/lists/query
Host: api.dingtalk.com
x-acs-dingtalk-access-token: {token}

{
  "userIdList": ["userId1", "userId2"],
  "fieldFilterList": ["sys01-positionLevel", "sys01-employeeStatus"],
  "appAgentId": 1185599675,
  "text2SelectConvert": true
}
```

**重要：**
- `userIdList` 一次最多 100 個
- `fieldFilterList` 不傳時返回全部字段（RT 較高，建議按需傳）
- `text2SelectConvert: true` 時，選項類型字段的 `value` 返回 ID（而非名稱），適合後續業務邏輯判斷
- 花名冊附件（員工照片、身份證等）**不支援通過 API 下載**

**返回結構：**
```json
{
  "result": [{
    "userId": "042519",
    "fieldDataList": [{
      "fieldCode": "sys01-employeeStatus",
      "fieldName": "員工狀態",
      "groupId": "sys01",
      "fieldValueList": [{
        "value": "3",
        "label": "正式",
        "itemIndex": 0
      }]
    }]
  }]
}
```

### 常用系統字段 fieldCode

| fieldCode | 含義 |
|---|---|
| `sys01-employeeStatus` | 員工狀態（試用/正式/離職等） |
| `sys01-positionLevel` | 崗位職級 |
| `sys01-hiredDate` | 入職日期 |
| `sys01-contractEndDate` | 合同到期日 |
| `sys01-mainDept` | 主部門 |

完整字段列表：呼叫「獲取花名冊元數據」接口，或參考[花名冊自定義字段業務 code](https://open.dingtalk.com/document/development/roster-custom-field-business-code)。

### 更新員工花名冊信息（舊版）

```http
POST https://oapi.dingtalk.com/topapi/smartwork/hrm/employee/updateinfo?access_token={token}

{
  "userid": "userId",
  "attr_type": 0,
  "texts": [
    {"field_code": "sys01-maritalStatus", "value": "1"}
  ]
}
```

**注意：** 更新接口目前只有舊版，需使用舊版 `access_token`。

### 查詢花名冊有權限的字段列表（第三方應用必讀）

```http
GET /v1.0/hrm/rosters/authFields
Host: api.dingtalk.com
```

第三方應用無法直接使用 `fieldFilterList`，必須先查此接口確認當前應用被授予了哪些字段的讀取權限。

---

## 2. 職位管理

智能人事支援三個維度的職位體系：**職位**（position，具體崗位）、**職級**（rank，能力等級）、**職務**（job，職能類型）。

**所需權限：** 智能人事流程讀寫權限

### 獲取企業職位列表

```http
GET /v1.0/hrm/masterData/positions?maxResults=50&nextToken=xxx
Host: api.dingtalk.com
```

返回每個職位的 `positionId`（調崗時必填）。

### 獲取企業職級列表

```http
GET /v1.0/hrm/masterData/ranks?maxResults=50&nextToken=xxx
Host: api.dingtalk.com
```

返回每個職級的 `rankId`。

### 獲取企業職務列表

```http
GET /v1.0/hrm/masterData/jobs?maxResults=50&nextToken=xxx
Host: api.dingtalk.com
```

返回每個職務的 `jobId`（需升級職位管理後才能使用）。

**職位管理升級說明：** 未升級時，職位是文本字段，傳 `positionNameAfterTransfer` 即可。升級後，職位是結構化數據，必須傳 `positionId`（否則接口報錯）。

---

## 3. 員工關係（入職、離職、調崗）

**所需權限：** 智能人事流程讀寫權限（**第三方應用大部分接口暫不支援，僅限企業內部應用**）

### 獲取在職員工列表

```http
GET https://oapi.dingtalk.com/topapi/smartwork/hrm/employee/queryonjob?access_token={token}

{
  "status_list": "2,3",   // 2=試用, 3=正式
  "offset": 0,
  "size": 50
}
```

`status_list` 枚舉：`2`（試用期）、`3`（正式）、`5`（待離職）

### 添加待入職員工（新版）

```http
POST /v1.0/hrm/preemployees
Host: api.dingtalk.com

{
  "name": "姓名",
  "mobile": "手機號",
  "deptId": 123456789,
  "preEntryTime": "2024-03-01T00:00:00Z"
}
```

### 員工加入待離職

```http
POST /v1.0/hrm/employees/{userId}/dismissions
Host: api.dingtalk.com

{
  "lastWorkDate": "2024-03-31",
  "reasonId": "離職原因ID",
  "operateUserId": "操作人userId"
}
```

先呼叫「獲取企業已有的所有離職原因」取得 `reasonId`：
```http
GET /v1.0/hrm/dismissionReasons
Host: api.dingtalk.com
```

### 撤銷員工待離職

```http
DELETE /v1.0/hrm/employees/{userId}/dismissions
Host: api.dingtalk.com
```

### 員工調崗（最複雜，需注意版本）

```http
POST /v1.0/hrm/processes/transfer
Host: api.dingtalk.com

{
  "userId": "被調崗員工userId",
  "deptIdsAfterTransfer": [123456789],
  "mainDeptIdAfterTransfer": 123456789,
  "positionNameAfterTransfer": "新職位名稱（未升級職位管理時必填）",
  "positionIdAfterTransfer": "新職位ID（已升級職位管理時必填）",
  "rankIdAfterTransfer": "新職級ID（已升級職位管理時必填）",
  "jobIdAfterTransfer": "新職務ID（已升級職位管理時選填）",
  "operateUserId": "操作人userId"
}
```

**調崗的關鍵坑：**
1. `mainDeptIdAfterTransfer` 必須包含在 `deptIdsAfterTransfer` 列表中
2. 如果已升級職位管理，`positionIdAfterTransfer` 中的職位和對應的部門必須有綁定關係
3. 職位和職級有約束綁定時，傳錯組合會報 `rankIdAgainstConstraint`

### 確認員工離職並刪除

```http
POST /v1.0/hrm/employees/dimissions/confirmAndDelete
Host: api.dingtalk.com

{
  "dismissUserId": "離職員工userId",
  "operateUserId": "操作人userId"
}
```

**注意：** 這個操作會從通訊錄中刪除該員工，不可恢復。

---

## 常用端點速查表

| 操作 | 方法 | 路徑 | 備注 |
|---|---|---|---|
| 查詢花名冊字段 | POST | `/v1.0/hrm/rosters/lists/query` | 新版，需 appAgentId |
| 獲取有權限的字段 | GET | `/v1.0/hrm/rosters/authFields` | 第三方應用必調 |
| 獲取在職員工列表 | POST | `oapi: /topapi/smartwork/hrm/employee/queryonjob` | 舊版 |
| 獲取待入職員工列表 | GET | `oapi: /topapi/smartwork/hrm/employee/querypreentry` | 舊版 |
| 獲取離職員工列表 | GET | `/v1.0/hrm/employees/dismissions` | 新版 |
| 添加待入職員工 | POST | `/v1.0/hrm/preemployees` | 新版 |
| 員工加入待離職 | POST | `/v1.0/hrm/employees/{userId}/dismissions` | 新版 |
| 員工調崗 | POST | `/v1.0/hrm/processes/transfer` | 新版，僅內部應用 |
| 確認離職並刪除 | POST | `/v1.0/hrm/employees/dimissions/confirmAndDelete` | 新版 |
| 獲取職位列表 | GET | `/v1.0/hrm/masterData/positions` | 需分頁 |
| 獲取職級列表 | GET | `/v1.0/hrm/masterData/ranks` | 需分頁 |
| 獲取離職原因 | GET | `/v1.0/hrm/dismissionReasons` | 辦理離職前先調 |

---

## 絕對不要

- **NEVER** 用通訊錄接口修改已啟用職位管理企業的員工部門或職位 — 會報 `positionManagementConflict` 錯誤，必須改用 `POST /v1.0/hrm/processes/transfer`
- **NEVER** 直接確認離職並刪除（跳過待離職步驟）— 正確流程是：加入待離職 → 辦理交接 → 確認刪除
- **NEVER** 假設花名冊字段 `fieldCode` 全企業一致 — 自定義字段的 code 是企業自己設定的，需先調「獲取花名冊元數據」確認
- **NEVER** 在第三方應用中呼叫員工調崗接口 — `POST /v1.0/hrm/processes/transfer` 僅支援企業內部應用
- **NEVER** 省略 `appAgentId` 查詢花名冊 — 新版花名冊查詢接口 `appAgentId` 是必填項，少傳返回 `invalidParameter`
- **NEVER** 傳 text2SelectConvert 為 false 後用返回的 value 做業務邏輯判斷 — false 時 value 是中文名稱而非 ID，無法作為後續接口的入參

---

## 常見錯誤

| 錯誤碼 | 說明 | 解法 |
|---|---|---|
| `noPermission` | 無訪問權限 | 申請「智能人事個人信息讀/寫權限」或「智能人事流程讀寫權限」 |
| `invalidParameter` | 參數錯誤（含 appAgentId 或 userId 傳錯） | 確認 appAgentId 與當前應用匹配，userId 格式正確 |
| `positionIdInvalid` | 職位 ID 不合法 | 先調職位列表接口確認 positionId 存在且未刪除 |
| `mainDeptIdInvalid` | 主部門 ID 有誤 | mainDeptId 必須包含在 deptIdsAfterTransfer 中 |
| `rankIdAgainstConstraint` | 職位職級違反綁定約束 | 在智能人事後台確認該職位允許使用的職級範圍 |
| `positioinAgainstConstraint` | 職位與主部門違反約束 | 確認職位在啟用部門範圍內，或檢查部門與職位的綁定配置 |

---

## 智能人事回調事件

可訂閱以下事件獲取 HR 異動通知，無需主動輪詢：
- `人事檔案變動` — 花名冊字段更新
- `人事平台員工異動事件 v2` — 入職/轉正/調崗/離職
- `培訓學習記錄同步事件`

---

## 相關參考

- **MANDATORY**（所有 API 調用前）：讀取 `../../reference/auth.md` 確認使用新版 token 還是舊版 token（部分花名冊接口仍需舊版）
- **MANDATORY**（遇到非預期錯誤時）：讀取 `../../reference/error-codes.md` 查閱通用錯誤碼含義
