# kore-plugin-firewall · 常见问题

内容忠实摘自仓库 [README.md](https://github.com/kore-pl/kore-plugin-firewall#readme)。

## 为什么不做 enable/disable

防火墙配置错误会直接锁死 SSH 会话。本插件把「启用/禁用/重置」排除在方法面之外，
只提供端口级 allow/deny/delete；启用防火墙应由运维在带外环境人工完成。

## 测试与证据边界

```sh
gofmt -l .
go vet ./...
go test -timeout 200s ./...
make build && make dist
```

- `internal/fwop`：参数白名单、SSH 保护（deny 22 / 自定义端口 / 删除放行规则）、
  dry-run 不执行、`ufw status verbose|numbered` 与 `iptables -S` fixture 解析、
  capability 门禁、后端选择与错误分类。
- `tests/fault/`：kill -9 / 超时 / 磁盘满 / cgroup 四类故障注入，覆盖 rules /
  allowPort / denyPort / deleteRule，断言 `E_UPSTREAM` / `E_INTERNAL` /
  `E_UNSUPPORTED` 与无故障 sanity。
- `tests/e2e/`：真实插件二进制 + 假内核 UDS，只做**只读 + dry-run**：
  `status` / `rules` 真实执行，`allowPort{dry_run:true}` 返回命令但不执行，
  前后 `ufw status verbose`、`iptables -S` 与 `/etc/ufw/user*.rules` 元信息 diff 为空，
  `denyPort{22}` 被拒。**E2E 绝不启用 ufw、绝不修改规则。**

真实写路径（非 dry-run 的 allow/deny/delete）只由单元测试与 fixture 覆盖，
本轮未在真机执行——这是刻意的安全选择，不是遗漏。

## 开源与贡献

[![CI](https://github.com/kore-pl/kore-plugin-firewall/actions/workflows/ci.yml/badge.svg)](https://github.com/kore-pl/kore-plugin-firewall/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Go 1.26](https://img.shields.io/badge/Go-1.26-00ADD8?logo=go&logoColor=white)](go.mod)

本仓库是 **kore** 的 `防火墙/端口管理插件`（id `firewall`），独立仓库、独立版本线、独立 CI：GitHub Actions 只手动触发（`workflow_dispatch`），按版本 tag 自动触发在 Gitea Actions（`.gitea/workflows/ci.yml`，push `v*` + 手动）。内核与协议见 [kore](https://github.com/kore-pl/kore)。

- **许可**：MIT（inbound = outbound，不要求 CLA）；提交用 `git commit -s` 签 DCO。
- **贡献**：[CONTRIBUTING.md](CONTRIBUTING.md)（构建、门禁、发版、边界）。
- **安全**：[SECURITY.md](SECURITY.md)——漏洞不要开公开 issue。
- **行为准则**：[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)。
- **兼容性**：`protocol: kore.plugin.v1` · `requires_kore: >=0.1.0 <0.2.0` · `lifecycle: lazy` · 深度等级 `production`。
- **验证方式**：本地 `make check` 优先（GitHub CI 只手动触发，Gitea CI 按版本 tag 触发；发布前 `make dist` 连跑两次核对 sha 一致）。
- **发布产物**：`make dist` → `dist/firewall-0.3.0.tar.gz` + `.sha256`（位级可复现，连跑两次 sha 相同）。
- **相关仓库**：[索引 kore-plugins](https://github.com/kore-pl/kore-plugins) · [协议文档](https://github.com/kore-pl/kore/blob/main/docs/PLUGIN-PROTOCOL.md) · [SDK 指南](https://github.com/kore-pl/kore/blob/main/docs/PLUGIN-SDK.md)

<!-- oss:end -->

## 支持本项目

如果这个防火墙插件帮你把端口管得明明白白，欢迎给仓库点一个 ⭐ star——一点鼓励会让更多人发现 kore 的插件生态；想改进它就从 [CONTRIBUTING.md](CONTRIBUTING.md) 开始。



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
