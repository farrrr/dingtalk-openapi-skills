# 限流與配額

## 月度限制

| 版本 | 月配額 | 說明 |
|------|--------|------|
| 標準版 | 10,000 次/月 | 所有 API 呼叫合計 |

**免計數接口**（不消耗月配額）：
- access_token 取得
- 身份驗證
- 通訊錄相關

## QPS 限制

### 應用維度

每個應用、每個接口 ≤ **20 次/秒**。

超限錯誤碼：`Forbidden.AccessDenied.QpsLimitForAppkeyAndApi`

### 全局維度

所有企業共用的接口層級上限（由釘釘平台控制）。

超限錯誤碼：`Forbidden.AccessDenied.QpsLimitForApi`

### IP 維度

20 秒內同一 IP 超過 **10,000 次**請求 → 當前 IP 被禁 **5 分鐘**。

被禁時返回 **HTML 頁面**（不是 JSON），直接 JSON.parse 會報錯。

## 限流處理建議

1. **sleep 1s 後重試** — 最簡單的做法，適合低頻場景
2. **佇列機制** — 所有 API 呼叫排隊，控制併發
3. **Guava RateLimiter**（Java）或等效 limiter — 預先限速，避免觸發限流
4. **避開整點高峰** — 每小時的第 0 分鐘通常是呼叫高峰

## 批量操作配額

batchSave 支持 `noExecuteExpression=true` 參數：
- 不觸發校驗規則、關聯業務規則、第三方回調
- 性能提升
- 支持更大數據量上限（不設此參數時限制更嚴格）

## 限流錯誤判斷

```javascript
// 判斷是否被 IP 封禁（返回 HTML 而非 JSON）
if (typeof response === 'string' && response.startsWith('<')) {
  // IP 被禁，等待 5 分鐘後重試
}

// 判斷 QPS 超限
if (error.code === 'Forbidden.AccessDenied.QpsLimitForAppkeyAndApi') {
  // 等待 1 秒後重試
}
```

## 補充說明

- **宜搭 API 呼叫不計入釘釘平台 API 月度配額** — 宜搭有自己的計量方式，不消耗釘釘平台的 10,000 次/月額度
- 專屬版/專業版的 QPS 上限可能更高，以實際環境為準
