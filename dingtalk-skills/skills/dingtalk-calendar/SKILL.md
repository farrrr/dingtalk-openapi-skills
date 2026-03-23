---
name: dingtalk-calendar
description: >
  DingTalk calendar API — event CRUD, attendee management, free/busy queries, meeting room booking.
  Use when creating/managing calendar events, checking availability, or booking meeting rooms.
  Trigger keywords: 日程, calendar, event, 日曆, 會議室, meeting room, 忙閒, free/busy, 參與者, attendee.
compatibility:
  - claude-code
metadata:
  auth: openapi
  platform: dingtalk
  version: 1.0.0
  tags: [dingtalk, calendar, event, meeting-room]
---

# 釘釘日程

## 概述

釘釘日程管理服務端 API，涵蓋日程 CRUD、參與者管理、忙閒查詢、會議室預定、簽到/簽退、訂閱日曆管理。

Base URL：`https://api.dingtalk.com`

所有日程 API 使用 **unionId**（非 userId），日曆 ID 統一為 `primary`（主日曆）。

## 操作前先確認

1. **是全天日程還是非全天日程？** — 全天日程用 `start.date`/`end.date`（yyyy-MM-dd），非全天用 `start.dateTime`/`end.dateTime`（ISO-8601）。兩者互斥，填錯會報錯
2. **全天日程的結束日期要 T+1** — 如 2024-06-01 的全天日程，end.date 需填 2024-06-02
3. **參與者人數？** — 每次操作最多 500 人，日程最多支援 5000 人。超過 500 人需分批呼叫
4. **需要新增/移除參與者嗎？** — 建議用專用的「添加/刪除日程參與者」API，不要用修改日程 API 覆蓋 attendees
5. **需要會議室嗎？** — 先查詢會議室忙閒，確認可用後再預定

## 章節 1：日程 CRUD

| 操作 | Method | Path | 關鍵參數 |
|------|--------|------|---------|
| 創建日程 | POST | `/v1.0/calendar/users/{userId}/calendars/{calendarId}/events` | summary, start, end |
| 查詢日程詳情 | GET | `/v1.0/calendar/users/{userId}/calendars/{calendarId}/events/{eventId}` | — |
| 修改日程 | PUT | `/v1.0/calendar/users/{userId}/calendars/{calendarId}/events/{eventId}` | 部分更新 |
| 刪除日程 | DELETE | `/v1.0/calendar/users/{userId}/calendars/{calendarId}/events/{eventId}` | — |
| 查詢日程列表 | GET | `/v1.0/calendar/users/{userId}/calendars/{calendarId}/events?timeMin={}&timeMax={}` | timeMin, timeMax |
| 查詢日程視圖 | POST | `/v1.0/calendar/users/{userId}/calendars/{calendarId}/eventviews/query` | timeMin, timeMax |

Path 參數：
- `userId`：日程組織者的 **unionId**
- `calendarId`：統一為 `primary`

### 創建日程範例

非全天日程：
```json
{
  "summary": "團隊週會",
  "start": {
    "dateTime": "2024-06-01T14:00:00+08:00",
    "timeZone": "Asia/Shanghai"
  },
  "end": {
    "dateTime": "2024-06-01T15:00:00+08:00",
    "timeZone": "Asia/Shanghai"
  },
  "attendees": [
    { "id": "unionId1" },
    { "id": "unionId2" }
  ],
  "reminders": [
    { "method": "dingtalk", "minutes": "15" }
  ]
}
```

全天日程（注意 end.date 為 T+1）：
```json
{
  "summary": "公司活動日",
  "isAllDay": true,
  "start": { "date": "2024-06-01" },
  "end": { "date": "2024-06-02" }
}
```

### 循環日程

```json
{
  "recurrence": {
    "pattern": {
      "type": "weekly",
      "interval": 1,
      "daysOfWeek": "monday,wednesday,friday"
    },
    "range": {
      "type": "endDate",
      "endDate": "2024-12-31"
    }
  }
}
```

