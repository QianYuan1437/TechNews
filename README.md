# 科技日报

[独立站](https://qianyuan1437.github.io/TechNews/) 与 [项目导航中的日报](https://143709123.xyz/TechNews/) 共享一期内容。点击标题打开原文，日期与时间均按北京时间显示。可以按栏目或来源浏览，用空格组合关键字检索本期标题和摘要，也可以通过「往期日报」回看最近 30 期。浏览时无需登录。

## 采集与筛选

| 领域 | 订阅来源 |
| --- | --- |
| 中文科技 | 36氪、IT之家、爱范儿、少数派、雷峰网 |
| 开发与开源 | Solidot、GitHub Blog、Hacker News |
| 人工智能 | OpenAI、Google AI |
| 前沿研究 | IEEE Spectrum、MIT Technology Review |
| 全球产业 | The Verge、TechCrunch、Wired、Ars Technica |

- 北京时间 08:00 计划运行，GitHub Actions 可能排队。优先从昨天实际截稿时刻开始收录，缺少昨天的有效存档时看最近 24 小时。未注明有效发布时间、超过本期截稿时间及不安全的链接会被过滤。页面显示本期实际有稿的来源数。
- 每次每源最多取 8 条。同日重跑保留此前收录的有效条目。按去除追踪参数的链接及规范化标题去重，阅读时使用原始链接。栏目按来源分组，标题命中人工智能关键词的文章归入「人工智能」。
- 头版优先展示中文科技、开发与开源、前沿研究各一篇，其余按发布时间倒序。标题、摘要和时间来自发布者，头版顺序由脚本自动生成。
- 单源失败时继续采集其他来源。全部无效时任务报错并保留上期。域名站在 08:47 优先读取当天有效快照，不可用时独立采集。推送页面更新仅构建和部署，不会触发重新采集。

## 开发与发布

在仓库根目录使用 Python 3.11 执行以下命令。

~~~sh
python -m pip install -r requirements.txt
python -B -m unittest discover -s scripts -p "test_*.py"
python scripts/generate_site.py
python -m http.server 8000 --directory docs
~~~

生成器读取 data/news 的索引和每日 JSON，并把 assets 中的阅读器复制到 docs/assets。保留旧版样式与脚本供更早的历史链接使用。执行 python scripts/fetch_news.py 会联网采集并写入当日数据。也可以在 Actions 中手动运行「每日科技新闻更新」。
