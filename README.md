# Bettbox scripts

个人 Bettbox / Mihomo JavaScript 订阅覆写脚本。

- `campus.js`：当前本机校内版快照，含 OpenAI 和校园 AWS 直连规则。
- `off-campus.js`：当前本机校外版快照，AI 服务通过 AI 策略组分流。

## 使用

1. 在支持此类 JavaScript 覆写的客户端导入自己的机场订阅。
2. 当前仓库为私有仓库：先登录 GitHub 下载对应 JS 文件，再从客户端本地导入。带鉴权 URL 的自动拉取尚未验证，不要直接填写无鉴权的 Raw URL。
3. 为订阅启用该脚本，重新应用配置，并在规则模式下检查分流。

这是覆写脚本，不是节点订阅，也不是通用手机 VPN 配置。不同客户端的 JavaScript API 不一定兼容。

仓库文件是本机脚本的快照；修改本机后需要再次提交推送，手机需要刷新远程脚本才会获取更新。

## 分流规则

| 流量 | 校内版 | 校外版 |
| --- | --- | --- |
| OpenAI / ChatGPT / Codex | 直连，使用系统 DNS | 走 AI 组，DNS 跟随出口 |
| Claude / Anthropic / Claude MCP | 走 AI 组，DNS 跟随出口 | 走 AI 组，DNS 跟随出口 |
| Sentry（`sentry.io` 及其子域名） | 走 AI 组，DNS 跟随出口 | 走 AI 组，DNS 跟随出口 |
| AWS Academy / Learner Lab / AWS 控制台 | 脚本优先直连 | 按常规规则匹配 |

Claude 和 Sentry 的域名规则优先匹配。没有 AI 组时，这些规则和校外版的 OpenAI 规则都回退到默认代理。

如需复现本机校内版设置，在 Bettbox 的脚本选项中关闭 `Meta`、`Line`、`Netflix`、`PikPak`、`EHentai`、`DLsite` 和 `DLsite固定出口`。校外版使用脚本默认选项。

## 内容与来源

保留当前个人分流规则及原作者注释；未包含 Bettbox 配置、机场订阅 URL、节点密码或运行缓存。

基于 AIsouler/MyClash 与 ValoHalo/ClashConfigProcesser 的脚本修改。原始作者和来源链接见各文件头部。原始作品的授权要求仍然适用。

## 私有仓库与 Bettbox

已核对 Bettbox 官方 main 分支源码：远程脚本下载支持从 URL user-info 构造 HTTP Basic Authorization；不能据此保证 GitHub 私有 Raw 文件接受该鉴权方式。当前未完成私有 URL 拉取兼容性实测。

如需继续测试，应由用户在 GitHub 为此仓库单独建立 Contents 只读的 fine-grained token，设置有效期，不使用日常 GitHub CLI 登录凭据。凭据不要提交到仓库或粘贴到聊天。

