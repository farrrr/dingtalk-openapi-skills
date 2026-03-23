# 表單組件數據格式

formDataJson 中各組件類型的精確 JSON 值格式。

> **關鍵**：formDataJson 本身必須是 **JSON 字串**（`JSON.stringify(obj)`），不是 JSON 物件。

## 格式速查表

| 組件 | componentName | 值格式 | 範例 |
|------|--------------|--------|------|
| 單行文本 | TextField | String | `"文字內容"` |
| 多行文本 | TextareaField | String | `"多行\n文字"` |
| 數值 | NumberField | Number | `123.45` |
| 單選 | RadioField | String | `"選項一"` |
| 複選 | CheckboxField | Array\<String\> | `["選項一","選項二"]` |
| 評分 | RateField | Number | `97` |
| 下拉單選 | SelectField | String | `"選項一"` |
| 下拉複選 | MultiSelectField | Array\<String\> | `["選項一","選項二"]` |
| 級聯選擇 | CascadeSelectField | Array\<String\> | `["part","part_b"]` |
| 日期 | DateField | Number（毫秒時間戳） | `1516204800000` |
| 日期區間 | CascadeDateField | Array\<String\> | `["1514736000000","1517328000000"]` |
| 圖片上傳 | ImageField | Array\<Object\> | 見下方 |
| 附件 | AttachmentField | Array\<Object\> | 見下方 |
| 成員 | EmployeeField | Array\<String\> | `["userId1","userId2"]` |
| 部門 | DepartmentSelectField | Array\<String\> | `["deptId"]` |
| 子表單 | TableField | Array\<Object\> | 見下方 |
| 國家/地區 | CountrySelectField | Array\<Object\> | `[{"value":"PG"}]` |
| 地址 | AddressField | Object | 見下方 |
| 城市選擇 | CitySelectField | Array\<String\> | `["110000","110100","110101"]` |
| 超鏈接 | LinkField | Array\<Object\> | `[{"link":"http://...","text":"顯示文字"}]` |
| 關聯表單 | AssociationFormField | Array\<Object\> | 見下方 |
| 富文本 | RichTextField | String | `"支援 \n 換行"` |

## 複雜組件詳細格式

### 圖片上傳

```json
[
  {
    "previewUrl": "https://...",
    "size": 2610734,
    "name": "photo.jpg",
    "downloadUrl": "https://..."
  }
]
```

### 附件

```json
[
  {
    "downloadUrl": "https://...",
    "name": "report.docx",
    "previewUrl": "https://...",
    "ext": "docx"
  }
]
```

### 子表單

每個元素是一筆子表記錄，key 是子表內組件的 ID：

```json
[
  { "textField_xxx": "val1", "numberField_yyy": 100 },
  { "textField_xxx": "val2", "numberField_yyy": 200 }
]
```

### 地址

```json
{
  "address": "詳細地址文字",
  "regionIds": [460000, 469027],
  "regionText": [
    { "zh_CN": "海南省" },
    { "zh_CN": "澄邁縣" }
  ]
}
```

### 關聯表單

```json
[
  {
    "appType": "APP_XXX",
    "formUuid": "FORM_XXX",
    "formType": "receipt",
    "instanceId": "實例ID",
    "title": "標題"
  }
]
```

## Double Serialization（雙重序列化）

CheckboxField、AttachmentField、AssociationFormField 等複雜組件的值需要**內層 stringify**：

```javascript
// 外層 stringify 包整個 formDataJson
// 內層 stringify 包複雜組件的值
const formDataJson = JSON.stringify({
  textField_xxx: "hello",                                    // 簡單值，不需內層 stringify
  checkboxField_yyy: JSON.stringify(["opt1", "opt2"]),       // 需要內層 stringify
  attachmentField_zzz: JSON.stringify([{ downloadUrl, name, ext }]),  // 需要內層 stringify
  associationFormField_www: JSON.stringify([{ appType, formUuid, instanceId, title }]),
})
```

需要 double serialization 的組件：CheckboxField、AttachmentField、ImageField、AssociationFormField

## API 不相容組件

| 組件 | 問題 | 解法 |
|------|------|------|
| CC_PhoneNumberField | 專屬版加密元件，API **完全無法讀寫** | 改用 TextField |
| SerialNumberField | 自動產生，API 無法覆寫 | 改用 TextField 手動管理（遷移時特別注意） |

## 注意事項

- **formDataJson 必須是 JSON 字串**：`JSON.stringify({ textField_xxx: "hello" })`，不能直接傳物件
- **RadioField 要寫 value 不是 display label** — 例如選項「法人」的 value 是 `"corporate"`，寫中文標籤會**靜默失敗**（不報錯但值沒存進去）
- **成員組件的 userId 順序必須完全匹配**：查詢比對時 `["a","b"]` 和 `["b","a"]` 視為不同
- **日期區間可以只填結束時間**：`["","1517328000000"]`（開始時間留空字串）
- **級聯選擇按階層順序排列**：第一個元素是最上層
- **城市選擇是省ID、市ID、區ID**：`["110000","110100","110101"]`（北京-北京市-東城區）
