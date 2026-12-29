# <picture><source media="(prefers-color-scheme: dark)" srcset="./assets/mark-dark.png"><img src="./assets/mark-light.png" width="46" height="46" align="absmiddle" alt=""></picture> YeShell

YeShell 是一款带 AI 伙伴的 SSH 终端。刚发完版就报错？让它对着日志和 GitLab 里的代码一起查。上次折腾了一晚上才找到的办法，也可以留给下次值班的自己。

**下载 v1.0.0-beta.14 预发布版** · [全部版本][releases] · [反馈][issues] · 内测交流 QQ 群 **1058294074**

[<img src="./assets/download-windows.png" width="158" height="54" alt="下载 Windows x64 安装包（EXE）">][win]
[<img src="./assets/download-mac-arm.png" width="158" height="54" alt="下载 macOS Apple 芯片版（DMG）">][mac-arm]
[<img src="./assets/download-mac-intel.png" width="158" height="54" alt="下载 macOS Intel 芯片版（DMG）">][mac-intel]
[<img src="./assets/download-linux.png" width="158" height="54" alt="下载 Linux x64 AppImage">][linux]

[其他安装包（.deb / .rpm / .pacman / 便携版）与 SHA-256 校验文件][version]

<details>
<summary>首次打开提示「未验证开发者」或「Windows 已保护你的电脑」？</summary>

还在预发布阶段，安装包暂时没做 Apple 公证和 Windows 代码签名，首次启动会被系统拦一下，不是安装包损坏：

- **macOS**：拖进「应用程序」后若打不开，去「系统设置 → 隐私与安全性」点「仍要打开」，或在终端执行 `xattr -dr com.apple.quarantine /Applications/YeShell.app`。
- **Windows**：SmartScreen 弹窗时点「更多信息 → 仍要运行」。
- **Linux**：AppImage 需先赋权 `chmod +x yeshell-*.AppImage`；习惯用包管理器可以直接在 [当前版本页][version] 下载 `.deb` / `.rpm` / `.pacman`。

下载后可用 [当前版本页][version] 同平台的 `SHA256SUMS-*.txt` 核对文件完整性。

</details>

