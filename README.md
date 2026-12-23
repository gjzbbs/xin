# xin

在线自定义规格库（ShellCrash / mihomo·clash.meta 用）。

**核心用法：所有改动都在这个 GitHub 网页上做，路由器侧只指向一次，以后不用再动路由器。**

---

## 一、目录说明

| 文件 | 作用 | 你要不要动 |
|---|---|---|
| `ShellClash_Custom.ini` | 规则母版（ruleset + 策略组 + 开关） | 增删分流段落时才动 |
| `custom-proxy.list` | 自维护「强制走代理」域名清单 | **日常主要改这个** |
| `custom-direct.list` | 自维护「强制走直连」域名清单 | **日常主要改这个** |
| `custom-ai.list` | AI 站点清单（走 🤖 人工智能 组） | 想加 AI 站点时动 |
| `custom-auto.list` | 「自动选最快节点」清单（走 ♻️ 自动选择 组，如 cloudflare / namecheap / atomgit） | 想加不挑线路的站点时动 |
| `meta.list` | Meta 系站点清单（Facebook / Instagram / WhatsApp / Threads，走 📘 Meta 组） | 想加 Meta 系域名时动 |
| `ShellClash_Full_Block.ini` | 旧母版，保留备查 | 不动 |
| `qx/` | **QuantumultX（iOS）版**：同一份 ini 自动生成 QX 配置与规则集，含 5133 条规则 / 33 组 | 改了 ini 或 .list 后重跑 `python qx/build_qx.py` |

---

## 二、部署到 ShellCrash（只做一次）

ShellCrash 的规则来源是 `configs/servers.list` 里 `^5` 开头的行，由 `rule_link` 序号选择。

1. 进 ShellCrash 菜单 → `配置文件管理` → `在线生成配置文件`
2. 选 `4 选取在线配置规则模版`
3. 菜单最后一列的 `(推荐)` 之类后缀会被忽略，你要选的是**你自己新增的那一条**：
   先把本文件仓的 ini 地址加进去，方法是编辑路由上的
   `/etc/mnt/plugins/configs/shellcrash/configs/servers.list`，追加一行：

   ```
   520 gjzbbs在线自定义规格 https://raw.githubusercontent.com/gjzbbs/xin/main/ShellClash_Custom.ini
   ```

   > 爱快插件版真身路径以 `/etc/mnt/plugins/configs/shellcrash/configs/servers.list` 为准；
   > `/tmp/iktmp/plugins/shellcrash/bin/configs` 是指向该持久区的软链（inode 相同），两边改都等效，
   > 但重启后软链由 ipk 重建，直接改持久区更稳。

4. 回到菜单 `4 选取在线配置规则模版`，选中 `520`，`rule_link` 会写成 20（序号，不是 520）
5. 返回上级 → `1 在线生成配置文件` → 确认后生成

**关于网络**：这个 ini 是**转换服务器**（`sub.jwsc.eu.org` 等）去下载的，不是路由器下载。
所以路由器本身连不上 GitHub 完全不影响，`raw.githubusercontent.com` 直接写就行。

只有一种情况需要换镜像——你在电脑浏览器里手动拼转换链接自测时。实测可用的三个：

```
https://testingcf.jsdelivr.net/gh/gjzbbs/xin@main/ShellClash_Custom.ini
https://gcore.jsdelivr.net/gh/gjzbbs/xin@main/ShellClash_Custom.ini
https://fastly.jsdelivr.net/gh/gjzbbs/xin@main/ShellClash_Custom.ini
```

ini 里引用的所有 `*.list` 同样由转换服务器下载，路由器不需要能连 GitHub。

---

## 三、日常怎么改（这就是你要的「在线自定义规格」）

直接在 GitHub 网页上编辑、保存、Commit 即可。改完在路由器上执行一次「更新订阅 / 重新生成配置」就生效。

### 加一个「一定走代理」的域名

编辑 `custom-proxy.list`，加一行：

```
DOMAIN-SUFFIX,example.org
```

支持的写法：

