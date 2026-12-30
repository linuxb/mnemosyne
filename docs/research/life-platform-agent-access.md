# 生活平台接入 AI agent 调研

> 信息截至 2026-12-30。目标：让 Claude、Codex、Antigravity 都能用上淘宝、美团、携程这类生活平台，优先官方、免费、个人可申请的方式。

## 1. 结论

**能接，但各平台差别很大。**

- **地图、打车、机酒查询、麦当劳和瑞幸点单**：个人已经有官方接口可用。
- **淘宝、京东、拼多多**：没有找到个人能用来下单或查自己订单的官方接口，目前只能查价格。
- **美团**：有官方工具，但没有找到能点外卖的。
- **携程**：个人可以申请，但名额有限，只能查询，不能预订。
- **几乎所有平台都把付款留给本人**：工具生成订单或链接，由你确认付款。打车是例外，见第 5 节。

官方接口有两种形式：

| 形式 | 是什么 | 哪里能用 |
|---|---|---|
| **MCP** | 给 AI 用的统一插座，填一个网址就能连 | 三个 agent 都支持 |
| **CLI + Skill** | CLI 是在电脑上运行的命令行工具，Skill 是教 AI 怎么用它的说明书 | 只能在本机的 agent 里用，网页版和云端版通常不行 |

**可信度标记**

- ✅ 读过官方页面、官方代码仓库，或直接连过官方地址
- 🟡 只有第三方说法，使用前需要自己确认
- ❓ 没查到。没查到不等于不存在

本次没有注册、登录或下过单，所以 ✅ 表示“官方是这么写的”，不表示“完整流程已跑通”。

## 2. 推荐的接入顺序

按“免费、门槛低、风险小”排序。前三个不需要密钥，可以先用来验证三个 agent 都能连通。

| 顺序 | 平台 | 用来做什么 | 个人门槛 | 费用 |
|---|---|---|---|---|
| 1 | 粉象生活 MCP | 查淘宝、京东、唯品会的到手价和历史价 | 无需密钥 | 免费，每分钟 60 次 |
| 2 | 飞猪 FlyAI | 查机票、火车票、酒店 | 无需密钥 | 未见收费，额度未公布 |
| 3 | 12306-mcp（社区项目） | 查余票、经停、中转 | 无需登录 | 免费 |
| 4 | 高德地图 MCP | 找地点、规划路线、查天气 | 个人认证开发者 | 每月搜索 5,000 次，路线等 15 万次 |
| 5 | 麦当劳 MCP | 领券、点餐、外送 | 手机号 | 未见收费 |
| 6 | 滴滴 MCP | 估价、叫车 | 滴滴个人账号 | 未见接口收费，车费照付 |
| 7 | 微信读书 Skill | 查书架、划线、阅读时长 | 微信读书账号 | 未见收费 |
| 8 | 携程问道 | 旅行咨询和查询 | 携程账号，名额有限 | ❓ |

## 3. 各平台明细

### 购物

