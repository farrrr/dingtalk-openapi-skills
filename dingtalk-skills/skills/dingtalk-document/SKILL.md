---
name: dingtalk-document
description: >
  DingTalk document and file management API — knowledge base, DingTalk Drive, group files, media files.
  Use when managing documents, files, or knowledge bases in DingTalk.
  Trigger keywords: 文檔, document, 知識庫, knowledge, 釘盤, drive, 文件, file, 群文件.
compatibility:
  - claude-code
metadata:
  auth: openapi
  platform: dingtalk
  version: 2.0.0
  tags: [dingtalk, document, file, knowledge, drive]
---

# 釘釘文檔與文件管理

## 概述

釘釘提供三種截然不同的文件儲存體系：**知識庫**（企業知識管理平台，支援多人協作文檔）、**釘盤/雲盤**（企業文件儲存，分私人盤和企業盤）、**群文件**（IM 群組的文件空間）。三者使用不同的 API 體系，且 ID 不互通。

媒體文件是第四套獨立體系，儲存空間不佔用釘盤配額，專為工作通知中的圖片/語音設計。

## 操作前先確認

在寫程式前，先回答這三個問題：

**1. 這個文件/文件夾需要被哪些人看到？**
- 全企業知識共享 → 選**知識庫** (`/v2.0/wiki/...`)
- 應用業務自用（用戶不可見）→ 選**釘盤自定義空間** (`/v1.0/drive/...`)
- 特定群組成員 → 選**群文件** (`/v1.0/convFile/...`)

**2. 是否需要文檔協作（在線編輯、評論）？**
- 需要 → 只有**知識庫**支援在線文檔，其他是文件儲存
- 不需要 → 釘盤或群文件均可

**3. 是否是圖片/語音要發送給用戶（工作通知/消息）？**
- 是 → 使用**媒體文件** API，獲取 `media_id` 後嵌入消息
- 否 → 不要用媒體文件 API（有效期問題、不可直接下載）

---

## 1. 知識庫管理

知識庫以 `workspaceId` 為頂層容器，內部是目錄樹（節點 dentry），節點分為文件夾和文件兩種。

**核心概念：**
- `workspaceId`（知識庫 ID）：知識庫的唯一標識
- `dentryId`（節點 ID）：目錄樹中每個文件/文件夾的 ID
- `rootNodeId`：創建知識庫時返回的根節點 ID
- `operatorId`：操作人的 `unionId`（必填，不是 `userId`）

**所需權限：** 知識庫讀/寫權限（需在開發者後台手動申請）

### 創建知識庫

```http
POST /v2.0/wiki/workspaces?operatorId={unionId}
Host: api.dingtalk.com
x-acs-dingtalk-access-token: {token}

{
  "name": "知識庫名稱",
  "option": {
    "description": "描述",
    "teamId": "知識小組ID（選填）"
  }
}
```

返回：`workspace.workspaceId`、`workspace.rootNodeId`（後續創建文檔需要用到）

### 查詢知識庫

```http
GET /v2.0/wiki/workspaces/{workspaceId}?operatorId={unionId}&withPermissionRole=true
Host: api.dingtalk.com
```

返回 `permissionRole` 枚舉：`OWNER` / `MANAGER` / `EDITOR` / `DOWNLOADER` / `READER` / `NONE`

### 獲取知識庫列表

```http
GET /v2.0/wiki/workspaces?operatorId={unionId}&maxResults=20&nextToken=xxx
Host: api.dingtalk.com
```

### 在知識庫中創建文檔

```http
POST /v2.0/wiki/workspaces/{workspaceId}/dentry?operatorId={unionId}
Host: api.dingtalk.com

{
  "parentDentryUuid": "父節點ID（首層用rootNodeId）",
  "dentryType": "DOC",   // DOC=文檔, FOLDER=文件夾
  "name": "文檔標題"
}
```

### 獲取節點列表（目錄樹）

