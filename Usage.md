# kore-plugin-firewall · 使用

内容忠实摘自仓库 [README.md](https://github.com/kore-pl/kore-plugin-firewall#readme)。

## 协议方法（kore.plugin.v1）

| 方法 | 入参 | 结果 | 写操作 |
| --- | --- | --- | --- |
| `kore.ping` | `{}` | `{status,uptime_s,goroutines,rss_kb}` | — |
| `kore.reload` | `{}` | `{ok:true,config_digest:""}`（无状态，空操作） | — |
| `kore.shutdown` | `{}` | `{ok:true}`，随后优雅退出 | — |
| `firewall.status` | `{}` | `{backend,available,enabled,default_in,rules_count,error}` | 只读 |
| `firewall.rules` | `{backend?}` | `{backend,rules[],count}` | 只读 |
| `firewall.allowPort` | `{port,proto?,from?,comment?,dry_run?}` | `{applied,dry_run,backend,command,rule}` | ufw |
| `firewall.denyPort` | `{port,proto?,from?,dry_run?}` | 同上（action=deny） | ufw |
| `firewall.deleteRule` | `{index,dry_run?}` | `{applied,dry_run,backend,command,deleted}` | ufw |
| `firewall.ipList` | `{}` | `{rules[],count,brute,backend,error?}` | 只读 |
| `firewall.ipAllow` | `{mode,ip,comment?,dry_run?}` | `{applied,dry_run,command,rule}` | nft root-action |
| `firewall.ipDeny` | 同上 | 同上（黑名单） | nft root-action |
| `firewall.ipRemove` | `{id,dry_run?}` | 同上 | nft root-action |
| `firewall.recordFail` | `{ip}` | `{ip,failures,banned,ban_until?,threshold}` | nft root-action（达阈值时） |
| `firewall.bruteSet` | `{enabled?,threshold?,ban_min?}` | `{enabled,threshold,ban_min}` | 配置（落盘） |

方法名同时接受 `firewall.<verb>` 与裸 `<verb>`。未知方法返回 `E_NOTFOUND`。

### firewall.status

- 后端探测优先级：`ufw` → `iptables` → `none`（固定路径优先，不依赖插件进程 PATH）。
- `ufw` 用 `ufw status verbose`：`Status:` → `enabled`，`Default:` 的 `(incoming)` →
  `default_in`（`allow`→`accept`、`deny`→`deny`、`reject`→`reject`），规则表格行数 →
  `rules_count`（含 v6 条目）。
- `iptables` 用 `iptables -S`：`-P INPUT` → `default_in`，可归一的 INPUT 规则数 →
  `rules_count`；iptables 无全局开关，规则集存在即 `enabled=true`。
- **探测失败不返回协议错误**：`available=false`，`error` 写明原因（例如非 root）。
  `enabled / default_in / rules_count` 仅在 `available=true` 时可信。
- 本插件**不提供**启用/禁用/重置防火墙的方法（避免误操作锁死 SSH）。

### firewall.rules

- `backend` 省略时自动探测；显式值只接受 `ufw` / `iptables`，其余 `E_INVALID`；
  显式后端未安装返回 `E_UNSUPPORTED`。
- `ufw`：解析 `ufw status numbered`，保留编号（删除时作为 `index`）。ufw inactive 时
  没有编号输出，返回空列表（不报错）。
- `iptables`：**只读 INPUT 链**。`ACCEPT/DROP/REJECT` 归一为
  `allow/deny/reject`；跳转自定义链（如 `DOCKER-USER`）无法归一到三值动作，跳过；
  `-j` 之外的非 TCP/UDP 协议（如 icmp）保留真实协议名，不伪装成 `any`；
  `-i` 接口名与目的地址限定注解到 `comment` 的 `[iface=…]` / `[to=…]` 中。
- 统一规则结构：

  ```json
  {"index":1,"action":"allow","direction":"in","proto":"tcp","port":22,
   "from":"0.0.0.0/0","comment":"ssh"}
  ```

  `port` 单端口输出 JSON 数字，区间/多端口（`"22:80"`、`"80,443"`）或全端口空值输出
  字符串；`direction` 为 `in|out`（ufw 的 `FWD` 按入站侧归一，保证 SSH 护栏目不漏判）；
  ufw 的 `LIMIT` 是限速放行，归为 `allow`；`from` 的 `Anywhere` → `0.0.0.0/0`、
  `Anywhere (v6)` → `::/0`。

### firewall.allowPort / denyPort（仅 ufw）

- `port` 必须是 1–65535 的整数；`proto` 缺省 `tcp`，只接受 `tcp|udp`；
  `from` 缺省 `any`，只接受 `any`、合法 IP 或 CIDR（用 `net.ParseIP/ParseCIDR` 白名单
  校验，拒绝主机名与任何 shell 元字符）；`comment` ≤64 字符，字符白名单。
- 固定 argv（逐项参数，无 shell）：

  ```
  ufw allow proto tcp from any to any port 18080 comment kore-web
  ufw deny  proto udp from 10.0.0.0/8 to any port 5353
  ```

- 返回 `applied=true` 表示 ufw 命令执行成功（exit 0）；`command` 是实际执行的 argv。
- **dry-run**：`dry_run=true` 时只做参数校验与命令构造，返回 `applied=false`、
  `dry_run=true` 与完整 `command`，**不执行任何外部命令**（包括不读取 ufw 状态）。

### firewall.deleteRule（仅 ufw）

- `index` 来自 `ufw status numbered`；删除命令固定为 `ufw --force delete <index>`。
- 删除前**先回读规则内容**：编号不存在 → `E_NOTFOUND`；目标是「入站 + allow + 覆盖
  SSH 端口」的规则 → `E_UNAUTHORIZED`（见下）。
- `dry_run=true` 只返回命令（仍需回读规则以完成 SSH 护栏目判断），不执行删除。
- 只有 ufw 后端支持删除；iptables 只读。

### `firewall.ipList / ipAllow / ipDeny / ipRemove`（IP 白/黑名单）

- 白名单（allow）优先放行、黑名单（deny）丢弃：数据面为 kore 自有 nft 表 `kore_fw`，集合 `allow4` / `deny4`，base chain `input` 的链规则为「白名单 accept → 黑名单/封禁 drop」（chain `policy accept`，只丢命中规则的包）。
- `ip` 只接受 IPv4 地址或 CIDR（`net.ParseIP/ParseCIDR` 校验，拒绝主机名与注入字符）；CIDR 会归一化成网络地址（`10.1.2.3/8` → `10.0.0.0/8`）后再落库与下发。`comment` ≤64 字符，与端口规则同一白名单。
- 写操作走 ADR-0018 内核 root-action 通道（6 条 nft 动作，`root_actions` 共 13 条，未超内核协议上限 16 条）：建表 + 建两个集合 + base chain + 两条链规则压进单个 `nft-init`（6 条语句，nft argv 用空格拼行 + 独立 `;` 分句，内核按语句级形状表逐句校验）。插件自身不提权、不直接改宿主防火墙。
- 非 root 且内核 root-action 通道不可用时 `E_NEED_ROOT`（HTTP 403）+ `hint`（fail-closed，绝不静默成功）；`dry_run=true` 只返回命令、不下发。
- 规则落 `<KORE_STATE_DIR>/iplist.json`（0600 原子写），`ipList` 回读含规则、防爆破配置与后端探测结果。
- **表是运行态**：nft 表不跨宿主重启持久化。插件进程内首次写操作会先探活（`nft-list`），表缺失则重建并把 `iplist.json` 里的规则回灌（过期封禁跳过），避免「界面有、宿主没有」。

### `firewall.bruteSet / recordFail`（防爆破）

- `bruteSet` 配置 `enabled` / `threshold`（1–1000，默认 5）/ `ban_min`（1–1440 分钟，默认 10），落盘并热生效，无 ticker。
- `recordFail{ip}` 记一次登录失败（10 分钟滑动窗口）；达到阈值时自动下发一条带 `timeout` 的元素到 nft 集合 `deny4`（黑名单与临时封禁共用同一集合），到期由内核超时自动移除、插件零 ticker；已封禁 IP 重复调用不重复封禁，封禁后失败计数清零。
- 审计接口的 `Detail.ip` 已脱敏，**不能**当封禁数据源；调用方需传精确来源 IP。当前闭环为「管理员录入 + UI 配置」，未来内核登录失败 hook 可在不插件侧改接口的前提下接入。

### 已知边界（0.3.0）

- **只支持 IPv4**（地址与 CIDR）：内核协议的 `root_actions` 上限是 16 条，ufw/iptables 已占 7 条，再为 allow6/deny6 各立「建集合 + 增 + 删」动作会超限。IPv6 地址/网段传入时返回 `E_UNSUPPORTED` 并提示改用 ufw 规则（`ufw allow from 2001:db8::1`），不会静默塞进 IPv4 集合。
- **真实下发需要 root**：非 root 的 kored 只能 dry-run + `E_NEED_ROOT`；本仓 CI/开发机（非 root）不验证真实 nft 写入，证据边界见下文。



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