[Q 版伙伴](#今晚选个-q-版伙伴一起值班) · [GitLab 联查](#刚发完版就报-502打开-gitlab-一起查) · [记忆 Agent](#陪你成长的记忆-agent) · [日常排障](#日常排障)

## 今晚，选个 Q 版伙伴一起值班

![六位 YeShell 伙伴轮流做出开心、思考、紧张、施法和跺脚的动作](./assets/companions.webp)

刚开始学 Linux，想弄懂 `ss -lnt` 里的每个字母？让「冒失的垂耳兔」慢慢讲给你听。半夜收到告警，找「值夜的雪鸮」一起翻日志。碰上慢查询，就换「守库的玄龟」来读执行计划。

打开 **AI 设置 → 通用 → 角色**，就能从 **11 个角色**里挑一位。她会歪着头想问题，碰到高风险命令会紧张得冒汗，命令跑成功了还会开心地跳一下。

![YeShell 选择 AI 职业界面，展示运维工程师「值夜的雪鸮」的立绘、专长和各个职业的 Q 版形象](./screenshots/companion-gallery.webp)

<details>
<summary>空闲时点一下她试试。要是连点三下呢？</summary>

选好喜欢的角色，点「确认选择」，再打开终端里的 AI 助手。闲下来摸摸头，她会送你一颗爱心。要是连点三下，小心她气得跺脚。

![SSH 里点了一下值夜的雪鸮，AI 侧栏里的 Q 版伙伴跳起来冒出一颗爱心](./screenshots/ssh-companion.png)

喜欢原来的小机器人？右键点终端里的 AI 助手入口，打开「经典模式」就能见到它。关掉经典模式，刚才选的伙伴就回来了。

</details>

## 刚发完版就报 502，打开 GitLab 一起查

> 网关和结算服务这次都发了版。帮我对照这两个版本和刚才的日志，看看请求断在哪儿了。

连上 GitLab.com 或公司自建的 GitLab，在终端助手里点 **＋ → 关联代码仓库**。网关和结算服务分两个仓库维护，给它们各自选好线上跑的版本就行。

助手对照了网关 `v1.6.0`、结算服务 `v2.8.1` 和终端里的启动日志，发现网关找对了服务，可 Service 把请求转到了 **8080**，应用却在监听 **8081**。

![终端左侧是 502 日志和应用监听端口，右侧助手对照两个 GitLab 仓库的发布标签，发现 8080 和 8081 对不上](./screenshots/gitlab-cross-repo.png)

<details>
<summary>想看看是哪一行配错了？点开 GitLab 仓库，直接问助手</summary>

在 **连接 → 代码仓库 → 新建 Git 连接** 里选 GitLab。打开仓库后，可以选分支、标签或某次提交，浏览文件、预览 Markdown，也能翻到单个文件的提交历史。

打开「AI 对话」，问一句「这两份 YAML 里的端口对得上吗？」助手会告诉你从哪儿查起。这次是 `service.yaml` 第 17 行和 `deployment.yaml` 第 19 行。

![GitLab 仓库浏览器打开 checkout-api 的 v2.8.1 标签，助手列出两份 YAML 的文件路径与行号](./screenshots/gitlab.png)

也支持 GitHub、GitHub Enterprise、Gitea 和通过 HTTPS 或 SSH 直连单个仓库。仓库工具只读。浏览文件时不会自动发送代码，提问后助手按需读取的目录和文件内容会发给所选模型。在终端里选「逐条确认」，每次读取前都能先核对仓库、版本和路径。

</details>

## 陪你成长的记忆 Agent

上次值班，归档盘明明还有空间，却怎么也写不进文件。你查了半天才发现，小文件太多，把 inode 用光了。于是你让 **YeShell PRO** 的记忆 Agent 记住自己的排查习惯，**看完 `df -h`，再看一眼 `df -i`。**

过了几天，另一台服务器也报了 `No space left on device`。这次你问「明明还剩 61G，为什么又写不进去了？」伙伴想起了你上次的排查顺序，帮你在输出里找到了 `IFree = 0`。点开回复里的记忆标记，还能看到它参考了哪条经验。

![归档服务器还剩 61G，终端助手展开「我的磁盘排查顺序」，结合 df -i 的结果解释 inode 已耗尽](./screenshots/memory-recall.png)

你也可以让伙伴从平时的终端对话里整理经验。在 **AI 设置 → 记忆** 里，「自动记住」和「回答时参考记忆」可以分开设置。想自己挑哪些值得留下，就只开后一个，手动记下你验证过的办法。

<details>
<summary>试着存下第一条经验，看看助手都记住了什么</summary>

把这条消息发到终端旁的 **AI 输入框**，就能存成一条个人排查手册，换台主机也能用。

```text
/remember user runbook 我的磁盘排查顺序: 磁盘还有空间却写不进文件时，先对照 df -h 和 df -i，再找小文件最多的目录。
```

只适用于某台主机的端口约定，可以记在对应的连接配置下。临时排查的线索也可以只留在当前会话里。

点「查看记忆」，就能核对每一条的来源、上次使用时间和使用次数。觉得有用的可以确认，已经过时的可以归档，以后需要还能恢复。

![记忆管理页展开个人运行手册，显示来源片段、上次使用时间和使用次数，顶部可切换已记住、待确认和已归档](./screenshots/ops-memory.png)

记忆保存在本机。自动整理时，相关对话和终端片段会发送给你选的模型。回答时，模型会收到这次用到的记忆。关联了代码仓库的那轮对话会跳过自动整理。

</details>

## 日常排障

### Nginx 明明还在跑，怎么一访问就 502？

碰到看不懂的报错，选中那几行，右键点「询问含义」。想接着查，就在旁边问助手「我该先看哪儿？」这次日志里写着连接本机 `8080` 时被拒绝了。助手建议先查有没有进程在监听，连检查命令也写好了。

![SSH 终端显示 Nginx 返回 502，右侧 AI 助手对照日志解释上游连接被拒绝，并给出检查 8080 监听的命令](./screenshots/ssh-diagnosis.png)

### K8s 集群有节点异常，三台机器一起查

打开「＋ → 联合诊断」或输入 `/diagnose`，勾上已经连好的三台 SSH 主机，问一句「哪个节点出了问题？帮我查查 kubelet。」助手会通过独立的 SSH 通道在后台同时检查，你手里的终端还可以照常用。

![联合诊断选择器同时勾选三台 SSH 节点，可分别备注业务标签、选择是否附带 Shell 上下文和审批策略](./screenshots/joint-diagnosis-targets.png)

| 后台并发巡检，结论附带原始证据与行号 | 每步回执可展开核对，审批策略独立可控 |
| :--- | :--- |
| ![联合诊断在三台节点上并发执行 kubectl、journalctl 与 systemctl 检查，汇总节点状态并附带带行号引用的终端快照](./screenshots/joint-diagnosis-results.png) | ![展开异常节点的 kubelet 日志回执并查看联合诊断独立的只读自动执行、逐条确认与完全控制策略](./screenshots/joint-diagnosis-permissions.png) |
| 先查集群节点状态，定位到 `worker-01` 异常后，自动并发去各工作节点翻 `kubelet` 日志和服务状态。汇总结果会单独附上带采集时间和行号（如 `[T1:L4]`）的原始终端快照，还能在底部接着追问，不用重复跑命令。 | 每台机器跑了什么命令、返回什么输出、退出码是多少，展开卡片就能一目了然并一键复制。浮窗支持拖动、缩放、最大化与后台收起，并自带独立的「只读自动执行 / 逐条确认 / 完全控制」策略，只对本次选中的主机生效。 |

*注：多主机联合诊断需相应授权。*

### 只取最近 20 笔订单，为什么等了快半秒？

把 PostgreSQL 的 `EXPLAIN` 执行计划贴给数据库助手，问问这条 SQL 慢在哪儿。原来它扫了一遍整张表，光是不符合条件的记录就读了 86 万多行。助手给了个按账户和时间建索引的草稿，你可以先拿到测试库试试。

数据库工作区也支持 MySQL、SQLite、SQL Server 和 Oracle。

![PostgreSQL 查询编辑器、执行计划与数据库助手并排展示，助手解释顺序扫描并给出待验证的复合索引建议](./screenshots/postgres-query-plan.png)

### Kafka 积压了 8,420 条消息，先查哪个消费者？

点开 `orders-worker` 消费组，六个分区里有五个已经追平，8,420 条积压全在 P2。助手建议先翻负责 P2 的消费者日志，看看它是不是一直在重试同一条消息。

![Kafka 消费组的分区位点表显示 P2 积压 8420 条，其余五个分区为零，右边是中间件 AI 的排查建议](./screenshots/kafka-consumer-lag.png)

### 要删文件、清缓存，能先让我看一眼吗？

可以。在终端里选「逐条确认」，每条命令都要等你点头才会执行。选「只读自动执行」，常规只读检查可以自动跑，涉及删除或覆盖的高风险命令仍会请你确认。若选择「完全控制」，终端助手也能自动执行高风险命令。

比如清理服务器 `/tmp` 目录时，AI 会先核对进程状态，分清哪些是能删的构建残留、哪些是绝不能动的系统目录（如 `.X11-unix`、`systemd-private-*`），并在真正执行 `rm -rf` 前弹出**高风险拦截卡**：

![SSH 终端排查 /tmp 目录残留，右侧 AI 助手区分可清理缓存与系统目录，并对 rm -rf 命令弹出红色高风险确认卡片](./screenshots/ssh-high-risk-audit.png)

| 数据库防呆：漏写 `WHERE` 的删改语句自动标红拦截 | 中间件防呆：清库、删键、重置位点层层把关 |
| :--- | :--- |
| ![数据库 AI 助手拦截未带 WHERE 条件的全表 DELETE 语句并弹出红色高风险确认卡](./screenshots/db-delete-audit.png) | ![中间件 AI 助手拦截 Redis FLUSHDB 高危清空命令并弹出红色确认卡](./screenshots/mw-delete-audit.png) |
| 像不带 `WHERE` 的全表 `DELETE` / `UPDATE`，以及 `DROP`、`TRUNCATE` 等破坏性 SQL 会被静态审计直接拦下；你可以点「预填到 SQL 控制台」补全条件后再手动执行。手动在表格里删单行时，没有主键也会主动拒绝操作，防止误删。 | 在 Redis 和 Kafka 里遇到 `FLUSHDB`、批量 `DEL`、删除 Topic 或重置消费位点时，同样会弹出红色高风险拦截，支持先「填入命令行」核对参数；界面上的删键、删分组按钮也全部带有二次确认。 |

---

## 皮肤中心：白天盯屏、夜班值守，换套顺眼的配色

每天对着终端好几个小时，看着舒服比什么都重要。在「设置 → 皮肤中心」里可以一键切换**暗色主题**与**明亮主题**（两套模式各自记住你喜欢的配色方案），下方还内置了数十款终端主题，带实时命令预览和 16 色色板，点一下就能全局生效。

![YeShell 皮肤中心展示暗色主题、明亮主题与多款内置终端配色方案预览](./screenshots/skin-center.png)

## 日常高频工具，也都替你准备齐了

| 连接中心：所有机器与服务统一归组 | 内置 SFTP：看完日志直接下载到本地 |
| :--- | :--- |
| ![浅色主题的连接中心按组列出网关、应用和后台节点](./screenshots/connections.png) | ![在 SSH 会话中打开 SFTP 浏览远端日志目录](./screenshots/sftp-logs.png) |
| 不管是 SSH 主机、跳板机、RDP 远程桌面、串口，还是数据库和中间件，都可以按业务分组管起来，不用记一串 IP，点开就能连。 | 在终端里刚定位到问题日志，想拉下来细看或发给同事，不用再额外打开传输软件，点开右侧 SFTP 面板勾选文件就能下载，删除远端文件也有防误删确认。 |

### 这笔订单还会在 Redis 里留多久？

在左边展开订单键，右边就能看到订单状态、金额和剩余时间。这笔订单的 TTL 是 900 秒，也就是再过 15 分钟缓存就会过期。

![Redis 工作区选中一笔演示订单，展示哈希字段和剩余的 900 秒 TTL](./screenshots/redis-order.png)

---

直接下载：[Windows (EXE)][win] · [macOS Apple 芯片 (DMG)][mac-arm] · [macOS Intel (DMG)][mac-intel] · [Linux (AppImage)][linux] · [全部版本][releases]

*支持接入主流云端大模型与本地 Ollama / vLLM 等 OpenAI 兼容接口。截图取自 YeShell 中文界面，主机、仓库、日志、记忆和 AI 对话均为演示数据。遇到问题或有建议，欢迎来 [Issues][issues] 交流。*

[releases]: https://github.com/yesifu/YeShell-releases/releases
[issues]: https://github.com/yesifu/YeShell-releases/issues
[version]: https://github.com/yesifu/YeShell-releases/releases/tag/v1.0.0-beta.14
[win]: https://github.com/yesifu/YeShell-releases/releases/download/v1.0.0-beta.14/yeshell-1.0.0-beta.14-setup-x64.exe
[mac-arm]: https://github.com/yesifu/YeShell-releases/releases/download/v1.0.0-beta.14/yeshell-1.0.0-beta.14-macos-arm64.dmg
[mac-intel]: https://github.com/yesifu/YeShell-releases/releases/download/v1.0.0-beta.14/yeshell-1.0.0-beta.14-macos-x64.dmg
[linux]: https://github.com/yesifu/YeShell-releases/releases/download/v1.0.0-beta.14/yeshell-1.0.0-beta.14-linux-x64.AppImage
