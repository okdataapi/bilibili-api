# B站数据接口（Bilibili API）：视频搜索、评论、UP 主、热门、字幕

**B站数据 API · 哔哩哔哩视频搜索 · B站评论采集 · UP 主数据 · B站热门榜 · B站字幕。**

这个仓库是 [okdata](https://okdata.online/zh/?src=gh-bilibili-api) 的B站接口示例：22 个接口在线可用，一个 API Key 调用，按次计费（$0.0025 起），不用订阅。不用登录平台账号，不用 Cookie，不开浏览器，所以也不存在账号被风控的问题。

[免费注册拿 Key（新 key 自带 $0.20 试用额度）](https://okdata.online/zh/signup/?src=gh-bilibili-api) · [全部接口文档](https://okdata.online/zh/apis/?src=gh-bilibili-api) · [接入 AI（MCP）](https://okdata.online/zh/mcp/?src=gh-bilibili-api)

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

**怎么收费？** 每个接口单独定价，表里写的就是一次调用的价格；按条计费的接口按实际返回条数算。新 key 自带 $0.20 试用额度，没有订阅。价格页：https://okdata.online/zh/pricing/?src=gh-bilibili-api ，计费说明：https://okdata.online/zh/docs/billing/?src=gh-bilibili-api

**和官方开放平台有什么区别？** 官方开放平台只能读授权给你的账号自己的数据，而且要企业资质和审核；这里是平台上任何人都能看到的公开数据，比如搜索结果、别人的笔记或视频、评论、热榜。

**能翻页吗？** 列表接口每页一次调用，把 `page.next_cursor` 原样传回 `cursor` 就是下一页，24 小时内有效。

**出错了怎么办？** 每个错误都有固定的 `code`、中文说明 `message_zh`，以及会不会扣费（`charged`）和要不要重试（`retry`）。全部错误码：https://okdata.online/zh/docs/errors/?src=gh-bilibili-api

## English

Examples for the okdata Bilibili API: 22 live endpoints behind one API key, pay per call from $0.0025, no platform login or cookies. Sign up at https://okdata.online/signup/?src=gh-bilibili-api, docs at https://okdata.online/apis/?src=gh-bilibili-api, MCP at https://okdata.online/mcp/?src=gh-bilibili-api.

## License

MIT. The data comes from the okdata API; its terms apply to API use.
