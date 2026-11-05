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

## 内容与来源

保留个人分流规则及原作者注释。配置文件或模板应移除敏感信息，不提交机场订阅 URL、访问令牌、节点密码、个人身份信息或运行缓存。

当前 Bettbox 脚本基于 AIsouler/MyClash 与 ValoHalo/ClashConfigProcesser 的脚本修改。原始作者和来源链接见各文件头部；后续收录的第三方文件也应保留来源与授权说明。原始作品的授权要求仍然适用。

## 私有仓库与 Bettbox

已核对 Bettbox 官方 main 分支源码：远程脚本下载支持从 URL user-info 构造 HTTP Basic Authorization；不能据此保证 GitHub 私有 Raw 文件接受该鉴权方式。当前未完成私有 URL 拉取兼容性实测。

如需继续测试，应由用户在 GitHub 为此仓库单独建立 Contents 只读的 fine-grained token，设置有效期，不使用日常 GitHub CLI 登录凭据。凭据不要提交到仓库或粘贴到聊天。