```http
GET /v2.0/wiki/workspaces/{workspaceId}/dentry?parentDentryUuid={parentId}&operatorId={unionId}
Host: api.dingtalk.com
```

### 批量獲取節點

```http
POST /v2.0/wiki/dentries/batchQuery?operatorId={unionId}
Host: api.dingtalk.com

{
  "dentryUuids": ["dentryId1", "dentryId2"]
}
```

### 知識庫權限角色說明

| permissionRole | 可新增文檔 | 可編輯 | 可下載 | 可管理成員 |
|---|---|---|---|---|
| OWNER | 是 | 是 | 是 | 是 |
| MANAGER | 是 | 是 | 是 | 是 |
| EDITOR | 是 | 是 | 是 | 否 |
| DOWNLOADER | 否 | 否 | 是 | 否 |
| READER | 否 | 否 | 否 | 否 |

---

## 2. 釘盤（雲盤）操作

釘盤以 `spaceId` 為容器（類似磁碟分區），每個群、每個自定義業務空間都有獨立的 `spaceId`。

**核心概念：**
- `spaceId`：儲存空間 ID
- `fileId`：文件在釘盤內的唯一標識
- `mediaId`：文件在存儲服務器上的 ID（先上傳至存儲服務器取得，再添加至釘盤）
- 自定義空間：企業或 ISV 專用，**在釘釘客戶端不可見**，僅在管理後台可查看

**所需權限：** 釘盤應用盤空間讀/寫權限

### 創建企業共享空間

```http
POST /v1.0/drive/spaces
Host: api.dingtalk.com

{
  "name": "空間名稱",
  "unionId": "操作人unionId"
}
```

返回：`spaceId`、`quota`（空間總額度 bytes）、`usedQuota`（已使用）

### 獲取空間列表

```http
GET /v1.0/drive/spaces?unionId={unionId}&nextToken=xxx&maxResults=20
Host: api.dingtalk.com
```

### 刪除空間

```http
DELETE /v1.0/drive/spaces/{spaceId}?unionId={unionId}
Host: api.dingtalk.com
```

**注意：** 刪除空間會同時刪除空間內所有文件，不可恢復。

### 釘盤容量說明

| 空間類型 | 初始容量 |
|---|---|
| 私人盤 | 2 GB/人 |
| 企業盤 | 100 GB/企業 |
| 自定義空間 | 佔用企業盤配額 |

管理員可在 OA 後台「雲盤-容量管理-微應用」查看各應用佔用情況。

---

## 3. 群文件管理

群文件本質是釘盤的一個特殊 space，每個群對應一個獨立的 `spaceId`。

**所需權限：** 群文件空間讀權限（**僅支援企業內部應用，第三方應用暫不支援**）

### 獲取群存儲空間信息

```http
POST /v1.0/convFile/conversations/spaces/query?unionId={operatorUnionId}
Host: api.dingtalk.com

{
  "openConversationId": "群的openConversationId"
}
```

返回：`space.spaceId`（後續文件操作需要用這個 spaceId）

**取得 openConversationId 的方式：** 呼叫「創建群」接口，或從群 IM 事件回調中獲取。

### 以應用身份發送文件給指定用戶

```http
POST /v1.0/convFile/files/transfer?unionId={operatorUnionId}
Host: api.dingtalk.com
```

### 發送文件到指定會話

群文件 API 的主要使用場景：將存在釘盤中的文件直接發送到群，省去下載再上傳的步驟。

---

## 4. 媒體文件（圖片、語音）

媒體文件使用**舊版 API**（`oapi.dingtalk.com`），儲存空間獨立，不佔釘盤配額。

**適用場景：** 發送工作通知時附帶圖片/語音/普通文件

**所需權限：** 默認開通，無需申請

### 上傳媒體文件

```http
POST https://oapi.dingtalk.com/media/upload?access_token={oldAccessToken}
Content-Type: multipart/form-data

type=image   // image/voice/video/file
media=@file  // 二進制文件
```

