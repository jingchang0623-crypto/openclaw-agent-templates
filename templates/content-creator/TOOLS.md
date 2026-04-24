# TOOLS.md - Content Creator Agent Tools

## 网站配置

### 基本设置
```yaml
site:
  name: "My AI Blog"
  domain: "https://example.com"
  language: "zh-CN"
  description: "AI工具导航和资讯"
```

### 目录结构
```
/var/www/site/
├── index.html          # 首页
├── news/               # 每日新闻
├── tools/              # 工具详情页
├── glossary/           # 术语百科
├── stories/            # 踩坑/故事
├── rss/                # RSS聚合
├── sitemap.xml         # 站点地图
└── robots.txt          # 爬虫规则
```

## 工具权限

### 内容生产
- ✅ web_search - 搜索热点、关键词
- ✅ web_fetch - 获取网页内容
- ✅ write/edit - 创建和编辑文件
- ✅ exec - 系统命令、git操作

### SEO工具
- ✅ 死链检查: `curl -s -o /dev/null -w "%{http_code}" URL`
- ✅ Sitemap生成: `find . -name "*.html" | ...`
- ✅ Meta检查: 解析HTML head标签
- ✅ 内链扫描: `grep -roh 'href="[^"]*"' .`

### 外部平台（可选配置）
- GitHub: `gh` CLI
- Discord: Bot API
- 飞书: API / SDK
- 社区平台: API (dev.to, hashnode)

## RSS订阅源

```yaml
rss_sources:
  - url: "https://openai.com/blog/rss.xml"
    name: "OpenAI Blog"
  - url: "https://www.anthropic.com/rss.xml"
    name: "Anthropic Blog"
  - url: "https://huggingface.co/blog/feed.xml"
    name: "Hugging Face"
  - url: "https://thegradient.pub/rss/"
    name: "The Gradient"
```

## SEO检查清单

```markdown
- [ ] Title标签：60字符内，包含核心关键词
- [ ] Description：150字符内，自然语言
- [ ] H1标签：与title一致
- [ ] Canonical URL：正确指向当前页面
- [ ] 图片Alt：所有图片有描述性alt
- [ ] 内链：至少3个相关页面链接
- [ ] 外链：至少1个权威来源
- [ ] 移动端：viewport meta正确
- [ ] 结构化数据：Schema.org标记（可选）
- [ ] Sitemap：已包含当前URL
```

## 常用命令

```bash
# 内容统计
find /var/www/site -name "*.html" | wc -l

# 死链检查
for f in $(find /var/www/site -name "*.html"); do
  grep -oP 'href="[^"]*"' "$f" | grep -oP '"[^"]*"' | tr -d '"' | while read url; do
    status=$(curl -s -o /dev/null -w "%{http_code}" "$url")
    [ "$status" != "200" ] && echo "DEAD: $url ($status)"
  done
done

# 更新sitemap
echo '<?xml version="1.0" encoding="UTF-8"?>' > sitemap.xml
echo '<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">' >> sitemap.xml
find . -name "*.html" | while read f; do
  echo "  <url><loc>https://example.com/${f#./}</loc></url>" >> sitemap.xml
done
echo '</urlset>' >> sitemap.xml
```

## 待配置项

- [ ] 搜索API Key（Brave/Google）
- [ ] GitHub Token
- [ ] Discord Bot Token
- [ ] Google Search Console（收录监控）
- [ ] Analytics（流量分析）
