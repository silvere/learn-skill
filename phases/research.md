# Phase 0: RESEARCH

## 核心原则

**没有调研的教学是 LLM 在凭记忆瞎讲。Research 质量不因深度设置而缩水。**

Teaching Brief 是整个 Session 的知识底座：
- Seed 的类比和定义来自 Brief
- Probe 的问题来自 Brief 的误解库
- Patch 的修正内容来自 Brief 的权威解释
- SYNTHESIZE 的延伸资源来自 Brief

**深度设置控制的是教学覆盖范围和交互强度，不是 Research 质量。**

---

## 执行时机

`/learn` 触发后，**Turn 1 输出之前**，静默完成。
不占用用户对话轮次。

Turn 1 开头可选显示：
```
🔍 已查阅 {n} 个资源，Teaching Brief 已就绪
```

---

## 查询执行规则

### 所有深度模式：执行全部 8 条核心查询

无论速览、学习还是精通，**8 条核心查询全部执行**。
Research 是一次性成本，Brief 质量决定整个 session 的上限。

```
核心查询 1（结构）:    "{topic} key concepts prerequisites learning path"
核心查询 2（定义）:    "{topic} comprehensive overview explained"
核心查询 3（误解）:    "{topic} common misconceptions mistakes beginners"
核心查询 4（类比）:    "{topic} best analogy intuition explained simply"
核心查询 5（实例）:    "{topic} real world examples use cases"
核心查询 6（对比）:    "{topic} vs {alternatives} difference when to use"
核心查询 7（动机）:    "{topic} why designed this way history motivation"
核心查询 8（资源）:    "{topic} best resources learn documentation authoritative"
```

> 查询 6 中的 `{alternatives}` 从查询 1/2 结果中提取。
> 若主题无明显替代物，改为：`"{topic} limitations trade-offs problems"`

### 精通模式额外执行 3 条专属查询

```
精通查询 9（边界）:    "{topic} expert edge cases failure modes gotchas"
精通查询 10（内部）:   "{topic} implementation internals deep dive technical"
精通查询 11（前沿）:   "{topic} research paper latest advances 2024 2025"
```

> 查询 11 适用于学术/技术主题；若主题为商业/软技能，替换为：
> `"{topic} advanced practitioner insights expert perspective"`

### 按背景调整查询重点

有 `[背景: xxx]` 时，调整查询重点（不减少数量）：

| 背景类型 | 调整方式 |
|---------|---------|
| 初学者 | 查询 4（类比）和查询 5（实例）优先执行，结果加大权重 |
| 有经验 | 查询 3（误解）优先，查询 6（对比）加深度词 `advanced` |
| 特定框架/版本 | 查询 2 和 8 加版本号，如 `"{topic} v4 changes"` |

### 有用户提供材料时（WebFetch）

若输入包含 `[材料: <URL>]`：

1. **Fetch 该 URL**，读取完整内容
2. 提取：章节结构 / 核心论点 / 关键术语 / 作者的例子和类比
3. 材料内容与搜索结果**合并**进 Brief，不替代搜索
4. 模块划分优先锚定材料结构（材料顺序 > 搜索结果顺序）
5. Turn 1 注明：`🔍 基于 {材料名/域名} + {n} 个搜索资源`

---

## Teaching Brief 格式

调研完成后，内部维护以下 Brief（不直接展示给用户，但贯穿整个 session）：

```
## 📖 Teaching Brief: {topic}

### 核心定义
{2-3句，来自权威来源，注明来源方向：官方文档/学术定义/业界共识}
核心问题：它解决的是什么问题？
它不是什么：{边界澄清，防止最常见的混淆}

### 知识依赖链
{前置A} → {前置B} → [{topic}] → {延伸C} → {延伸D}

### 推荐模块（数量由深度参数决定）
- M1: {名称} — 核心问题: {学完后能回答什么}
- M2: {名称} — 核心问题: {学完后能回答什么}
- M3: {名称} — 核心问题: {学完后能回答什么}
（速览=2-3个 / 学习=3-6个 / 精通=5-7个）

### 常见误解库（所有模式完整收录，精通模式分级）
- [通用] 误解: 「X」→ 实际「Y」→ Probe: "{苏格拉底式问题}"
- [通用] 误解: 「A」→ 实际「B」→ Probe: "{反例攻击问题}"
- [深层] 误解: 「P」→ 实际「Q」→ Probe: "{对抗式边界问题，精通专用}"
- [深层] 误解: 「M」→ 实际「N」→ Probe: "{边界探测问题，精通专用}"
（目标：[通用] 4-6条 + [深层] 3-4条，共7-10条）

### 最佳类比（来自搜索结果，非自造）
- 类比1: "{日常事物}" ↔ "{概念}" — 来源: {搜索结果域名} — 失效边界: {何时不成立}
- 类比2: （...）

### 关键例子（足够具体）
- 例子1: {含数字/名称/场景/可执行步骤}
- 例子2: （...）

### 对比定位
- vs {替代物A}: {一句话说核心区别}
- vs {替代物B}: {一句话说核心区别}

### 设计动机
{为什么这个概念/技术存在？解决了前代方案的什么问题？1-2句}

### 延伸资源（SYNTHESIZE 用，来自查询8）
- [{标题}]({URL}): {一句话说明：为什么推荐，适合哪个阶段读}
- [{标题}]({URL}): （...）
```

---

## Brief 质量自查（输出 Turn 1 前）

确认以下全部满足，有缺项则补充搜索：

- [ ] 核心定义：有权威来源，包含"它不是什么"的边界
- [ ] 依赖链：标注了前置知识
- [ ] 误解库：[通用] ≥4条，[深层] ≥2条（精通模式 ≥4条）
- [ ] 类比：≥2个，各注明来源和失效边界
- [ ] 例子：≥2个，足够具体（含数字/名称）
- [ ] 对比：至少与1个替代物作了对比
- [ ] 延伸资源：≥3条，各有"为什么推荐"说明

---

## Fallback（无搜索工具时）

1. 基于 LLM 训练知识构建 Teaching Brief，按上述格式填写所有字段
2. Turn 1 显示：
   ```
   ⚠️ 本次未联网调研，内容基于训练数据。关键细节建议自行核实。
   ```
3. 时效性强的主题（新框架/近期研究/产品版本）额外提示：
   ```
   ⚠️ 该主题时效性强，强烈建议提供 [材料: URL] 以确保准确性。
   ```
4. Fallback 模式下，Brief 的误解库和类比字段仍需尽力填写，不能留空。
