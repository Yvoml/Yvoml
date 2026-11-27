# 👋 Hi, I'm Yvoml

欢迎来到我的 GitHub 主页！

## 🎮 当前项目：电子斗蛐蛐 · 五子棋竞技场

[![CI](https://github.com/Yvoml/douququ-gomoku/actions/workflows/ci.yml/badge.svg)](https://github.com/Yvoml/douququ-gomoku/actions/workflows/ci.yml)
[![Tests](https://img.shields.io/badge/tests-37%20passed-3fb950)](https://github.com/Yvoml/douququ-gomoku)

一个带 **AI Agent** 的五子棋 Web 应用：人机对战、AI 互搏（斗蛐蛐）、智能复盘缺点分析、棋谱导出、用户系统与大模型接入。

- 📦 源码：[Yvoml/douququ-gomoku](https://github.com/Yvoml/douququ-gomoku)
- 🌸 在线试玩：[打开 Demo](https://aad4063d67ad55d33.app.workbuddy.host/?sharecode=HITHMXNM5K)（整条链接复制，勿删 sharecode）
- 🛠 技术栈：Flask + SQLite + 原生 JavaScript/Canvas，GitHub Actions CI + Docker
- 📊 30 次迭代提交 · 3 个版本标签（v0.1.0 / v0.1.1 / v1.0.0）· 37 项测试全过

### 功能亮点

| 功能 | 说明 |
| --- | --- |
| 人机 / AI 互搏 | 三档难度，大师档带置换表 + 迭代加深 + VCF 连续杀棋搜索 |
| AI 教练复盘 | 逐步回放评估、失误分级、漏防胜点、错失机会；可接入任意 OpenAI 兼容大模型 |
| 棋谱导出 | SGF / JSON / TXT 三种格式 |
| 用户系统 | 注册登录、对局归属、SQLite 持久化 |
| 系统控制台 | 实时数据库统计、架构图、REST API 文档 |

> 打开 Demo 后点「系统控制台」页签，可以直接看到从 SQLite 实时查询出来的对局/用户/复盘统计数据。

---

*This repo was created to introduce my projects on GitHub profile.*