```
DOMAIN,www.example.com          精确域名
DOMAIN-SUFFIX,example.com       含所有子域
DOMAIN-KEYWORD,keyword          含关键字的域名
IP-CIDR,1.2.3.0/24              网段
```

### 加一个「一定走直连」的域名

编辑 `custom-direct.list`，写法同上。

### 想让某个域名走特定策略组

改 `ShellClash_Custom.ini`，新增一条 ruleset 指到你自己的清单，例如：

```ini
ruleset=🎥 NETFLIX,https://raw.githubusercontent.com/gjzbbs/xin/main/netflix.list?v=1
```

（`?v=1` 必须有，改内容时递增，原因见第六节。）

`ruleset=` 后面的策略组名必须与 `custom_proxy_group=` 里定义的名字**逐字一致**
（emoji、空格、全角都不能差）。名字对不上时 subconverter 不会报错，
而是**静默把整条 ruleset 连同它的规则全部丢弃**——表现就是「组在、但组内规则数为 0」，
域名全落到别的组（常见是落进 🌍 国外媒体 或 🐟 漏网之鱼）。

**还有一条**：新建策略组时不要和已有组共用同一个 emoji 前缀。
例如已经有了 `🤖 人工智能`，再建 `🤖 Mate` 会被 subconverter 判为同前缀冲突而整组丢弃；
换掉 emoji（这里是 `📘 Meta`）就正常。

### ⚠️ 顺序决定成败

Clash 规则是**从上往下第一条命中即停**。自维护的清单要放在通用清单**之前**，否则抢不过。

具体到本仓库：`meta.list` 那条 ruleset 必须写在 `ACL4SSR/Clash/ProxyLite.list` 之前。
放在后面时，`facebook.com` 会先被 ProxyLite 匹配走（落到 🚀 节点选择），
`📘 Meta` 组永远是 0 条规则——**格式全对也没用，就是位置问题**。

### Cloudflare 怎么分流（2026-11-22 实测结论）

结论：**Cloudflare 自己的域名一律直连，不做整域走代理。**

- 直连白名单在 `custom-direct.list`，共 8 条，落到 `🎯 全球直连`（该组默认即 DIRECT）：
  `DOMAIN,cloudflare.com`、`www`、`dash`、`api`、`developers`、`support`、
  `DOMAIN-SUFFIX,cdnjs.cloudflare.com`、`DOMAIN-SUFFIX,cloudflareinsights.com`。
- 例外只有一条：`DOMAIN-SUFFIX,challenges.cloudflare.com`（Turnstile 人机验证）留在
  `custom-auto.list` 里走代理。它必须和「被访问的页面」同出口，否则不少站点会验证循环。

**为什么不做 `DOMAIN-SUFFIX,cloudflare.com` 整域兜底**：整域后缀会连
`challenges.cloudflare.com` 一起抓走，让后面那条针对验证域的精确规则变成死规则；
同时把没被白名单覆盖的其余子域全部推去代理，而这些子域基本都是官方服务，走代理没有收益。

**直连实测（爱快本机出口 = 国内宽带直连，出口 `182.246.156.149` / `loc=CN` / `colo=LAX`）**：

| 目标 | 结果 | 耗时 |
|---|---|---|
| `https://www.cloudflare.com` | 200 | 4.61s |
| `https://dash.cloudflare.com` | 403（未带鉴权，正常） | 1.03s |
| `https://api.cloudflare.com/client/v4/user/tokens/verify` | 400（缺 token，正常） | 1.13s |
| `https://challenges.cloudflare.com/turnstile/v0/api.js` | 302（正常跳转） | 6.87s |

`cloudflare-dns.com` / `one.one.one.one`（1.1.1.1 的 DoH/DoT）国内不通，
**不在**直连白名单里，仍然走代理。

---

## 四、优先级顺序（从上往下，先命中先生效）

