# 釘釘 access_token 認證

## 取得 Token（企業內部應用）

```
POST https://api.dingtalk.com/v1.0/oauth2/accessToken
Content-Type: application/json

{
  "appKey": "dingXXXXXXXXXX",
  "appSecret": "GT-lsu-taDAxxxsTsxxxx"
}
```

### 回應

```json
{
  "accessToken": "fw8ef8we8f76e6f7s8dxxxx",
  "expireIn": 7200
}
```

| 欄位 | 型別 | 說明 |
|------|------|------|
| accessToken | String | 存取令牌 |
| expireIn | Long | 有效秒數，固定 7200（2 小時） |

### 錯誤回應

| HttpCode | 錯誤碼 | 說明 |
|----------|--------|------|
| 400 | `invalidClientIdOrSecret` | appKey 或 appSecret 不正確 |

## 憑證類型選擇

釘釘有四種 accessToken，選錯會導致 API 回傳空資料或 403：

| 憑證類型 | 適用場景 | 取得端點 |
|----------|----------|----------|
| 企業內部應用 accessToken | 自建應用調用服務端 API（**最常用**） | `POST /v1.0/oauth2/accessToken` |
| 用戶 accessToken | 需要用戶登入授權的場景（讀個人日程、手機號） | `POST /v1.0/oauth2/userAccessToken` |
| 第三方企業應用 accessToken | ISV 應用替授權企業調用 API | `POST /v1.0/oauth2/accessToken`（帶 suiteKey + suiteSecret + authCorpId） |
| suiteAccessToken | 獲取第三方應用自身資訊 | `POST /v1.0/oauth2/suiteAccessToken` |

> 決策：後台服務、批量處理、定時任務 → 用**企業內部應用 accessToken**。涉及用戶個人隱私數據 → 用**用戶 accessToken**。

## 使用方式

### 新版服務端 API（推薦）

所有新版 API 透過 Header 傳遞 token：

```
x-acs-dingtalk-access-token: {accessToken}
```

Base URL：`https://api.dingtalk.com`

### 舊版服務端 API

舊版 API 透過 Query 參數傳遞 token：

```
https://oapi.dingtalk.com/topapi/xxx?access_token={accessToken}
```

> 新版與舊版的 accessToken **互通**，取得一次即可用於兩種規範的 API。

## 環境變數

| 變數 | 對應欄位 | 說明 |
|------|----------|------|
| `DINGTALK_CLIENT_ID` | appKey | 開發者後台 → 應用 → 憑證與基礎資訊 → Client ID |
| `DINGTALK_CLIENT_SECRET` | appSecret | 同上頁面 → Client Secret |

## 緩存策略

- 有效期 7200 秒，建議在 **7000 秒**時主動刷新（預留 200 秒緩衝）
- 有效期內重複呼叫 `/v1.0/oauth2/accessToken` 會返回**相同的 token** 並自動續期
- **每個應用的 accessToken 彼此獨立** — 多應用環境務必以 appKey 為 key 分開緩存
- 建議用 in-memory 變數或 Redis 存 token + 取得時間戳，到期前刷新即可

## 常見錯誤

| 錯誤 | 原因 | 解法 |
|------|------|------|
| `invalidClientIdOrSecret` | appKey 或 appSecret 錯誤 | 到開發者後台重新複製 |
| `InvalidAuthentication`（400） | accessToken 過期或不存在 | 重新取得 token，檢查緩存刷新邏輯 |
| `Forbidden.AccessDenied.AccessTokenPermissionDenied`（403） | 應用未申請目標接口的權限 | 到開發者後台 → 權限管理 → 搜尋並申請權限 |
| `Forbidden.AccessDenied.IpNotInWhiteList`（403） | 伺服器 IP 不在白名單 | 開發者後台 → 應用 → 安全設定 → 添加 IP |

## Client Secret 安全

- **絕對不要**在前端程式碼、日誌、git repo 中暴露 Secret
- 使用 `.env` 或 secret manager 管理
- 如果 Secret 洩漏，立即到開發者後台重置
