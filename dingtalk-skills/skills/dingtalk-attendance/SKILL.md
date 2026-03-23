---
name: dingtalk-attendance
description: >
  DingTalk attendance API — attendance groups, shifts, scheduling, punch records, statistics, leave approval.
  Use when reading or managing attendance data via DingTalk OpenAPI.
  Trigger keywords: 考勤, attendance, 打卡, punch, 班次, shift, 排班, schedule, 請假, leave, 加班, overtime.
compatibility:
  - claude-code
metadata:
  auth: openapi
  platform: dingtalk
  version: 1.0.0
  tags: [dingtalk, attendance, punch, shift, leave]
---

# 釘釘考勤

## 概述

釘釘考勤打卡服務端 API，涵蓋考勤組管理、班次與排班、打卡記錄查詢、考勤統計報表、假勤審批通知及假期管理。

注意：考勤打卡的 API 分為**新版**（`api.dingtalk.com`）和**舊版**（`oapi.dingtalk.com`）兩套，大部分核心接口仍為舊版規範。

## 操作前先確認

1. **是讀取考勤數據還是管理考勤設定？** — 讀取打卡結果/統計用查詢類 API；管理考勤組/班次用寫入類 API，需要對應的寫權限
2. **要打卡結果還是打卡詳情？** — 「獲取打卡結果」每個卡點只返回一條判定結果（含遲到/早退/缺卡）；「獲取打卡詳情」返回所有打卡流水（含位置、設備等），根據需求選擇
3. **考勤組類型？** — 固定班制、排班制、自由工時三種，排班制需額外排班操作
4. **groupId 還是 groupKey？** — 新舊 API 使用不同的考勤組標識，需要時可透過轉換 API 互轉
5. **是否需要啟用智能報表？** — 使用考勤統計 API 前需確認企業已啟用智能統計報表

## 章節 1：考勤組管理

舊版 API Base URL：`https://oapi.dingtalk.com`

| 操作 | Method | Path | 關鍵參數 |
|------|--------|------|---------|
| 創建考勤組 | POST | `/topapi/attendance/group/add` | — |
| 更新考勤組 | POST | `/topapi/attendance/group/modify` | group_id |
| 刪除考勤組 | POST | `/topapi/attendance/group/remove` | group_key |
| 搜索考勤組摘要 | POST | `/topapi/attendance/group/search` | group_name |
| 獲取考勤組詳情 | POST | `/topapi/attendance/group/get` | group_id |
| 根據 groupKey 查詢 | POST | `/topapi/attendance/group/query` | group_key |
| groupKey→groupId | POST | `/topapi/attendance/group/key2id` | group_key |
| groupId→groupKey | POST | `/topapi/attendance/group/id2key` | group_id |
| 批量獲取考勤組摘要 | POST | `/topapi/attendance/groups/query` | offset, size |
| 批量獲取考勤組詳情 | POST | `/topapi/attendance/group/minimalist/list` | offset, size |
| 獲取用戶考勤組 | POST | `/topapi/attendance/getusergroup` | userid |

### 考勤組成員管理

| 操作 | Method | Path |
|------|--------|------|
| 批量新增成員 | POST | `/topapi/attendance/group/member/add` |
| 更新成員 | POST | `/topapi/attendance/group/member/update` |
| 獲取成員列表 | POST | `/topapi/attendance/group/member/list` |
| 獲取成員 userId | POST | `/topapi/attendance/group/member/listbyids` |
| 批量刪除成員 | POST | `/topapi/attendance/group/member/remove` |
| 校驗用戶是否在考勤組 | POST | `/topapi/attendance/group/membercheck` |

## 章節 2：班次與排班

### 班次管理

| 操作 | Method | Path | 關鍵參數 |
|------|--------|------|---------|
| 創建班次 | POST | `/topapi/attendance/shift/add` | shift（JSON 結構） |
| 刪除班次 | POST | `/topapi/attendance/shift/delete` | shift_id |
| 按名稱搜索班次 | POST | `/topapi/attendance/shift/search` | shift_name |
| 獲取班次摘要 | POST | `/topapi/attendance/shift/list` | offset, size |
| 獲取班次詳情 | POST | `/topapi/attendance/shift/query` | shift_id |
| 查詢歷史班次 | POST | `/topapi/attendance/shift/history` | shift_id, version |

