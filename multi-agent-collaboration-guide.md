# 多 Agent 协作方针（基于 OpenClaw）

## 📋 总览

**核心理念**：让每个 Agent 专注于一个领域，通过明确的组织架构实现协作。

**关键原则**：
1. ✅ **职责分明** - 每个 Agent 只负责一件事
2. ✅ **向上汇报** - 所有 Agent 向总助汇报
3. ✅ **数据闭环** - 建立数据反馈机制
4. ✅ **成本控制** - 按任务选择模型

---

## 🏢 组织架构

### 推荐架构（5-10 Agent 团队）

```
总助 (Chief of Staff)
├── PR 监控 Agent
│   └── 职责：监控所有 GitHub PR 状态
│
├── 小红书运营 Agent
│   └── 职责：小红书内容创作、发布、数据采集
│
├── 公众号运营 Agent
│   └── 职责：公众号选题、写作、排版、发布
│
├── 邮件处理 Agent
│   └── 职责：邮件分类、回复、整理
│
├── 日程管理 Agent
│   └── 职责：日程安排、提醒、冲突检测
│
└── 数据分析 Agent
    └── 职责：数据采集、分析、生成报告
```

---

## 📝 配置示例

### 总助配置

```json
{
  "agents": {
    "chief-of-staff": {
      "description": "总助 - 协调所有 Agent，汇总工作进度",
      "model": "custom-open-bigmodel-cn-2/glm-5",
      "skills": ["github-pr-monitor"],
      "context": {
        "role": "coordinator",
        "subordinates": ["pr-monitor", "xiaohongshu-manager", "wechat-manager"]
      }
    }
  }
}
```

### PR 监控 Agent

```json
{
  "agents": {
    "pr-monitor": {
      "description": "监控 GitHub PR 质量和状态",
      "model": "custom-open-bigmodel-cn-2/glm-5",
      "skills": ["github-pr-monitor"],
      "schedule": {
        "daily-report": "09:00",
        "ci-check": "every 1 hour"
      },
      "context": {
        "githubUsername": "uninhibite-scholar",
        "repositories": ["openclaw/openclaw"],
        "alertTarget": "chief-of-staff"
      }
    }
  }
}
```

### 小红书运营 Agent

```json
{
  "agents": {
    "xiaohongshu-manager": {
      "description": "小红书内容运营",
      "model": "custom-open-bigmodel-cn-2/glm-5",
      "skills": ["xiaohongshu-mcp", "content-creator"],
      "schedule": {
        "topic-research": "08:00",
        "content-creation": "10:00",
        "publish": "15:00"
      },
      "context": {
        "niche": "AI工具 / 效率提升",
        "publishFrequency": "2篇/天",
        "reportTo": "chief-of-staff"
      }
    }
  }
}
```

---

## 🔄 工作流程

### 1. 日常监控（自动化）

**PR 监控 Agent**（每小时）：
```python
# 1. 检查 CI 状态
check_ci_status() → 发现失败 → 推送告警到飞书群

# 2. 检查审查状态
check_review_status() → 有新反馈 → 推送通知

# 3. 生成日报（每天 9:00）
generate_daily_report() → 推送到飞书群
```

**小红书运营 Agent**（每天）：
```python
# 08:00 - 选题研究
research_topics() → 从热点中筛选 5 个选题

# 10:00 - 内容创作
create_content() → 生成文案和配图

# 15:00 - 发布
publish() → 调用 RPA 发布到小红书

# 20:00 - 数据采集
collect_data() → 抓取阅读/点赞/评论数据
```

### 2. 协作流程（手动触发）

**示例：发现 PR CI 失败**

```
[PR 监控 Agent] → 发现 #42811 CI 失败
          ↓
[推送告警到飞书群] → "🚨 PR #42811 CI 失败"
          ↓
[总助] → 分析失败原因
          ↓
[总助] → 通知开发者修复
          ↓
[PR 监控 Agent] → 持续监控修复进度
```

---

## 💡 最佳实践

### ✅ DO

1. **明确角色定义**
   - 每个 Agent 只负责一个领域
   - 避免职责重叠

2. **向上汇报机制**
   - 所有 Agent 向总助汇报
   - 总助汇总后推送到飞书群

3. **数据闭环**
   - 记录每次操作的输入和输出
   - 定期分析效果，优化策略

4. **成本控制**
   - 监控任务：用 GLM-5（便宜）
   - 内容创作：用更强模型（质量优先）
   - 根据任务难度选择模型

5. **定期复盘**
   - 每周检查 Agent 效果
   - 移除无效的 Agent
   - 优化工作流程

### ❌ DON'T

1. **不要创建太多 Agent**
   - 10 个以内，重在质量
   - 避免 Token 消耗过大

2. **不要安装过多技能**
   - 每个 Agent 只安装必要的 Skills
   - 避免 Skill 冲突

3. **不要让 Agent 互相聊天**
   - Agent 之间不互通
   - 通过总助协调

4. **不要频繁切换模型**
   - 固定模型配置
   - 减少配置热重载

---

## 📊 监控指标

### Agent 效率指标

```json
{
  "metrics": {
    "pr-monitor": {
      "alertsSent": 5,
      "reportsGenerated": 7,
      "accuracyRate": "98%",
      "responseTime": "< 5min"
    },
    "xiaohongshu-manager": {
      "contentCreated": 14,
      "publishedSuccess": 12,
      "avgEngagement": "500 views",
      "avgCost": "¥0.05/post"
    }
  }
}
```

---

## 🚀 实施步骤

### 第 1 周：搭建基础

1. ✅ 创建总助 Agent
2. ✅ 创建 PR 监控 Agent
3. ✅ 配置飞书群推送
4. ✅ 测试日报功能

### 第 2 周：扩展功能

1. 创建小红书运营 Agent
2. 创建数据分析 Agent
3. 建立 RPA 对接

### 第 3 周：优化迭代

1. 分析数据反馈
2. 优化工作流程
3. 降低成本

---

## 📚 参考资料

- **养虾经验谈会议纪要** - 2026-03-11
- **OpenClaw 官方文档** - https://docs.openclaw.ai
- **GitHub PR 监控 Skill** - https://github.com/uninhibite-scholar/github-pr-monitor-skill

---

**创建时间**：2026-03-11  
**作者**：OpenClaw Assistant  
**版本**：v1.0
