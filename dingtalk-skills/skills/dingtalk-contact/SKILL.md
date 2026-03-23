---
name: dingtalk-contact
description: >
  DingTalk contact/directory API — query users, departments, roles, external contacts.
  Use when looking up employees, org structure, or managing directory data.
  Trigger keywords: 通訊錄, contact, 用戶, user, 部門, department, 角色, role, 組織架構.
compatibility:
  - claude-code
metadata:
  auth: openapi
  platform: dingtalk
  version: 2.0.0
  tags: [dingtalk, contact, user, department, role]
---

# 釘釘通訊錄 API

## 概述

通訊錄管理涵蓋用戶管理、部門管理、角色管理、外部聯繫人、企業管理等模組。大部分端點使用**舊版**服務端 API 規範（`oapi.dingtalk.com`），少數進階功能使用新版。

Base URL（舊版）：`https://oapi.dingtalk.com`
Base URL（新版）：`https://api.dingtalk.com`

## 操作前先確認

1. **知不知道 userId？** — 如果只有手機號，先用「根據手機號查詢用戶」取得 userId
2. **是查個人還是遍歷組織？** — 查個人用 `user/get`；遍歷組織要從根部門 ID=1 開始遞迴走部門樹
3. **需要哪些敏感欄位？** — 手機號和 email 需要額外申請「企業員工手機號信息」和「郵箱等個人信息」權限
4. **企業內部應用還是第三方？** — 第三方應用無法取得手機號和 email，需走「釘釘統一授權套件」
5. **通訊錄權限範圍** — 應用只能存取其配置的通訊錄範圍內的部門和用戶，超範圍查詢返回空
6. **是普通用戶還是企業帳號？** — 企業帳號（專屬帳號）的 API 端點和參數有差異

## 1. 查詢用戶

### 根據 userId 查詢用戶詳情

```
POST https://oapi.dingtalk.com/topapi/v2/user/get?access_token={token}

{
  "userid": "manager4220",
  "language": "zh_CN"
}
```

回傳 `result` 包含：`userid`, `unionid`, `name`, `mobile`, `email`, `dept_id_list`, `role_list`, `title`, `job_number`, `active`, `admin`, `boss`, `senior` 等。

**釘釘特有的坑**：
- `mobile` 只有申請了「企業員工手機號信息」權限才會返回
- 第三方應用永遠拿不到 `mobile`/`email`/`telephone`，要走統一授權套件
- `job_number`（工號）在企業內**不保證唯一**，不能當主鍵
- `dept_id_list` 是陣列 — 一個人可以屬於多個部門
- 預設頭像時 `avatar` 欄位不返回（不是返回 null，是直接沒有這個 key）
- 欄位值為空時整個 key 不返回，不要依賴 key 存在性判斷

### 根據手機號查詢用戶

```
POST https://oapi.dingtalk.com/topapi/v2/user/getbymobile?access_token={token}

{
  "mobile": "13800138000"
}
```

回傳 `result.userid`。僅企業內部應用可用，第三方應用不支持。

### 根據 unionId 查詢 userId

```
POST https://oapi.dingtalk.com/topapi/user/getbyunionid?access_token={token}

{
  "unionid": "z21HjQliSzpw0YWCNxmii6u2Os62cZ62iSZ"
}
```

回傳 `result.userid`。`unionId` 在同一釘釘開放平台帳號下所有應用唯一。

### 搜尋用戶（新版 API）

```
POST https://api.dingtalk.com/v1.0/contact/users/search
x-acs-dingtalk-access-token: {token}

{
  "queryWord": "張三",
  "offset": 0,
  "size": 10
}
```

根據用戶名稱搜尋，返回 userId 列表。

### 獲取部門用戶列表

```
POST https://oapi.dingtalk.com/topapi/v2/user/list?access_token={token}

{
  "dept_id": 1,
  "cursor": 0,
  "size": 100,
  "language": "zh_CN"
}
```

回傳 `result.list`（完整用戶資訊陣列）+ `result.has_more` + `result.next_cursor`。**遊標分頁**，size 上限 100。

> 如果只需要 userId 列表（不需要詳情），改用 `/topapi/user/listid` — 更輕量。

## 2. 查詢部門

### 部門樹遍歷策略

釘釘的根部門 ID 固定為 **1**。要取得完整組織架構，從 1 開始遞迴：

```
根部門 (deptId=1)
  ├── 子部門 A (deptId=123)
  │   ├── 孫部門 A-1
  │   └── 孫部門 A-2
  └── 子部門 B (deptId=456)
```

### 獲取子部門列表

```
POST https://oapi.dingtalk.com/topapi/v2/department/listsub?access_token={token}

{
  "dept_id": 1,
  "language": "zh_CN"
}
```

回傳 `result`：子部門陣列，每個包含 `dept_id`, `name`, `parent_id`。

### 獲取子部門 ID 列表

```
POST https://oapi.dingtalk.com/topapi/v2/department/listsubid?access_token={token}

{
  "dept_id": 1
}
```

僅返回子部門 ID 列表，比 `listsub` 更輕量。

### 獲取部門詳情

```
POST https://oapi.dingtalk.com/topapi/v2/department/get?access_token={token}

{
  "dept_id": 123,
  "language": "zh_CN"
}
```

回傳 `result`：`dept_id`, `name`, `parent_id`, `order`, `create_dept_group` 等。

### 獲取用戶所有父部門

```
POST https://oapi.dingtalk.com/topapi/v2/department/listparentbydept?access_token={token}

{
  "dept_id": 123
}
```