### 排班管理

| 操作 | Method | Path | 關鍵參數 |
|------|--------|------|---------|
| 查詢成員排班 | POST | `/topapi/attendance/schedule/query` | userid, work_date |
| 批量查詢排班 | POST | `/topapi/attendance/schedule/listbyday` | userids[], work_date |
| 排班制排班 | POST | `/topapi/attendance/schedule/async` | schedules |
| 查詢排班打卡結果 | POST | `/topapi/attendance/schedule/result/listbyids` | — |
| 查詢企業排班詳情 | POST | `/topapi/attendance/schedule/listbygroup` | group_id, work_date |
| 批量查詢排班概要 | POST | `/topapi/attendance/schedule/listbycondition` | userids[], from_date, to_date |

## 章節 3：打卡記錄查詢

| 操作 | Method | Path | 關鍵限制 |
|------|--------|------|---------|
| 獲取打卡結果 | POST | `oapi.dingtalk.com/attendance/list` | 最多 7 天、50 人/次、不支援半年前數據 |
| 獲取打卡詳情 | POST | `oapi.dingtalk.com/attendance/listRecord` | 最多 7 天、50 人/次、不支援 180 天前數據 |
| 上傳打卡記錄 | POST | `/v1.0/attendance/punchRecords`（新版） | user_check_time 需 13 位毫秒時間戳 |

### 打卡結果 vs 打卡詳情的差異

| | 獲取打卡結果（/attendance/list） | 獲取打卡詳情（/attendance/listRecord） |
|---|---|---|
| 返回筆數 | 每卡點一筆判定結果 | 每次實際打卡一筆 |
| 未打卡 | **返回卡點信息**（timeResult=NotSigned） | **返回空** |
| 位置信息 | 僅 locationResult | 含經緯度、地址 |
| 適用場景 | 考勤結果匯總 | 打卡明細分析 |

打卡結果欄位值：
- `timeResult`：Normal, Early, Late, SeriousLate, Absenteeism, NotSigned
- `locationResult`：Normal, Outside, NotSigned
- `checkType`：OnDuty（上班）, OffDuty（下班）

## 章節 4：考勤統計

前提：企業需啟用智能統計報表，先呼叫確認：

```
POST oapi.dingtalk.com/topapi/attendance/getattcolumns
```

| 操作 | Method | Path | 關鍵參數 |
|------|--------|------|---------|
| 查詢是否啟用報表 | POST | `/topapi/attendance/getattcolumns` | — |
| 獲取用戶考勤數據 | POST | `/topapi/attendance/getupdatedata` | userid, work_date |
| 獲取報表假期數據 | POST | `/topapi/attendance/getleavetimebynames` | userid, leave_names, from_date, to_date |
| 獲取報表列定義 | POST | `/topapi/attendance/getattcolumns` | — |
| 獲取報表列值 | POST | `/topapi/attendance/getcolumnval` | userid, column_id_list, from_date, to_date |
| 查詢封賬狀態 | POST | `/v1.0/attendance/closingAccounts/query`（新版） | userId, from_date, to_date |

報表列值注意：
- column_id_list 是 String 類型，多個 ID 用逗號分隔（不是陣列）
- 應出勤天數欄位只支援距今 15 天內的值，超過返回 0
- 不支援查詢離職人員
- from_date 到 to_date 不超過 31 天

## 章節 5：假勤審批

當企業自有 OA 系統的假勤審批通過後，需通知釘釘考勤系統更新打卡結果：

| 操作 | Method | Path | 支援類型 |
|------|--------|------|---------|
| 通知審批通過 | POST | `/topapi/attendance/approve/finish` | 加班、請假、外出、出差 |
| 通知審批撤銷 | POST | `/topapi/attendance/approve/cancel` | 加班、請假、外出、出差、補卡 |
| 通知補卡通過 | POST | `/topapi/attendance/approve/checkInModify` | 補卡 |
| 通知換班通過 | POST | `/topapi/attendance/approve/swap` | 換班 |
| 預計算時長 | POST | `/topapi/attendance/approve/duration/calculate` | 加班、出差、請假 |
| 計算請假時長 | POST | `/topapi/attendance/approve/leave/duration` | 請假 |
| 查詢請假狀態 | POST | `/topapi/attendance/getleaveapproveduration` | 請假 |

