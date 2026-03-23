---
name: yida-form-api
description: >
  Yida form server-side API — CRUD, batch operations, advanced queries with sub-table support.
  Use when creating, reading, updating, or deleting form instances via DingTalk OpenAPI.
  Trigger keywords: 表單, form, CRUD, 查詢, query, 批量, batch, 子表, sub-table, 新增, 更新, 刪除.
compatibility:
  - claude-code
metadata:
  auth: openapi
  platform: yida
  version: 2.0.0
  tags: [yida, form, crud, batch, query]
---

# 宜搭表單 API

## 概述

宜搭表單服務端 API，涵蓋單筆 CRUD、批量操作、一般查詢與高級查詢（含子表）。

Base URL：`https://api.dingtalk.com`

## 操作前先確認

1. **是普通表單還是流程表單？** — 流程表單的數據操作要用 yida-process-api 的 startInstance，不是 saveFormData
2. **需要子表數據嗎？** — 需要子表用高級查詢 `advances/queryAll`，不需要用一般查詢 `instances/search`
3. **是單筆還是批量？** — 批量操作有數量限制，務必設 `noExecuteExpression=true` 提升上限和性能
4. **需要 createOrUpdate？** — 用 `insertOrUpdate`，以 searchCondition 判斷 create 還是 update
5. **資料量超過 5000 筆嗎？** — 注意 `form.dataAmountExceedFiveThousand` 錯誤，可能需要分批處理

## API 端點速查

| 操作 | Method | Path | 關鍵參數 |
|------|--------|------|---------|
| 查詢列表 | POST | `/v2.0/yida/forms/instances/search` | searchFieldJson, currentPage, pageSize |
| 查詢單筆 | GET | `/v2.0/yida/forms/instances/{id}` | formUuid |
| 高級查詢（含子表） | POST | `/v2.0/yida/forms/instances/advances/queryAll` | searchCondition, pageNumber, pageSize(max 100) |
| 新增 | POST | `/v2.0/yida/forms/instances` | formDataJson |
| 更新 | POST | `/v2.0/yida/forms/instances/{id}/update` | formDataJson |
| 刪除 | DELETE | `/v1.0/yida/forms/instances` | formInstanceId |
| 新增或更新 | POST | `/v2.0/yida/forms/instances/insertOrUpdate` | searchCondition, formDataJson |
| 批量新增 | POST | `/v1.0/yida/forms/instances/batchSave` | formDataJsonList |
| 批量更新 | POST | `/v2.0/yida/forms/instances/batch-update` | — |
| 批量刪除 | POST | `/v2.0/yida/forms/instances/batch-delete` | — |
| 取得子表 | GET | `/v1.0/yida/forms/innerTables/{formInstanceId}` | tableFieldId |
| 取得組件定義 | GET | `/v2.0/yida/forms/components` | formUuid |
| 附件臨時地址 | GET | `/v1.0/yida/apps/temporaryUrls/{appType}` | — |

## 三種查詢 API 的差異

這是最容易搞混的部分，選錯 API 會導致拿不到子表或格式不對：

| | searchFormDatas | searchFormDataSecondGeneration | NoTableField 版 |
|---|---|---|---|
| Path | `/instances/search` | `/instances/advances/queryAll` | `/instances/advances/query` |
| 子表數據 | **不含** | **含** | **不含** |
| 時間格式 | `yyyy-MM-dd` | `yyyy-MM-dd HH:mm:ss` | `yyyy-MM-dd HH:mm:ss` |
| pageSize 上限 | 無明確限制 | **100** | **100** |
| useAlias | 支援 | 支援 | 不支援 |
| 適用場景 | 簡單列表查詢 | 需要子表或精確時間 | 大量數據不需子表 |

> **選擇原則**：預設用 `searchFormDatas`。需要子表數據時改用 `searchFormDataSecondGeneration`。不要無腦用高級查詢，pageSize 100 的限制會讓分頁效率變差。

