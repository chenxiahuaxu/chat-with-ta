# 💬 和TA聊天

> 先跟AI练聊天，再让AI帮你回消息。
> 不会和异性聊天？两个Skill，一个陪你练，一个帮你想。

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-Compatible-blue)]()
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Compatible-orange)]()
[![OpenClaw](https://img.shields.io/badge/OpenClaw-Compatible-purple)]()

---

## 你什么时候需要它？

逻辑一清二楚，跟异性说话舌头打结。消息打好了删、删了打，最后还是发了句"好的"。
想知道她那条"哈哈哈"到底什么意思，但问兄弟——兄弟比你更不会。
想练习聊天，但不想拿真人练手——搞砸了就是社死。

**这个套件就是给你的。两个Skill，一个沙盒：**

---

## 两个Skill，一个闭环

| | ChatMate 💬 | SocialWing 🎯 |
|---|---|---|
| **定位** | AI陪聊练习伙伴 | AI聊天军师 |
| **做什么** | 扮演一个有性格的人，和你对话练习 | 分析你和别人的聊天，给策略和回复建议 |
| **什么时候用** | "今天想找人说说话" "我想练习和女生聊天" | "她发这句什么意思？" "我怎么回比较好？" |
| **产物** | 一次自然对话 + 可选复盘报告 | 意图分析 + 策略建议 + 3条可选回复 |
| **一句话** | 先练 | 再问 |

**闭环：先用ChatMate练习聊天，再用SocialWing分析你和别人的真实对话——练完就实战，实战完再练。**

---

## 快速开始

```bash
# 安装陪聊伙伴
clawhub install chatmate

# 安装聊天军师
clawhub install socialwing
```

或手动 clone：

```bash
git clone https://github.com/your-org/chat-with-ta ~/.claude/skills/
```

---

## ChatMate：怎么用

### 触发方式
说出下面任何一句话，ChatMate就会激活：
- "陪我聊聊"
- "聊会天"
- "模拟约会聊天"
- "我想练习和女生说话"
- "今天好无聊，找个人聊天"
- "chat practice"

### 三句话初始化
```
你：陪我聊聊
ChatMate：你想让我扮演男生还是女生？
你：女生
ChatMate：性格呢？温柔治愈 / 活泼元气 / 高冷御姐 / 腹黑傲娇 / 理性知性
你：活泼元气
ChatMate：我们现在假设是什么关系？刚认识 / 暧昧中 / 恋人
你：暧昧中
ChatMate：嘿！你来啦～今天怎么想到找我聊天呀？（附带一个表情包语气）
```

### 五种性格
| 性格 | 风格 |
|---|---|
| 温柔治愈 | 轻声细语，善解人意 |
| 活泼元气 | 话多爱笑，分享日常 |
| 高冷御姐 | 话少精准，偶有锋芒 |
| 腹黑傲娇 | 嘴上嫌弃心里关心 |
| 理性知性 | 逻辑清晰，深度对话 |

### 聊完还能复盘
每次对话结束，ChatMate会问你要不要复盘——输出一份简短报告：做得好的、可以试试的、一句话建议。

---

## SocialWing：怎么用

### 触发方式
- "帮我分析这段聊天"
- "她发这句什么意思"
- "我该怎么回"
- "军师，帮我看看"
- "这段对话帮我拆一下"

### 工作流
```
输入 → 意图分析 → 策略建议 → 可选回复
```

### 分析维度
| 分析层 | 回答什么 |
|---|---|
| 🔍 意图分析 | 表面意思 + 潜台词（1-3种可能） + 情绪基调 + 关键信号 |
| 🎯 策略建议 | 2-4个行动方向，标注推荐指数、理由、风险 |
| 💬 可选回复 | 2-3条可直接发送的回复草稿，标注风格和适用场景 |

### 核心方法论
基于公开、可验证的沟通研究：
- **非暴力沟通(NVC)** — 表达感受和需求
- **STATE路径** — 高风险对话处理
- **3F倾听** — 理解对方真实意图
- **Gottman软启动** — 安全地开启困难话题

---

## 安全边界

### 两个Skill共同的红线
- ❌ 不教PUA话术、情感操纵、打压、推拉
- ❌ 不教"故意冷暴力""让对方吃醋""展示预选"等策略
- ❌ 不对用户的外貌、收入、能力做负面评价
- ❌ 不建议人肉搜索、偷看手机、跟踪、骚扰
- ❌ 不存储或上传用户的真实聊天记录到外部服务器
- ❌ 遇到自伤/暴力暗示时，转介专业帮助，不继续分析

### 什么时候会停下来问你
- 你输入的内容涉及人身安全风险时
- 你要求教PUA或操纵话术时（会拒绝并解释为什么）
- 输入信息不足，无法做出负责任的分析时

---

## 文件结构

```
chat-with-ta/
├── README.md                        # 本文件
├── LICENSE                          # MIT
├── chatmate/
│   ├── SKILL.md                     # 陪聊Skill核心
│   ├── README.md                    # ChatMate独立文档
│   ├── references/
│   │   ├── personas.md              # 5种性格详细设定
│   │   └── conversation-guide.md    # 对话引导技巧
│   └── test-prompts.json
├── socialwing/
│   ├── SKILL.md                     # 军师Skill核心
│   ├── README.md                    # SocialWing独立文档
│   ├── references/
│   │   ├── frameworks.md            # 沟通框架库
│   │   ├── signals.md               # 社交信号解读库
│   │   └── anti-patterns.md         # 禁用语术清单
│   └── test-prompts.json
└── assets/
    └── showcase/                    # demo GIF和截图（待补充）
```


## License

MIT — 随便用、随便改、随便分享。PR即邀约，Commit即告白。
