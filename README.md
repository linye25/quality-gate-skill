# Quality Gate Skill

Four-gate quality interceptor for Claude Code analysis output.

四道拦截质量门控 — 置信度阈值 + 概率完整性 + 信源可信度惩罚 + 四标准验证。

[English](#what-it-does) | [中文](#中文说明)

---

## What It Does

Every analysis is forced through four gates before it can be saved or presented:

| Gate | Rule | Block Condition |
|------|------|----------------|
| **G1: Confidence** | Score 0-100% required | Score < 50% → blocked |
| **G2: Probability** | Distributions must sum to 100% | Sum off by > 0.5% → blocked |
| **G3: Source Cap** | Source tier limits max confidence | Social media capped at 49% |
| **G4: Verification** | 4 standards rated per claim | All "unverified" → blocked |

### Source Tiers

| Tier | Type | Max Confidence |
|------|------|----------------|
| 1 | Official / Regulatory | 100% |
| 2 | Academic / Peer-reviewed | 95% |
| 3 | Professional / Industry | 85% |
| 4 | Mainstream Media | 75% |
| 5 | Trade / Niche Media | 65% |
| 6 | Social Media / Forums | **49%** |
| 7 | Anonymous / Unverifiable | 30% |
| 8 | AI-generated / Circular | 15% |

---

## 中文说明

任何分析输出在保存或呈现之前，必须通过四道拦截：

| 拦截道 | 规则 | 拦截条件 |
|--------|------|---------|
| **第一道：置信度** | 必须 0-100% 评分 | < 50% → 拦截 |
| **第二道：概率分布** | 多情景概率总和必须 = 100% | 偏差 > 0.5% → 拦截 |
| **第三道：信源上限** | 信源等级限制最高置信度 | 社交媒体封顶 49% |
| **第四道：验证标准** | 四项标准逐条评估 | 全部"待验证" → 拦截 |

### 四项验证标准

| 标准 | 问题 |
|------|------|
| 准确性 | 信息是否事实正确？ |
| 时效性 | 信息是否最新？ |
| 完整性 | 有哪些盲区？ |
| 可验证性 | 能否被独立验证？ |

### 信源分级

| 等级 | 类型 | 最高置信度 |
|------|------|-----------|
| 1 | 官方/监管 | 100% |
| 2 | 学术/同行评审 | 95% |
| 3 | 专业/行业 | 85% |
| 4 | 主流媒体 | 75% |
| 5 | 行业/垂直媒体 | 65% |
| 6 | 社交媒体/论坛 | **49%** |
| 7 | 匿名/不可验证 | 30% |
| 8 | AI生成/循环引用 | 15% |

---

## Install 安装

This repo contains two skill files 本仓库包含两个 skill 文件：

| File 文件 | Language 语言 | Skill Name |
|-----------|--------------|------------|
| `SKILL.md` | English | `quality-gate` |
| `SKILL.zh-CN.md` | 中文 | `quality-gate-zh` |

Choose one or install both. 选一个装，或者两个都装。

### Option 1: Clone & copy

```bash
cd your-project
git clone https://github.com/linye25/quality-gate-skill.git
mkdir -p .claude/skills/quality-gate

# English version 英文版
cp quality-gate-skill/SKILL.md .claude/skills/quality-gate/SKILL.md

# Or Chinese version 或中文版
cp quality-gate-skill/SKILL.zh-CN.md .claude/skills/quality-gate/SKILL.md
```

### Option 2: Install both 双语同时安装

```bash
cd your-project
git clone https://github.com/linye25/quality-gate-skill.git
mkdir -p .claude/skills/quality-gate .claude/skills/quality-gate-zh
cp quality-gate-skill/SKILL.md .claude/skills/quality-gate/SKILL.md
cp quality-gate-skill/SKILL.zh-CN.md .claude/skills/quality-gate-zh/SKILL.md
```

### Option 3: One-liner via curl

```bash
# English 英文版
curl -sL https://raw.githubusercontent.com/linye25/quality-gate-skill/main/SKILL.md -o .claude/skills/quality-gate/SKILL.md

# Chinese 中文版
curl -sL https://raw.githubusercontent.com/linye25/quality-gate-skill/main/SKILL.zh-CN.md -o .claude/skills/quality-gate/SKILL.md

# Or global 或全局安装
curl -sL https://raw.githubusercontent.com/linye25/quality-gate-skill/main/SKILL.md -o ~/.claude/skills/quality-gate/SKILL.md
```

## Usage 使用

The skill activates automatically for analysis, research, and fact-checking tasks.

分析、调研、事实核查任务自动激活。也可显式调用：

```
/quality-gate          — English 英文版
/quality-gate-zh       — 中文版

quality check          — 显式调用英文版
四道拦截                — 显式调用中文版
质量检查                — 显式调用中文版
```

Audit a previous response 审计之前回复：

```
Run quality gates on your last response
对你上一条回复执行四道拦截
```

## Output Example 输出示例

English:
```
| Gate | Status | Detail |
|------|--------|--------|
| G1: Confidence | PASS | Score: 82% (High) |
| G2: Probability | N/A | Single claim |
| G3: Source Cap | PASS | Source: SEC Filing (Tier 1) |
| G4: Verification | PASS | 3/4 verified |

Verdict: PASS WITH WARNINGS
- Single-source claim — seek corroboration
```

中文：
```
| 拦截道 | 状态 | 详情 |
|--------|------|------|
| 第一道：置信度 | 通过 | 评分：82%（高） |
| 第二道：概率分布 | 不适用 | 单一声明 |
| 第三道：信源上限 | 通过 | 信源：证监会公告（第 1 级） |
| 第四道：验证标准 | 通过 | 3/4 已验证 |

判定：通过（附警告）
- 单一信源声明——请寻找佐证
```

## Customize 定制

Add overrides to your `CLAUDE.md` 在 CLAUDE.md 中添加覆写：

```markdown
Quality Gate Overrides 覆写：
- Domain 领域: Medical Research 医学研究
- Gate 1 threshold 第一道阈值: 70%
- Additional standard 额外标准: "Peer review status 评审状态"
- Source override 信源覆写: "PubMed preprint" → Tier 3
```

## Comparison 对比

| Feature 特性 | This Skill | grounded-research | stop-hallucination-guard |
|-------------|-----------|-------------------|--------------------------|
| Confidence scoring 置信度 | 0-100 + hard threshold 硬阈值 | High/Med/Low/Unknown | 0-100 (soft 软) |
| Probability validation 概率校验 | Sum = 100% | No | No |
| Source tiers 信源分级 | 8 tiers + caps 8级+上限 | No | No |
| Verification standards 验证标准 | 4 standards 4项 | No | No |
| Hard block 硬拦截 | Yes | No | No |
| Bilingual 双语 | EN + ZH | EN only | EN only |

## License

MIT
