# 跨模組通用錯誤碼

## 錯誤回應格式

### 新版服務端 API

```json
{
  "code": "Forbidden.AccessDenied.QpsLimitForAppkeyAndApi",
  "message": "您的企業應用調用釘釘開放平台當前接口的所有請求都被暫時禁用了",
  "requestId": "21B0BD8E-744B-45D2-A3E4-C28382860B38"
}
```

HTTP 狀態碼即為錯誤類型（400/401/403/404/500）。用 `requestId` 向釘釘技術支持排查問題。

### 舊版服務端 API

```json
{
  "errcode": 90002,
  "errmsg": "server limited",
  "request_id": "4jzllmte0wau"
}
```

`errcode` 為 0 時才算成功。**不要用 errmsg 判斷成功** — errmsg 僅供參考。

## HTTP 狀態碼

| 狀態碼 | 含義 | 常見原因 |
|--------|------|----------|
| 400 | Bad Request | 參數錯誤、token 過期 |
| 401 | Unauthorized | access_token 缺失 |
| 403 | Forbidden | 權限不足、限流 |
| 404 | Not Found | 端點路徑錯誤或資源不存在 |
| 500 | Internal Server Error | 釘釘平台內部問題 |

## 限流錯誤碼

### QPS 限流（全局維度）

所有企業、所有應用對**同一接口**的累計呼叫超限：

| 錯誤碼 | 觸發條件 |
|--------|----------|
| `Forbidden.AccessDenied.QpsLimitForApi`（新版） | 全平台該接口 QPS 超限 |
| `errcode: 90002`（舊版） | 同上 |

觸發後**所有呼叫方**都無法成功，只能等待。

### QPS 限流（應用維度）

| 錯誤碼 | 觸發條件 |
|--------|----------|
| `Forbidden.AccessDenied.QpsLimitForAppkeyAndApi` | 單一企業應用對某接口每秒超限 |
| `Forbidden.AccessDenied.QpmLimitForAppkeyAndApi` | 單一企業應用對某接口每分鐘超限 |
| `Forbidden.AccessDenied.QpsLimitForSuitekeyAndOrgAndApi` | ISV 應用對單一客戶企業每秒超限 |
| `Forbidden.AccessDenied.QpmLimitForSuitekeyAndOrgAndApi` | ISV 應用對單一客戶企業每分鐘超限 |

### IP 維度限流

- **閾值**：20 秒內同一出口 IP 超過 **10,000 次**請求
- **後果**：該 IP 被禁止呼叫所有接口 **5 分鐘**
- **回應格式**：返回 **HTML 頁面**或非標準 JSON，直接 `JSON.parse` 會報錯

```json
{
  "status": 1111,
  "wait": 5,
  "source": "x5",
  "punish": "deny",
  "uuid": "xxx"
}
```

> 多應用共用 NAT 出口 IP 時特別容易觸發。雲服務共用集群 IP 也可能提前觸達。

## 認證相關錯誤碼

| HttpCode | 錯誤碼 | 說明 |
|----------|--------|------|
| 400 | `InvalidAuthentication` | access_token 過期或不存在 |
| 400 | `invalidClientIdOrSecret` | appKey 或 appSecret 錯誤 |
| 403 | `Forbidden.AccessDenied.AccessTokenPermissionDenied` | 應用未申請該接口權限 |
| 403 | `Forbidden.AccessDenied.IpNotInWhiteList` | IP 不在白名單 |

## 限流處理策略

### 收到限流錯誤時

1. **指數退避重試** — 間隔 1s → 2s → 4s → 8s，最多重試 3 次
2. **不要立即暴力重試** — 會加劇限流，可能觸發 IP 封禁
3. **記錄日誌** — 記錄 `requestId` 和錯誤碼以便排查

### 預防措施

1. **本地緩存** — 組織架構、用戶資料等低頻變化數據不要每次 API 查詢
2. **佇列機制** — 所有 API 呼叫排隊，控制併發上限
3. **避開整點高峰** — 每小時 :00 分鐘是呼叫高峰
4. **分散出口 IP** — 如果呼叫量大，避免所有請求走同一個 NAT
5. **監控 QPS** — 設定接近閾值（如 8000 次/20s）時觸發告警

### IP 封禁偵測

```javascript
// 判斷是否被 IP 封禁（返回 HTML 而非 JSON）
if (typeof response === 'string' && response.startsWith('<')) {
  // IP 被禁，等待 5 分鐘後重試或切換出口 IP
}

// 判斷 QPS 超限
if (error.code?.includes('QpsLimit') || error.code?.includes('QpmLimit')) {
  await sleep(1000); // 至少等 1 秒
}
```

## 新版 vs 舊版錯誤碼對照

| 情境 | 新版錯誤碼 | 舊版 errcode |
|------|-----------|--------------|
| 全局限流 | `Forbidden.AccessDenied.QpsLimitForApi` | `90002` |
| Token 無效 | `InvalidAuthentication` | `40014` |
| 權限不足 | `Forbidden.AccessDenied.AccessTokenPermissionDenied` | `60011` |
| 參數錯誤 | 各 API 不同 | `40035` |
