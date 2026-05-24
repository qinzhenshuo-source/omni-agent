# 领域路由详细规则

## 分类引擎

Omni Agent 使用关键词匹配 + 意图推断两级分类：

```
用户输入 → Tokenize → 关键词扫描 → 主领域 + 置信度
                                        ↓
                              置信度 < 阈值 → 上下文推断
                                        ↓
                              最终领域 + 次级领域
```

## 关键词规则表

### 1. 编程 (code)
**权重最高的关键词**：
- 写代码、改代码、修bug、debug、重构、refactor
- 部署、deploy、上线、发布到服务器
- API、接口、数据库、database、SQL
- 脚本、script、自动化、automation
- Git、commit、push、PR、分支、合并
- npm、pip、cargo、go mod、依赖、dependency
- React、Vue、Python、Go、Rust、TypeScript

**产出类型**：代码文件、脚本、PR、部署配置

### 2. 安全 (security)
**权重最高的关键词**：
- 漏洞、vulnerability、CVE、攻击
- 审计、audit、渗透、penetration
- SQL注入、XSS、CSRF、SSRF、命令注入
- 加密、encryption、密钥、token、认证
- 权限、permission、授权、authorization
- 安全扫描、security scan、OWASP

**产出类型**：审计报告、修复patch、安全配置

### 3. 内容/创意 (creative)
**权重最高的关键词**：
- 写文章、写帖子、写文案、写推文
- 生成图片、做图、配图、封面
- 做视频、生成视频、剪辑
- 配音、音频、播客
- 文案、copy、标题、钩子
- 去AI痕迹、改写、润色

**产出类型**：文章、推文、图片、视频、音频

### 4. 增长/商业 (business)
**权重最高的关键词**：
- 涨粉、增长、growth、引流
- SEO、搜索引擎优化、关键词
- 竞品分析、市场分析、行业报告
- 变现、赚钱、收入、ROI
- 数据分析、指标、转化
- 定价、策略、商业模式

**产出类型**：分析报告、策略建议、优化方案

### 5. 趋势/情报 (intelligence)
**权重最高的关键词**：
- 热点、热搜、趋势、trending
- 最新、新闻、news、发生了什么
- 今天、昨日、本周
- AI新闻、科技动态、行业动态

**产出类型**：简报、趋势报告、总结

### 6. 短剧/AI影视 (drama)
**权重最高的关键词**：
- 短剧、爽剧、甜剧、虐剧
- 分镜、剧本、镜头
- AI视频、AI影视、漫剧
- 红果、抖音短剧、快手短剧
- 角色设计、场景设计
- Seedance、即梦、可灵、Vidu

**产出类型**：剧本、分镜、角色设计、视频

### 7. 发布/分发 (publish)
**权重最高的关键词**：
- 发布、发到、推送、同步
- 头条、X、推特、公众号、知乎、小红书
- 上线、publish、deploy（非代码）

**产出类型**：已发布内容链接

## 跨领域协同规则

当多个领域关键词同时命中时：

1. **creative + publish**（最常见）：先创作再发布
2. **intelligence + creative**：先搜情报再写文章
3. **code + publish**：先写代码再推仓库
4. **drama + publish**：仅支持发布到视频平台

## 降级规则

- 分类置信度 < 0.3 → 进入自然语言理解模式，询问用户澄清
- 子技能不可用 → 降级到直接工具调用
- Playwright MCP 不可用 → 降级到桌面草稿

## 平台路由规则

| 目标平台 | 路由方式 | 降级方案 |
|----------|---------|---------|
| 头条号 | Playwright MCP → mp.toutiao.com | 桌面草稿 |
| X/Twitter | `post-x` 技能 | 手动提示 |
| 公众号/知乎/小红书 | `publish-all` 技能 | 桌面草稿 |
| GitHub | Bash(gh) | 手动 git push |
