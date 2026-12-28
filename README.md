# Proxy Configs

个人代理配置仓库，用于存储 Bettbox 和 Shadowrocket 的脚本、规则集及其他配置文件。

## 收录范围与目录规划

按客户端分类，再按文件用途组织：

```text
bettbox/
  scripts/     # JavaScript 订阅覆写脚本
  rulesets/    # 规则集
  configs/     # 配置文件或模板
shadowrocket/
  scripts/     # 脚本
  rulesets/    # 规则集
  configs/     # 配置文件或模板
```

以上为规划结构，尚未创建或迁移。目前仓库仅有根目录下的两个 Bettbox / Mihomo 覆写脚本，Shadowrocket 文件待补充：

- `campus.js`：本机校内版快照，含 OpenAI 和校园 AWS 直连规则。
- `off-campus.js`：本机校外版快照，AI 服务通过 AI 策略组分流。

## 使用方式

### Bettbox

1. 在支持此类 JavaScript 覆写的客户端导入自己的机场订阅。
2. 当前仓库为私有仓库：先登录 GitHub 下载对应 JS 文件，再从客户端本地导入。带鉴权 URL 的自动拉取尚未验证，不要直接填写无鉴权的 Raw URL。
3. 为订阅启用该脚本，重新应用配置，并在规则模式下检查分流。

当前两个 JS 文件是覆写脚本，不是节点订阅，也不是通用手机 VPN 配置。

### Shadowrocket

尚未收录文件。后续按文件类型补充对应的导入方式、适用场景及必要的使用说明。

### 更新与兼容性

仓库文件与客户端本地文件不会自动同步。修改本机文件后，需要同步到仓库并提交推送；使用端需重新导入，或在已验证远程更新可用的情况下刷新文件。

不同客户端的脚本 API、规则语法及配置格式可能不同，不能默认互换使用。收录文件时应注明适用客户端及已验证范围。

## 分流规则

| 流量 | 校内版 | 校外版 |
| --- | --- | --- |
| OpenAI / ChatGPT / Codex | 直连，使用系统 DNS | 走 AI 组，DNS 跟随出口 |
| Claude / Anthropic / Claude MCP | 走 AI 组，DNS 跟随出口 | 走 AI 组，DNS 跟随出口 |
| Sentry（`sentry.io` 及其子域名） | 走 AI 组，DNS 跟随出口 | 走 AI 组，DNS 跟随出口 |
| AWS Academy / Learner Lab / AWS 控制台 | 脚本优先直连 | 按常规规则匹配 |
| `portal.akiracloud.net`、`panel.akiracloud.net`、`minecraft.moe` | 优先直连，仅匹配这三个完整域名 | 按常规规则匹配 |

Claude 和 Sentry 的域名规则优先匹配。没有 AI 组时，这些规则和校外版的 OpenAI 规则都回退到默认代理。

如需复现本机校内版设置，在 Bettbox 的脚本选项中关闭 `Meta`、`Line`、`Netflix`、`PikPak`、`EHentai`、`DLsite` 和 `DLsite固定出口`。校外版使用脚本默认选项。

### Windows 校内版策略组选择（2026-12-21）

本机使用规则模式，订阅的额外规则覆写已关闭。导入脚本后需在客户端单独选择出口，以下仅记录地区和策略，省略具体节点。

| 策略组 | 本机选择 |
| --- | --- |
| 默认代理 | 自动选择 |
| AI | 新加坡单节点 |
| Google、漏网之鱼 | 新加坡地区组 |
| Microsoft、开发服务 | 直连 |
| Apple、Telegram、Steam、Twitter | 低倍率节点 |
| 手动选择 | 香港单节点 |

## 内容与来源

保留个人分流规则及原作者注释。配置文件或模板应移除敏感信息，不提交机场订阅 URL、访问令牌、节点密码、个人身份信息或运行缓存。

当前 Bettbox 脚本基于 AIsouler/MyClash 与 ValoHalo/ClashConfigProcesser 的脚本修改。原始作者和来源链接见各文件头部；后续收录的第三方文件也应保留来源与授权说明。原始作品的授权要求仍然适用。

## 私有仓库与 Bettbox

已核对 Bettbox 官方 main 分支源码：远程脚本下载支持从 URL user-info 构造 HTTP Basic Authorization；不能据此保证 GitHub 私有 Raw 文件接受该鉴权方式。当前未完成私有 URL 拉取兼容性实测。

如需继续测试，应由用户在 GitHub 为此仓库单独建立 Contents 只读的 fine-grained token，设置有效期，不使用日常 GitHub CLI 登录凭据。凭据不要提交到仓库或粘贴到聊天。


## Android 手机版

下载 [mobile.js](mobile.js)，在 Bettbox 的「配置 → 覆写脚本 → + → 通过文件导入」中保存为 Andy-Mobile。通过右上角设置将它指定给目标订阅，首页使用规则模式。取消指定可恢复此前未绑定脚本的状态。

- 默认按校外网络处理。OpenAI、Claude、Sentry 走 AI 组。手机当前默认代理选新加坡，AI 选美国，Microsoft、OneDrive、学术和开发服务选直连。换设备时需重新选择出口。
- 在脚本的「自定义」中手动开启校内模式后，OpenAI 改用直连和系统 DNS，AWS Academy、Vocareum、AWS 控制台与 amazonaws.com 也直连。离校或切换蜂窝网络时关闭。Claude 和 Sentry 保持 AI 出口。
- 两种模式都精确直连 portal.akiracloud.net、panel.akiracloud.net 和 minecraft.moe。
- 「更多 → 分应用代理」独立管理 Android VPN 白名单。仅选中的应用进入规则引擎。原机保留 75 项，包含 ChatGPT、Claude、Chrome、OneDrive 等。Google Play 服务和 Play 商店未纳入，FCM 策略不覆盖绕过 VPN 的连接。
- 包名规则在常规分类后、最终地区兜底前匹配。ChatGPT 和 Claude 跟随对应服务，交管 12123、北京一卡通、CSDN 和力扣的未分类流量直连。依赖内核识别包名。脚本不恢复系统白名单、节点或策略组选择。
