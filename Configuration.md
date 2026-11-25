# kore-plugin-firewall · 配置

内容忠实摘自仓库 [README.md](https://github.com/kore-pl/kore-plugin-firewall#readme)。

## 安全护栏

| 护栏 | 行为 |
| --- | --- |
| deny 22 | **拒绝**：`拒绝屏蔽 SSH 端口 22：这会导致你无法再连接到服务器。如确实需要，请先确认有其他登录方式`（`E_UNAUTHORIZED`）；`dry_run` 同样被拒 |
| `KORE_SSH_PORT` | 逗号分隔的额外 SSH 端口，始终并入 22 一起保护；非法取值**启动即失败**，不静默退回默认 |
| 删除 SSH 放行规则 | 入站 + `allow` + 端口覆盖 SSH 端口 → `E_UNAUTHORIZED`，不执行删除；删除 `deny`/`out` 规则不受影响 |
| 写操作能力 | 三个写方法要求 `system:admin`（插件侧纵深校验，内核另有调用前授权） |
| 参数白名单 | 端口 1–65535、proto 仅 tcp/udp、from 仅 any/IP/CIDR、comment 字符与长度受限 |
| 命令注入 | 固定 argv、无 shell、不拼接字符串；命令统一 `LC_ALL=C` 执行 |
| 启用/禁用 | **不在方法面**：插件永远不启用、禁用或重置防火墙 |
| 后端范围 | 写操作只支持 ufw；iptables 只读 INPUT 链 |

被拒绝的写操作不会构造或执行任何外部命令（护栏在命令执行前完成）。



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
