# 抖音图文 · 工作流

## 5 阶段闭环

```
评分 → 盲预测 → 发布 → T+3复盘 → 进化规则
```

---

### Step 1: 评分（发布前）

写稿后（scripts/xxx.md），跟我说"打分这篇 scripts/xxx.md"。

我会按 rubric_notes.md 的 7 维度逐项打分，给出各维度的评分和理由。

**产出：** 各维度 1-10 分数 + 关键评语

---

### Step 2: 盲预测（不可逆）

评分确认后，"启动预测 scripts/xxx.md"。

> ⚠️ 盲预测在看完实际数据之前写完。一旦确认，预测段不可修改。

**产出：** predictions/YYYY-MM-DD_xxx.md（immutable 预测日志）

---

### Step 3: 发布登记

发布后，"已发布 https://www.douyin.com/note/xxxxx"。

我会提取 aweme_id，写入 prediction header。

**产出：** predictions/xxx.md 更新元数据（发布链接 + 时间戳）

---

### Step 4: T+3 复盘

发布 3 天后，"复盘这篇"。

我拉数据（或你手动提供播放/点赞/评论/收藏/转发）→ 对比预测 → 写复盘段。

**产出：** predictions/xxx.md 追加复盘段 → videos/xxx/report.md

---

### Step 5: 升级 rubric

校准池 ≥ 10 条有效数据后，"升级 rubric"。

全量重打分 → 与实际排序对比（≥ 4/5 一致才通过）→ 更新 rubric_notes.md。

**产出：** rubric_notes.md 新版本
