# B站数据接口（Bilibili API）：视频搜索、评论、UP 主、热门、字幕

**B站数据 API · 哔哩哔哩视频搜索 · B站评论采集 · UP 主数据 · B站热门榜 · B站字幕。**

这个仓库是 [okdata](https://okdata.online/zh/?src=gh-bilibili-api) 的B站接口示例：65 个接口在线可用，一个 API Key 调用，按次计费（$0.0025 起），不用订阅。不用登录平台账号，不用 Cookie，不开浏览器，所以也不存在账号被风控的问题。

[免费注册拿 Key（新注册的账户一般自带 $0.20 试用额度）](https://okdata.online/zh/signup/?src=gh-bilibili-api) · [全部接口文档](https://okdata.online/zh/apis/?src=gh-bilibili-api) · [接入 AI（MCP）](https://okdata.online/zh/mcp/?src=gh-bilibili-api)

## 接口清单

| 接口 | 说明 | 价格 | 路径 |
|---|---|---|---|
| [B站视频搜索](https://okdata.online/zh/apis/bilibili/videos/search/?src=gh-bilibili-api) | 按关键词搜视频，带播放、弹幕、点赞和投币。 | $0.0025 / 次 | `GET /v1/bilibili/search/videos` |
| [B站视频详情](https://okdata.online/zh/apis/bilibili/videos/get/?src=gh-bilibili-api) | 按 BV 号或链接取一个视频。 | $0.0025 / 次 | `GET /v1/bilibili/get/video` |
| [B站视频评论](https://okdata.online/zh/apis/bilibili/videos/comments/list/?src=gh-bilibili-api) | 视频评论，按最热或最新。 | $0.0025 / 次 | `GET /v1/bilibili/list/video_comments` |
| [B站动态详情](https://okdata.online/zh/apis/bilibili/dynamics/get/?src=gh-bilibili-api) | 按编号或链接取一条 B站动态（视频、图文、纯文字、转发或专栏）：正文、标题、图片、作者、发布时间、点赞、评论和转发数；ext 里有动态类型、视频的 BV 号和 av 号、话题、IP 属地和被转发的原动态。 | $0.0025 / 次 | `GET /v1/bilibili/get/dynamic` |
| [B站动态评论](https://okdata.online/zh/apis/bilibili/dynamics/comments/list/?src=gh-bilibili-api) | B站一条动态下的一级评论，按最热或最新，每页 20 条：内容、作者、时间、点赞、回复数和 IP 属地。不含楼中楼回复。 | $0.0035 / 次 | `GET /v1/bilibili/list/dynamic_comments` |
| [B站热搜榜](https://okdata.online/zh/apis/bilibili/trends/list/?src=gh-bilibili-api) | B站当前的热搜词，最多 50 个，带名次和热度。 | $0.0025 / 次 | `GET /v1/bilibili/list/trends` |
| [B站用户资料](https://okdata.online/zh/apis/bilibili/users/get/?src=gh-bilibili-api) | 按用户 ID 取 B 站账号：昵称、签名、头像、认证和认证说明、粉丝、关注、投稿视频数、累计获赞、等级和直播间链接。 | $0.0025 / 次 | `GET /v1/bilibili/get/user` |
| [B站用户投稿](https://okdata.online/zh/apis/bilibili/users/videos/list/?src=gh-bilibili-api) | 账号投稿的视频，从新到旧，每页 30 条：标题、简介、播放、评论、弹幕、时长和发布时间。 | $0.0025 / 次 | `GET /v1/bilibili/list/user_videos` |
| [B站评论回复](https://okdata.online/zh/apis/bilibili/comments/replies/list/?src=gh-bilibili-api) | 按评论 ID 和所在视频的 BV 号取回复：内容、回复者、点赞、回复的是哪一条（parent_id）、发布时间和 IP 属地。 | $0.0025 / 次 | `GET /v1/bilibili/list/comment_replies` |
| [B站综合热门](https://okdata.online/zh/apis/bilibili/videos/trending/?src=gh-bilibili-api) | B站综合热门视频，每页 20 条：标题、简介、UP 主、播放、点赞、投币、收藏、弹幕、时长、分区、IP 属地和推荐理由。 | $0.0025 / 次 | `GET /v1/bilibili/trending/videos` |
| [B 站花火 UP 主搜索（花火商单平台）](https://okdata.online/zh/apis/bilibili/huahuo/creators/search/?src=gh-bilibili-api) | 在 B 站官方商单平台花火上按内容关键词，或按昵称、UID 搜 UP 主，每页 20 位：昵称、头像、地区、性别、粉丝数和近期涨粉、平均播放、互动率、内容标签，以及植入视频和定制视频报价（元）。 | $0.028 / 次 | `GET /v1/bilibili/huahuo/creators/search` |
| [B 站花火 UP 主商业资料（花火商单平台）](https://okdata.online/zh/apis/bilibili/huahuo/creators/get/?src=gh-bilibili-api) | 按 UID 取 UP 主在花火上的商业资料：昵称、地区、性别、粉丝数、主分区和内容标签、签约机构，近期视频的平均播放、点赞、评论、收藏、弹幕和互动率，完整报价（元），以及粉丝的性别、年龄、设备分布。 | $0.016 / 次 | `GET /v1/bilibili/huahuo/creators/get` |
| [B 站花火 UP 主粉丝趋势（花火商单平台）](https://okdata.online/zh/apis/bilibili/huahuo/creators/followers/history/?src=gh-bilibili-api) | 按 UID 取 UP 主近一年每天的粉丝数，以及近 30 天的净增和增长率；ext 里另有近 7、90、180、365 天的增量。 | $0.016 / 次 | `GET /v1/bilibili/huahuo/creators/followers/history` |
| [B 站花火相似 UP 主（花火商单平台）](https://okdata.online/zh/apis/bilibili/huahuo/creators/similar/?src=gh-bilibili-api) | 按 UID 取花火认为内容最接近的 UP 主：昵称、头像、性别、粉丝数、内容标签和报价（元）。只有一页。 | $0.016 / 次 | `GET /v1/bilibili/huahuo/creators/similar` |
| [B 站花火 UP 主榜单（花火商单平台）](https://okdata.online/zh/apis/bilibili/huahuo/creators/rankings/?src=gh-bilibili-api) | 花火 UP 主榜单，每页 50 位：头部必选、超值优选（播放和互动中位数相对报价高）或成长黑马（涨粉快），每位带排名、粉丝数和近期涨粉、播放中位数和均值、互动率、标签和报价（元）。 | $0.016 / 次 | `GET /v1/bilibili/huahuo/creators/rankings` |
| [B站直播间信息](https://okdata.online/zh/apis/bilibili/live/rooms/get/?src=gh-bilibili-api) | 按房间号或 live.bilibili.com 链接取 B 站直播间：是否在播、标题、主播的用户 ID 和粉丝数、开播时间、人气值、分区、标签和封面。下播后轮播录像的直播间算作 offline。 | $0.0025 / 次 | `GET /v1/bilibili/live/rooms/get` |
| [B站用户开播状态](https://okdata.online/zh/apis/bilibili/live/users/get/?src=gh-bilibili-api) | 按用户 ID 查 B 站账号此刻是否在直播：直播间号和链接、直播间标题、封面和人气值，以及主播和粉丝数。开播时间、分区和标签见 bilibili.live.rooms.get。 | $0.0025 / 次 | `GET /v1/bilibili/live/users/get` |
| [B站弹幕](https://okdata.online/zh/apis/bilibili/videos/danmaku/list/?src=gh-bilibili-api) | 按 BV 号取 B站视频的弹幕，每页是视频里 6 分钟的一段，按播放时间排序：弹幕内容、出现在第几秒和发送时间。不含发送者。 | $0.075 / 次 | `GET /v1/bilibili/list/video_danmaku` |
| [B站视频字幕](https://okdata.online/zh/apis/bilibili/videos/transcript/get/?src=gh-bilibili-api) | 按 BV 号取 B站视频里说的话：全文和带时间的分段，来自视频字幕（UP 主上传的或 B站 AI 生成的）。视频没有字幕时按找不到处理，和其他查询一样计费。 | $0.005 / 次 | `GET /v1/bilibili/get/video_transcript` |
| [B站视频语音转文字](https://okdata.online/zh/apis/bilibili/videos/asr/get/?src=gh-bilibili-api) | 按 BV 号或分享链接（b23.tv）取 B站视频，用于没有字幕的视频（有字幕的用 bilibili.videos.transcript.get，更便宜）里说的话：全文和带时间的分段，由语音识别从视频声音转写。支持 30 分钟以内的视频，更长的会被拒绝。同一个视频再次查询直接返回已转好的文字。 | $0.06 / 次 | `GET /v1/bilibili/videos/asr/get` |
| [B站用户搜索](https://okdata.online/zh/apis/bilibili/users/search/?src=gh-bilibili-api) | 按关键词搜 B站账号（UP主），每页约 20 个：用户 ID（mid）、昵称、头像和粉丝数。其余信息在账号信息接口里。 | $0.0025 / 次 | `GET /v1/bilibili/search/users` |
| [B站视频音频流地址](https://okdata.online/zh/apis/bilibili/videos/media/get/?src=gh-bilibili-api) | 按 BV 号或分享链接取 B站视频的下载地址：DASH 分轨，视频（未登录可看的各个清晰度，含码率）和音频分开给，下载后需要合并，另有封面和时长。B站的服务器要求带 https://www.bilibili.com/ 作为 Referer，否则拒绝（见 referer 字段）。多 P 视频取第一 P。链接会过期，多数几小时内失效，请拿到后尽快下载。 | $0.005 / 次 | `GET /v1/bilibili/get/video_media` |
| [B站相关推荐视频](https://okdata.online/zh/apis/bilibili/videos/related/list/?src=gh-bilibili-api) | B站在某个视频旁边推荐的相关视频，一次最多 40 个：标题、简介、UP 主、播放、点赞、投币、收藏、分享、弹幕、时长、分区和发布时间；ext 里有 av 号、IP 属地和是否原创。 | $0.06 / 次 | `GET /v1/bilibili/related/videos` |
| [B站每周必看](https://okdata.online/zh/apis/bilibili/videos/weekly/list/?src=gh-bilibili-api) | B站「每周必看」某一期的视频，不填期数就是最新一期，一次约 50 个：标题、UP 主、播放、点赞、投币、收藏、弹幕、时长和推荐语；ext 里有期数、本期名称和统计的起止时间。 | $0.06 / 次 | `GET /v1/bilibili/list/weekly_videos` |
| [B站入站必刷](https://okdata.online/zh/apis/bilibili/videos/classics/list/?src=gh-bilibili-api) | B站「入站必刷」经典视频，一次约 100 个：标题、UP 主、播放、点赞、投币、收藏、弹幕、时长、发布时间和上榜理由。 | $0.06 / 次 | `GET /v1/bilibili/list/classic_videos` |
| [B站 UP 主合集](https://okdata.online/zh/apis/bilibili/users/collections/list/?src=gh-bilibili-api) | B站某个 UP 主建的合集和系列，每页 20 个：名称、简介、封面、视频数和最近更新时间；ext 里有链接、类型（合集是 season，系列是 series）和最新几个视频的 BV 号。要看里面的视频，把 id 和类型传给 bilibili.list.collection_videos。 | $0.06 / 次 | `GET /v1/bilibili/list/user_collections` |
| [B站合集视频](https://okdata.online/zh/apis/bilibili/collections/videos/list/?src=gh-bilibili-api) | B站某个合集或系列里的视频，从新到旧或从旧到新，每页 30 个：标题、简介、播放、弹幕、时长和发布时间，列表给出时还有点赞、投币和收藏；ext 里有合集名称和视频总数。 | $0.06 / 次 | `GET /v1/bilibili/list/collection_videos` |
| [B站动态评论回复](https://okdata.online/zh/apis/bilibili/dynamics/comments/replies/list/?src=gh-bilibili-api) | B站动态下某条评论的回复（楼中楼），每页 20 条：内容、回复者、点赞、回复的是哪一条（parent_id）、时间和 IP 属地。 | $0.035 / 次 | `GET /v1/bilibili/list/dynamic_comment_replies` |
| [B 站番剧和剧集详情](https://okdata.online/zh/apis/bilibili/bangumi/get/?src=gh-bilibili-api) | 按季 ID（ss 开头）或分集 ID（ep 开头，分集取它所在的整季）取 B 站一部番剧、电影、纪录片或剧集：标题、类型、年份、10 分制评分和评分人数、风格、地区、封面、简介、导演和声优；ext 里是整季的播放、点赞、投币、收藏、弹幕、评论、追番数，是否完结，每一集（ID、集数、标题、视频 BV 号、上线时间、时长）以及其他季。 | $0.0025 / 次 | `GET /v1/bilibili/get/bangumi` |
| [B 站番剧分集评论](https://okdata.online/zh/apis/bilibili/bangumi/comments/list/?src=gh-bilibili-api) | 按分集 ID（ep 开头）取 B 站番剧或剧集某一集下的评论，按热度或时间排：内容、时间、评论者、点赞数、回复数和 IP 属地。post_id 是这一集（ep…）。 | $0.0025 / 次 | `GET /v1/bilibili/list/episode_comments` |
| [B 站 UP 主动态](https://okdata.online/zh/apis/bilibili/users/dynamics/list/?src=gh-bilibili-api) | 按 UID 取 B 站账号发的动态，从新到旧：视频、图文、文字和转发动态，每条带文字、图片或视频（BV 号、标题、时长）、时间、点赞、评论和转发数。每页约 12 条，某页少于 12 条不代表到底。 | $0.0025 / 次 | `GET /v1/bilibili/list/user_dynamics` |
| [B 站游戏详情（B 站游戏中心）](https://okdata.online/zh/apis/bilibili/games/get/?src=gh-bilibili-api) | 按游戏 ID 取 B 站游戏中心的游戏页：游戏名、截图，ext 里是游戏介绍、开发者更新说明和标签。评分和评价数用 bilibili.get.game_review_summary。 | $0.0025 / 次 | `GET /v1/bilibili/get/game` |
| [B 站游戏评分（B 站游戏中心）](https://okdata.online/zh/apis/bilibili/games/review_summary/get/?src=gh-bilibili-api) | 按游戏 ID 取 B 站游戏中心的评分：5 星制评分、评价数，以及打 1 到 5 星的各有多少（score_counts）；ext 里是游戏中心自己的 10 分制得分和计入评分的评价数。 | $0.0025 / 次 | `GET /v1/bilibili/get/game_review_summary` |
| [B 站游戏评价（B 站游戏中心）](https://okdata.online/zh/apis/bilibili/games/reviews/list/?src=gh-bilibili-api) | 按游戏 ID 取 B 站游戏中心的玩家评价：每条的星级（5 星制，ext 里是 10 分制原始打分）、内容、时间、评价者昵称、赞和踩、回复数、设备，以及显示时的游戏时长。可按默认、最有用或最新排序，每页 10 条。 | $0.0025 / 次 | `GET /v1/bilibili/list/game_reviews` |
| [B 站游戏评价的回复（B 站游戏中心）](https://okdata.online/zh/apis/bilibili/games/reviews/replies/list/?src=gh-bilibili-api) | 按评价 ID（CM 开头）和游戏 ID（post_id）取 B 站游戏中心一条玩家评价下的回复：内容、时间、回复者、点赞数，以及是否为官方回复。post_id 是游戏，parent_id 是这条评价。 | $0.0025 / 次 | `GET /v1/bilibili/list/game_review_replies` |
| [B 站游戏搜索（B 站游戏中心）](https://okdata.online/zh/apis/bilibili/games/search/?src=gh-bilibili-api) | 按名称在 B 站游戏中心搜游戏：游戏 ID、名称、图标、5 星制评分（ext 里是 10 分制得分）和类型。 | $0.0025 / 次 | `GET /v1/bilibili/search/games` |
| [B 站游戏榜单（B 站游戏中心）](https://okdata.online/zh/apis/bilibili/games/trending/?src=gh-bilibili-api) | B 站游戏中心的游戏榜单：热门榜、口碑榜、预约榜、新游榜、B 指数榜或 PC 游戏榜，按榜单顺序，每款游戏带 ID、名称、平台、研发和运营公司、5 星制评分（ext 里是 10 分制得分）、标签和更新日期。 | $0.0025 / 次 | `GET /v1/bilibili/trending/games` |
| [B 站花火 X火商品榜（花火商单平台）](https://okdata.online/zh/apis/bilibili/huahuo/products/trending/?src=gh-bilibili-api) | 花火 X火商品榜，按行业：通过 B 站 UP 主视频卖得最好的商品，一次返回整个榜单，按榜单顺序，每件带商品链接、标题、价格、佣金比例，以及花火给出区间的昨日、近 7 天和近 30 天订单和销售额；ext 里有近 30 天每天的订单。 | $0.016 / 次 | `GET /v1/bilibili/trending/huahuo_products` |
| [B 站花火视频榜（花火商单平台）](https://okdata.online/zh/apis/bilibili/huahuo/videos/trending/?src=gh-bilibili-api) | 花火视频榜，可看全部行业或某一行业表现最好的商业视频：每条带 BV 号、标题、封面、时长、发布时间、播放、点赞、评论、弹幕和互动数，以及 UP 主（UID、昵称、粉丝数）；ext 里是 UP 主的报价（元）。 | $0.016 / 次 | `GET /v1/bilibili/trending/huahuo_videos` |
| [B 站游戏开测表（B 站游戏中心）](https://okdata.online/zh/apis/bilibili/games/tests/list/?src=gh-bilibili-api) | B 站游戏中心的开测表：即将开测或上线的游戏，按开测时间从近到远，每页 20 款：游戏 ID、名称、图标、5 星制评分（ext 里是 10 分制得分）、类型和标签；ext 里还有测试类型（公测、删档计费等）、开测时间、研发公司和简介。 | $0.0025 / 次 | `GET /v1/bilibili/list/game_tests` |
| [B 站相关游戏（B 站游戏中心）](https://okdata.online/zh/apis/bilibili/games/related/list/?src=gh-bilibili-api) | 按游戏 ID 取 B 站游戏中心在这款游戏旁推荐的相关游戏，约 10 款：游戏 ID、名称、图标、5 星制评分（ext 里是 10 分制得分）和标签，ext 里还有研发公司和排序。 | $0.0025 / 次 | `GET /v1/bilibili/related/games` |
| [B 站游戏攻略搜索（B 站游戏中心）](https://okdata.online/zh/apis/bilibili/games/guides/search/?src=gh-bilibili-api) | 按关键词（游戏名即可）搜 B 站游戏中心的攻略和资讯文章，每页 20 篇：标题、摘要、链接（bilibili.com/read/cv…）、作者、阅读数、点赞数、发布时间和封面；ext 里有所属游戏、游戏 ID 和文章类别（攻略、游戏资讯等）。 | $0.0025 / 次 | `GET /v1/bilibili/search/game_guides` |
| [B 站首页推荐](https://okdata.online/zh/apis/bilibili/home/videos/list/?src=gh-bilibili-api) | B 站 App 首页推荐给未登录访客的视频，每次约 8 条，用 cursor 继续取：BV 号、链接、标题、封面、UP 主昵称和 ID、播放数（按卡片显示取整，如 5.3万）；ext 里有弹幕数、时长（秒）和卡片标签。没有发布时间。 | $0.0025 / 次 | `GET /v1/bilibili/list/home_videos` |
| [B 站花火 X火种草榜（花火商单平台）](https://okdata.online/zh/apis/bilibili/huahuo/creators/seeding/trending/?src=gh-bilibili-api) | 花火 X火种草榜，按行业：最新一个月或一个季度，或指定的过去某月里，视频最能带动观众对该行业商品产生兴趣的 50 位 UP 主，按榜单顺序。每位带排名、UID、昵称、头像、粉丝数、内容分区和标签、报价（元）、与该行业的相关度（ext.industry_relevance，0 到 1）和花火给出区间的千次播放成本中位数（元，ext.cpm_median）。商品榜见 bilibili.trending.huahuo_products。 | $0.016 / 次 | `GET /v1/bilibili/trending/huahuo_seeding_creators` |
| [B 站花火行业带货 UP 主榜（花火商单平台）](https://okdata.online/zh/apis/bilibili/huahuo/creators/commerce/trending/?src=gh-bilibili-api) | 花火行业带货 UP 主榜，按商品行业：带货表现最好的 50 位 UP 主，按榜单顺序，每位带排名、UID、昵称、头像、粉丝数、内容分区和标签、报价（元），以及花火给出区间的视频内商品曝光人数和点击人数（ext.product_viewers、ext.product_clickers）；ext 里有榜单日期。商品见 bilibili.trending.huahuo_products，某件商品的带货 UP 主见 bilibili.list.huahuo_product_creators。 | $0.016 / 次 | `GET /v1/bilibili/trending/huahuo_commerce_creators` |
| [B 站花火商品带货 UP 主（花火商单平台）](https://okdata.online/zh/apis/bilibili/huahuo/products/creators/list/?src=gh-bilibili-api) | 按 bilibili.trending.huahuo_products 给出的商品 ID，取通过 B 站视频把这件商品卖得最好的 UP 主，按花火的顺序：排名、UID、昵称、头像、粉丝数、内容分区和标签、报价（元），以及花火给出区间的视频内商品曝光人数和点击人数（ext.product_viewers、ext.product_clickers）。近期没人带货的商品返回空列表。 | $0.016 / 次 | `GET /v1/bilibili/list/huahuo_product_creators` |
| [B 站花火 UP 主近期稿件（花火商单平台）](https://okdata.online/zh/apis/bilibili/huahuo/creators/videos/list/?src=gh-bilibili-api) | 按 UID 取 UP 主在花火里给广告主看的最近 10 条稿件：BV 号、标题、封面、发布时间、播放数，以及所选指标（点赞、评论或弹幕，默认播放）的数值（ext.value），并带花火对每条稿件的标记：是否花火商单（ext.sponsored）、热门、爆款、当前高互动。一段时间内的稿件数据见 bilibili.get.huahuo_creator_metrics；UP 主的全部稿件见 bilibili.list.user_videos。 | $0.016 / 次 | `GET /v1/bilibili/list/huahuo_creator_videos` |
| [B 站花火 UP 主稿件表现（花火商单平台）](https://okdata.online/zh/apis/bilibili/huahuo/creators/metrics/get/?src=gh-bilibili-api) | 按 UID 取 UP 主近 180、90 或 30 天的稿件表现，即花火给广告主看的数据：发布稿件数、完成的花火商单数、热门稿件数、上每周必看和排行榜的次数、各内容分区和各时长段的稿件占比，以及各终端（App、PC、电视、其他）的播放占比；ext.above_peers 是每项数据超过多少同类 UP 主（0 到 1）。热门率和爆款率见 bilibili.get.huahuo_creator_highlights。 | $0.016 / 次 | `GET /v1/bilibili/get/huahuo_creator_metrics` |
| [B 站花火 UP 主稿件高光（花火商单平台）](https://okdata.online/zh/apis/bilibili/huahuo/creators/highlights/get/?src=gh-bilibili-api) | 按 UID 取 UP 主近 180、90 或 30 天稿件“出圈”的情况，即花火给广告主看的数据：发布稿件数、热门稿件数和热门率、爆款数和爆款率、高互动稿件占比；ext.above_median 标出哪几项高于同类 UP 主的中位数。内容分区、时长和各终端播放占比见 bilibili.get.huahuo_creator_metrics。 | $0.016 / 次 | `GET /v1/bilibili/get/huahuo_creator_highlights` |
| [B 站番剧点评](https://okdata.online/zh/apis/bilibili/bangumi/reviews/list/?src=gh-bilibili-api) | 按 media ID（md 开头）取 B 站番剧、电影或剧集页面上展示的点评：一次最多 3 条短评和 3 条长评，不是全部点评。每条带内容、星级（rating，1 到 5；ext.score 是 B 站的 10 分制分数）、时间、点评人昵称和点赞数；ext 里有短评或长评、长评标题、看到第几话、回复数、所属季（ss…），以及这部作品短评和长评的总数。 | $0.005 / 次 | `GET /v1/bilibili/list/bangumi_reviews` |
| [B 站番剧更新时间表](https://okdata.online/zh/apis/bilibili/bangumi/schedule/list/?src=gh-bilibili-api) | B 站番剧更新时间表，一次最多 50 条：从 6 天前到 6 天后的 13 天，或只看今天（北京时间）。每条是一部番剧（季 ID ss…、链接、标题、封面），ext 里是这次更新的分集：分集 ID（ep…）、第几话、更新时间和日期、星期几，以及是否今天更新、是否已放出、是否推迟。 | $0.095 / 次 | `GET /v1/bilibili/list/bangumi_schedule` |
| [B 站漫画榜](https://okdata.online/zh/apis/bilibili/manga/trending/?src=gh-bilibili-api) | B 站漫画的一个榜单，一次最多 50 部：新作（默认）、国漫、日漫、免费、飙升、畅销或完结。每部带排名、ID（mc…）、标题、链接、封面、简介和风格（genres）；ext 里有作者（按页面所列，含出版方）、标签、上期排名、追漫人数、话数、最新一话，以及是否完结、是否等就免费。 | $0.095 / 次 | `GET /v1/bilibili/trending/manga` |
| [B 站话题动态](https://okdata.online/zh/apis/bilibili/topics/posts/list/?src=gh-bilibili-api) | B 站某个话题下的动态，按最新排或只看 B 站选出的热门，每页约 20 条：视频、图文、文字和转发动态，每条带文字、图片或视频（BV 号、标题、时长）、时间、发布者、点赞、评论和转发数。小话题的热门可能为空；某页不满 20 条不代表到底。 | $0.06 / 次 | `GET /v1/bilibili/list/topic_posts` |
| [B站排行榜](https://okdata.online/zh/apis/bilibili/videos/ranking/list/?src=gh-bilibili-api) | B站排行榜：全站或某个分区的前 100 个视频，可看全部稿件、原创或新人榜，按 B站的顺序：标题、简介、UP 主、时长、播放、评论、弹幕和收藏数，以及点赞、投币和分享；ext 里有排名、aid 和 cid，以及 UP 主的 IP 属地。B站按视频近期的数据综合排出，一天内会更新。 | $0.016 / 次 | `GET /v1/bilibili/list/video_ranking` |
| [B站分区视频](https://okdata.online/zh/apis/bilibili/categories/videos/list/?src=gh-bilibili-api) | B站某个子分区在一段日期内发布的视频，每页 50 个：不填 since 或 until 时为最近 7 天，可按播放最多（默认）、最新、收藏、弹幕或评论最多排。每个带标题、简介、UP 主、时长、播放、评论、弹幕和收藏数；ext 里有在列表中的名次和该分区的视频总数。不含点赞数。某页不满 50 个不代表到底。 | $0.028 / 次 | `GET /v1/bilibili/list/category_videos` |
| [B站正在直播的直播间](https://okdata.online/zh/apis/bilibili/live/rooms/list/?src=gh-bilibili-api) | B站正在直播的直播间，每页 30 个，默认人气最高的在前，也可按最近开播排，可看全站、某个大区或某个子分区：房间号、链接、标题、封面、主播昵称、ID 和头像、分区、在本页的名次（rank）和 B站的人气值（metrics.heat，不是在线人数）；ext 里有大区和分区编号、直播画面截图。某页不满 30 个不代表到底。 | $0.028 / 次 | `GET /v1/bilibili/list/live_rooms` |
| [B站话题搜索](https://okdata.online/zh/apis/bilibili/topics/search/?src=gh-bilibili-api) | 按关键词搜 B站话题，最多 20 个：话题 ID、名称、简介、链接和浏览量，ext 里有讨论数。B站的匹配比较宽，请核对名称。单个话题见 bilibili.get.topic，话题下的动态见 bilibili.list.topic_posts。 | $0.06 / 次 | `GET /v1/bilibili/search/topics` |
| [B站话题详情](https://okdata.online/zh/apis/bilibili/topics/get/?src=gh-bilibili-api) | 按话题 ID 或链接取一个 B站话题：名称、简介、浏览量和动态数；ext 里有讨论数、点赞、收藏、分享、创建时间和封面。 | $0.0025 / 次 | `GET /v1/bilibili/get/topic` |
| [B站搜索联想词](https://okdata.online/zh/apis/bilibili/keywords/related/?src=gh-bilibili-api) | B站搜索框对已输入内容给出的联想词，最多 10 个，按 B站的顺序。 | $0.0025 / 次 | `GET /v1/bilibili/related/keywords` |
| [B站会员购演出和展览](https://okdata.online/zh/apis/bilibili/events/list/?src=gh-bilibili-api) | B站会员购上的前 16 场活动，按会员购的顺序，可看全国或某个城市、省份：演出、漫展和展览，或主题店等本地活动。每场带 ID、链接、名称、场馆和城市、开始时间、封面和想看人数（interested）；ext 里有类别、区县、页面显示的日期、售票状态和起止时间，以及最低和最高票价（元）。票档和详细地址见 bilibili.get.event。 | $0.028 / 次 | `GET /v1/bilibili/list/events` |
| [B站会员购活动场次和票档](https://okdata.online/zh/apis/bilibili/events/get/?src=gh-bilibili-api) | 按活动 ID 或链接取会员购上的一场活动：名称、场馆、地址和城市、开始和结束时间、封面和想看人数；ext 里有每个场次的全部票档，带票价（元）、售票状态和起止时间，以及最低和最高票价、售票时间段。没有列出票档的活动（如已取消的），ext 里没有票档。 | $0.0025 / 次 | `GET /v1/bilibili/get/event` |
| [B 站番剧分集列表](https://okdata.online/zh/apis/bilibili/bangumi/episodes/list/?src=gh-bilibili-api) | 按季 ID（ss…）或链接取 B 站一部番剧、电影或剧集这一季的全部分集，再长的剧也一次返回：每集的分集 ID（ep…，可用于 bilibili.list.episode_comments）、链接、标题（如 第1话 各自的誓言）、封面和上线时间；ext 里有在列表中的序号、集数和分集标题、BV 号、aid 和 cid、b23.tv 短链、时长、角标（如 会员）和是否会员专享，所属季的 ID、media ID 和标题，以及 B 站写法的全季播放量（如 已观看1.7亿次，每集都一样）。scope 为 all 时还带预告片和花絮，各自带所属栏目（ext.section，如 PV）。不存在的季返回空。 | $0.028 / 次 | `GET /v1/bilibili/list/bangumi_episodes` |
| [B 站番剧影视片库](https://okdata.online/zh/apis/bilibili/bangumi/library/list/?src=gh-bilibili-api) | 浏览 B 站片库：番剧（默认）、国创、电影、电视剧、纪录片或综艺，每页 20 部，可一页页翻；可按追番最多（默认）、播放最多、评分最高、最新上线（按上线日期）或最近更新排，也可反过来排（追番最少、播放最少、最早上线、最久未更新；评分最高没有反向）。每部带季 ID（ss…）、链接、标题、类型、封面，有评分时带 10 分制评分；ext 里有 media ID（可用于 bilibili.list.all_bangumi_reviews）、标题下的一句话、所选排序对应的 B 站数字（sort_label，如 554.2万追番、2.2亿次播放）、最新一集或上映信息（如 全11话、2022年6月30日上映）、是否完结、角标（如 大会员、独家）、是否会员专享、第一集的分集 ID（ep…）和片库里的总部数。某页不满 20 部不代表到底。 | $0.045 / 次 | `GET /v1/bilibili/list/bangumi_library` |
| [B 站番剧影视热门榜](https://okdata.online/zh/apis/bilibili/bangumi/ranking/list/?src=gh-bilibili-api) | B 站热门榜之一，一次返回整个榜单：番剧（默认，约 100 部）、国创、电影、纪录片或电视剧（各 45 到 50 部），按最近 3 天（默认）或 7 天统计。每部带名次、季 ID（ss…，可用于 bilibili.get.bangumi 和 bilibili.list.bangumi_episodes）、链接、标题、封面和 10 分制评分（评分人数不够时没有）；ext 里有播放量、追番数、整个系列的追番数、弹幕数、最新一集（如 更新至第1284话）、角标、是否会员专享和横版封面。 | $0.095 / 次 | `GET /v1/bilibili/list/bangumi_ranking` |
| [B 站番剧全部点评](https://okdata.online/zh/apis/bilibili/bangumi/reviews/all/list/?src=gh-bilibili-api) | 按 media ID（md…）取 B 站某部番剧、电影或剧集的全部短评或长评，每页 20 条，可一直翻到最后一条，按最热（默认）或最新排。每条带内容、星级（rating，1 到 5；ext.score 是 B 站的 10 分制分数）、时间和点赞数；ext 里有短评或长评、长评标题、看到第几话（如 看到第12话）和回复数。不含点评人。bilibili.list.bangumi_reviews 只给作品页上展示的 3 条短评和 3 条长评（带总数），这个接口给全部。没人点评的作品返回空。某页不满 20 条不代表到底。 | $0.022 / 次 | `GET /v1/bilibili/list/all_bangumi_reviews` |

## 快速开始

1. 在 [okdata 控制台](https://okdata.online/zh/signup/?src=gh-bilibili-api) 用邮箱注册，拿到 `okd_` 开头的 Key。
2. 调一次接口：

```bash
export OKDATA_API_KEY=okd_...
curl -G "https://api.okdata.online/v1/bilibili/search/videos" \
  -H "Authorization: Bearer $OKDATA_API_KEY" \
  --data-urlencode 'query=Claude Code 教程' \
  --data-urlencode 'since=2026-11-01'
```

Python 版在 [examples/quickstart.py](examples/quickstart.py)（只用标准库，会顺带演示翻页）：`python3 examples/quickstart.py`。

返回统一的结构：列表在 `data.items`，下一页用 `page.next_cursor` 传回 `cursor`，这次扣了多少钱在 `meta.billing.amount`，平台不提供的字段为 null 并在 `meta.unavailable` 里写明原因。

B站热搜榜不用翻页，一条命令取 50 条：

```bash
curl -G "https://api.okdata.online/v1/bilibili/trends/list" \
  -H "Authorization: Bearer $OKDATA_API_KEY"
```

### 真实输出（2026-11-24 实跑）

上面这条命令当天取回 50 条，前三条是：

```console
1  巴基斯坦航天员普通话自我介绍  1,937,986
2  蓝色星原涂山小玉PV  1,842,093
3  中国造出已知最冷人造物质  1,368,803
花费 $0.002
```

完整响应在 [examples/bilibili.trends.list.json](examples/bilibili.trends.list.json)（50 条，含每条的 `rank`、`name`、`heat` 和B站搜索链接）。榜单会变，以你调用时为准。

## 让 AI 直接用（MCP）

Claude Code：

```bash
claude mcp add --transport http --scope user okdata https://api.okdata.online/mcp --header "Authorization: Bearer $OKDATA_API_KEY"
```

Cursor、Cherry Studio、WorkBuddy 等支持远程 MCP 的客户端：

```json
{
  "mcpServers": {
    "okdata": {
      "url": "https://api.okdata.online/mcp",
      "headers": {
        "Authorization": "Bearer okd_..."
      }
    }
  }
}
```

接好以后直接用中文说需求，比如「B站视频搜索：Claude Code 教程、2026-11-01」。AI 会先用免费的 `find`、`describe` 找接口和看价格，再用 `call` 取数据。

## 常见问题

**要登录平台账号吗？** 不用。数据是公开内容，okdata 在服务端获取，你的账号完全不参与。

**怎么收费？** 每个接口单独定价，表里写的就是一次调用的价格；按条计费的接口按实际返回条数算。新注册的账户一般自带 $0.20 试用额度，没有订阅。价格页：https://okdata.online/zh/pricing/?src=gh-bilibili-api ，计费说明：https://okdata.online/zh/docs/billing/?src=gh-bilibili-api

**和官方开放平台有什么区别？** 官方开放平台只能读授权给你的账号自己的数据，而且要企业资质和审核；这里是平台上任何人都能看到的公开数据，比如搜索结果、别人的笔记或视频、评论、热榜。

**能翻页吗？** 列表接口每页一次调用，把 `page.next_cursor` 原样传回 `cursor` 就是下一页，24 小时内有效。

**出错了怎么办？** 每个错误都有固定的 `code`、中文说明 `message_zh`，以及会不会扣费（`charged`）和要不要重试（`retry`）。全部错误码：https://okdata.online/zh/docs/errors/?src=gh-bilibili-api

## English

Examples for the okdata Bilibili API: 65 live endpoints behind one API key, pay per call from $0.0025, no platform login or cookies. Sign up at https://okdata.online/signup/?src=gh-bilibili-api, docs at https://okdata.online/apis/?src=gh-bilibili-api, MCP at https://okdata.online/mcp/?src=gh-bilibili-api.

## License

MIT. The data comes from the okdata API; its terms apply to API use.
