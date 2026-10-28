# Bettbox scripts

个人 Bettbox / Mihomo JavaScript 订阅覆写脚本。

- `campus.js`：当前本机校内版快照，含 OpenAI 和校园 AWS 直连规则。
- `off-campus.js`：当前本机校外版快照，AI 服务通过 AI 策略组分流。

## 使用

1. 在支持此类 JavaScript 覆写的客户端导入自己的机场订阅。
2. 在脚本管理中添加对应 JS 文件的 GitHub Raw URL。
3. 为订阅启用该脚本，重新应用配置，并在规则模式下检查分流。

这是覆写脚本，不是节点订阅，也不是通用手机 VPN 配置。不同客户端的 JavaScript API 不一定兼容。

仓库文件是本机脚本的快照；修改本机后需要再次提交推送，手机需要刷新远程脚本才会获取更新。

## 内容与来源

保留当前个人分流规则及原作者注释；未包含 Bettbox 配置、机场订阅 URL、节点密码或运行缓存。

基于 AIsouler/MyClash 与 ValoHalo/ClashConfigProcesser 的脚本修改。原始作者和来源链接见各文件头部。原始作品的授权要求仍然适用。
