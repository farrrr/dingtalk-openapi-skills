# 釘釘 access_token 認證

## 取得 Token

```
POST https://api.dingtalk.com/v1.0/oauth2/accessToken
Content-Type: application/json

{
  "appKey": "dingXXXXXXXXXX",
  "appSecret": "XXXXXXXXXXXXXXXXXXXXXXXX"
}
```

### 回應

```json
{
  "accessToken": "xxxxxxxxxxxxxxxxxxxxxxxxx",
  "expireIn": 7200
}
```

| 欄位 | 型別 | 說明 |
|------|------|------|
| accessToken | String | 存取令牌 |
| expireIn | Long | 有效秒數，通常 7200（2 小時） |

## 使用方式

所有宜搭 API 在 Header 中帶入：

```
x-acs-dingtalk-access-token: {accessToken}
```

## 環境變數

| 變數 | 對應 | 說明 |
|------|------|------|
| `DINGTALK_CLIENT_ID` | appKey | 釘釘應用的 AppKey |
| `DINGTALK_CLIENT_SECRET` | appSecret | 釘釘應用的 AppSecret |

## 緩存策略

- 有效期 7200 秒，建議在 **7000 秒**時主動刷新（預留 200 秒緩衝）
- 有效期內重複呼叫 `/v1.0/oauth2/accessToken` 會返回**相同的 token**，並自動續期
- 不要每次請求都重新取 token — 這會浪費配額且無意義
- 建議用 in-memory 變數存 token + 取得時間，到期前刷新即可

## 常見錯誤

| 錯誤 | 原因 | 解法 |
|------|------|------|
| `invalidAppKey` | appKey 錯誤或應用未啟用 | 確認釘釘開放平台後台的應用狀態 |
| `invalidAppSecret` | appSecret 錯誤 | 重新從後台複製 |
| `Forbidden.AccessDenied` | 應用無權限呼叫該 API | 在後台申請對應 API 權限 |