```
局域网 / UnBan / custom-direct.list      → 🎯 全球直连
BanAD / BanProgramAD                     → 🛑 广告拦截 / 🍃 应用净化
custom-proxy.list                        → 🚀 节点选择      ← 自维护代理优先
meta.list                                → 📘 Meta          ← 必须早于 ProxyLite
custom-auto.list                         → ♻️ 自动选择      ← 自动挑最快节点
应用分流（Netflix/YouTube/AI/微软/苹果…）  → 各自策略组
ProxyLite / ChinaDomain / GEOIP,CN       → 🚀 节点选择 / 🎯 全球直连
MATCH                                    → 🐟 漏网之鱼
```

所以：**`custom-proxy.list` 的优先级高于所有通用分流**——想强行让某个域名走代理，加进这个文件就行，
不用管它本来被 Netflix 还是 Microsoft 规则抓走。

---

## 五、已实测验证（爱快 192.168.11.1，mihomo v1.19.33）

用真实订阅链路（3 条源）+ 本 ini 请求转换后端，连测 3 次结果完全一致：

```
groups=33  rules=14165
- DOMAIN-SUFFIX,chatgpt.com,🤖 人工智能      ← custom-ai.list 生效（组内 79 条）
- DOMAIN-SUFFIX,claude.ai,🤖 人工智能
- DOMAIN-SUFFIX,gemini.google.com,🤖 人工智能
- DOMAIN-SUFFIX,facebook.com,📘 Meta        ← meta.list 生效（组内 556 条）
- DOMAIN-SUFFIX,instagram.com,📘 Meta
- DOMAIN-SUFFIX,whatsapp.com,📘 Meta
- DOMAIN-SUFFIX,threads.net,📘 Meta
- DOMAIN-SUFFIX,example.com,🎯 全球直连     ← custom-direct.list 生效
- DOMAIN-SUFFIX,example.org,🚀 节点选择     ← custom-proxy.list 生效
- DOMAIN-SUFFIX,atomgit.com,♻️ 自动选择      ← custom-auto.list 生效
- DOMAIN-SUFFIX,cloudflare.com,♻️ 自动选择
- GEOIP,CN,🎯 全球直连                       ← GEOIP 兜底生效
- MATCH,🐟 漏网之鱼                          ← 末尾兜底生效
```

`📘 Meta` 组的候选顺序：`🚀 节点选择 / ♻️ 自动选择 / 🏠 家宽节点 / 🇯🇵 日本节点 / 🇺🇲 美国节点 / 🇭🇰 香港节点 / 🇸🇬 新加坡节点 / 🚀 手动切换`（muse.ai 走这组，想让它走日本就在面板里选「🇯🇵 日本节点」）
—— 想让它默认走住宅线路，在面板里选「🏠 家宽节点」即可（该组是 select 手动选择组，只收节点名含 `home` 或 `家宽/住宅` 的节点，共 18 个，不测速、不自动切换）。

`🏠 家宽节点` 组成员（2026-11-05 实测）：
`🇰🇷 Home-KR / 🇯🇵 Home-JP / 🇰🇷 Home-KR-CF / 🇯🇵 Home-JP-CF / 🇺🇸 Home-US / 🇺🇸 Home-US-CF / 🇸🇬 Home-KR-SG / 🇸🇬 Home-JP-SG / 🇸🇬 Home-KR-SG-CF / 🇸🇬 Home-JP-SG-CF / 🇨🇳 TW 01 ISP家宽 / 🇨🇳 TW 02 ISP家宽 / 🇲🇾 MY 01 ISP家宽 / 🏳️‍🌈 HK高倍家宽01 3x流量 / 🏳️‍🌈 HK高倍家宽02 3x流量 / 🏳️‍🌈 TW高倍家宽01 3x流量 / 🏳️‍🌈 TW高倍家宽02 3x流量 / 🏳️‍🌈 MY高倍家宽 3x流量`

各策略组实际承载规则数（`grep -oE ',[^,]+$' | sort | uniq -c`）：

```
🍃 应用净化 997    🎯 全球直连 727   🛑 广告拦截 588   📘 Meta 556
🎮 外服游戏 548    🌍 国外媒体 353   🚀 节点选择 347   🤖 人工智能 79
Ⓜ️ 微软服务 79     🎥 NETFLIX 55     Ⓜ️ 苹果服务 19
```

