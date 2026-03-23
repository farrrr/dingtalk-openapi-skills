---
name: dingtalk-crm
description: >
  DingTalk CRM API — customer management, contacts, follow-up records, custom objects.
  Use when managing customer data, sales contacts, or CRM records in DingTalk.
  Trigger keywords: 客戶, customer, CRM, 聯繫人, contact, 跟進, follow-up, 銷售, sales.
compatibility:
  - claude-code
metadata:
  auth: openapi
  platform: dingtalk
  version: 2.0.0
  tags: [dingtalk, crm, customer, sales, contact]
---

# 釘釘客戶管理（官方 CRM）

## 概述

釘釘客戶管理（官方 CRM）是釘釘內建的 CRM 應用，以客戶為中心進行一站式管理。核心對象包括：**企業客戶**（ToB）、**個人客戶**（ToC）、**聯繫人**、**跟進記錄**、**自定義對象**。

CRM 的數據結構採用「元數據（Metadata）+ 實例數據」的模式 — 先定義表單字段結構（元數據），再創建具體數據（實例）。操作前務必先取得目標對象的元數據，確認可用字段和必填字段。

## 操作前先確認

**官方 CRM vs 自建 CRM，哪種場景合適？**

| 場景 | 官方 CRM (`/v1.0/crm/...`) | 自建方案（OA 審批 / 宜搭） |
|---|---|---|
| 標準銷售流程（客戶-聯繫人-跟進） | 是，開箱即用 | 需要自己設計表單 |
| 高度自定義業務對象 | 有限（通過自定義對象擴展） | 是，靈活度高 |
| 需要客戶群（B2C 社群運營） | 是，有客戶群接口 | 否 |
| 需要與 OA 審批深度集成 | 有 TAB 表單接口 | 是 |

**客戶類型的關鍵差異：**

| 對象名稱 | `objectType` 值 | 說明 |
|---|---|---|
| 企業客戶 | `crm_customer` | ToB，默認查重字段：客戶名稱 |
| 個人客戶 | `crm_customer_personal` | ToC，默認查重字段：手機號 |
| 聯繫人 | `crm_contact` | 歸屬於某個企業/個人客戶 |
| 跟進記錄 | `crm_follow_record` | 關聯客戶和聯繫人 |

**先查元數據再創建數據：** CRM 字段結構由企業自定義，創建數據前必須先呼叫「獲取元數據」接口確認字段 `bizAlias`（業務別名）和字段類型。

---

## 1. 客戶管理

**所需權限：** 客戶管理讀/寫權限

### 獲取客戶元數據（必須先調）

```http
GET /v1.0/crm/objects/metaDatas?objectType=crm_customer&appAgentId={agentId}
Host: api.dingtalk.com
x-acs-dingtalk-access-token: {token}
```

也支援個人客戶：`objectType=crm_customer_personal`

返回所有字段定義，包括 `bizAlias`（後續 CRUD 操作用的字段 key）。

**預設系統字段（企業客戶）：**
| bizAlias | 字段類型 | 說明 |
|---|---|---|
| `customer_name` | TextField | 客戶名稱（查重字段） |
| `customer_follow_up_status` | DDSelectField | 跟進狀態 |
| `address` | AddressField | 地址 |

**預設系統字段（個人客戶）：**
| bizAlias | 字段類型 | 說明 |
|---|---|---|
| `customer_name` | TextField | 客戶姓名 |
| `customer_phone` | PhoneField | 手機號（查重字段） |
| `customer_follow_up_status` | DDSelectField | 跟進狀態 |
| `gender` | DDSelectField | 性別 |
| `birthday` | DDDateField | 生日 |

### 創建個人或企業客戶

```http
POST /v1.0/crm/customers?userId={operatorUserId}
Host: api.dingtalk.com

{
  "objectType": "crm_customer",
  "data": {
    "customer_name": "客戶名稱",
    "customer_follow_up_status": "選項key值",
    "address": {
      "country": "CN",
      "province": "浙江省",
      "city": "杭州市",
      "district": "西湖區",
      "detail": "詳細地址"
    }
  }
}
```

**返回：** `instanceId`（後續更新/刪除需要用這個 ID）

### 批量創建客戶

```http
POST /v1.0/crm/customers/batch?userId={operatorUserId}
Host: api.dingtalk.com

{
  "objectType": "crm_customer",
  "dataList": [
    {"customer_name": "客戶A"},
    {"customer_name": "客戶B"}
  ]
}
```

**注意：** 每次最多 50 條。

### 更新客戶數據

```http
PUT /v1.0/crm/customers/{instanceId}?userId={operatorUserId}
Host: api.dingtalk.com

{
  "objectType": "crm_customer",
  "data": {
    "customer_follow_up_status": "新狀態key"
  }
}
```

只需傳要更新的字段，不需要傳全量字段。

### 根據條件查詢客戶