**文件類型限制：**
| type | 支持格式 | 最大大小 |
|---|---|---|
| image | jpg/gif/png/bmp | 20 MB |
| voice | amr/mp3/wav | 2 MB |
| video | mp4 | 20 MB |
| file | doc/docx/xls/xlsx/ppt/pptx/zip/pdf/rar | 20 MB |

返回：`media_id`（格式如 `@#lAzPD...`，可重複使用，長期有效）

**curl 範例：**
```bash
curl -X POST 'https://oapi.dingtalk.com/media/upload?access_token=ACCESS_TOKEN' \
  --form 'media=@"/path/to/image.png"' \
  --form 'type="image"'
```

**注意：** 媒體文件 API 使用舊版 `access_token`（透過 `oapi.dingtalk.com/gettoken` 獲取），而非新版 `x-acs-dingtalk-access-token`。

---

## 常用端點速查表

| 操作 | 方法 | 路徑 | 所需 ID |
|---|---|---|---|
| 創建知識庫 | POST | `/v2.0/wiki/workspaces` | operatorId (unionId) |
| 獲取知識庫 | GET | `/v2.0/wiki/workspaces/{workspaceId}` | workspaceId, operatorId |
| 獲取知識庫列表 | GET | `/v2.0/wiki/workspaces` | operatorId |
| 創建知識庫文檔 | POST | `/v2.0/wiki/workspaces/{workspaceId}/dentry` | workspaceId, parentDentryUuid |
| 獲取節點列表 | GET | `/v2.0/wiki/workspaces/{workspaceId}/dentry` | workspaceId, parentDentryUuid |
| 創建釘盤空間 | POST | `/v1.0/drive/spaces` | unionId |
| 獲取釘盤空間列表 | GET | `/v1.0/drive/spaces` | unionId |
| 獲取群文件空間 | POST | `/v1.0/convFile/conversations/spaces/query` | openConversationId, unionId |
| 上傳媒體文件 | POST | `https://oapi.dingtalk.com/media/upload` | access_token (舊版) |

---

## 絕對不要

- **NEVER** 混用知識庫和釘盤的 spaceId — 兩者 ID 體系完全不同，互換會導致 404
- **NEVER** 用 `userId` 當 `operatorId` — 知識庫 API 要求 `unionId`，傳錯會報 `paramError`
- **NEVER** 假設媒體文件 API 使用新版 token — 必須用舊版 `access_token`（`oapi.dingtalk.com/gettoken` 獲取）
- **NEVER** 刪除釘盤空間前未確認 — 刪除空間連同內部所有文件一起刪除，不可恢復
- **NEVER** 在第三方應用中使用群文件 API — 群文件 `convFile` 接口**僅支援企業內部應用**
- **NEVER** 假設 `media_id` 跨企業可用 — media_id 只能在同一個企業組織內使用

---

## 常見錯誤

| 錯誤碼 | 說明 | 解法 |
|---|---|---|
| `permissionDenied` | 無操作權限 | 在開發者後台申請「知識庫讀/寫權限」 |
| `isNotWorkspace` | workspaceId 不是知識庫 | 確認傳入的是 workspaceId 而非 dentryId |
| `workspaceNotExist` | 知識庫不存在 | 確認 workspaceId 和 operatorId 都正確 |
| `paramError.conversationId` | 群會話 ID 錯誤 | openConversationId 格式以 `cid` 開頭 |
| `addSpace.forbiden` | 管理員禁止新建共享空間 | 聯繫管理員解除限制，或改用現有空間 |
| `40004` | 不合法的媒體文件類型 | C# 調用時把 `type` 參數加到 URL 而非 body |

---

## 相關參考

- **MANDATORY**（所有 API 調用前）：讀取 `../../reference/auth.md` 確認使用新版 token（`x-acs-dingtalk-access-token`）還是舊版 token（`access_token`）
- **MANDATORY**（遇到非預期錯誤時）：讀取 `../../reference/error-codes.md` 查閱通用錯誤碼含義
