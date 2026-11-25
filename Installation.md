# kore-plugin-firewall · 安装

内容忠实摘自仓库 [README.md](https://github.com/kore-pl/kore-plugin-firewall#readme)。

## 构建与确定性

`make dist` 用固定 mtime/owner 的 tar + `gzip -9n`。`size_bytes` 采用「迭代 + 2-cycle
检测」收敛：gzip 压缩长度对数字内容敏感，可能出现 ±1 字节往返；脚本检测到往返后取
较小值固定并重建，保证包内清单与源 `info.json` 一致，且重复构建 / 任意起点重建的
sha256 相同（声明值与实际包体允许 ≤2 字节偏差）。

<!-- oss:begin -->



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
