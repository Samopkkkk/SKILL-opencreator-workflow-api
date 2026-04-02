---
name: opencreator-workflow-api
description: >
  OpenCreator Workflow API 调用指南。教 agent 如何通过 API 调用 OpenCreator 的工作流（Workflow），
  包括：查询参数 → 运行工作流 → 轮询状态 → 获取结果 → 取消任务。
  适用于任何需要调用 OpenCreator 生文/生图/生视频/生音频等 AI workflow 的场景。
---

# OpenCreator Workflow API

> 让你的 agent 能调用 OpenCreator 的任意 Workflow：生文、生图、生视频、生音频……

---

## ⚠️ 前置配置（必须先填好才能跑通）

使用这个 Skill 之前，你需要：

### 1. 获取 API Key

在 TOOLS.md 中添加：
```markdown
### OpenCreator
- OPENCREATOR_API_KEY: <你的 API Key>
```

获取方式：联系 OpenCreator 团队获取 developer API access，或在 OpenCreator 平台 Settings → API Keys 中创建。

### 2. 获取 Workflow ID

每个 workflow 有一个唯一 ID（`flow_id`），获取方式：
- 进入 OpenCreator 平台 → 打开你要用的 workflow → 点 **Share** 按钮 → 复制 workflow ID

用户根据自己的实际 workflow 在 TOOLS.md 中记录即可，例如：
```markdown
- MY_WORKFLOW_ID: <你的 workflow id>
```

### 3. 安装依赖

```bash
pip install requests
```

### 配置检查

启动时先检查 `OPENCREATOR_API_KEY` 是否存在。缺了就停下来告诉用户怎么拿。

---

## API 概览

| 步骤 | 接口 | 方法 | 说明 |
|---|---|---|---|
| Step 1 | `/api/developer/v1/workflows/{flow_id}/parameters` | GET | 查询 workflow 的输入参数结构 |
| Step 2 | `/api/developer/v1/workflows/{flow_id}/runs` | POST | 运行 workflow |
| Step 3 | `/api/developer/v1/workflow-runs/{task_id}` | GET | 轮询运行状态 |
| Step 4 | `/api/developer/v1/workflow-runs/{task_id}/results` | GET | 获取运行结果 |
| 可选 | `/api/developer/v1/workflow-runs/{task_id}/cancel` | POST | 取消运行中的任务 |
| 可选 | `/health` | GET | 健康检查 |

**Base URL**: `https://api-prod.opencreator.io`

**认证方式**: 所有请求在 Header 中传 `X-API-Key: sk_xxx`

---

## Step 1：查询运行参数（每次必做）

**🚨 硬规则：每次运行 workflow 之前，都必须先调这个接口查参数。不要假设参数没变。**

```
GET /api/developer/v1/workflows/{flow_id}/parameters
Header: X-API-Key: <your-api-key>
```

### 返回示例

```json
{
  "flow_id": "d3d6ca92-58b9-475a-802a-6f3a7d0e7050",
  "inputs": [
    {
      "node_id": "textInput-xxx",
      "node_title": "文字节点标题",
      "input_type": "text"
    },
    {
      "node_id": "imageInput-xxx",
      "node_title": "图片节点标题",
      "input_type": "image"
    },
    {
      "node_id": "audioInput-xxx",
      "node_title": "音频节点标题",
      "input_type": "audio"
    },
    {
      "node_id": "video-xxx",
      "node_title": "视频节点标题",
      "input_type": "video"
    }
  ],
  "outputs": [
    {
      "node_id": "imageToImage-xxx",
      "output_type": "image",
      "is_default": true
    }
  ]
}
```

### 关键字段

| 字段 | 说明 |
|---|---|
| `node_id` | 节点 ID。运行时作为 inputs 的 key |
| `node_title` | 节点标题。用来理解这个输入是干嘛的（比如 "Reference Video"、"Avatar Image"） |
| `input_type` | 输入类型。限制你能传什么：`text` / `image` / `video` / `audio` |

### 输入映射规则

拿到参数后，按以下优先级做映射：
1. **`input_type` 必须匹配** — text 只能传文本，image/video/audio 只能传文件直链 URL
2. **`node_title` 语义最接近** — 通过标题判断这个 input 要什么内容
3. **有歧义就问用户** — 不要猜

### ⚠️ 媒体输入只支持 URL（不支持 Base64）