```http
POST /v1.0/crm/customers/query?userId={operatorUserId}
Host: api.dingtalk.com

{
  "objectType": "crm_customer",
  "queryCondition": {
    "conditions": [
      {
        "bizAlias": "customer_name",
        "operator": "LIKE",
        "values": ["阿里"]
      }
    ],
    "logicalConnective": "AND"
  },
  "maxResults": 20,
  "nextToken": "xxx"
}
```

支援的 operator：`EQ`（等於）、`NEQ`（不等於）、`LIKE`（模糊匹配）、`IN`、`GT`（大於）、`LT`（小於）

### 獲取全量客戶數據

```http
POST /v1.0/crm/customers/listAll?userId={operatorUserId}
Host: api.dingtalk.com

{
  "objectType": "crm_customer",
  "maxResults": 100,
  "nextToken": "xxx"
}
```

用於數據同步，一次最多 100 條，需分頁循環調用直到 `nextToken` 為空。

### 查詢客戶查重字段

```http
GET /v1.0/crm/customers/duplicateCheckFields?objectType=crm_customer
Host: api.dingtalk.com
```

創建前先調此接口，避免因重複而創建失敗。

### 刪除客戶

```http
DELETE /v1.0/crm/customers/{instanceId}?userId={operatorUserId}&objectType=crm_customer
Host: api.dingtalk.com
```

---

## 2. 聯繫人管理

聯繫人必須歸屬於某個客戶（企業客戶或個人客戶），一個客戶下最多 **30** 個聯繫人。

**所需權限：** 客戶管理讀/寫權限

### 獲取聯繫人元數據

```http
GET /v1.0/crm/objects/metaDatas?objectType=crm_contact&appAgentId={agentId}
Host: api.dingtalk.com
```

預設系統字段：
| bizAlias | 字段類型 | 說明 |
|---|---|---|
| `contact_related_customer` | FormRelatedField | 關聯的客戶（必填） |
| `contact_name` | TextField | 聯繫人姓名 |
| `contact_phone` | PhoneField | 電話 |

### 批量新增聯繫人

```http
POST /v1.0/crm/contacts/batch?userId={operatorUserId}
Host: api.dingtalk.com

{
  "dataList": [
    {
      "contact_related_customer": "{customerId}",  // 關聯客戶的 instanceId
      "contact_name": "聯繫人姓名",
      "contact_phone": "13800000000"
    }
  ]
}
```

### 根據條件查詢聯繫人

```http
POST /v1.0/crm/contacts/query?userId={operatorUserId}
Host: api.dingtalk.com

{
  "queryCondition": {
    "conditions": [
      {
        "bizAlias": "contact_related_customer",
        "operator": "EQ",
        "values": ["{customerId}"]
      }
    ]
  },
  "maxResults": 30
}
```

### 批量修改聯繫人

```http
PUT /v1.0/crm/contacts/batch?userId={operatorUserId}
Host: api.dingtalk.com

{
  "dataList": [
    {
      "instanceId": "{contactInstanceId}",
      "contact_phone": "新電話"
    }
  ]
}
```

### 刪除聯繫人（舊版 API）

```http
POST https://oapi.dingtalk.com/topapi/crm/contact/delete?access_token={token}

{
  "instanceId": "{contactInstanceId}"
}
```

**注意：** 刪除聯繫人目前僅有舊版 API，需使用舊版 `access_token`。

---

## 3. 跟進記錄

跟進記錄關聯客戶（必填）和聯繫人（選填），用於記錄每次客戶溝通的情況。

**所需權限：** 客戶管理讀/寫權限

### 獲取跟進記錄元數據

```http
GET /v1.0/crm/objects/metaDatas?objectType=crm_follow_record&appAgentId={agentId}
Host: api.dingtalk.com
```

預設系統字段：
| bizAlias | 字段類型 | 說明 |
|---|---|---|
| `follow_record_related_customer` | FormRelatedField | 關聯的客戶（必填） |
| `follow_record_related_contact` | FormRelatedField | 關聯的聯繫人（選填） |

### 批量新增跟進記錄（新版）

```http
POST /v1.0/crm/followRecords/batch?userId={operatorUserId}
Host: api.dingtalk.com

{
  "dataList": [
    {
      "follow_record_related_customer": "{customerId}",
      "follow_record_related_contact": "{contactId}",
      "follow_content": "電話溝通，客戶有意向",
      "follow_time": "2024-03-01T10:00:00Z"
    }
  ]
}
```

### 根據條件查詢跟進記錄（舊版）

```http
POST https://oapi.dingtalk.com/topapi/crm/follow/record/query?access_token={token}

{
  "customerId": "{customerId}",
  "pageNumber": 1,
  "pageSize": 20
}
```

### 批量更新跟進記錄（新版）

```http
PUT /v1.0/crm/followRecords/batch?userId={operatorUserId}
Host: api.dingtalk.com

{
  "dataList": [
    {
      "instanceId": "{recordInstanceId}",
      "follow_content": "更新後的跟進內容"
    }
  ]
}
```

### 批量刪除跟進記錄（新版）

```http
DELETE /v1.0/crm/followRecords/batch?userId={operatorUserId}
Host: api.dingtalk.com

{
  "instanceIds": ["{recordId1}", "{recordId2}"]
}
```