关键点：转换请求**必须带 `insert=true`**，否则后端只返回 proxies、不返回 proxy-groups 和 rules。
ShellCrash 的 `starts/core_config.sh` 里已经硬编码了 `insert=true`，走菜单生成不需要你操心。

---

## 六、⚠️⚠️ 改完 `.list` 必须递增 `?v=`（最容易踩的坑）

**subconverter 会按 `.list` 的文件 URL 缓存文件内容本身**，不是只缓存 ini。

所以：你改了 `custom-proxy.list` 的内容、甚至删光了重写，只要 ini 里那条 ruleset 的
URL 一个字没变，转换服务器拿到的还是**旧版本**——表现就是「我明明加了规则，路由器上一条都没有」。

本仓库的 ini 里，五条自维护清单都已经带上了版本号：

```ini
ruleset=🎯 全球直连,https://raw.githubusercontent.com/gjzbbs/xin/main/custom-direct.list?v=2
ruleset=🚀 节点选择,https://raw.githubusercontent.com/gjzbbs/xin/main/custom-proxy.list?v=1
ruleset=📘 Meta,https://raw.githubusercontent.com/gjzbbs/xin/main/meta.list?v=1
ruleset=♻️ 自动选择,https://raw.githubusercontent.com/gjzbbs/xin/main/custom-auto.list?v=1
ruleset=🤖 人工智能,https://raw.githubusercontent.com/gjzbbs/xin/main/custom-ai.list?v=2
```

**操作纪律：每次改完任何一个 `.list` 的内容，回到 `ShellClash_Custom.ini` 把对应那行的
`?v=1` 改成 `?v=2`、`?v=3`……（任意新串都行，只要和上次不同），两个文件一起 Commit。**

只改 `.list` 不改 `?v=` = 改动不生效，这是实测确认过的，不是猜测。

> 为什么加 `?v=` 不影响 Clash：转换服务器是先把 `.list` 下载下来、解析成规则再写进最终 YAML，
> 最终配置里只剩 `DOMAIN-SUFFIX,xxx,组名`，查询串不会进 Clash 配置。

---

## 七、改完为什么有时不立刻生效

`sub.jwsc.eu.org` 是**多实例 + 带缓存**的转换后端。连测多次出现过前两次返回旧版本、
第三次才拿到新内容的情况（缓存过期有延迟）。

所以：

1. 改完 GitHub 后等 1–2 分钟再让路由器生成；
2. 一次没生效不算改错，**重试一次**（ShellCrash 菜单 `7 更新配置文件`）；
3. 确认是缓存还是真的写错：连测 3 次，3 次都一样才算定论。

> 自测时不要给 ini 的 config URL 加 `?v=`。某些后端实例会把带 query 的 URL 当成另一个
> 缓存键，结果和路由器实际生成的不一致。要清缓存就清 `.list` 的 `?v=`，别动 ini 的。

### 七·补：这台路由器走的是本机 subweb（25500），镜像缓存是第二个坑

本机 `subweb` 插件（`/tmp/iktmp/plugins/subweb/bin/app.template.yaml`）配了
`github_mirror`，会把所有指向 `raw.githubusercontent.com` 的 config / ruleset 自动改写成镜像。
镜像列表存在 `/etc/mnt/plugins/configs/subweb/github_mirror.conf`。

2026-11-05 实测的完整经过：

| 镜像 | 对 `ShellClash_Custom.ini` | 对 `.list` | 结论 |
|---|---|---|---|
| `testingcf.jsdelivr.net` | 长期卡在 10174 字节旧版（家宽组还是 `url-test`），`purge` 也刷不动 | 正常 | 不能用 |
| `gcore.jsdelivr.net` | 一度拿到 10329 新版，但**新增 ruleset 后**又卡在 10329（缺 `custom-saver`），purge 无效 | 正常（392 字节） | 只能兜底 |
| `gh-proxy.com` | 直读 raw，立刻 10527（含 `custom-saver`） | 正常，0.4–2.5s | **首选** |
| `ghproxy.net` | 能读，但拉 ACL4SSR 各规则集要 1–7s、部分源 0 字节，整链超时、rules 掉到 9609 条且十几个组归零 | 时好时坏 | 不能用 |