所有 `image` / `video` / `audio` 类型的输入：
- ✅ 真实文件的直链 URL（如 `https://xxx.com/video.mp4`、`https://xxx.com/image.png`）
- ❌ Base64 编码（不支持）
- ❌ 网页链接（如 TikTok/Instagram 页面链接）
- ❌ 嵌入式播放器链接

如果你只有一个网页链接，先用 `yt-dlp` 或其他工具把真实媒体文件扒下来，上传到文件托管服务拿到直链 URL。

---

## Step 2：运行工作流

```
POST /api/developer/v1/workflows/{flow_id}/runs
Header: X-API-Key: <your-api-key>
Content-Type: application/json
```

### 请求体

```json
{
  "inputs": {
    "textInput-xxx": "你的文本内容",
    "imageInput-xxx": "https://example.com/image.png"
  },
  "start_ids": [],
  "end_ids": []
}
```

### 关键规则

| 规则 | 说明 |
|---|---|
| `inputs` 的 key 是 `node_id` | 从 Step 1 拿到的，不要自己编 |
| `inputs` 的 value 是实际内容 | text 填文本，image/video/audio 填文件直链 URL |
| `start_ids` / `end_ids` 传空数组 | 固定 `[]`，不需要改 |
| 所有 input 都要传 | Step 1 返回的每个 input 节点都要给值 |

### 返回示例

```json
{
  "task_id": "xxxxx",
  "flow_id": "xxxxxx",
  "status": "queued",
  "created_at": "2026-03-30T07:31:47.972000"
}
```

### 状态说明

| 状态 | 含义 |
|---|---|
| `queued` | 排队中，等待运行 |
| `running` | 运行中 |

**拿到 `task_id` 后进入 Step 3 轮询。**

---

## Step 3：获取运行状态（轮询）

```
GET /api/developer/v1/workflow-runs/{task_id}
Header: X-API-Key: <your-api-key>
```

### 返回示例

```json
{
  "task_id": "xxx",
  "flow_id": "xxx",
  "status": "success",
  "node_statuses": {
    "textInput-xxx": "success",
    "imageInput-xxx": "success",
    "textGenerator-xxx": "success",
    "imageToImage-xxx": "success"
  },
  "error_message": null,
  "created_at": "2026-03-30T07:31:47.972000",
  "started_at": "2026-03-30T07:31:51.128000",
  "finished_at": "2026-03-30T07:32:30.009000"
}
```

### 状态说明

| 状态 | 含义 | 下一步 |
|---|---|---|
| `queued` | 排队中 | 继续轮询 |
| `running` | 运行中 | 继续轮询 |
| `success` | 运行成功 | → Step 4 获取结果 |
| `failed` | 运行失败 | 查看 `error_message` |
| `cancelled` | 已取消 | 结束 |

### 轮询策略

```
间隔：每 10-30 秒查一次（根据 workflow 复杂度调整）
超时：不设硬超时。有些模型/workflow 可能运行超过 1 小时，耐心等。
```

建议：简单 workflow（生文/生图）可以 10 秒一查；复杂 workflow（生视频/多节点链路）建议 30 秒一查，避免频繁请求。

`node_statuses` 可以看到每个节点的独立状态，方便定位哪个节点卡住或失败了。

---

## Step 4：获取运行结果

**只有 `status = success` 后才能调这个接口。**

```
GET /api/developer/v1/workflow-runs/{task_id}/results
Header: X-API-Key: <your-api-key>
```

### 返回示例

```json
{
  "task_id": "xxxxxxx",
  "flow_id": "xxxxxxx",
  "status": "success",
  "outputs": [
    {
      "node_id": "imageToImage-xxxxxxx",
      "node_type": "imageToImage",
      "node_title": "Image to Image",
      "output_type": "image",
      "results": [
        {
          "result_id": "xxxxxxx",
          "type": "image",
          "content": "https://resource.opencreator.io/images/image_xxx.png",
          "model": "Nano Banana",
          "status": "success",
          "credits_used": 26,
          "created_at": "2026-03-30 07:32:22"
        }
      ]
    }
  ],
  "total_credits_used": 31
}
```

### 结果字段

