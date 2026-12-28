# 中国大陆、PayPal、Microsoft 和 Telegram 分流规则

分类和文件名参考 [Rabbit-Spec/Surge 的 Rules 目录](https://github.com/Rabbit-Spec/Surge/tree/c4abeb4eb6fd8ef44013bdab2eba67d3f1cd7797/Rules)。本批规则于 2026-12-28 根据下方公开数据独立整理，未引入参考仓库维护者的个人直连例外。数据按需手动更新，Surge 只从本仓库读取已发布的版本。

[查看接入示例和模块链接](../README.md)

## 选择规则

| 规则集 | 条数 | 用途 |
| --- | ---: | --- |
| [PayPal](PayPal.list) | 14 | 支付页、账户、接口、静态资源与地区入口。按域名后缀匹配，避免匹配名称中恰好带有 PayPal 的第三方站点。 |
| [Microsoft](Microsoft.list) | 142 | 登录、Microsoft 365、Teams、OneDrive、Bing、Copilot、Windows、Azure、开发工具及 Xbox。保留 GitHub、npm 的专用域名给其他规则，避免笼统匹配共享云服务域名。 |
| [Telegram](Telegram.list) | 29 | 15 个域名后缀和官方的 9 段 IPv4、5 段 IPv6。建议优先使用。 |
| [TelegramASN](TelegramASN.list) | 20 | 同一组域名加 5 个自治系统编号，可替换 Telegram。 |
| [ChinaMedia](ChinaMedia.list) | 297 | 国内视频、音乐、播客和直播。腾讯视频、QQ 音乐、网易云音乐等按业务子域名匹配。 |
| [China](China.list) | 107,554 | 常用国内域名、带例外条件的 `.cn` 和中文地区后缀。 |
| [ChinaCIDR](ChinaCIDR.list) | 5,398 | 国内路由前缀，含 4,109 段 IPv4 与 1,289 段 IPv6。 |
| [ChinaASN](ChinaASN.list) | 5,274 | 用自治系统编号匹配网络，可替换 ChinaCIDR。 |

- 需要不同策略时，先放各服务的专用规则，再放 `ChinaMedia` 和 `China`。例如 `v.qq.com` 同时属于腾讯视频和通用的 `qq.com`。
- `ChinaCIDR` 与 `ChinaASN` 的覆盖不同。建议先用网段版。ASN 版依赖本机的 ASN 数据库，一个运营商的网络可能跨地区。两者都不能保证识别服务器的实际地理位置。
- 网段与 ASN 使用 [no-resolve](https://manual.nssurge.com/rules/ruleset.html)，不会为匹配主动发起 DNS 查询。只有域名且还没有解析结果时，请靠域名规则分流。
- 如主配置对部分域名已有特殊处理，安装模块后请检查规则优先级。模块仅引用对应规则集，不包含节点、证书、脚本或解密配置。

## 数据版本与处理

| 来源 | 使用方式 |
| --- | --- |
| [felixonmars/dnsmasq-china-list · 域名数据](https://github.com/felixonmars/dnsmasq-china-list/blob/cec9ce1eb38bc8feced1282cf494a82e4e8b1e5f/accelerated-domains.china.conf) | China 提取有效域名，去掉 DNS 地址、重复项和已被上级后缀覆盖的条目。`.cn` 的逻辑规则排除了本仓库 Google、Microsoft、PayPal 的 18 个地区后缀。 |
| [gaoyifan/china-operator-ip · china46.txt](https://github.com/gaoyifan/china-operator-ip/blob/aacde8b11d4b545105e5257817d3e5be64f07b23/china46.txt) | ChinaCIDR 将 IPv4 和 IPv6 路由前缀分别转换为 `IP-CIDR` 与 `IP-CIDR6`。 |
| [xingpingcn/china-mainland-asn · asn_txt](https://github.com/xingpingcn/china-mainland-asn/tree/81dc018b77c5c44fa692078c814528bf78150b22/asn_txt) | ChinaASN 汇总运营商、教育科研网与其他网络编号，去重并排除 AS45102、AS142111 和 AS24424，以减少跨境网络和 Google 服务误匹配。 |
| [v2fly/domain-list-community · 服务域名](https://github.com/v2fly/domain-list-community/tree/a7c1bf078fcf19d9853a74b913b1be8acbf2b9e6/data) | 选取国内音视频平台、PayPal、Microsoft 与 Telegram 的常用域名，并按服务范围筛选和补充。 |
| [PayPal REST API](https://developer.paypal.com/api/rest/requests/) · [支付链接与按钮](https://developer.paypal.com/payment-links-buttons/troubleshooting/) · [Microsoft 365 网络终结点](https://learn.microsoft.com/en-us/microsoft-365/enterprise/urls-and-ip-address-ranges) | 核对支付、登录与办公服务的域名。 |
| [Telegram 链接](https://core.telegram.org/api/links) · [官方网段](https://core.telegram.org/resources/cidr.txt) · [Telegram Messenger 的 ASN](https://bgp.he.net/search?commit=Search&search%5Bsearch%5D=Telegram+Messenger+Inc) | 两版共用域名。网段版使用官方前缀，ASN 版使用 AS44907、AS59930、AS62014、AS62041、AS211157。 |

## 上游许可

felixonmars/dnsmasq-china-list 的域名数据由 Felix Yan 提供，Copyright © 2013 Felix Yan，按 [WTFPL v2](https://github.com/felixonmars/dnsmasq-china-list/blob/cec9ce1eb38bc8feced1282cf494a82e4e8b1e5f/LICENSE) 发布。

以下 MIT 许可及版权声明分别适用于 gaoyifan/china-operator-ip、xingpingcn/china-mainland-asn 和 v2fly/domain-list-community 的对应数据。

```text
MIT License

Copyright (c) 2017 Yifan Gao
Copyright (c) 2023 xingpingcn
Copyright (c) 2018-2019 V2Ray

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
