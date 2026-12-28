# Surge

适用于 Surge iOS 和 Mac 的域名分流规则。策略组由使用者在本地指定。

| 服务 | 覆盖范围 | 规则集 | 可选模块 |
| --- | --- | --- | --- |
| Meta | Instagram、Facebook、Threads、Messenger、WhatsApp、Meta AI 和 Quest | [Meta.list](https://raw.githubusercontent.com/luvkigal/Surge/main/Rules/Meta.list) | [Meta.sgmodule](https://raw.githubusercontent.com/luvkigal/Surge/main/Modules/Meta.sgmodule) |
| OpenAI | ChatGPT、OpenAI API、静态资源及文件上传 | [OpenAI.list](https://raw.githubusercontent.com/luvkigal/Surge/main/Rules/OpenAI.list) | [OpenAI.sgmodule](https://raw.githubusercontent.com/luvkigal/Surge/main/Modules/OpenAI.sgmodule) |

同一服务只选下列一种方式接入。规则覆盖常用域名，部分共享服务和新域名可能需要另外核对。

## 可编辑配置

将所需行加入已有的 `[Rule]` 段，保留优先级更高的例外规则。把引用放在可能提前匹配的通用规则和 `FINAL` 之前。将 `MyPolicy` 换成当前配置中实际存在的策略组，两条规则可使用不同的策略。

```ini
RULE-SET,https://raw.githubusercontent.com/luvkigal/Surge/main/Rules/Meta.list,MyPolicy,update-interval=3600
RULE-SET,https://raw.githubusercontent.com/luvkigal/Surge/main/Rules/OpenAI.list,MyPolicy,update-interval=3600
```

## 托管配置

1. 复制上表中所需模块的链接，在 Surge 的模块管理中从 URL 安装。
2. 在模块参数 `policy` 中填入已有的策略组名称，再启用模块。模块规则会插在主配置的规则前面，请先检查是否影响已有例外。
3. 如果当前版本不支持模块参数，可在可编辑的关联配置中使用上面的规则集引用。

## 验证与更新

- 刷新对应 App，在 Surge 最近请求中核对域名、命中规则和实际策略。可用 `www.threads.com` 与 `chatgpt.com` 分别验证两组规则。
- 远程规则集的更新间隔设为 3600 秒。需要立即检查改动时，在 Surge 中刷新对应外部资源。模块本身有改动时，请另行更新模块。
- 需要恢复时，停用对应模块，或移除新加的 `RULE-SET` 引用。确认新规则符合预期后再调整旧规则。

## 维护

规则按服务保存在 [Rules](Rules/) 中，模块放在 [Modules](Modules/)，[Scripts](Scripts/) 预留给脚本。公开提交前检查差异，避免上传个人配置、订阅地址、密钥、证书和请求记录。

参考 [Surge 规则集](https://manual.nssurge.com/rules/ruleset.html) · [Surge 模块](https://manual.nssurge.com/profile/module.html) · [OpenAI 网络说明](https://help.openai.com/en/articles/9247338-network-recommendations-for-chatgpt-errors-on-web-and-apps)