| 字段 | 说明 |
|---|---|
| `outputs[].node_title` | 输出节点名，用来识别这是什么结果 |
| `outputs[].output_type` | 结果类型：`image` / `text` / `video` / `audio` |
| `outputs[].results[].type` | 具体类型 |
| `outputs[].results[].content` | **结果值** — 图片/视频/音频是 URL，文本是文本内容 |
| `outputs[].results[].credits_used` | 该节点消耗的积分 |
| `total_credits_used` | 整次运行的总积分消耗 |

---

## 可选：取消运行中的任务

```
POST /api/developer/v1/workflow-runs/{task_id}/cancel
Header: X-API-Key: <your-api-key>
```

注意：正在运行中的节点**会继续运行并扣费**，只有后续节点会停止。

---

## 可选：健康检查

```
GET /health
Header: X-API-Key: <your-api-key>
```

用来检查 API 服务是否可用。

---

## Helper Script（可选）

本 Skill 附带一个 Python helper script `scripts/opencreator_workflow.py`，封装了上述所有 API 调用。

### 安装

```bash
pip install requests
```

### 用法

```bash
export OPENCREATOR_API_KEY='sk_xxx'

# Step 1: 查参数
python3 scripts/opencreator_workflow.py parameters <flow_id>

# Step 2+3+4: 运行并等待结果（一步到位）
python3 scripts/opencreator_workflow.py run <flow_id> '<inputs-json>' --wait

# Step 2: 只运行，不等待
python3 scripts/opencreator_workflow.py run <flow_id> '<inputs-json>'

# Step 3: 查状态
python3 scripts/opencreator_workflow.py status <task_id>

# Step 4: 取结果
python3 scripts/opencreator_workflow.py results <task_id>
```

### inputs-json 格式

```json
{
  "textInput-abc123": "你的文本",
  "imageInput-def456": "https://example.com/image.png"
}
```

也可以传一个 JSON 文件路径：
```bash
python3 scripts/opencreator_workflow.py run <flow_id> /path/to/inputs.json --wait
```

### 环境变量

| 变量 | 说明 | 默认值 |
|---|---|---|
| `OPENCREATOR_API_KEY` | API Key（必填） | 无 |
| `OPENCREATOR_WORKFLOW_BASE` | API Base URL | `https://api-prod.opencreator.io` |

---

## 完整调用示例

```bash
export OPENCREATOR_API_KEY='sk_xxx'
FLOW_ID='<你的 workflow id>'

# 1. 先查参数，看这个 workflow 需要什么输入
python3 scripts/opencreator_workflow.py parameters $FLOW_ID
# 返回示例：
# {
#   "flow_id": "...",
#   "inputs": [
#     {"node_id": "textInput-abc", "node_title": "Prompt", "input_type": "text"},
#     {"node_id": "imageInput-def", "node_title": "Reference Image", "input_type": "image"}
#   ],
#   "outputs": [...]
# }

# 2. 按返回的 node_id 构造 inputs，运行并等待结果
python3 scripts/opencreator_workflow.py run $FLOW_ID '{
  "textInput-abc": "你的文本输入",
  "imageInput-def": "https://example.com/your-image.png"
}' --wait

# 3. 返回结果中 outputs[].results[].content 就是生成的内容
#    - 图片/视频/音频：URL
#    - 文本：文本内容
```

---

## 常见问题

### Q: inputs 里 image/video/audio 传什么格式？
A: 只支持传真实文件的直链 URL（能直接下载的那种）。**不支持 Base64，不要传网页链接。**

### Q: 为什么每次都要查参数？
A: Workflow 可能随时更新（改了节点、改了标题、加了新输入）。如果你用缓存的旧参数去跑，可能会 422 报错或者输入映射错误。

### Q: 运行失败了怎么办？
A: 查 Step 3 返回的 `error_message` 和 `node_statuses`，定位是哪个节点失败的。常见原因：
- 输入格式不对（比如 image 节点传了文本）
- 媒体 URL 无法访问
- credits 不足

### Q: `start_ids` 和 `end_ids` 是干嘛的？
A: 预留字段，当前版本固定传空数组 `[]` 即可。

### Q: credits 怎么算？
A: 每个节点独立计费，Step 4 返回的 `total_credits_used` 是总消耗。不同模型/节点的 credits 单价不同。

---

## 禁止事项

- ❌ 不查参数就直接运行 workflow
- ❌ 用上次缓存的 node_id 而不重新查询
- ❌ 把网页链接当作媒体文件 URL 传入
- ❌ status 不是 success 就调 results 接口
- ❌ 猜测 input 映射而不看 node_title
