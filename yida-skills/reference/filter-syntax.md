# 篩選條件語法

用於 searchFormDatas、searchFormDataSecondGeneration 等查詢 API 的 searchFieldJson / searchCondition 參數。

## 篩選結構

```json
[
  {
    "key": "textField_xxx",
    "value": "搜尋值",
    "type": "TEXT",
    "operator": "like",
    "componentName": "TextField"
  }
]
```

| 欄位 | 說明 |
|------|------|
| key | 組件 ID（如 `textField_xxx`）或預置字段名 |
| value | 搜尋值，格式依組件類型而異 |
| type | 值類型：`TEXT`、`DOUBLE`、`ARRAY`、`STRING` |
| operator | 運算子 |
| componentName | 組件類型名稱 |
| parentId | 子表組件 ID（僅子表內字段需要） |

## 各組件支援的運算子

| 組件類型 | componentName | 支援的 operator | type |
|---------|--------------|----------------|------|
| 單行/多行文本 | TextField / TextareaField | `eq`, `like` | TEXT |
| 數值 | NumberField | `gt`, `ge`, `lt`, `le`, `between` | DOUBLE |
| 評分 | RateField | `gt`, `ge`, `lt`, `le`, `between` | DOUBLE |
| 單選 | RadioField | `eq` | STRING |
| 下拉單選 | SelectField | `eq` | STRING |
| 複選 | CheckboxField | `eq`, `contains` | ARRAY |
| 下拉複選 | MultiSelectField | `eq`, `contains` | ARRAY |
| 日期 | DateField | `gt`, `ge`, `lt`, `le`, `between` | TEXT |
| 日期區間 | CascadeDateField | 不傳 operator | ARRAY |
| 成員 | EmployeeField | `eq`, `contains` | TEXT / ARRAY |
| 部門 | DepartmentSelectField | `eq`, `contains` | TEXT / ARRAY |
| 附件/圖片 | AttachmentField / ImageField | `like` | TEXT |
| 子表 | TableField | `contains` | — |

### 特殊用法

**日期篩選**（值為毫秒時間戳字串）：
```json
{ "key": "dateField_xxx", "value": "1516204800000", "type": "TEXT", "operator": "ge", "componentName": "DateField" }
```

**日期 between**：
```json
{ "key": "dateField_xxx", "value": ["1514736000000", "1517328000000"], "type": "ARRAY", "operator": "between", "componentName": "DateField" }
```

**日期區間（CascadeDateField）**：
```json
{ "key": "cascadeDateField_xxx", "value": [["1514736000000", "1517328000000"]], "type": "ARRAY", "componentName": "CascadeDateField" }
```

**成員 contains**（value 為 JSON 字串化的陣列）：
```json
{ "key": "employeeField_xxx", "value": "[\"userId1\",\"userId2\"]", "type": "TEXT", "operator": "contains", "componentName": "EmployeeField" }
```

**子表內組件篩選**（需加 parentId）：
```json
{ "key": "textField_yyy", "value": "val", "type": "TEXT", "operator": "like", "componentName": "TextField", "parentId": "tableField_xxx" }
```

## 預置字段

### 普通表單

| key | 說明 | 範例 |
|-----|------|------|
| `originator` | 提交人 userId | `"manager123"` |
| `originatorCorp` | 提交人組織 ID | — |
| `createTime` | 建立時間（毫秒時間戳） | `"1516204800000"` |
| `modifiedTime` | 修改時間（毫秒時間戳） | `"1516204800000"` |
| `serialNo` | 流水號 | `"No-001"` |

### 流程表單額外字段

| key | 說明 | 枚舉值 |
|-----|------|--------|
| `currentNodeName` | 當前節點名稱 | — |
| `processApprovedResult` | 審批結果 | `agree`, `disagree` |
| `processInstanceStatus` | 流程狀態 | `RUNNING`, `NEW`, `PAUSED`, `TERMINATED`, `COMPLETED`, `ERROR`, `CANCELED` |
| `taskId` | 任務 ID | — |
