# /init-project — Claude Code 项目脚手架命令

一个 [Claude Code](https://claude.com/claude-code) 自定义斜杠命令：**一句话描述项目，一键生成完整的 AI 协作开发环境**。

不只是生成一个 `CLAUDE.md`，而是把"项目从 0 到交付（build phase）"和"项目长期不烂（maintain phase）"两套治理基建一次铺好。

## 它生成什么

```
项目/
├── CLAUDE.md                 # 项目章程（≤100 行，治理硬约束 + 检查流程 + Git 规则）
├── CLAUDE_MAP.md             # 项目地图（结构 / 入口 / 跳转表）
├── PROJECT_STATUS.md         # 健康仪表盘（指标 / 待删区 / 章程违章）
├── PROJECT_LOG.md            # 流水账（append-only，每次会话追加）
├── .claude/
│   └── settings.json         # 项目级 hook（新建文件警告 / 文档过期提醒 / 会话收尾）
├── docs/
│   └── governance.md         # 治理文档（代码改动后 4 步流程 + 三层验收）
├── references/               # 已验证参考实现层
├── reviews/                  # 复核记录
├── src/  tests/  logs/  output/
```

## 核心理念

- **build phase / maintain phase 分离**：90% 的项目时间在维护，光有初始化不够，得有长期治理基建。
- **治理硬约束**：改任何文件前先读 `docs/governance.md`，无视即违章。
- **三层验收（不重叠）**：① 自动化测试 ② 代码审查 ③ **实际运行验证产物本身**——测试过 ≠ 跑通 ≠ 产物正确。
- **规则 vs 事实分离**：`CLAUDE.md` 写不变的规则，`PROJECT_STATUS.md` 写会变的状态，两者不混写。

## 安装

把命令文件放进 Claude Code 的命令目录：

```bash
cp commands/init-project.md ~/.claude/commands/init-project.md
```

（项目级安装则放到 `<你的项目>/.claude/commands/`）

## 用法

在 Claude Code 里：

```
/init-project 数据合并工具 Python pandas
/init-project 图像处理自动化 Python Pillow OpenAI
/init-project                    # 不带参数则交互式询问
```

生成后建议的工作流：

```
/init-project → /spec → /spec-plan → /plan → /tdd → 写代码 → /verify → /learn
```

## 说明

- 命令本体是一个纯 Markdown 文件，无任何依赖。
- `docs/governance.md` 派生到你的项目后归项目自管，本命令的后续更新不会自动覆盖。
- 文中的 `聚水潭 / 电商生图 / 经营报表` 等只是举例，替换成你自己的项目即可。

## License

MIT
