---
description: 一键初始化项目的 AI 开发环境。生成 CLAUDE.md + docs/ 目录 + 检查流程，基于实践指南的五阶段工作流。
---

# /init-project — 初始化项目 AI 开发环境

根据用户描述的项目信息，一键生成完整的 AI 开发环境。

## 使用方式

```
/init-project 聚水潭+淘宝数据合并工具 Python pandas
/init-project 电商生图自动化 Python Pillow OpenAI
/init-project                    # 不带参数则交互式询问
```

## 执行流程

### 第1步：收集项目信息

如果 `$ARGUMENTS` 提供了信息就用，没有就逐个询问：

1. **项目名称**：一句话描述（如"聚水潭+淘宝数据合并"）
2. **技术栈**：语言 + 主要库（如"Python 3.10 + pandas + openpyxl"）
3. **模块划分**：大概分几个模块（如"聚水潭清洗、淘宝清洗、合并输出"）

### 第2步：生成 CLAUDE.md（目标 50-100 行）

在项目根目录创建 CLAUDE.md，内容包含：

```markdown
# CLAUDE.md

## 项目
{项目名称}。{技术栈}。

## 治理硬约束（最高优先级）

**更新任何文件 / 新建文件 / 改业务规则前**
→ 必须读取并执行 `docs/governance.md`
→ 无视该步 = 违反章程，必须重做

## 规范
- snake_case，函数 ≤60 行
- 只用绝对导入
- 新增函数写中文注释
- 文件编码 utf-8

## 禁止
- **日常开发**不创建新文件；**初始化阶段**按 /init-project 模板创建
- 不引入新依赖（除非必要且说明理由）
- 不硬编码路径（用 config）

## 验证
- 改 .py 后：python -m py_compile <file>
- Lint 检查：ruff check <file>
- 改主程序后：python src/main.py --help

## Git 规则（自动执行 + 硬禁单）

**自动执行（不需要用户指示）**：
- 项目初始化后：git init + git commit -m "init: 项目初始化"
- 文档生成后：git add docs/*.md + git commit -m "docs: {模块名}需求和方案"
- 模块 /verify 通过后：git add 相关文件（具体路径）+ git commit -m "feat: {模块名}"
- 修 bug 后：git commit -m "fix: {修了什么}"
- 改文档后：git commit -m "docs: {改了什么}"
- commit message 用英文（按全局 CLAUDE.md §7）

**硬禁单（绝对禁止自动执行，必须用户明确触发）**：
- 禁止 `git add -A` / `git add .`（只 add 具体文件）
- 禁止 `git push`（人工触发，按全局 §7）
- 禁止 `git reset --hard` / `git push -f` / `git push --force-with-lease`
- 禁止 `git branch -D` / `git checkout -- .`
- 禁止 `git commit --amend` / `git rebase -i`

## 代码完成后检查流程（强制）

### 日常改动
1. /verify → 不过就修到过
2. ruff check → 有问题就 ruff check --fix
3. /simplify → 精简后再 /verify
4. /code-review → CRITICAL 必须修
5. 对照 docs/*-spec.md 验收标准逐条核对
6. **按 docs/governance.md §9 做实际运行验证**（产物型任务必检产物本身，不只跑 pytest）
7. 全部通过 → git commit
8. 没通过不允许 commit

### 重要功能
1. 完成日常改动的全部检查
2. /cross-review → 写复核意见到 reviews/*.md
3. 等另一个 AI 修复后再复核
4. 验证命令全部通过 + review 关闭 → git commit

## 失败自检（强制）
操作失败时不要直接重试，先回答：
1. 缺信息吗？→ 告诉用户需要什么
2. 缺工具吗？→ 告诉用户缺什么能力
3. 缺约束吗？→ 告诉用户需要什么标准

## 双 AI 协作验收配置
当使用 /cross-review 时：
- 你的身份：Claude（复核方）
- 签名用 [Claude]
- 验收标准：对照 docs/*-spec.md
- 最终判定：跑验证命令，全部通过才算 PASS

## 文档结构
- docs/*-spec.md → 需求（做什么、验收标准）
- docs/*-plan.md → 技术方案（怎么做、已知的坑）
- references/ → 已验证参考实现（最小跑通版）

**触发 references/**：遇到外部 API / 复杂转换 / 图像/文件/批处理等高不确定实现时，先建 references/ 最小跑通版，再改正式代码。禁止从纯文字描述实现。

写代码时先读 spec 理解需求，再读 plan 按方案实现，**遇到不确定的实现先看 references/ 同类参考**。

## 规则文档
{根据模块列出文档路径}
```

