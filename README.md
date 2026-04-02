# OpenCreator Workflow API Skill

> 让你的 OpenClaw agent 能调用 OpenCreator 的任意 AI Workflow。

## 这是什么？

一个 OpenClaw Agent Skill，封装了 OpenCreator Workflow API 的完整调用流程。
你的 agent 读完 SKILL.md 就知道怎么：查参数 → 跑 workflow → 轮询状态 → 拿结果。

## 快速开始

### 1. 安装

```bash
cp -r opencreator-workflow-api/ ~/.openclaw/workspace/.agent/skills/
pip install requests
```

### 2. 配置

在 `TOOLS.md` 中添加：

```markdown
### OpenCreator
- OPENCREATOR_API_KEY: sk_xxx
- MY_WORKFLOW_ID: <你的 workflow id>
```

API Key 获取：联系 OpenCreator 团队 或 平台 Settings → API Keys
Workflow ID 获取：OpenCreator 平台 → 打开 workflow → Share → 复制 ID

### 3. 使用

跟你的 agent 说：
- "用 OpenCreator 帮我生成一张图"
- "跑一下生文 workflow，输入是……"
- "帮我查一下这个 workflow 需要哪些参数"

## 文件结构

```
opencreator-workflow-api/
├── SKILL.md                          # Skill 主文件（完整 API 文档 + 调用指南）
├── README.md                         # 你正在看的这个
└── scripts/
    └── opencreator_workflow.py       # Python helper（封装所有 API 调用）
```

## API 文档

完整 API 文档见：https://docs-api-workflow.opencreator.io/

## License

内部使用，随便传。
