# 卡片书斋 · card-library

> 把一本书变成可浏览的知识卡片集。支持 **PDF / Markdown / TXT / ZIP** 上传，自动生成七类知识卡。

---

## ✨ 它能做什么

- **一键上传**：PDF / Markdown / TXT / ZIP 都能读
- **自动生成**：Claude CLI 把素材拆成 **七类卡片**（术语 / 人名 / 反常识 / 金句 / 行动 / 技巧 / 任意）
- **纸质感书架**：胶带装饰、程序化封面、三种主题（cream / mint / ink）
- **完全本地**：数据在 `data/`，无服务器依赖

## 🚀 快速开始

### 1. 环境准备

- **Node.js ≥ 18**
- **Claude CLI**（生成卡片需要）— 装完跑一次 `claude` 完成登录
- **pdf2x.cn API Key**（仅 PDF 上传需要）— 去 [pdf2x.cn/api/apikey/page](https://pdf2x.cn/api/apikey/page) 用手机号免费领（**前 100 次免费**）

### 2. 启动

```bash
npm install
npm start
```

浏览器会自动打开 http://localhost:3013

### 3. 第一次用 PDF

1. 点右上角 🔑 打开 API Key 弹窗
2. 按引导去 pdf2x.cn 领 Key，粘贴回来保存
3. 点右上角「＋ 上传一本书」，选个 PDF
4. 等 30 秒~3 分钟（PDF 越大越久）

---

## 📦 四种上传路径

| 类型 | 处理流程 | 耗时 |
|------|---------|------|
| **PDF** | pdf2x.cn 转 Markdown → Claude 生成卡片 | 30s ~ 3min |
| **Markdown / TXT** | 直接扔给 Claude 生成卡片 | 1 ~ 3min |
| **ZIP（素材）** | 解压取 `.md/.txt` → Claude 生成卡片 | 1 ~ 3min |
| **ZIP（成品）** | 含 `book.json + cards.json`，直接落盘 | 秒级 |

### 成品 ZIP 格式

```
book.zip
├─ book.json          # { title, author, subtitle, description, tapeColor, accentColor }
├─ cards.json         # 卡片数组
└─ cover.png          # 可选封面
```

`cards.json` 单张卡：

```json
{
  "id": "c1",
  "type": "term",
  "title": "心流 Flow",
  "fields": {
    "首创者": "Mihaly Csikszentmihalyi",
    "诞生时间": "1975",
    "原始定义": "..."
  },
  "source": "《Beyond Boredom and Anxiety》",
  "tags": ["心理学"]
}
```

`type` 取值：`term` / `people` / `counter` / `quote` / `action` / `tech` / `wild`

---

## ⚙️ 环境变量

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `PORT` | `3013` | 监听端口 |
| `CARD_DATA_DIR` | `./data` | 数据目录（书架、卡片、源材料） |
| `CLAUDE_CLI` | 自动探测 | Claude CLI 可执行文件路径（覆盖自动探测） |
| `PDF2X_ENDPOINT` | `https://insightdoc.memect.cn` | pdf2x.cn API 地址 |
| `PDF2X_API_KEY` | 无 | （可选）服务端默认 Key；前端也可通过 🔑 弹窗设置 |
| `NO_AUTO_OPEN` | 无 | 设为任意值则不自动开浏览器 |

---

## 🗂 数据布局

```
data/
├─ books.json                     # 书籍索引（列表页用）
└─ books/
   └─ <id>/
      ├─ book.json                # 完整元数据
      ├─ cards.json               # 卡片数组
      ├─ cover.png                # 可选封面
      └─ source.txt               # 保留的原始素材（供后续扩展）
```

---

## 🧠 API

| Method | Path | 说明 |
|--------|------|------|
| GET | `/api/books` | 书架列表 |
| GET | `/api/books/:id` | 单本书元数据 |
| GET | `/api/books/:id/cards` | 单本书全部卡片 |
| GET | `/api/books/:id/cover` | 封面图 |
| DELETE | `/api/books/:id` | 删除一本书 |
| POST | `/api/books/upload` | ZIP 上传（`multipart/form-data`, 字段 `zipFile`） |
| POST | `/api/books/upload-text` | Markdown/TXT 上传（字段 `textFile`） |
| POST | `/api/books/upload-pdf` | PDF 上传（字段 `pdfFile`，Header `X-Pdf2x-Key: sk-...`） |
| GET | `/api/books/jobs/:id` | 生成任务进度轮询 |
| GET | `/api/cc/status` | Claude 忙闲状态 |

---

## 🔒 关于 API Key 的隐私

- pdf2x.cn 的 Key 只保存在**浏览器 localStorage**（`cs.pdf2xKey`），不写到服务器
- 每次 PDF 上传时通过 `X-Pdf2x-Key` 请求头临时发给后端，后端转发后不存储
- 你也可以用环境变量 `PDF2X_API_KEY`（适合单人使用，免得每次打开浏览器要重填）

---

## 📜 License

MIT
