# <picture><source media="(prefers-color-scheme: dark)" srcset="./assets/mark-dark.png"><img src="./assets/mark-light.png" width="46" height="46" align="absmiddle" alt=""></picture> YeShell

**让日常运维和线上排障，变得更轻松、更踏实。**

平时处理线上问题，最折腾人的往往不是故障本身，而是要在 SSH 终端、数据库客户端、Redis / Kafka 工具和网页版 AI 之间来回切换、反复复制日志。

YeShell 把这些日常工作放进了同一个桌面端里：AI 助手就在终端、数据库和中间件旁边，随时陪你读报错、多机联查、看执行计划、理清排查方向；遇到拿不准的报错输出，划选文字右键点「询问含义」就能立刻看懂；一旦涉及删文件、清表、清缓存这类高风险操作，内置的风险审计还会主动替你踩一脚刹车。\
**内测反馈交流QQ群：1058294074**

**v1.0.0-beta.13 预发布版** · [全部版本][releases] · [问题反馈][issues]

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

下面通过 5 个常见的排障与运维场景，带你快速看看它平时是怎么帮忙的：

---

## 场景 1：Nginx 明明还在跑，怎么一访问就 502？

遇到「服务看着是活的，接口却不通」的情况不用慌。直接在终端右侧问一句，AI 会结合你刚查出来的错误日志定位原因：Nginx 转发到本机 `8080` 时连接被拒了，先确认端口有没有进程在监听，连检查命令也一并备好；如果每一步都想先过目再跑，切到「逐条确认」模式即可。

![SSH 终端显示 Nginx 返回 502，右侧 AI 助手对照日志解释上游连接被拒绝，并给出检查 8080 监听的命令](./screenshots/ssh-diagnosis.png)

## 场景 2：K8s 集群有节点异常，三台机器一起联合排查

线上故障常常牵涉好几台服务器，以前得在三四个黑框之间来回切、自己对着日志凑线索。现在打开「+ → 联合诊断」（或输入 `/diagnose`），直接把已连接的 SSH 主机一起勾上，填好问题就能在一个窗口里并发联查——所有检查都在后台独立 SSH 通道里静默运行，不会打断你前台正在用的终端。

![联合诊断选择器同时勾选三台 SSH 节点，可分别备注业务标签、选择是否附带 Shell 上下文和审批策略](./screenshots/joint-diagnosis-targets.png)

| 后台并发巡检，结论附带原始证据与行号 | 每步回执可展开核对，审批策略独立可控 |
| :--- | :--- |
| ![联合诊断在三台节点上并发执行 kubectl、journalctl 与 systemctl 检查，汇总节点状态并附带带行号引用的终端快照](./screenshots/joint-diagnosis-results.png) | ![展开异常节点的 kubelet 日志回执并查看联合诊断独立的只读自动执行、逐条确认与完全控制策略](./screenshots/joint-diagnosis-permissions.png) |
| 先查集群节点状态，定位到 `worker-01` 异常后，自动并发去各工作节点翻 `kubelet` 日志和服务状态。汇总结果会单独附上带采集时间和行号（如 `[T1:L4]`）的原始终端快照，还能在底部接着追问，不用重复跑命令。 | 每台机器跑了什么命令、返回什么输出、退出码是多少，展开卡片就能一目了然并一键复制。浮窗支持拖动、缩放、最大化与后台收起，并自带独立的「只读自动执行 / 逐条确认 / 完全控制」策略，只对本次选中的主机生效。 |

*注：多主机联合诊断需相应授权。*

## 场景 3：只取最近 20 笔订单，为什么慢了快半秒？

排查完应用直接切到数据库工作区（支持 MySQL、PostgreSQL、SQLite、SQL Server、Oracle）。把 `EXPLAIN` 执行计划交给旁边的数据库助手，很快就能看清慢在哪：为了取 20 条记录，全表扫描硬生生筛掉了 86 万行。助手会直接给出复合索引建议，方便你先去测试库验证效果。

![PostgreSQL 查询编辑器、执行计划与数据库助手并排展示，助手解释顺序扫描并给出待验证的复合索引建议](./screenshots/postgres-query-plan.png)

## 场景 4：Kafka 积压了 8,420 条消息，先查哪台消费者？

打开中间件工作区点进 `orders-worker` 消费组，6 个分区里 5 个都是正常的，8,420 条积压全卡在 P2 一个分区上。配合右侧助手的分析，不用盲目重启整组服务，直接去排查负责 P2 的那台消费者是不是卡在某条异常消息上反复重试就行。

![Kafka 消费组的分区位点表显示 P2 积压 8420 条，其余五个分区为零，右边是中间件 AI 的排查建议](./screenshots/kafka-consumer-lag.png)

## 场景 5：清理缓存、删表、清键值时，自动替你防呆兜底

线上操作最怕一时手滑，也怕清理命令误伤正在运行的服务。YeShell 在终端、数据库和中间件里都内置了独立的**风险分级审计与防呆保护**：常规只读检查可以顺畅放行，一旦碰到删除、清空、覆盖等高风险动作，哪怕开着自动模式也会强制拉响红色预警，交给你最后拍板。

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

| Redis 键值浏览：状态与过期时间一目了然 | 本地运维记忆：查明白的坑，存成自己的手册 |
| :--- | :--- |
| ![Redis 工作区选中一笔演示订单，展示哈希字段和剩余生存时间](./screenshots/redis-order.png) | ![本地记忆列表保存了网关 502 排查手册和测试环境的监听端口](./screenshots/ops-memory.png) |
| 不用进命令行反复手敲 `HGETALL` 和 `TTL`。按目录树点开键名，字段内容、数据类型和剩余过期时间清清楚楚，临时改个值也会先提示确认。 | 好不容易折腾清楚的故障排查顺序、端口约定和常用步骤，可以随手存进本地记忆（数据只保存在你本机）。下次遇到同类问题，翻出来就能照着查。 |

---

直接下载：[Windows (EXE)][win] · [macOS Apple 芯片 (DMG)][mac-arm] · [macOS Intel (DMG)][mac-intel] · [Linux (AppImage)][linux] · [全部版本][releases]

*支持接入主流云端大模型与本地 Ollama / vLLM 等 OpenAI 兼容接口。文中截图均取自 YeShell 中文界面（点击可查看大图），里面的主机、日志和业务数据均为演示用虚构数据。使用中遇到问题或有任何建议，欢迎来 [Issues][issues] 交流。*

[releases]: https://github.com/yesifu/YeShell-releases/releases
[issues]: https://github.com/yesifu/YeShell-releases/issues
[version]: https://github.com/yesifu/YeShell-releases/releases/tag/v1.0.0-beta.13
[win]: https://github.com/yesifu/YeShell-releases/releases/download/v1.0.0-beta.13/yeshell-1.0.0-beta.13-setup-x64.exe
[mac-arm]: https://github.com/yesifu/YeShell-releases/releases/download/v1.0.0-beta.13/yeshell-1.0.0-beta.13-macos-arm64.dmg
[mac-intel]: https://github.com/yesifu/YeShell-releases/releases/download/v1.0.0-beta.13/yeshell-1.0.0-beta.13-macos-x64.dmg
[linux]: https://github.com/yesifu/YeShell-releases/releases/download/v1.0.0-beta.13/yeshell-1.0.0-beta.13-linux-x64.AppImage