循環規則類型：
- `daily`：每 interval 天
- `weekly`：每 interval 週的第 daysOfWeek 天
- `absoluteMonthly`：每 interval 月的第 dayOfMonth 天
- `relativeMonthly`：每 interval 月的第 index 週的第 daysOfWeek 天
- `absoluteYearly`：每 interval 年

循環範圍類型：
- `noEnd`：永不結束
- `endDate`：到指定日期結束
- `numbered`：指定次數後結束

### 線上會議

創建日程時帶 `onlineMeetingInfo`：
```json
{
  "onlineMeetingInfo": {
    "type": "dingtalk"
  }
}
```

返回中會包含 conferenceId 和參會 url。

## 章節 2：參與者管理

| 操作 | Method | Path |
|------|--------|------|
| 添加參與者 | POST | `/v1.0/calendar/users/{userId}/calendars/{calendarId}/events/{eventId}/attendees` |
| 刪除參與者 | DELETE | `/v1.0/calendar/users/{userId}/calendars/{calendarId}/events/{eventId}/attendees/batchRemove` |
| 獲取參與者列表 | GET | `/v1.0/calendar/users/{userId}/calendars/{calendarId}/events/{eventId}/attendees` |
| 設置回應邀請狀態 | POST | `/v1.0/calendar/users/{userId}/calendars/{calendarId}/events/{eventId}/respondStatus` |

參與者回應狀態：
- `needsAction`：未操作（預設）
- `accepted`：已接受
- `declined`：已拒絕
- `tentative`：暫定接受

每次操作最多 500 人。大量參與者需分批處理。

## 章節 3：忙閒查詢

```
POST /v1.0/calendar/users/{userId}/freebusy/query
```

查詢指定用戶列表在指定時間範圍內的忙閒信息。用於在創建日程前確認參與者是否有空。

## 章節 4：會議室預定

| 操作 | Method | Path |
|------|--------|------|
| 獲取會議室忙閒 | POST | `/v1.0/calendar/users/{userId}/calendars/{calendarId}/events/{eventId}/meetingRooms/query` |
| 預定會議室 | POST | `/v1.0/calendar/users/{userId}/calendars/{calendarId}/events/{eventId}/meetingRooms` |
| 取消預定 | DELETE | `/v1.0/calendar/users/{userId}/calendars/{calendarId}/events/{eventId}/meetingRooms/{roomId}` |

流程：先查詢會議室忙閒 → 確認可用 → 預定。

## 章節 5：日曆與訪問控制

### 日曆管理

| 操作 | Method | Path |
|------|--------|------|
| 查詢日曆 | GET | `/v1.0/calendar/users/{userId}/calendars/{calendarId}` |
| 訂閱公共日曆 | POST | `/v1.0/calendar/users/{userId}/publicCalendars/subscribe` |
| 取消訂閱 | POST | `/v1.0/calendar/users/{userId}/publicCalendars/unsubscribe` |
| 創建訂閱日曆 | POST | `/v1.0/calendar/users/{userId}/calendars/subscriptions` |
| 更新訂閱日曆 | PUT | `/v1.0/calendar/users/{userId}/calendars/subscriptions/{calendarId}` |
| 刪除訂閱日曆 | DELETE | `/v1.0/calendar/users/{userId}/calendars/subscriptions/{calendarId}` |

### 訪問控制

| 操作 | Method | Path |
|------|--------|------|
| 創建訪問控制 | POST | `/v1.0/calendar/users/{userId}/calendars/{calendarId}/acls` |
| 刪除訪問控制 | DELETE | `/v1.0/calendar/users/{userId}/calendars/{calendarId}/acls/{aclId}` |
| 獲取控制列表 | GET | `/v1.0/calendar/users/{userId}/calendars/{calendarId}/acls` |

權限值：
- `free_busy_reader`：查看忙閒
- `title_reader`：查看標題
- `reader`：查看詳情
- `writer`：創建和編輯