### 假期管理

| 操作 | Method | Path |
|------|--------|------|
| 添加假期規則 | POST | `/v1.0/attendance/leaves`（新版） |
| 更新假期規則 | PUT | `/v1.0/attendance/leaves/{leaveCode}`（新版） |
| 刪除假期規則 | POST | `/topapi/attendance/vacation/type/delete` |
| 查詢假期規則列表 | POST | `/topapi/attendance/vacation/type/list` |
| 初始化假期餘額 | POST | `/topapi/attendance/vacation/quota/init` |
| 查詢假期餘額 | POST | `/topapi/attendance/vacation/quota/list` |
| 批量更新假期餘額 | POST | `/topapi/attendance/vacation/quota/update` |

## 常用端點速查表

| 操作 | Base URL | Path |
|------|----------|------|
| 獲取打卡結果 | oapi.dingtalk.com | `/attendance/list` |
| 獲取打卡詳情 | oapi.dingtalk.com | `/attendance/listRecord` |
| 獲取考勤組詳情 | oapi.dingtalk.com | `/topapi/attendance/group/get` |
| 獲取用戶考勤組 | oapi.dingtalk.com | `/topapi/attendance/getusergroup` |
| 查詢排班 | oapi.dingtalk.com | `/topapi/attendance/schedule/query` |
| 獲取報表列值 | oapi.dingtalk.com | `/topapi/attendance/getcolumnval` |
| 通知假勤審批通過 | oapi.dingtalk.com | `/topapi/attendance/approve/finish` |
| 上傳打卡記錄 | api.dingtalk.com | `/v1.0/attendance/punchRecords` |

## 絕對不要

- **NEVER** 混用 groupId 和 groupKey — 不同 API 使用不同標識，需要時用轉換 API 互轉
- **NEVER** 查詢超過 7 天的打卡結果 — workDateFrom 和 workDateTo 相隔最多 7 天，超過會報錯
- **NEVER** 用獲取打卡詳情判斷「未打卡」 — 該 API 在未打卡時返回空，不返回缺卡記錄。用「獲取打卡結果」才能看到 NotSigned
- **NEVER** 假設 isI18n 預設為 true — 國內企業必須傳 false（或不傳），傳 true 會導致查不到數據
- **NEVER** 在報表列值 API 中用陣列傳 column_id_list — 它是 String 類型，多 ID 用逗號分隔，如 `"id1,id2,id3"`
- **NEVER** 期望獲取距今 15 天前的應出勤天數 — 超過 15 天的應出勤天數值會返回 0
- **NEVER** 上傳打卡記錄時用 10 位秒級時間戳 — user_check_time 必須是 13 位毫秒時間戳，否則 OA 後台不生效

## 常見錯誤

| 錯誤碼/訊息 | 原因 | 解法 |
|-------------|------|------|
| 打卡結果返回空 `[]` | userId 錯誤、isI18n 設為 true、時間參數格式錯 | 依次確認 userId 存在、isI18n=false、時間格式 yyyy-MM-dd HH:mm:ss |
| `850015: 系統異常` | column_id_list 格式錯或用了 expression_id | 確認用逗號分隔的 String，且值來自報表列定義 API 的 id 欄位 |
| 上傳打卡成功但後台未生效 | user_check_time 不是 13 位毫秒時間戳 | 確認時間戳為 13 位（如 1599450909000） |
| 缺卡記錄延遲生成 | 考勤結果根據中線時間或最晚打卡時間生成 | 等待排班卡點中線時間過後再查詢 |
| 應出勤天數為 0 | 查詢日期距今超過 15 天 | 此為系統限制，無法規避 |

## 相關參考

- **MANDATORY**（處理認證問題時）：讀取 `../../reference/auth.md` 確認 accessToken 取得方式（舊版用 oapi token，新版用 dingtalk access token）
- **MANDATORY**（遇到錯誤碼時）：讀取 `../../reference/error-codes.md` 確認通用錯誤處理