---

## 4. 自定義對象

自定義對象是企業在官方 CRM 之外擴展的業務表單（如「合同」「報價單」等）。操作方式與客戶/聯繫人類似，但 `objectType` 是企業自定義的。

**所需權限：** 客戶管理讀/寫權限

### 獲取自定義對象元數據

```http
GET /v1.0/crm/objects/metaDatas?objectType={自定義objectType}&appAgentId={agentId}
Host: api.dingtalk.com
```

### 根據條件查詢自定義對象（新版）

```http
POST /v1.0/crm/customObjects/{objectType}/query?userId={operatorUserId}
Host: api.dingtalk.com

{
  "queryCondition": {
    "conditions": [],
    "logicalConnective": "AND"
  },
  "maxResults": 20,
  "nextToken": "xxx"
}
```

### 創建自定義對象數據（舊版）

```http
POST https://oapi.dingtalk.com/topapi/crm/custom/object/data/create?access_token={token}

{
  "objectType": "{自定義objectType}",
  "data": {
    "field_1": "值"
  }
}
```

---

## 常用端點速查表

| 操作 | 方法 | 路徑 | 版本 |
|---|---|---|---|
| 獲取客戶元數據 | GET | `/v1.0/crm/objects/metaDatas` | 新版 |
| 創建客戶 | POST | `/v1.0/crm/customers` | 新版 |
| 批量創建客戶 | POST | `/v1.0/crm/customers/batch` | 新版 |
| 更新客戶 | PUT | `/v1.0/crm/customers/{instanceId}` | 新版 |
| 查詢客戶 | POST | `/v1.0/crm/customers/query` | 新版 |
| 獲取全量客戶 | POST | `/v1.0/crm/customers/listAll` | 新版 |
| 刪除客戶 | DELETE | `/v1.0/crm/customers/{instanceId}` | 新版 |
| 批量新增聯繫人 | POST | `/v1.0/crm/contacts/batch` | 新版 |
| 查詢聯繫人 | POST | `/v1.0/crm/contacts/query` | 新版 |
| 刪除聯繫人 | POST | `oapi: /topapi/crm/contact/delete` | 舊版 |
| 批量新增跟進記錄 | POST | `/v1.0/crm/followRecords/batch` | 新版 |
| 查詢跟進記錄 | POST | `oapi: /topapi/crm/follow/record/query` | 舊版 |
| 查詢自定義對象 | POST | `/v1.0/crm/customObjects/{objectType}/query` | 新版 |

---

## 絕對不要

- **NEVER** 在不查元數據的情況下直接創建客戶數據 — 企業自定義字段的 `bizAlias` 和是否必填因企業不同而異，必須先調「獲取元數據」
- **NEVER** 忽略查重字段創建重複客戶 — 企業客戶默認按「客戶名稱」查重，個人客戶默認按「手機號」查重，創建前先調查重字段接口
- **NEVER** 假設一個客戶可以有無限聯繫人 — 每個客戶最多 **30** 個聯繫人，超過後創建會失敗
- **NEVER** 混用企業客戶和個人客戶的 `objectType` — `crm_customer` 和 `crm_customer_personal` 是完全不同的對象，互換 instanceId 會導致數據錯誤
- **NEVER** 不分頁直接獲取全量數據 — 客戶量大時必須使用 `nextToken` 分頁，不分頁可能超時或數據截斷

---

## 常見錯誤

| 錯誤碼 | 說明 | 解法 |
|---|---|---|
| `duplicateData` | 客戶數據重複 | 先調查重字段接口，確認是否已存在同名/同手機號客戶 |
| `contactExceedLimit` | 聯繫人超過上限 | 每個客戶最多 30 個聯繫人，需要先刪除部分再新增 |
| `objectTypeNotExist` | 對象類型不存在 | 確認 `objectType` 拼寫，自定義對象需在 CRM 後台確認名稱 |
| `fieldRequired` | 必填字段未傳 | 先調「獲取元數據」確認哪些字段是必填的 |
| `noPermission` | 無訪問權限 | 在開發者後台申請「客戶管理讀/寫權限」 |
| `instanceNotFound` | 實例不存在 | 確認 `instanceId` 是否有效，或數據是否已被刪除 |

---

## CRM 回調事件

可訂閱以下事件獲取 CRM 數據異動通知：
- `主數據實例新增事件` — 新客戶/聯繫人創建時觸發
- `主數據實例更新事件` — 客戶/聯繫人數據更新時觸發
- `主數據實例刪除事件` — 刪除客戶/聯繫人時觸發

---

## 相關參考

- **MANDATORY**（所有 API 調用前）：讀取 `../../reference/auth.md` 確認使用新版 token（大部分 CRM 接口）還是舊版 token（刪除聯繫人、查詢跟進記錄等舊版接口）
- **MANDATORY**（遇到非預期錯誤時）：讀取 `../../reference/error-codes.md` 查閱通用錯誤碼含義