## 章節 6：簽到/簽退

| 操作 | Method | Path |
|------|--------|------|
| 查看簽到詳情 | GET | `/v1.0/calendar/users/{userId}/calendars/{calendarId}/events/{eventId}/signin/query` |
| 簽到 | POST | `/v1.0/calendar/users/{userId}/calendars/{calendarId}/events/{eventId}/signin` |
| 簽退 | POST | `/v1.0/calendar/users/{userId}/calendars/{calendarId}/events/{eventId}/signout` |
| 獲取簽到連結 | GET | `/v1.0/calendar/users/{userId}/calendars/{calendarId}/events/{eventId}/signinLink` |
| 獲取簽退連結 | GET | `/v1.0/calendar/users/{userId}/calendars/{calendarId}/events/{eventId}/signoutLink` |

## 常用端點速查表

| 操作 | Method | Path |
|------|--------|------|
| 創建日程 | POST | `/v1.0/calendar/users/{userId}/calendars/primary/events` |
| 查詢日程列表 | GET | `/v1.0/calendar/users/{userId}/calendars/primary/events` |
| 修改日程 | PUT | `/v1.0/calendar/users/{userId}/calendars/primary/events/{eventId}` |
| 刪除日程 | DELETE | `/v1.0/calendar/users/{userId}/calendars/primary/events/{eventId}` |
| 添加參與者 | POST | `.../events/{eventId}/attendees` |
| 刪除參與者 | DELETE | `.../events/{eventId}/attendees/batchRemove` |
| 查詢忙閒 | POST | `/v1.0/calendar/users/{userId}/freebusy/query` |
| 預定會議室 | POST | `.../events/{eventId}/meetingRooms` |

## 回調事件

日程支援用戶日程變更回調事件。當日程被創建、修改或刪除時，可透過事件訂閱接收通知。

## 絕對不要

- **NEVER** 在全天日程中填寫 dateTime/timeZone — 全天日程只能用 date 欄位，兩者互斥，混用會報錯
- **NEVER** 全天日程的 end.date 和 start.date 填同一天 — end.date 必須是 T+1（如 start=2024-06-01 則 end=2024-06-02）
- **NEVER** 用修改日程 API 管理大量參與者 — 修改日程會**覆蓋**整個 attendees 列表，容易漏掉人。用專用的添加/刪除參與者 API
- **NEVER** 單次操作超過 500 個參與者 — API 限制每次最多 500 人，超過需分批
- **NEVER** 在 Path 中用 userId 而非 unionId — 日程 API 全部使用 unionId
- **NEVER** 忽略 x-client-token 的幂等功能 — 在不穩定網路環境下，帶上 x-client-token 可防止重複創建日程（有效期 1 天）
- **NEVER** 假設日程時間格式統一 — 非全天用 ISO-8601（2024-06-01T14:00:00+08:00），全天用 yyyy-MM-dd，格式完全不同

## 常見錯誤

| 錯誤碼/訊息 | 原因 | 解法 |
|-------------|------|------|
| 全天日程只有一天卻設了 T+0 結束 | end.date 未設為 T+1 | end.date 設為 start.date 的下一天 |
| 日程創建成功但看不到 | calendarId 沒填 primary | 確認 calendarId 為 `primary` |
| 參與者添加失敗 | unionId 格式錯誤或用了 userId | 確認使用 unionId |
| 循環日程修改影響所有實例 | 修改了主日程 | 若只改單次，需用單次日程的 eventId |
| 忙閒查詢返回空 | 用戶未開放忙閒權限 | 確認目標用戶的日曆訪問控制包含 free_busy_reader |

## 相關參考

- **MANDATORY**（處理認證問題時）：讀取 `../../reference/auth.md` 確認 accessToken 取得方式
- **MANDATORY**（遇到錯誤碼時）：讀取 `../../reference/error-codes.md` 確認通用錯誤處理
