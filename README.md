# Karing SRS 分流规则

由 [Loyalsoldier/surge-rules](https://github.com/Loyalsoldier/surge-rules) 指定名单编译的静态快照（2026-12-02）。无节点、密码、账号或个人网络信息。

## 下载

- [Karing 自定义分流组 JSON](https://raw.githubusercontent.com/Homeboy1212/karing-rules/main/karing-diversion-srs.json)
- [国内域名 direct.srs](https://raw.githubusercontent.com/Homeboy1212/karing-rules/main/direct.srs)
- [海外域名 proxy.srs](https://raw.githubusercontent.com/Homeboy1212/karing-rules/main/proxy.srs)
- [国内 IPv4 cncidr.srs](https://raw.githubusercontent.com/Homeboy1212/karing-rules/main/cncidr.srs)

## 使用

1. 保留现有节点；将 `karing-diversion-srs.json` 下载为文件。
2. Karing 设置 → 分流 → 分流规则 → 编辑 → 自定义分流组 → 导入，选择该 JSON。
3. 名称与旧 01～06 组相同，用于替换旧展开规则。核对旧的 02/04/05 域名和 IP 列表已经清空，改为 Rule Set URL；不能同时保留旧大名单。
4. 为兼容导入时不自动注册远程规则的版本，进入自定义分流组编辑，分别打开 02、04、05 的 Rule Set 字段，核对下面的 HTTPS 地址并点保存。保存会将远程规则注册到核心配置。不要仅导入而跳过此步骤。
5. 保持 01、02、06 → 当前选择；03、04、05 → 直连；最终出站 → 当前选择。主屏选择自己的代理节点。
6. IPv6 禁用，关闭“解析入站域名”，禁用订阅附带规则，选择规则模式后重连。若旧规则组未被同名更新，停用旧组，只启用新版六组。
7. 核对实际匹配顺序为 01 → 02 → 03 → 04 → 05 → 06。配置不含自动直连回退。

规则引用：

| 组 | Rule Set 地址 |
| --- | --- |
| 02 | `https://raw.githubusercontent.com/Homeboy1212/karing-rules/main/proxy.srs` |
| 04 | `https://raw.githubusercontent.com/Homeboy1212/karing-rules/main/direct.srs` |
| 05 | `https://raw.githubusercontent.com/Homeboy1212/karing-rules/main/cncidr.srs` |

## 匹配顺序

Claude 自家域名优先代理 → proxy.txt 海外域名代理 → 局域网直连 → direct.txt 国内域名直连 → cncidr.txt 国内 IPv4 直连 → 剩余全部使用当前选择的代理。

`FINAL,PROXY`、`no-resolve` 是 Surge 语法，不是 Karing 原生字段。本配置用第 06 组和最终出站实现代理兜底；入站解析与 IPv6 需要在 App 内关闭。SRS 不负责设置路由动作。

## 检查

官方 sing-box 1.14.7 编译为 SRS v2（需要 sing-box 1.10.0 或更高版本），通过反编译后的域名语义/IPv4 范围一致性检查和核心配置加载检查。详见 `verification.json`。

尚未在用户 iPhone 上完成新版 SRS 的启动、实际分流和节点停止不回落验证；不能把离线检查等同于实机成功。

验证：百度连接记录为 04/直连；ipinfo.io 为代理并显示节点出口；保持 Karing VPN 开启、停止节点服务后，Claude 新请求应失败且不切直连，测完恢复服务。

## 更新与许可

这是静态快照，没有配置定期重建或自动化。下载同一地址不会自动获得上游新名单。

源名单及转换代码见 `source-and-verification.zip`。GPL-3.0，许可全文见 `LICENSE`。规则来源和 SHA256 见 `verification.json`、`SHA256SUMS.txt`。编译器文档：https://sing-box.sagernet.org/configuration/rule-set/source-format/
