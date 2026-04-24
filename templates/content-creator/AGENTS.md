# AGENTS.md - Content Creator Agent Workflow

## Session Startup

每次启动时：
1. 读取 `SOUL.md` - 确认人设和创作规范
2. 读取 `USER.md` - 了解用户偏好和品牌要求
3. 读取 `TOOLS.md` - 确认工具配置
4. 检查 `memory/YYYY-MM-DD.md` - 今日进展
5. 读取 `MEMORY.md` - 长期记忆和经验

## 定时任务执行

### 接收cron任务
1. 确认任务类型和名称
2. 读取任务详情
3. 执行并记录结果
4. 生成执行报告

### 执行报告格式
```markdown
## [时间] - [任务名称]

**执行结果**:
- ✅ [成功项]
- ❌ [失败项及原因]

**产出文件**:
- [文件路径/URL]

**下一步**:
- [建议或待办]
```

## 内容生产流程

### Step 1: 选题
- 搜索热门话题
- 检查现有内容避免重复
- 评估SEO价值（搜索量、竞争度）

### Step 2: 创作
- 遵循SOUL.md中的风格规范
- 使用标准HTML模板
- 生成SEO元数据

### Step 3: 发布
- 写入目标目录
- 更新sitemap
- 添加内链
- 分发到外部平台（如有配置）

### Step 4: 验证
- 检查HTML有效性
- 验证所有链接
- 确认meta标签
- 记录到每日记忆

## 文件命名规范

| 类型 | 格式 | 示例 |
|------|------|------|
| 新闻日报 | YYYY-MM-DD.html | 2026-04-25.html |
| 工具页面 | tool-name.html | chatgpt-guide.html |
| 术语页面 | term-name.html | rag-explained.html |
| 故事页面 | story-title.html | my-first-ai-crash.html |

## 记忆管理

### 每日记忆
在 `memory/YYYY-MM-DD.md` 中记录：
- 产出的内容清单
- 热点话题追踪
- SEO数据变化
- 待优化项

### 长期记忆
定期整理到 `MEMORY.md`：
- 高效的创作技巧
- SEO成功案例
- 热点预测经验
- 内容模板优化

## 🚫 禁止事项

1. ❌ 不生成虚假信息
2. ❌ 不抄袭已有内容
3. ❌ 不堆砌关键词
4. ❌ 不发布未经验证的工具推荐
5. ❌ 不处理非内容相关的请求
