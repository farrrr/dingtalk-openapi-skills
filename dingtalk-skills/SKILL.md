---
name: dingtalk-server-api
description: >
  DingTalk (釘釘) server-side OpenAPI for enterprise integrations.
  Use when calling DingTalk APIs — contacts, messaging, approval, attendance, calendar, documents, CRM, HR, project management.
  Authentication via OAuth2 access_token.
  Trigger keywords: 釘釘, dingtalk, 通訊錄, 消息, 機器人, 審批, 考勤, 日程, 文檔, CRM, 人事.
compatibility:
  - claude-code
metadata:
  auth: openapi
  platform: dingtalk
  version: 2.0.0
  tags: [dingtalk, openapi, enterprise]
---

# 釘釘服務端 API 指南

## 概述

釘釘開放平台服務端 API，涵蓋 10 個服務模組：通訊錄、消息推送、OA 審批、考勤、日程、文檔與檔案、客戶管理（CRM）、智能人事（HR）、專案管理、待辦任務。

釘釘 API 有**新版**（RESTful，`api.dingtalk.com`）和**舊版**（`oapi.dingtalk.com`）兩種規範。新版持續開放新能力，推薦優先使用。部分功能（如工作通知、通訊錄 CRUD）仍僅有舊版 API。

## 認證流程

1. 用 `DINGTALK_CLIENT_ID`（appKey）+ `DINGTALK_CLIENT_SECRET`（appSecret）呼叫 `POST /v1.0/oauth2/accessToken`
2. 取得 `accessToken`（有效 7200 秒），在 7000 秒時刷新
3. 新版 API → Header：`x-acs-dingtalk-access-token: {token}`
4. 舊版 API → Query：`?access_token={token}`

> 完整細節見 `reference/auth.md`

## 環境變數

| 變數 | 用途 |
|------|------|
| `DINGTALK_CLIENT_ID` | 應用 AppKey（Client ID） |
| `DINGTALK_CLIENT_SECRET` | 應用 AppSecret（Client Secret） |

## 子技能索引

| 技能 | 路徑 | 用途 | 端點數 | 觸發關鍵詞 |
|------|------|------|--------|-----------|
| dingtalk-contact | `skills/dingtalk-contact/SKILL.md` | 通訊錄 — 用戶、部門、角色、外部聯繫人 | ~30 | 通訊錄, contact, 用戶, 部門, 角色 |
| dingtalk-message | `skills/dingtalk-message/SKILL.md` | 消息推送 — 工作通知、機器人、群消息、卡片 | ~25 | 消息, message, 通知, 機器人, bot, 群 |
| dingtalk-approval | `skills/dingtalk-approval/SKILL.md` | OA 審批 — 流程實例、審批模板、表單 | ~15 | 審批, approval, OA, 流程 |
| dingtalk-attendance | `skills/dingtalk-attendance/SKILL.md` | 考勤 — 打卡記錄、排班、假期 | ~20 | 考勤, attendance, 打卡, 排班, 假期 |
| dingtalk-calendar | `skills/dingtalk-calendar/SKILL.md` | 日程 — 創建/查詢/更新日程事件 | ~10 | 日程, calendar, 日曆, 會議 |
| dingtalk-document | `skills/dingtalk-document/SKILL.md` | 文檔與檔案 — 雲端文件、知識庫 | ~15 | 文檔, document, 檔案, file, 知識庫 |
| dingtalk-crm | `skills/dingtalk-crm/SKILL.md` | 客戶管理 — 客戶、聯繫人、商機 | ~15 | CRM, 客戶, customer, 商機 |
| dingtalk-hr | `skills/dingtalk-hr/SKILL.md` | 智能人事 — 花名冊、入轉調離 | ~10 | 人事, HR, 花名冊, 入職, 離職 |
| dingtalk-project | `skills/dingtalk-project/SKILL.md` | Teambition 專案管理 — 任務、看板 | ~10 | 專案, project, Teambition, 任務 |
| dingtalk-todo | `skills/dingtalk-todo/SKILL.md` | 待辦任務 — 創建/完成/查詢個人待辦 | ~8 | 待辦, todo, 任務 |

## 參考文件

| 文件 | 路徑 | 內容 |
|------|------|------|
| 認證 | `reference/auth.md` | access_token 取得、緩存策略、Header 格式、憑證類型選擇 |
| 通用錯誤碼 | `reference/error-codes.md` | 限流錯誤碼、IP 封禁、錯誤回應格式 |

> **Loading trigger**：遇到認證或 token 問題時，**必須**讀取 `reference/auth.md`。遇到限流或錯誤碼問題時，**必須**讀取 `reference/error-codes.md`。

## 決策樹：我要做什麼 → 用哪個子技能

| 需求 | 子技能 |
|------|--------|
| 查詢員工資訊、手機號、userId | dingtalk-contact |
| 查詢部門結構、遍歷組織樹 | dingtalk-contact |
| 發送應用內通知給員工 | dingtalk-message（工作通知） |
| 機器人推送消息到群或個人 | dingtalk-message（機器人消息） |
| 發送互動卡片 | dingtalk-message（互動卡片） |
| 發起/審批 OA 流程 | dingtalk-approval |
| 查詢打卡記錄、排班表 | dingtalk-attendance |
| 創建/管理日程事件 | dingtalk-calendar |
| 操作雲端文件、知識庫 | dingtalk-document |
| 管理客戶和商機 | dingtalk-crm |
| 查詢花名冊、入轉調離 | dingtalk-hr |
| 管理 Teambition 任務 | dingtalk-project |
| 創建個人待辦 | dingtalk-todo |

## 共通規則

### Base URL

| 版本 | Base URL | 認證方式 |
|------|----------|----------|
| 新版（推薦） | `https://api.dingtalk.com` | Header `x-acs-dingtalk-access-token` |
| 舊版 | `https://oapi.dingtalk.com` | Query `?access_token=xxx` |

### Header 格式（新版 API）

```
POST https://api.dingtalk.com/v1.0/{resource}
Content-Type: application/json
x-acs-dingtalk-access-token: {accessToken}
```

### 成功判斷

- 新版 API：HTTP 200 = 成功
- 舊版 API：HTTP 200 + `errcode === 0` 才是成功。**errcode 非 0 即為失敗**，即使 HTTP 狀態碼是 200

### 限流概要

- 應用維度：每個應用、每個接口有 QPS 上限
- IP 維度：20 秒 10,000 次 → 禁 5 分鐘，返回 HTML（不是 JSON）
- 全局維度：所有企業共用的接口層級上限
- 處理：指數退避重試、佇列控制、本地緩存

> 完整限流規則見 `reference/error-codes.md`

## NEVER

- **不要每次 API 呼叫都重新取 access_token** — token 有效 7200 秒，緩存後重複使用
- **不要在前端或日誌中暴露 Client Secret**
- **不要用 errmsg 判斷舊版 API 是否成功** — 只看 errcode 是否為 0
- **不要忽略新版和舊版 API 的差異** — Base URL、認證方式、錯誤格式全不同
- **不要假設所有 API 都支持同一種 accessToken** — 部分 API 僅支持用戶 token，部分僅支持應用 token
- **不要在密集迴圈中不加間隔呼叫 API** — 極容易觸發 IP 封禁
- **不要跳過權限申請** — 大部分接口需在開發者後台申請對應權限包