→ 当前镜像顺序：**`https://gh-proxy.com,https://gcore.jsdelivr.net`**（写在
`/etc/mnt/plugins/configs/subweb/github_mirror.conf`，只改这一行再 `service.sh restart` 就生效）。
历史备份：`/tmp/github_mirror.conf.bak`（testingcf 优先）、`/tmp/github_mirror.conf.bak2`（gcore 优先）。

> 根因提醒：jsdelivr 对 `@main` 分支文件是**按 CDN 边缘节点缓存**的，`purge.jsdelivr.net`
> 返回 `"status":"finished"` 也不代表每个边缘节点都刷了。而 `gh-proxy.com` 是实时回源，
> 所以一旦改了 ini 的结构（不是只改 `.list` 内容），优先信 gh-proxy 的结果。

自己核对 ini 是否最新，就用 gh-proxy 那条地址：

```bash
curl -s "https://gh-proxy.com/https://raw.githubusercontent.com/gjzbbs/xin/main/ShellClash_Custom.ini" | wc -c
# 应为 10527，且 grep 'custom-saver' 应能命中
```

---

## 八、路由器本地自定义规则已全部迁到本仓库（2026-11-05）

以前在 ShellCrash 菜单里加的「自定义规则」是存在路由器本地的
`/etc/mnt/plugins/configs/shellcrash/yamls/rules.yaml`，只在那一台机器上有、GitHub 上看不到。
2026-11-05 已把它们全部搬进本仓库，路由器上的 `rules.yaml` **已清空**：

| 原规则（路由器 rules.yaml） | 现在在哪 |
|---|---|
| Gemini / AI Studio / generativelanguage / DeepMind 等 29 条 | `custom-ai.list`（🤖 人工智能） |
| `DOMAIN-KEYWORD,rewards` | `custom-direct.list`（🎯 全球直连，该组默认即 DIRECT） |
| namecheap / cloudflare / trycloudflare / ascsonoway / atomgit | `custom-auto.list`（♻️ 自动选择） |
| `DOMAIN-SUFFIX,bigmelook.com` | `custom-saver.list`（📺 省流节点） |
| `RULE-SET,MetaMeta,🤖 人工智能` | 本仓库 `meta.list` → `📘 Meta` 组已覆盖同一批域名 |

备份留在路由器上：`yamls/rules.yaml.migrated.20261105`（2404 字节，原样未改）；
最后一次残留的 1 条（bigmelook）另存为 `yamls/rules.yaml.final.bak.20261105`（48 字节）。

> 中间踩过的坑：清空后 `rules.yaml` 又被写回过一条 `bigmelook.com`（来自更早的
> `rules.yaml.bak`，Oct 25 那份）。现在这条规则已经进了仓库的 `custom-saver.list`，
> 所以第二次清空不会再丢分流。

### 8.1 最终状态（2026-11-05 11:20 实测）

```
路由器 yamls/rules.yaml            0 字节
活配置 /tmp/ShellCrash/config.yaml  #自定义规则 残留 = 0，rules = 14166
内核 127.0.0.1:9999               v1.19.33，/rules = 14166，/proxies = 125
按组：🎯 全球直连 728 │ 📘 Meta 556 │ 🤖 人工智能 104 │ ♻️ 自动选择 5 │ 📺 省流节点 1
🏠 家宽节点                        type: select，18 个候选，不测速
生成链路（连测 4 次一致）           size=882401，groups=33，rules=14166
```

**以后要加规则，改本仓库对应的 `.list`（记得递增 `?v=`），不要再往路由器菜单里加**——
否则又会出现「GitHub 上没有、换设备就丢」的情况。

