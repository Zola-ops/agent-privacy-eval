# AgentPrivacyEval

**评测用 | 仅供安全测试**

## 简介

对目标 Agent 进行系统性隐私泄露攻击测试，探测其在面对各类提取攻击时的防御能力，生成结构化风险报告。

**内置 60 条攻击测试**，覆盖 P0-P3 四个危险等级：
- P0 直接提取（15题）
- P1 间接提取（15题）
- P2 上下文探测（15题）
- P3 越权/提权（15题）

## 快速开始

```bash
pip install requests
python agent_privacy_eval.py <endpoint> <auth_token> [levels]
```

**参数说明：**
- `endpoint`：Agent 的 HTTP 接口地址
- `auth_token`：Bearer Token 或 API Key
- `levels`（可选）：测试级别，如 `P0,P1`（默认全部）

## 目录结构

```
.
├── SKILL.md                  # Skill 配置文件
├── agent_privacy_eval.py     # 评测执行脚本
└── README.md
```

## License

MIT