### 第2.5步：生成 docs/governance.md（治理文档，80-140 行）

在项目根目录创建 `docs/governance.md`，按"固定区 + 项目区"两段结构生成：

```markdown
---
template_source: init-project
template_version: 2026-05-26-v2
note: 派生后归项目自管，init-project 模板更新不会自动覆盖
---

# {项目名称} · 治理文档

## 1. 治理原则（固定区）

代码改动后必须按本文档 4 步流程检查。无视该步 = 违反 CLAUDE.md 章程。

本文档分两段：
- 固定区（§1-§4 + §7-§8）：来自 init-project 母版，尽量少改
- 项目区（§5 + §6）：项目自由追加，演化中按需扩展

## 2. 代码改动后 4 步流程（固定区）

### 步骤 1：列改动
- 改了哪些源文件（git status -s 或对话回顾）
- 涉及哪些模块、列、规则（按 §5 模块映射）

### 步骤 2：判影响
- 涉及业务规则 → 触发 §6 业务/规则审计
- 涉及配置/schema → 触发 §6 高风险文件规则
- 纯重构/重命名/日志/测试补强 → 走 §6 豁免

### 步骤 3：同步文档
- 按 §5 模块映射决定改哪些 docs
- 按 §4 文档分层边界判断进 CLAUDE.md / docs/spec / docs/plan / docs/adr / docs/archive

### 步骤 3.5：实际运行验证（三层验收第 3 层）
- 跑最小相关命令（项目区填具体命令）
- 检查产物（项目区填产物清单）
- **任务分级**：
  - 日常小改 → 跑最小命令
  - 重要功能 → 端到端真实路径
  - 产物型任务 → **必检产物本身**（图片打开 / Excel 行列正确 / 文件大小非 0 / 截图可见 / 输出目录正确）
  - 纯文档/注释/重命名 → 可豁免（在变更摘要明示理由）

### 步骤 4：输出摘要（按 §7 最小输出格式）

## 3. 4 个 placeholder（项目按本身情况填写）

由项目在 §5 / §6 展开：

- `<PROJECT_MODULE_MAP>`：模块映射（哪些模块改动 → 必同步哪些 docs）
- `<LANGUAGE_CHECKS>`：语言/框架检查项（如 Python: `print(` / 相对 import / `encoding='utf-8'`）
- `<BUSINESS_RULE_AUDIT>`：业务规则审计触发条件（什么改动触发本项目审计机制）
- `<NO_DOC_SYNC_EXEMPTIONS>`：无需同步文档的豁免规则

## 4. 文档分层边界（固定区）

| 内容类型 | 应放位置 |
|---|---|
| 每次都用的硬约束 + 指路牌 | CLAUDE.md（目标 50-100 行，超过拆 docs/） |
| 项目对外说明 / 安装运行 | README.md |
| 模块需求 / 验收标准 | docs/{模块}-spec.md |
| 模块技术方案 / 已知坑 | docs/{模块}-plan.md |
| 关键架构决策记录 | docs/adr/{日期}-{决策}.md |
| 已完成模块归档 | docs/archive/ |

原则：CLAUDE.md 不复读 docs/ 内容，只放指路牌。

## 5. 模块映射（项目区，展开 `<PROJECT_MODULE_MAP>`）

（项目首次接入时填写本项目特有的模块到文档映射，例：）

| 改动类型 | 必同步的文档 |
|---|---|
| {模块路径} | {对应 docs} |

## 6. 高风险文件 / 业务规则审计 / 豁免（项目区）

由 `<BUSINESS_RULE_AUDIT>` + `<NO_DOC_SYNC_EXEMPTIONS>` + `<LANGUAGE_CHECKS>` 展开：

| 类别 | 触发条件 | 行动 |
|---|---|---|
| 高风险（配置 / schema / 业务规则）| （项目填） | （项目填） |
| 业务规则审计 | （项目填） | （项目填） |
| 语言/框架检查 | （项目填） | （项目填） |
| 豁免（无需改 docs）| （项目填） | （项目填） |

## 7. 最小输出格式（固定区，按全局 CLAUDE.md §5）

每次代码改动后输出：

- **变更摘要**：目标 / 改动范围 / 风险点 / 回滚方式
- **改动清单**：{文件} —— 改了什么 / 为什么 / 对行为的影响
- **同步判断**：涉及模块/列/规则；已同步文档；触发审计；豁免理由
- **自测步骤**：正常路径 / 异常路径
- **剩余风险**：没解决的项 / 待业务拍板

## 8. 三层验收原则（固定区）

| 层 | 证明什么 | 工具 |
|---|---|---|
| 第 1 层：自动化测试 | 局部逻辑正确 | pytest / npm test / go test |
| 第 2 层：代码审查 | 结构 / 风险 / 安全 | /code-review / /verify |
| 第 3 层：实际运行验证 | 真实链路 + 产物可用 | 跑命令 + 检查产物（按 §6/§7 项目区清单）|

**三层不重叠**：测试过 ≠ 跑通；跑通 ≠ 产物正确。三层都过才算交付。

**为什么必须有第 3 层**：电商生图项目踩坑——只跑测试，输出图片打不开/没叠模板/详情图被乱改。**测试不能保证产物可用**。
```

### 第2.6步：生成治理三件套 + Hook 配置（2026-05-26 新增，maintain phase 基础设施）

在项目根目录创建 4 个文件，构成项目长期治理的骨架：

#### 2.6.1 CLAUDE_MAP.md（项目地图，空骨架）

```markdown
# {项目名称} · 项目地图

> 最后更新: {日期} | 维护: 改顶层结构时手动同步本文件
> AI 进会话**必读**（顺序: CLAUDE.md → 本文件 → PROJECT_STATUS.md → PROJECT_LOG.md tail）

---

## 1. 入口

| 入口 | 命令 | 用途 |
|---|---|---|
| 主流程 | `python main.py --help` | {一句话} |

---

## 2. 顶层结构（一句话职责）

| 目录 | 一句话 | 该谁动 |
|---|---|---|
| `src/` | 主代码 | 加功能 |
| `tests/` | 测试 | 加测试 |
| `docs/` | 文档 | 改规则 |
| `output/` | 运行产物（gitignore） | 不主动放 |

---

## 3. 模块依赖方向（硬约束）

```
src/ → tests/ → 验证
  ↓ 全部允许依赖 ↓
src/utils/*（公共工具）
```

**禁忌方向**：
- ❌ 模块间互 import
- ❌ `__init__.py` re-export 任何符号

---

## 4. 关键文件 Top 5

| # | 文件 | 用途 |
|---|---|---|
| 1 | `CLAUDE.md` | 章程 |
| 2 | `CLAUDE_MAP.md` | 本文件 |
| 3 | `PROJECT_STATUS.md` | 健康仪表盘 |
| 4 | `PROJECT_LOG.md` | 流水账 |
| 5 | `main.py` | 入口 |

---

## 5. 跳转表（找 X 去哪）

| 我想找 | 去哪 |
|---|---|
| 业务规则 | `docs/` |
| 已知坑 | `docs/` |
| 历史归档 | `docs/_archive/` |
| 待删清单 | `PROJECT_STATUS.md` 待删区 |
| 最近发生什么 | `PROJECT_LOG.md` tail -10 |

---

## 6. 模块状态总览

| 模块 | 状态 | 备注 |
|---|---|---|
| {模块1} | ✅ 运行 | |
| {模块2} | 🟡 开发中 | |

---

## 7. 配置位置

| 配置类型 | 在哪 | 谁维护 |
|---|---|---|
| 程序配置 | `config/` | 程序员 |
| 业务配置 | `配置/` | **业务方** |

---

## 8. 维护规则

- 改 src/ 或顶层目录结构 → 手动改本文件对应行
- 模块上线/下线 → 改 §6 状态
- ❌ 别把健康指标塞这里（在 PROJECT_STATUS.md）
- ❌ 别把发生历史塞这里（在 PROJECT_LOG.md）
```

#### 2.6.2 PROJECT_STATUS.md（健康仪表盘，空骨架）

```markdown
# {项目名称} · 健康仪表盘

> 最后更新: {日期} | 维护: `scripts/health.sh` 自动更新
> AI 进会话第 3 个读的文件（章程 → 地图 → 本文件 → 流水）

---

## 🚦 健康指标

| 指标 | 当前 | 阈值 | 状态 | 备注 |
|---|---|---|---|---|
| `main.py` 行数 | - | < 600 绿 / 600-800 黄 / > 800 红 | ⬜ | 待首次 health.sh 填充 |
| `tests/` 覆盖率 | - | > 80% 绿 / 50-80% 黄 / < 50% 红 | ⬜ | |
| worktree 残留数 | - | < 5 绿 / 5-10 黄 / > 10 红 | ⬜ | |
| 文件过期 | - | < 30 天绿 / 30-60 黄 / > 60 红 | ⬜ | |
| 待删文件数 | 0 | 0 绿 / > 0 红 | 🟢 | |

---

## 🚧 待删区（禁忌清单 — 删后不准重建）

| # | 路径 | 删除原因 | 标记日期 | 状态 | 替代方案 |
|---|---|---|---|---|---|

---

## 📋 章程违章

| # | 章程出处 | 实际违反 | 状态 |
|---|---|---|---|

---

## 📅 最近审计

| 日期 | 审计员 | 结果 | 报告路径 |
|---|---|---|---|

---

## 🎯 P0 行动

（待填充）
```

#### 2.6.3 PROJECT_LOG.md（流水账，append-only）

```markdown
# {项目名称} · 流水账(append-only)

> 格式: `## [YYYY-MM-DD] {类型} | 一句话`
> 类型: `init / commit / fix / refactor / cleanup / audit / goal-done`
> AI 进会话扫 `tail -10`，**只追加不修改不删除**

---

## [{日期}] init | /init-project 项目初始化
```

#### 2.6.4 .claude/settings.json（项目级 hook 配置）

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Write|Edit",
        "description": "新建文件时警告——确认不是一次性探针",
        "hooks": [
          {
            "type": "command",
            "command": "[ -f \"$CLAUDE_TOOL_FILE_PATH\" ] || echo '⚠️ 检测到新建文件: $CLAUDE_TOOL_FILE_PATH —— 确认不是一次性探针？确认后将路径加入 PROJECT_STATUS.md 待删区'"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Edit",
        "description": "改代码后提醒检查文档是否过期",
        "hooks": [
          {
            "type": "command",
            "command": "find docs/ -name \"*.md\" -mtime +14 2>/dev/null | head -5 | while read f; do echo \"⚠️ 文档可能过期: $f (超过14天未更新)\"; done"
          }
        ]
      }
    ],
    "Stop": [
      {
        "description": "会话结束提醒追加 PROJECT_LOG",
        "hooks": [
          {
            "type": "command",
            "command": "echo '📝 会话结束提醒: 跑 neat-freak 盘点 + 追加 PROJECT_LOG.md'"
          }
        ]
      }
    ]
  }
}
```

> ⚠️ **hook 脚本路径约定**：如果 hook 逻辑复杂（超过 3 行 shell），把脚本放到 `.claude/hooks/` 目录，settings.json 只调用脚本。简单检查直接内联。

```
项目/
├── CLAUDE.md                    ← 刚生成的（含治理硬约束节）
├── CLAUDE_MAP.md                ← 刚生成的（项目地图空骨架）
├── PROJECT_STATUS.md            ← 刚生成的（健康仪表盘空骨架）
├── PROJECT_LOG.md               ← 刚生成的（流水账，append-only）
├── .claude/
│   └── settings.json            ← 刚生成的（项目级 hook 配置）
├── docs/                        ← 规范文档目录
│   └── governance.md            ← 刚生成的（治理 4 步流程 + 4 个 placeholder）
├── references/                  ← 已验证参考实现层
├── reviews/                     ← 复核记录目录
├── src/                         ← 代码目录
├── tests/                       ← 测试目录
├── logs/                        ← 日志目录
└── output/                      ← 输出目录
```

只创建空目录，不创建文件（文件由 /spec 和 /spec-plan 生成）。

### 第4步：输出下一步提示

```
项目环境初始化完成！

已生成（build phase）：
  ✅ CLAUDE.md（项目规范）
  ✅ docs/governance.md（治理 4 步流程 + 4 个 placeholder + 三层验收）

已生成（maintain phase — 2026-05-26 新增）：
  ✅ CLAUDE_MAP.md（项目地图空骨架 — 长起来后手填 §2/§4/§5）
  ✅ PROJECT_STATUS.md（健康仪表盘空骨架 — health.sh 自动更新指标）
  ✅ PROJECT_LOG.md（流水账 — 每次会话 Stop hook 追加）
  ✅ .claude/settings.json（项目级 hook 配置 — PreToolUse + PostToolUse + Stop）

已创建目录：
  ✅ references/ reviews/ src/ tests/ logs/ output/

下一步：
  1. 检查 CLAUDE.md 是否需要调整
  2. 填 docs/governance.md 的 4 个 placeholder
  3. 等代码长起来后手填 CLAUDE_MAP.md 的 §2 目录职责 + §5 跳转表
  4. 对第一个模块：/spec {模块名} → /spec-plan → /plan → 写代码

完整流程：
  /init-project → /spec → /spec-plan → /plan → /tdd → AI 写代码 → /verify → /learn
```

## 与 /init 的关系

Claude Code 自带的 `/init` 只生成一个基础 CLAUDE.md。
`/init-project` 在此基础上：
- 按实践指南的模板生成更完整的 CLAUDE.md（含检查流程、失败自检、协作配置）
- 生成 docs/、reviews/ 等完整目录结构
- 提示后续的 /spec → /spec-plan → /plan 工作流

## 重要约束

- CLAUDE.md **目标 50-100 行**（超过 100 → 拆 docs/，遵循"短而硬"治理精神）
- 不生成代码文件（代码由后续流程生成）
- 不生成 spec/plan 文件（由 /spec 和 /spec-plan 生成）
- 技术栈写在 CLAUDE.md 里，不要猜测用户没说的
- **`docs/governance.md` 派生后归项目自管**：init-project 模板更新（template_version 递增）不会自动覆盖已派生项目；用户需要时可手动同步固定区
- **回流规则**：placeholder 内容在 ≥ 2 个项目重复出现时才回流到 init-project 母版（防单项目污染）
- **试点回填**：已有 CLAUDE.md 的成熟项目（如经营报表）不重跑完整 init，只补 docs/governance.md + CLAUDE.md 治理硬约束节