| 平台 | 官方接口 | 个人能否用 | 能做什么 | 可信度 |
|---|---|---|---|---|
| 淘宝、天猫 | 桌面版 MCP，[2026-10-22 起暂时下线](https://jianghu.taobao.com/detail/47301_94927182)，恢复时间待定 | 现在不能 | 下线前可搜索、加购、看订单页 | ✅ |
| 京东 | [联盟接口](https://mcpcoverage.com/)，面向推广者 | 能，但不适合买家 | 查商品和佣金，看不到自己的购物订单 | 🟡 |
| 拼多多 | [多多进宝接口](https://mcpcoverage.com/)，面向推广者 | 能，但不适合买家 | 同上 | 🟡 |
| 唯品会 | [官方 Skill](https://github.com/vipshop/vipshop-ai-skills)，2026-04-24 后没有更新 | 能，扫码登录 | 搜索、详情、促销；下单“待开发” | ✅ |
| 1688 | [Skill Hub](https://clawhub.1688.com/)，面向商家采购 | ❓ | 找货、店铺管理 | ✅ |
| 闲鱼、抖音商城、得物 | 没找到买家接口 | — | — | ❓ |
| **粉象生活**（返利 App） | [官方 MCP](https://github.com/fenxianglife-ai/fenxianglife-skills) `https://api.fenxianglife.com/njia/mcp` | 能 | 到手价、历史价、同款比价；只读。拼多多和抖音的链接解析不了 | ✅ |
| **什么值得买** | [海纳 MCP](https://github.com/uuuuuuu33/muse-china-shopping) | 手机号申请，需审核 | 跨平台搜索、好价、评论；只读。测试额度约每天 1,000 次 | 🟡 |

粉象靠返利盈利，推荐结果和购买链接可能带有它自己的推广利益，比价时不要只看它一家。

### 吃喝和本地生活

| 平台 | 官方接口 | 个人能否用 | 能做什么 | 可信度 |
|---|---|---|---|---|
| **麦当劳中国** | [MCP](https://github.com/M-China/mcd-mcp-server) `https://mcp.mcd.cn` | 能，手机号登录领密钥；仅中国大陆 | 查菜单、领券、外送或自取下单，返回付款链接 | ✅ |
| **瑞幸** | MCP `https://gwmcp.lkcoffee.com/order/user/mcp` | [据用户实测](https://jishuzhan.net/article/2064622360598228994)能，手机号登录 | 自取下单，扫码付款；不支持外送 | 🟡 地址有响应，其余为用户反馈 |
| **美团跑腿** | [官方 Skill](https://github.com/meituan/MT-Paotui-For-Client) | 美团 App 扫码登录 | 帮取送、帮买，创建真实订单，15 分钟内由本人付款 | ✅ 但有限制，见下 |
| **美团酒旅** | [官方 CLI](https://www.npmjs.com/package/@meituan-travel/ht-ai) | 需要密钥，[据报道](https://qclaw.qq.com/docs/210805139605942272)个人实名后可领 | 查机票、酒店、火车票、景点 | 工具 ✅ 资格 🟡 |
| 美团外卖 | 没找到官方接口 | — | — | ❓ |
| 大众点评 | 没找到 | — | — | ❓ |
| 饿了么、淘宝闪购 | [35 个 MCP](https://finance.sina.com.cn/tech/roll/2026-08-05/doc-inimfshr4750491.shtml)，面向商家 | 不能 | 顾客只能在千问 App 里点 | 🟡 |
| 肯德基、蜜雪冰城 | 只接入了千问 App | 不能 | — | 🟡 |
| 盒马、叮咚、山姆、星巴克中国、喜茶、猫眼、淘票票、大麦、58、贝壳 | 没找到 | — | — | ❓ |

**美团跑腿的限制：** 官方说明要求调用它的 AI 助手“已在中国大陆完成安全备案”。Claude、Codex、Antigravity 很可能不满足，使用前请自行判断。

### 出行

| 平台 | 官方接口 | 个人能否用 | 能做什么 | 可信度 |
|---|---|---|---|---|
| **携程** | [携程问道](https://www.ctrip.com/wendao/openclaw)，不是 MCP | 能申请，测试期名额有限 | 旅行查询和建议；[条款写明](https://contents.ctrip.com/activitysetupapp/mkt/index/wendaotc)不能预订、更改或取消 | ✅ 当前是否有名额 ❓ |
| Trip.com | [MCP](https://github.com/Trip-com-Group/trip-deals-plugin)，搜索暂停中 | 现在不能 | 目前返回的工具列表是空的 | ✅ 仓库是否官方未完全证实 |
| **飞猪** | [FlyAI](https://github.com/alibaba-flyai/flyai-skill)，CLI + Skill | 能，无需密钥 | 查机票、火车票、酒店、景点，返回预订链接 | ✅ |
| **途牛** | [MCP 和 CLI](https://open.tuniu.com/mcp/docs/) | 能，手机号账号 | 能创建机酒、火车票等订单，用链接付款；[每分钟 5 次、每天 50 次](https://open.tuniu.com/mcp/docs/guide/ratelimit.html) | ✅ |
| **滴滴** | [MCP](https://mcp.didichuxing.com/api.md) `https://mcp.didichuxing.com/mcp-servers?key=` | 能，个人账号自助领密钥 | 估价、**真实叫车**、查单、取消 | ✅ |
| **曹操出行** | [MCP](https://toa.caocaokeji.cn/workbench/business/kb/docs/selftest-doc.md) | 能，需开通免密支付 | **真实叫车并支付** | ✅ |
| **哈啰顺风车** | [MCP](https://aiopen.hellobike.com/) | 能，手机号 | **真实下单** | ✅ |
| 飞常准 | [MCP](https://ai.variflight.com/llms.txt) | 能 | 航班动态、高铁时刻；送 50 元额度，之后付费 | ✅ |
| 同程 | [程心 Skill](https://clawhub.ai/tongcheng-ai/chengxin) | App 内领激活码 | 查询，返回链接 | 🟡 |
| **12306** | 没找到官方接口 | — | 社区项目 [12306-mcp](https://github.com/Joooook/12306-mcp) 可查票，不用登录 | 项目 ✅ |
| 去哪儿、马蜂窝、航旅纵横、华住、锦江、亚朵 | 没找到 | — | — | ❓ |

出国场景：

- **Kiwi.com**：`https://mcp.kiwi.com/`，无需密钥，查机票并返回预订链接。✅
- **[Booking.com](https://developers.booking.com/mcp/booking-connector/about)**：可在 Claude 网页版、桌面版和手机版查酒店，官方写明不支持 Claude Code。✅
- **Expedia、Uber**：Claude 有官方连接器，但只面向美国用户或美国行程。✅
- **Airbnb**：没有官方接口。社区项目 [mcp-server-airbnb](https://github.com/openbnb-org/mcp-server-airbnb) 可以免登录搜房源。

### 地图、支付和快递

| 平台 | 官方接口 | 个人能否用 | 免费额度或限制 | 可信度 |
|---|---|---|---|---|
| **高德地图** | [MCP](https://lbs.amap.com/api/mcp-server/gettingstarted) `https://mcp.amap.com/mcp?key=` | 个人认证开发者，非商业用途 | [每月](https://lbs.amap.com/upgrade)搜索 5,000、天气 5,000、路线等 15 万次 | ✅ |
| 高德打车 | [Skill 和 MCP](https://github.com/AMap-Web/amap-ride-hailing-skill) | 需在 App 内开通免密支付 | **真实叫车** | ✅ |
| 腾讯地图 | [MCP](https://lbs.qq.com/service/MCPServer/MCPServerGuide/userGuide) | 个人开发者 | [每天](https://lbs.qq.com/quotaImprove)地点搜索 200 次，路线 6,000 次 | ✅ |
| 百度地图 | [MCP](https://lbs.baidu.com/faq/api?title=mcpserver/quickstart) | 需要服务端密钥 | 个人额度 ❓ | ✅ |
| **支付宝** | [Agent Pay](https://aipay.alipay.com/products/office-agent-pay.md)，CLI + Skill | 能，每笔都需本人授权 | 官方支持名单有 Claude、Claude Code、Codex CLI，没有 Antigravity | ✅ |
| 微信支付 | [官方 Skill](https://github.com/wechatpay-apiv3/wechatpay-skills) 面向商户 | 个人用的“AI 专属卡”发布时只支持 WorkBuddy | — | 商户 ✅ 个人 🟡 |
| **快递100** | [用户版 Skill](https://github.com/kuaidi100-api/kuaidi100-user-skill) | 能，微信小程序里领密钥 | 额度 ❓ | ✅ |
| 顺丰、菜鸟 | 没找到 | — | 可用快递100 代替 | ❓ |

### 内容、音乐、家居和办公

| 平台 | 官方接口 | 个人能否用 | 说明 | 可信度 |
|---|---|---|---|---|
| **微信读书** | [Skill](https://github.com/Tencent/WeChatReading) | 能 | 读自己的书架、划线、阅读统计 | ✅ |
| QQ 音乐 | [Skill](https://github.com/tencentmusic/qqmusic-skills) | 能 | 搜索、推荐、听歌报告 | ✅ |
| 网易云音乐 | [CLI](https://github.com/NetEase/skills) | 能，需个人入驻 | 搜索、歌单、播放 | ✅ |
| 抖音 | [CLI + Skill](https://lf-aihub.douyinpic.com/obj/developer/douyin-open-cli/douyin-open-cli-installation-guide.md) | 扫码登录 | 据报道只支持个人账号，授权一次管 1 天 | 安装 ✅ 能力 🟡 |
| **米家** | [小米官方 Home Assistant 集成](https://github.com/XiaoMi/ha_xiaomi_home) + [Home Assistant 官方 MCP](https://www.home-assistant.io/integrations/mcp_server/) | 能，需要自己运行 Home Assistant（一套开源智能家居中枢） | 不支持蓝牙和红外设备 | ✅ |
| 飞书 | [CLI + Skill](https://github.com/larksuite/cli) | 能 | 消息、文档、日历、任务 | ✅ |
| 腾讯文档 | [MCP](https://docs.qq.com/open/document/mcp/) | 能 | 每天 2,000 次免费 | ✅ |
| 微信 | [ClawBot 插件](https://github.com/Tencent/openclaw-weixin) | 部分 | 只能和自己的机器人聊天，不能读好友聊天；官方只写了 OpenClaw 的用法 | ✅ |
| 小红书、B站、豆瓣 | 没找到个人可用的 | — | 非官方工具风险见第 5 节 | ❓ |

## 4. 怎样接进三个 agent

写法来自三家官方文档，尚未在本机实测。

### 能力差别

| | Claude Code | Codex（命令行、桌面版） | Antigravity |
|---|---|---|---|
| MCP 配置文件 | `~/.claude.json` | `~/.codex/config.toml` | `~/.gemini/config/mcp_config.json` |
| 网址字段 | `url`，同时要写 `type` | `url` | `serverUrl` |
| Skill 目录 | `~/.claude/skills/` | `~/.agents/skills/` | `~/.agents/skills/` |
| 官方文档 | [MCP](https://code.claude.com/docs/en/mcp.md) | [MCP](https://learn.chatgpt.com/docs/extend/mcp.md) | [MCP](https://antigravity.google/docs/mcp/) |

- **claude.ai 网页版**：只能连公网地址，连不到电脑上的本地工具。
- **ChatGPT 网页版**：不能填自定义密钥，官方只对 Business、Enterprise 和 Edu 开放自定义 MCP。
- **Antigravity**：官方[支持地区](https://antigravity.google/docs/faq/)不含中国大陆。它不支持旧式 SSE 地址，遇到以 `/sse` 结尾的地址要换成 `/mcp` 版本。

### 示例：粉象（无密钥）和麦当劳（有密钥）

Claude Code：

```bash
claude mcp add --transport http --scope user fenxiang https://api.fenxianglife.com/njia/mcp
```

```bash
claude mcp add --transport http --scope user mcd https://mcp.mcd.cn --header 'Authorization: Bearer ${MCD_TOKEN}'
```

Codex，写入 `~/.codex/config.toml`：

```toml
[mcp_servers.fenxiang]
url = "https://api.fenxianglife.com/njia/mcp"

[mcp_servers.mcd]
url = "https://mcp.mcd.cn"
bearer_token_env_var = "MCD_TOKEN"
```

Antigravity，写入 `~/.gemini/config/mcp_config.json`：

```json
{
  "mcpServers": {
    "fenxiang": { "serverUrl": "https://api.fenxianglife.com/njia/mcp" },
    "mcd": {
      "serverUrl": "https://mcp.mcd.cn",
      "headers": { "Authorization": "Bearer 你的密钥" }
    }
  }
}
```

### 一份 Skill，三家共用

把 Skill 放在 `~/.agents/skills/`，Codex 和 Antigravity 会直接读取，Claude Code 加一个快捷方式即可。以飞猪为例，先安装它的命令行工具：

```bash
npm i -g @fly-ai/flyai-cli
```

再把[官方仓库](https://github.com/alibaba-flyai/flyai-skill)里的 `skills/flyai` 文件夹复制到 `~/.agents/skills/flyai`，然后运行：

```bash
ln -s ~/.agents/skills/flyai ~/.claude/skills/flyai
```

### 要不要统一网关

网关像一个前台：agent 只连它，由它转接各个平台。服务少的时候不需要，直接在三家各配一次更省事。等列表变长、重复配置开始烦人，再考虑 [agentgateway](https://github.com/agentgateway/agentgateway)（开源，仍在活跃更新）。[MetaMCP](https://github.com/metatool-ai/metamcp) 已归档，不建议新用。

不要把网关直接暴露到公网，它保管着所有平台的密钥。

## 5. 风险和使用规则

**会直接花钱的工具要先确认**

- 滴滴、曹操、哈啰和高德打车会产生真实订单，取消也可能收费。
- 麦当劳的积分商城下单会直接扣积分。
- 建议先关掉下单工具，只留查询。例如滴滴在 Codex 里设置 `disabled_tools = ["taxi_create_order"]`。

**密钥等于账号**

- 滴滴、曹操、高德打车的密钥能以你的身份下单，不要提交到 Git，也不要发给别人。
- 高德、滴滴的密钥写在网址里，容易随日志或截图泄露。Claude Code 可以在网址里写 `${变量名}`，避免明文保存；Codex 和 Antigravity 的文档没有写明支持。

**没有官方接口时**

可以让 agent 操作你已经登录的浏览器，查询和填单交给它，提交和付款自己来。风险从低到高：

1. 官方 MCP、CLI、Skill
2. 免登录的只读查询，例如 12306 查票
3. 操作已登录的浏览器
4. 导入完整 Cookie（浏览器里的登录凭证）
5. 自动抢票、自动发帖、模拟微信操作

已知的平台态度：

- **小红书**：[据报道](https://m.gmw.cn/2026-03/10/content_1304371172.htm)，用 AI 托管工具注册、发布或互动的账号会被封禁。
- **微信**：[据报道](https://ithome.com/1/036/601.htm)，禁止模拟按键、自动化脚本和自制通信协议。
- **美团**：[用户协议](https://rules-center.meituan.com/m/detail/guize/4)禁止未经授权的第三方工具影响服务，也禁止用机器人抓取内容。
- **12306**：[服务条款](https://www.12306.cn/mormhweb/gljd/wzls/)要求不要把密码交给第三方。不要用索要密码或自动抢票的工具。

没有找到普通用户因使用官方接口被封号的案例。

## 6. 还需要本人确认的事

| 事项 | 怎样确认 |
|---|---|
| 携程问道现在有没有名额 | 登录[申请页](https://www.ctrip.com/wendao/openclaw)查看 |
| 美团 11 个 MCP 分别是什么，哪些对个人开放 | 登录[美团开发者中心](https://developer.meituan.com/ai-hub/mcp-list)查看 |
| 瑞幸的正式条款和调用上限 | 登录瑞幸开放平台查看 |
| 非中国大陆手机号能否注册 | 多数平台没有写明，需要逐个尝试 |
| 淘宝桌面版 MCP 何时恢复 | 留意[官方通知](https://jianghu.taobao.com/detail/47301_94927182) |
