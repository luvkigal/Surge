# Surge

适用于 Surge iOS 和 Mac 的域名分流规则。策略组由使用者在本地指定。

| 服务 | 覆盖范围 | 规则集 | 可选模块 |
| --- | --- | --- | --- |
| Meta | Instagram、Facebook、Threads、Messenger、WhatsApp、Meta AI 和 Quest | [Meta.list](https://raw.githubusercontent.com/luvkigal/Surge/main/Rules/Meta.list) | [Meta.sgmodule](https://raw.githubusercontent.com/luvkigal/Surge/main/Modules/Meta.sgmodule) |
| OpenAI | ChatGPT、OpenAI API、静态资源及文件上传 | [OpenAI.list](https://raw.githubusercontent.com/luvkigal/Surge/main/Rules/OpenAI.list) | [OpenAI.sgmodule](https://raw.githubusercontent.com/luvkigal/Surge/main/Modules/OpenAI.sgmodule) |
| Google | 搜索、Gmail、Drive、地图、Google Play、Gemini、AI Studio、NotebookLM、YouTube 和 YouTube Music | [Google.list](https://raw.githubusercontent.com/luvkigal/Surge/main/Rules/Google.list) | [Google.sgmodule](https://raw.githubusercontent.com/luvkigal/Surge/main/Modules/Google.sgmodule) |

同一服务只选下列一种方式接入。规则覆盖常用域名，部分共享服务和新域名可能需要另外核对。

**Google、Gemini 和 YouTube 共用一个策略组。** 规则覆盖 YouTube 视频流与缩略图，也包括 `google.cn` 等地区站点。其他 App 调用 Google API、字体或图片时也可能命中。若主配置已有单独的 YouTube 或 Gemini 规则，启用此模块后，匹配的请求将优先走模块指定的策略。

## 可编辑配置

将所需行加入已有的 `[Rule]` 段，保留优先级更高的例外规则。把引用放在可能提前匹配的通用规则和 `FINAL` 之前。将 `MyPolicy` 换成当前配置中实际存在的策略组，各条规则可使用不同的策略。

```ini
RULE-SET,https://raw.githubusercontent.com/luvkigal/Surge/main/Rules/Meta.list,MyPolicy,update-interval=3600
RULE-SET,https://raw.githubusercontent.com/luvkigal/Surge/main/Rules/OpenAI.list,MyPolicy,update-interval=3600
RULE-SET,https://raw.githubusercontent.com/luvkigal/Surge/main/Rules/Google.list,MyPolicy,update-interval=3600
```

## 托管配置

1. 复制上表中所需模块的链接，在 Surge 的模块管理中从 URL 安装。
2. 在模块参数 `policy` 中填入已有的策略组名称，再启用模块。模块规则会插在主配置的规则前面，请先检查是否影响已有例外。
3. 如果当前版本不支持模块参数，可在可编辑的关联配置中使用上面的规则集引用。

## 验证与更新

- 刷新对应 App，在 Surge 最近请求中核对域名、命中规则和实际策略。可用 `www.threads.com` 与 `chatgpt.com` 分别验证 Meta 和 OpenAI。
- 验证 Google 时，分别打开 Google 搜索、Gemini 对话和 YouTube 视频。确认 `www.google.com`、`gemini.google.com`、`www.youtube.com` 和 `*.googlevideo.com` 命中同一策略组。视频播放时再检查媒体请求，避免只测试首页。
- 远程规则集的更新间隔设为 3600 秒。需要立即检查改动时，在 Surge 中刷新对应外部资源。模块本身有改动时，请另行更新模块。
- 需要恢复时，停用对应模块，或移除新加的 `RULE-SET` 引用。确认新规则符合预期后再调整旧规则。

## 维护

规则按服务保存在 [Rules](Rules/) 中，模块放在 [Modules](Modules/)，[Scripts](Scripts/) 预留给脚本。公开提交前检查差异，避免上传个人配置、订阅地址、密钥、证书和请求记录。

参考 [Surge 规则集](https://manual.nssurge.com/rules/ruleset.html) · [Surge 模块](https://manual.nssurge.com/profile/module.html) · [OpenAI 网络说明](https://help.openai.com/en/articles/9247338-network-recommendations-for-chatgpt-errors-on-web-and-apps)

Google 域名参考 [地区站点](https://www.google.com/supported_domains) · [Workspace](https://knowledge.workspace.google.com/admin/getting-started/set-up-a-google-workspace-host-name-allowlist) · [Gemini API](https://ai.google.dev/api) · [Google Maps](https://developers.google.com/maps/domains) · [YouTube](https://knowledge.workspace.google.com/admin/youtube/control-youtube-content-available-to-users)