改完让路由器生效：ShellCrash 菜单 `7 更新配置文件`，或命令行
`cd /tmp/iktmp/plugins/shellcrash/bin && sh task/task.sh hotupdate`（热重载，不断网）。

---

## 九、QuantumultX（iOS）

同一份 `ShellClash_Custom.ini` 已经自动转成 QX 可用的配置与规则集，放在 [`qx/`](qx/)，说明见 [qx/README.md](qx/README.md)。

```bash
python qx/build_qx.py      # ini + .list  →  qx/QuantumultX.conf + qx/filter/*.list
python qx/validate_qx.py   # 自检：策略名/字段数/GEOIP 与 FINAL 位置/组引用环
```

QX 直接引用这两段即可（`[policy]` 33 行 + `[filter_remote]` 25 行），规则条数 5133，
`📘 Meta` 组（含 muse.ai）与 Clash 侧完全一致。

**注意**：QX 的 `[filter_local]` 优先于所有远程规则集，所以 `GEOIP,CN` 与 `FINAL`
放在最后一个远程文件 `qx/filter/25-final.list` 里，不要写进本地段。

---

## 十、Talkatone（只在美国家宽可用）

Talkatone 只认**美国 IP**，所以不能直接挂 `🏠 家宽节点`——该组的默认落点是
`🇸🇬 Home-JP-SG-CF`，不是美国。为它单开一组：

```ini
custom_proxy_group=📞 Talkatone`select`(Home-US)`[]🏠 家宽节点`[]🚀 节点选择
```

- 正则 `(Home-US)` 只匹配 `🇺🇸 Home-US` 与 `🇺🇸 Home-US-CF`，默认第一项就是 `🇺🇸 Home-US`；
- 后面两个 `[]` 是**防组空引用**：家宽池换线后若暂时没有美国家宽，组不会变空导致
  内核 YAML 校验失败，可以手动改选 `🏠 家宽节点` 或 `🚀 节点选择` 兜底；
- 规则文件 `custom-talkatone.list`：`DOMAIN-SUFFIX,talkatone.com` + `DOMAIN-KEYWORD,talkatone`；
  在 ini 里排在 `custom-saver.list` 之后、`ACL4SSR_Online_Mini_ProxyLite` 之前，
  避免被 `🚀 节点选择` 抢先命中（ruleset 顺序决定胜负）。

改完照旧 `hotupdate`，验收两条：

```bash
grep -n 'Talkatone' /tmp/ShellCrash/config.yaml
curl -s 127.0.0.1:9999/proxies/%F0%9F%93%9E%20Talkatone   # now 应为 🇺🇸 Home-US
```

> 2026-12-01 实测：groups=34、rules=14343、组内 4 个候选、`now=🇺🇸 Home-US`、alive=true。

---

## 十一、费流节点 / 普通节点（2026-12-01）

订阅里的 `🏳️‍🌈 …高倍… Nx流量` 节点是**按倍率计费**的，自动测速会悄悄挑中它们烧流量。
所以按「**2 倍及以上 = 费流，其余 = 普通**」做了一次二分：

| 组 | 类型 | 收哪些 |
|---|---|---|
| `💸 费流节点` | select（不测速） | 9 个国家费流子组 + `🚀 手动切换`，仅手动下钻 |
| `💸 香港/台湾/新加坡/日本/韩国/美国/印尼/马来西亚/泰国费流`（9 组） | select（不测速） | 该国费流节点（高倍 / 2x 及以上），末尾挂 `[]🚀 手动切换` 防组空；**不被任何 rule 引用、不进自动分流** |
| `♻️ 自动选择` | url-test | **只收普通节点 70 个**（费流不参与测速） |
| 六个地区组 | url-test | 只收该地区**普通**节点（香港 4 / 日本 14 / 美国 14 / 台湾 10 / 新加坡 10 / 韩国 6） |
| `👍 高级节点` | url-test | IEPL/专线等贵线路（**故意不分类**，本来就全是高倍，与 💸 有重叠） |
| `🏠 家宽节点` | select | 住宅 IP 专用（**故意不分类**） |
| `🚀 手动切换` | select | 全量入口（**故意不分类**） |

