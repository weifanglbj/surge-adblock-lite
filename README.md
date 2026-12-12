# 毒奶特供精简版（Surge 模块）

基于 [limbopro/Adblock4limbo](https://github.com/limbopro/Adblock4limbo) 的精简版，功劳归原作者 limbopro。

## 与原版的区别

只改了 `[MITM]` 的 hostname 列表：从 475 个域名精简到 401 个，移除了与去广告无关的域名，包括 OpenAI、新闻站（纽约时报/BBC/彭博等）、大学（MIT/斯坦福等）、CloudFront 通配 `*.cloudfront.net` 等，并去除了重复项。

- 脚本本体仍走作者服务器自动更新（`limbopro.com/Adguard/Adblock4limbo.js`），去广告效果与原版一致
- 已并入作者的去广告分流（模块内 `[Rule]` 段引用 `Adblock4limbo_surge.list`，策略 REJECT，自动跟作者更新），无需按原版教程再手动配置规则集；Pornhub/91Porn/韩剧TV 的视频广告靠这份分流拦截
- Google 搜索保留（清理内容农场）
- 唯一实际损失：一条依赖 CloudFront 通配的 MissAV 播放页弹窗拦截规则

## 安装

Surge 模块链接：

```
https://raw.githubusercontent.com/weifanglbj/surge-adblock-lite/main/adblock4limbo-lite.sgmodule
```

需要开启 MITM 并信任证书。
