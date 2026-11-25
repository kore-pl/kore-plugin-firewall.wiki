# kore-plugin-firewall · 首页

# kore-plugin-firewall

语言：[简体中文](docs/DETAIL.md) · [English](docs/DETAIL.en.md) · [Español](docs/DETAIL.es.md) · [Français](docs/DETAIL.fr.md) · [Deutsch](docs/DETAIL.de.md) · [Русский](docs/DETAIL.ru.md) · [Português](docs/DETAIL.pt.md)
kore 的防火墙/端口管理插件：**真实探测后端、读取规则、管理 ufw 端口规则**。
执行面只调用固定 argv 的外部命令（`ufw` / `iptables`），不经过 shell、不读写宿主
配置文件、不启用或禁用防火墙。写操作统一经过 SSH 保护、参数白名单与 dry-run。



## 章节导航

- [协议方法（kore.plugin.v1）](Usage#协议方法-kore-plugin-v1)
- [安全护栏](Configuration#安全护栏)
- [为什么不做 enable/disable](FAQ#为什么不做-enable-disable)
- [测试与证据边界](FAQ#测试与证据边界)
- [构建与确定性](Installation#构建与确定性)
- [开源与贡献](FAQ#开源与贡献)
- [支持本项目](FAQ#支持本项目)


## 相关页面

[首页](Home) · [安装](Installation) · [配置](Configuration) · [使用](Usage) · [常见问题](FAQ) · [变更记录](Changelog)