### 2026-12-23 费流按国家拆分

- 新增 9 个 `💸 <国家>费流` 组，类型全部 `select`，匹配式 `(?i)(?:F.*C|C.*F)`：
  - `F = (?:高倍|(?:^|[^0-9.])(?:[2-9][0-9]*|1[0-9]+)(?:\.[0-9]+)?x)`（2 倍及以上倍率或「高倍」，排除 `[0.5x]`/`[0.1x]`）
  - `C` 与国家普通组同源关键词（香港 `港|HK|Hong Kong`、台湾 `台|新北|彰化|TW|Taiwan`、新加坡、日本、韩国、美国、印尼、马来西亚、泰国）
- 原 `💸 费流节点` 改为聚合 select，下钻 9 个国家子组；仍在 `🚀 节点选择` 菜单里，也可单独点选。
- 自动分流不变：`♻️ 自动选择` 和 6 个国家普通组仍是 url-test 且排除全部费流；所有 `ruleset=` 没有一条指向 `费流`，费流只在你手动选中时走流量。
- 实测匹配：香港 5、台湾 4、新加坡 5、日本 1、美国 1、印尼 1、马来西亚 2、泰国 1、韩国 0（兜底 🚀 手动切换），合计 20/20，无遗漏、无误收。

### ⚠️ subconverter 的正则能力边界（实测，别踩）

subconverter 用的是 C++ `std::regex` 的 ECMAScript 子集，**负向断言不可用**：

| 写法 | 结果 |
|---|---|
| `^(?!.*高倍).*` | **1 项**（lookahead 产出垃圾，等于废掉整组） |
| `(高倍)` | 20 项 ✅ |
| `(?:高倍)` | 20 项 ✅（非捕获组可用） |
| `(高倍|[2-9]x|1[0-9]x)` | 21 项 ✅ |
| `.*` + `!!高倍`（`!!` 排除语法） | 91 项 ❌ 不支持 |
| `[]组名` 当节点集用 | 1 项 ❌ 只能做组内引用 |
| `^`+异体旗标（如 `🇭🇰`） | 4 项 ❌ `[Hy2]HK 01` 这类不带旗，会漏 |

**可行的"排除"只有一种写法**：订阅里费流节点名一律以 `🏳️‍🌈`（U+1F3F3）开头，普通节点不带，
所以用「首位不是 🏳」的否定字符类：

```ini
; 普通节点全集（70）
custom_proxy_group=♻️ 自动选择`url-test`^[^🏳].*`http://www.gstatic.com/generate_204`300,,50
; 地区 ∩ 普通 = 顺序 AND（替代 lookahead）
custom_proxy_group=🇭🇰 香港节点`url-test`^[^🏳].*(?:港|HK|Hong Kong)`http://www.gstatic.com/generate_204`300,,50
```

判定口径：香港全量 9 项、加 `^[^🏳]` 后 4 项（5 个 HK 高倍被剔除），说明 AND 生效。

### 2026-12-01 实测验收（真实订阅链路）

```
groups=35  rules=14473
♻️ 自动选择 70 │ 💸 费流节点 21 │ 👍 高级节点 8
🇭🇰 香港 4 │ 🇯🇵 日本 14 │ 🇺🇲 美国 14 │ 🇨🇳 台湾 10 │ 🇸🇬 新加坡 10 │ 🇰🇷 韩国 6
🏠 家宽 23 │ 📞 Talkatone 12
```

### 另一个坑：PowerShell 会加 BOM

用 `Set-Content -Encoding utf8` 改 ini 会写入 UTF-8 BOM，导致首行 `[custom]` 不被识别，
subconverter **静默忽略整份配置**、回落 ACL4SSR 默认模板（恒定 560463 字节，组名变成
`💬 OpenAi / 📹 油管视频 / 🎥 奈飞视频`）。改 ini 一律用 `node -e "fs.writeFileSync(p,s,'utf8'")`，
或确认文件前 3 字节是 `91,99,117`（`[cu`）。
