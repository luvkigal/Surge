# Surge

适用于 Surge iOS 和 Mac 的域名、IP 网段及 ASN 分流规则。策略组由使用者在本地指定。

| 服务 | 覆盖范围 | 规则集 | 可选模块 |
| --- | --- | --- | --- |
| Meta | Instagram、Facebook、Threads、Messenger、WhatsApp、Meta AI 和 Quest | [Meta.list](https://raw.githubusercontent.com/luvkigal/Surge/main/Rules/Meta.list) | [Meta.sgmodule](https://raw.githubusercontent.com/luvkigal/Surge/main/Modules/Meta.sgmodule) |
| OpenAI | ChatGPT、OpenAI API、静态资源及文件上传 | [OpenAI.list](https://raw.githubusercontent.com/luvkigal/Surge/main/Rules/OpenAI.list) | [OpenAI.sgmodule](https://raw.githubusercontent.com/luvkigal/Surge/main/Modules/OpenAI.sgmodule) |
| Google | 搜索、Gmail、Drive、地图、Google Play、Gemini、AI Studio、NotebookLM、YouTube 和 YouTube Music | [Google.list](https://raw.githubusercontent.com/luvkigal/Surge/main/Rules/Google.list) | [Google.sgmodule](https://raw.githubusercontent.com/luvkigal/Surge/main/Modules/Google.sgmodule) |
| PayPal | PayPal 支付、登录、API、地区入口和静态资源 | [PayPal.list](https://raw.githubusercontent.com/luvkigal/Surge/main/Rules/PayPal.list) | [PayPal.sgmodule](https://raw.githubusercontent.com/luvkigal/Surge/main/Modules/PayPal.sgmodule) |
| Microsoft | Microsoft 365、Outlook、OneDrive、Teams、Bing、Copilot、Windows、Azure 与 Xbox | [Microsoft.list](https://raw.githubusercontent.com/luvkigal/Surge/main/Rules/Microsoft.list) | [Microsoft.sgmodule](https://raw.githubusercontent.com/luvkigal/Surge/main/Modules/Microsoft.sgmodule) |
| Telegram | Telegram 域名与官方 IPv4、IPv6 网段，推荐先用此版 | [Telegram.list](https://raw.githubusercontent.com/luvkigal/Surge/main/Rules/Telegram.list) | [Telegram.sgmodule](https://raw.githubusercontent.com/luvkigal/Surge/main/Modules/Telegram.sgmodule) |
| TelegramASN | Telegram 域名与 5 个 ASN，供替换 Telegram 版 | [TelegramASN.list](https://raw.githubusercontent.com/luvkigal/Surge/main/Rules/TelegramASN.list) | [TelegramASN.sgmodule](https://raw.githubusercontent.com/luvkigal/Surge/main/Modules/TelegramASN.sgmodule) |
| ChinaMedia | 哔哩哔哩、爱奇艺、优酷、腾讯视频、芒果 TV、抖音、直播、音乐与播客 | [ChinaMedia.list](https://raw.githubusercontent.com/luvkigal/Surge/main/Rules/ChinaMedia.list) | [ChinaMedia.sgmodule](https://raw.githubusercontent.com/luvkigal/Surge/main/Modules/ChinaMedia.sgmodule) |
| China | 中国大陆常用域名及地区后缀 | [China.list](https://raw.githubusercontent.com/luvkigal/Surge/main/Rules/China.list) | [China.sgmodule](https://raw.githubusercontent.com/luvkigal/Surge/main/Modules/China.sgmodule) |
| ChinaCIDR | 中国大陆 IPv4、IPv6 路由前缀，推荐作为 IP 补充 | [ChinaCIDR.list](https://raw.githubusercontent.com/luvkigal/Surge/main/Rules/ChinaCIDR.list) | [ChinaCIDR.sgmodule](https://raw.githubusercontent.com/luvkigal/Surge/main/Modules/ChinaCIDR.sgmodule) |
| ChinaASN | 中国大陆自治系统编号，供替换 ChinaCIDR 版 | [ChinaASN.list](https://raw.githubusercontent.com/luvkigal/Surge/main/Rules/ChinaASN.list) | [ChinaASN.sgmodule](https://raw.githubusercontent.com/luvkigal/Surge/main/Modules/ChinaASN.sgmodule) |

同一服务只选下列一种方式接入。规则覆盖常用域名，部分共享服务和新域名可能需要另外核对。

## 选择规则

- **Telegram** 优先使用 `Telegram`，同时匹配域名和官方网络地址。`TelegramASN` 提供另一种匹配方式，二选一即可。
- **国内分流** 可选 `China` 加 `ChinaCIDR`。需要独立指定音视频策略时，把 `ChinaMedia` 放在 `China` 之前。若偏好按运营商匹配，可用 `ChinaASN` 替换 `ChinaCIDR`。
- **优先级** 先放个人例外和各服务专用规则，再放国内通用域名，最后放 IP 规则和 `FINAL`。网段和 ASN 均带 `no-resolve`，不会为了匹配而主动解析域名。若请求只有尚未解析的域名，仍需依靠域名规则。
- **Microsoft** 覆盖微软 Copilot。GitHub、GitHub Copilot 与 npm 的专用域名仍由原配置决定。

**Google、Gemini 和 YouTube 共用一个策略组。** 规则覆盖 YouTube 视频流与缩略图，也包括 `google.cn` 等地区站点。其他 App 调用 Google API、字体或图片时也可能命中。若主配置已有单独的 YouTube 或 Gemini 规则，启用此模块后，匹配的请求将优先走模块指定的策略。

## 可编辑配置

将所需行加入已有的 `[Rule]` 段，保留优先级更高的例外规则。把引用放在可能提前匹配的通用规则和 `FINAL` 之前。将 `MyPolicy` 换成已有的策略组名，各服务可分别设置。示例中假设国内服务使用 `DIRECT`，可按需替换。

```ini
RULE-SET,https://raw.githubusercontent.com/luvkigal/Surge/main/Rules/Meta.list,MyPolicy,update-interval=3600
RULE-SET,https://raw.githubusercontent.com/luvkigal/Surge/main/Rules/OpenAI.list,MyPolicy,update-interval=3600
RULE-SET,https://raw.githubusercontent.com/luvkigal/Surge/main/Rules/Google.list,MyPolicy,update-interval=3600
RULE-SET,https://raw.githubusercontent.com/luvkigal/Surge/main/Rules/PayPal.list,MyPolicy,update-interval=3600
RULE-SET,https://raw.githubusercontent.com/luvkigal/Surge/main/Rules/Microsoft.list,MyPolicy,update-interval=3600
RULE-SET,https://raw.githubusercontent.com/luvkigal/Surge/main/Rules/Telegram.list,MyPolicy,no-resolve,update-interval=3600
RULE-SET,https://raw.githubusercontent.com/luvkigal/Surge/main/Rules/ChinaMedia.list,DIRECT,update-interval=3600
RULE-SET,https://raw.githubusercontent.com/luvkigal/Surge/main/Rules/China.list,DIRECT,update-interval=3600
RULE-SET,https://raw.githubusercontent.com/luvkigal/Surge/main/Rules/ChinaCIDR.list,DIRECT,no-resolve,update-interval=3600
```

如选用 ASN 版本，用对应行替换上面的 `Telegram.list` 或 `ChinaCIDR.list` 引用。

```ini
RULE-SET,https://raw.githubusercontent.com/luvkigal/Surge/main/Rules/TelegramASN.list,MyPolicy,no-resolve,update-interval=3600
RULE-SET,https://raw.githubusercontent.com/luvkigal/Surge/main/Rules/ChinaASN.list,DIRECT,no-resolve,update-interval=3600
```

## 托管配置

1. 复制上表中所需模块的链接，在 Surge 的模块管理中从 URL 安装。
2. 在模块参数 `policy` 中填入已有的策略组名称或 `DIRECT`，再启用模块。模块规则会插在主配置的规则前面，请先检查是否影响已有例外。
3. 如果当前版本不支持模块参数，可在可编辑的关联配置中使用上面的规则集引用。

## 验证与更新

- 刷新对应 App，在 Surge 最近请求中核对域名、命中规则和实际策略。可用 `www.threads.com` 与 `chatgpt.com` 分别验证 Meta 和 OpenAI。
- 验证 Google 时，分别打开 Google 搜索、Gemini 对话和 YouTube 视频。确认 `www.google.com`、`gemini.google.com`、`www.youtube.com` 和 `*.googlevideo.com` 命中同一策略组。视频播放时再检查媒体请求，避免只测试首页。
- 验证专用分流时，可查看 `www.paypal.com`、`login.microsoftonline.com`、`web.telegram.org` 和 `www.bilibili.com` 的命中结果。再用 `www.baidu.com` 检查通用 China。Telegram 客户端可能直接连接 IP，也请检查请求详情中的网段或 ASN。
- 远程规则集的更新间隔设为 3600 秒。需要立即检查改动时，在 Surge 中刷新对应外部资源。模块本身有改动时，请另行更新模块。
- 需要恢复时，停用对应模块，或移除新加的 `RULE-SET` 引用。确认新规则符合预期后再调整旧规则。

## 维护

[查看规则来源、数据版本及许可](Rules/README.md)。外部数据按需手动更新。Surge 刷新时读取本仓库已发布的版本。

规则按服务保存在 [Rules](Rules/) 中，模块放在 [Modules](Modules/)，[Scripts](Scripts/) 预留给脚本。公开提交前检查差异，避免上传个人配置、订阅地址、密钥、证书和请求记录。

参考 [Surge 规则集](https://manual.nssurge.com/rules/ruleset.html) · [Surge 模块](https://manual.nssurge.com/profile/module.html) · [OpenAI 网络说明](https://help.openai.com/en/articles/9247338-network-recommendations-for-chatgpt-errors-on-web-and-apps)

Google 域名参考 [地区站点](https://www.google.com/supported_domains) · [Workspace](https://knowledge.workspace.google.com/admin/getting-started/set-up-a-google-workspace-host-name-allowlist) · [Gemini API](https://ai.google.dev/api) · [Google Maps](https://developers.google.com/maps/domains) · [YouTube](https://knowledge.workspace.google.com/admin/youtube/control-youtube-content-available-to-users)