## createOrUpdate 行為

`insertOrUpdate` 的邏輯：

1. 根據 `searchCondition` 查詢匹配的記錄
2. **有匹配** → 更新**所有**匹配記錄的 formDataJson 欄位
3. **無匹配** → 新增一筆記錄

```json
{
  "appType": "APP_XXX",
  "systemToken": "xxx",
  "userId": "xxx",
  "formUuid": "FORM_XXX",
  "searchCondition": "[{\"key\":\"textField_xxx\",\"value\":\"唯一識別值\",\"type\":\"TEXT\",\"operator\":\"eq\",\"componentName\":\"TextField\"}]",
  "formDataJson": "{\"textField_xxx\":\"唯一識別值\",\"numberField_yyy\":100}"
}
```

## noExecuteExpression 參數

設為 `true` 時：
- 不觸發校驗規則
- 不觸發關聯業務規則
- 不觸發第三方回調
- **性能提升**且支持更大數據量

適用於批量匯入、資料遷移等不需要觸發業務邏輯的場景。

## useAlias 參數

設為 `true` 時，formDataJson 和回傳結果使用組件**別名**而非組件 ID：

- 組件 ID：`textField_lqvr3xyz`（不可讀）
- 組件別名：`customerName`（可讀）

在宜搭表單設計器中設定組件別名後即可使用。

## 絕對不要

- **NEVER** 混用查詢 API — 根據是否需要子表數據選擇正確的 API，選錯 API 不會報錯但子表數據會是空的
- **NEVER** 忽略 formDataJson 是字串 — 這是 `JSON.stringify()` 的結果，不是物件。API 不會報錯但數據存不進去
- **NEVER** 假設 pageSize 無上限 — 高級查詢（advances）最大 100，超過不報錯但只返回 100 筆
- **NEVER** 在批量操作中不設 noExecuteExpression — 不設的話數量限制更小且性能更差
- **NEVER** 忽略 batchSave 的異步模式 — `asynchronousExecution=true` 時 API 立即返回，無法從回應取得新建記錄的 ID
- **NEVER** 假設 batchSave 返回的 ID 順序跟輸入一致 — **順序不保證**，需要透過 SeqNo 或其他唯一欄位重建 mapping
- **NEVER** 批量更新舊 schema instance 的新欄位時不帶 `useLatestFormSchemaVersion: true` — 新欄位會被**靜默忽略**，不報錯但資料沒寫入

## 常見錯誤

| 錯誤碼/訊息 | 原因 | 解法 |
|-------------|------|------|
| `form.dataAmountExceedFiveThousand` | 單次操作數據量超限 | 分批處理，每批 ≤ 限制數量 |
| `InvalidParameter.FormDataJson` | formDataJson 格式錯誤 | 確認是 JSON 字串、組件 ID 正確、值格式正確 |
| `instanceId not found` | formInstanceId 不存在 | 確認 ID 來源正確，注意表單和流程的 ID 不通用 |
| `Forbidden.AccessDenied` | 無權限 | 確認 userId 有該表單的操作權限 |
| `InvalidParameter.SearchCondition` | 篩選條件格式錯 | 確認 searchCondition 是 JSON 字串，operator 和 type 匹配 |
| PUT 回傳 `{}` | 更新成功的正常回傳 | PUT 成功回傳空物件，以 HTTP 200 判斷成功，不要預期回傳更新後的資料 |

## 相關參考

- **MANDATORY**（組裝 formDataJson 時）：讀取 `../../reference/component-format.md` 確認每個組件的值格式
- **MANDATORY**（撰寫篩選條件時）：讀取 `../../reference/filter-syntax.md` 確認 operator 和 type
- **MANDATORY**（批量操作或高頻呼叫時）：讀取 `../../reference/rate-limits.md` 確認配額和限流
- **Do NOT load** `../../reference/auth.md`（除非需要處理認證問題）