回傳 `result.parent_id_list`：從直屬父部門到根部門的有序 ID 列表。

### 遍歷全部門的程式碼模式

```javascript
async function getAllDepts(token) {
  const result = [];
  const queue = [1]; // 從根部門開始
  while (queue.length > 0) {
    const deptId = queue.shift();
    const res = await fetch(
      `https://oapi.dingtalk.com/topapi/v2/department/listsub?access_token=${token}`,
      { method: 'POST', body: JSON.stringify({ dept_id: deptId }) }
    );
    const data = await res.json();
    if (data.errcode === 0 && data.result) {
      for (const dept of data.result) {
        result.push(dept);
        queue.push(dept.dept_id);
      }
    }
  }
  return result;
}
```

> 部門數多時注意限流 — 加入 100ms 間隔或用佇列控制。

## 3. 查詢角色

### 獲取角色列表

```
POST https://oapi.dingtalk.com/topapi/role/list?access_token={token}

{
  "size": 200,
  "offset": 0
}
```

回傳 `result.list`：角色組陣列，每個角色組內含 `roles` 陣列。分頁使用 `offset` + `size`。

### 獲取角色詳情

```
POST https://oapi.dingtalk.com/topapi/role/getrole?access_token={token}

{
  "roleId": 100
}
```

### 獲取指定角色的員工列表

```
POST https://oapi.dingtalk.com/topapi/role/simplelist?access_token={token}

{
  "role_id": 100,
  "size": 200,
  "offset": 0
}
```

回傳 `result.list`：包含 `userid` 和 `name` 的簡要資訊。

## 4. 外部聯繫人

外部聯繫人是企業維護的外部合作夥伴資料，僅企業內部應用可讀寫。

### 獲取列表

```
POST https://oapi.dingtalk.com/topapi/extcontact/list?access_token={token}

{
  "size": 100,
  "offset": 0
}
```

### 獲取詳情

```
POST https://oapi.dingtalk.com/topapi/extcontact/get?access_token={token}

{
  "user_id": "ext_user123"
}
```

### 標籤列表

```
POST https://oapi.dingtalk.com/topapi/extcontact/listlabelgroups?access_token={token}

{
  "size": 100,
  "offset": 0
}
```

## 常用端點速查表

| 操作 | Method | 路徑（舊版） | 權限 |
|------|--------|-------------|------|
| 查詢用戶詳情 | POST | `/topapi/v2/user/get` | 成員資訊讀權限 |
| 部門用戶列表（詳情） | POST | `/topapi/v2/user/list` | 成員資訊讀權限 |
| 部門用戶 ID 列表 | POST | `/topapi/user/listid` | 成員資訊讀權限 |
| 根據手機號查用戶 | POST | `/topapi/v2/user/getbymobile` | 成員手機號資訊 |
| 根據 unionId 查用戶 | POST | `/topapi/user/getbyunionid` | 成員資訊讀權限 |
| 獲取員工人數 | POST | `/topapi/user/count` | 成員資訊讀權限 |
| 子部門列表 | POST | `/topapi/v2/department/listsub` | 部門資訊讀權限 |
| 子部門 ID 列表 | POST | `/topapi/v2/department/listsubid` | 部門資訊讀權限 |
| 部門詳情 | POST | `/topapi/v2/department/get` | 部門資訊讀權限 |
| 父部門列表 | POST | `/topapi/v2/department/listparentbydept` | 部門資訊讀權限 |
| 角色列表 | POST | `/topapi/role/list` | 角色資訊讀權限 |
| 角色員工列表 | POST | `/topapi/role/simplelist` | 角色資訊讀權限 |
| 外部聯繫人列表 | POST | `/topapi/extcontact/list` | 外部聯繫人讀權限 |

| 操作（新版） | Method | 路徑（新版） | 權限 |
|-------------|--------|-------------|------|
| 搜尋用戶 | POST | `/v1.0/contact/users/search` | 通訊錄搜尋權限 |
| 查詢離職記錄 | POST | `/v1.0/contact/empLeaveRecords` | 成員資訊讀權限 |
| 通訊錄 userId 排序 | POST | `/v1.0/contact/users/sort` | 成員資訊讀權限 |

## NEVER

- **不要用工號（job_number）當唯一識別** — 工號在釘釘中不保證唯一
- **不要假設 userId 是數字** — userId 是字串，格式如 `manager4220` 或純數字字串
- **不要忽略通訊錄權限範圍** — 應用只能存取配置範圍內的部門/用戶，範圍外查詢返回空（不報錯）
- **不要在遍歷組織樹時不加限流** — 大型企業可能有數千部門，直接全速遞迴會觸發 IP 封禁
- **不要假設回傳欄位一定存在** — 舊版 API 欄位值為空時會直接省略 key
- **不要用第三方應用呼叫根據手機號查用戶** — 該接口僅限企業內部應用

## 常見錯誤

| errcode | 說明 | 解法 |
|---------|------|------|
| 60011 | 沒有呼叫該接口的權限 | 開發者後台 → 權限管理 → 申請對應權限 |
| 60012 | 不在通訊錄權限範圍 | 確認應用的通訊錄讀取範圍是否包含目標部門/用戶 |
| 60121 | 找不到該用戶 | userId 可能拼錯，或用戶已離職 |
| 40035 | 參數格式不正確 | 檢查 `dept_id` 是否為數字、`userid` 是否為字串 |

## 相關參考

- 認證：`../../reference/auth.md`
- 通用錯誤碼：`../../reference/error-codes.md`
- 入口技能：`../../SKILL.md`
