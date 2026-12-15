# Mihon Harmony Preview —— 维护手册

> 面向后续接手维护的人或 AI 助手。读完本文并拿到一个有 `repo` + `workflow` 权限的 GitHub token，
> 就应能完整理解现状并继续维护本仓库。
>
> 仓库：`https://github.com/Xun2202/mihon-harmony`　维护者 GitHub 账号：`Xun2202`
> 本仓库在 GitHub 上仍标记为 fork 自 `zsyou/mihon-harmony`（无法自行取消），但 `main` 上已经没有 Mihon 源码，
> 只有补丁、脚本、workflow 和文档。2026-09-26 之前的 fork 历史仍在 git 里。

---

## 1. 背景与目标

- [Mihon](https://github.com/mihonapp/mihon) 是安卓漫画阅读器。用户在华为 HarmonyOS NEXT 设备上通过**卓易通**（安卓兼容层）运行它。
- 卓易通的 SAF 文件提供方不支持 `renameDocument`，导致章节下载失败。[zsyou/mihon-harmony](https://github.com/zsyou/mihon-harmony)
  做了改名回退修复，上游 PR [mihonapp/mihon#3446](https://github.com/mihonapp/mihon/pull/3446) 截至 2026-10 仍未合并。
- 用户要用 Mihon 的 **Private 扩展安装器**（把扩展装进 App 自己的目录，绕开卓易通对安装第三方 APK 的限制）。
  上游在 `release` 构建类型里隐藏了该选项（`SettingsAdvancedScreen.kt` 里 `if (isReleaseBuildType) it != PRIVATE`），
  只有 `preview` 构建类型才显示。
- 作者只发布 `release` 构建，官方 Beta 又没有下载修复。因此本仓库：**基于官方稳定版 + 补丁，编译 `preview` 构建类型，并让 App 从本仓库检查更新。**

## 2. 现状总览

| 项目 | 内容 |
| --- | --- |
| 产物 | 每个官方稳定版对应一个 Release，tag `v<官方版本>-harmony-preview.<N>` |
| 包名 | `app.mihon.debug`（nightly 构建类型自带后缀——官方 v0.21.0 把 preview 改名为 nightly，可与官方 `app.mihon` 并存） |
| 推荐安装文件 | `mihon-<tag>-arm64-v8a.apk` |
| 构建方式 | GitHub Actions `.github/workflows/harmony_preview.yml` |
| 触发 | 每天 UTC 04:17 定时 + 手动 `workflow_dispatch`（支持 `dry_run`） |
| 补丁检查 | `.github/workflows/check_patches.yml`：补丁改动时 + 每周一，试套官方最新稳定版（必须成功）和 `main`（只警告） |
| 签名 | 自建密钥，存放于仓库 Secrets；备份见 §6 |
| 应用内更新 | 已启用，指向本仓库 Release |

已发布版本：

- `v0.20.4-harmony-preview.1` —— 首个 preview 构建，**没有**应用内更新器（旧 fork 流水线）。
- `v0.20.4-harmony-preview.2` —— 加入应用内更新器（旧流水线）。
- `v0.20.4-harmony-preview.3` —— 加入 CBZ 临时目录 / 残留容错（旧流水线）。
- 从 2026-10-03 起由本补丁流水线构建；补丁内容与 preview.3 完全一致（已用两套流程产出的源码树逐文件比对确认）。
  切换当天用 `dry_run` 构建了 `v0.20.4-harmony-preview.4` 的 APK 做验证（未发布）：包名 `app.mihon.debug`、versionCode 2904、
  versionName `0.20.4-harmony.4-7876`、签名证书与 preview.3 相同、ZIP 条目数相同。
- `v0.20.4-harmony-preview.4` —— 2026-10-06，加入补丁 0004（数据库 busy timeout / 连接池配置），修复 `database is locked` 闪退。
  是补丁流水线发布的第一个正式版本（versionCode 2904）。
- `v0.20.4-harmony-preview.5` —— 2026-10-06，加入补丁 0005（后台保活：静音音轨 + 唤醒锁，下载服务改 `mediaPlayback` 类型，
  设置 → 下载 新增开关）。修复卓易通后台冻结导致下载停住、以及由此触发的 dataSync 6 小时超时闪退（versionCode 2905）。
- `v0.20.4-harmony-preview.6` —— 2026-10-06，加入补丁 0006（下载通知统一为 Animeko 样式：数量标题、速度 + 进度正文、
  进度条、展开显示当前项；新文件 `DownloadSpeedMeter.kt`）。与 anikku-harmony preview.4、animeko-harmony harmony.7 同一轮
  （versionCode 2906）。
- `v0.20.4-harmony-preview.7` —— 2026-10-06，加入补丁 0007（启动时删除已安装完成的 `update.apk`）。Mihon 的更新流程本身在卓易通里一直正常，
  这一版只是跟 anikku-harmony preview.5 / animeko-harmony harmony.8 一起把"更新包残留在缓存里"统一清掉（versionCode 2907）。
- `v0.20.4-harmony-preview.8` —— 2026-10-06，加入补丁 0008（检查更新先读 `repo` 分支的 `releases.json` 镜像，再退回 `api.github.com`）。
  起因是 Anikku 用户撞上匿名 GitHub 接口每 IP 每小时 60 次的配额（HTTP 403）；Mihon 走同一条路，只是还没撞上。
  与 anikku-harmony preview.7 / animeko-harmony harmony.9 同一轮（versionCode 2908）。
- `v0.20.4-harmony-preview.9` —— 2026-10-11，加入补丁 0009（FlexibleAdapter 改从 Maven Central 取，构建修复）和 0010（移植 anikku-harmony 0016：
  目录改名 `moveDocument` / 合并 / 校验 / 重试，下载队列显示失败原因）。起因是 Anikku 用户的「下载 100% 后变 !」；Mihon 的 0001 是同一份
  `renameToOrCopy`，按跨 App 规则一起改（versionCode 2909）。
- `v0.20.4-harmony-preview.10` —— 2026-10-12，加入补丁 0011（点「下载」被静默跳过的修复：按下载缓存判断已下载、磁盘残留目录完整则登记 / 不完整则删掉重下、
  漫画页面 Snackbar 说明没入队的原因）和 0012（崩溃日志过滤卓易通图形层噪音 + 附应用自己的最近 600 行日志）。起因是用户上报「有个资源点了下载按钮卡了一下但没开始」，
  导出的 crash log 里 701 行有 690 行是卓易通噪音、Mihon 自己只剩 3 行（versionCode 2910）。
- `v0.20.4-harmony-preview.11` —— 2026-10-12，加入补丁 0013（重试失败章节不再弹「已在队列中」）。preview.10 发出后自查发现的，与 Anikku preview.10 同一轮（versionCode 2911）。
- `v0.21.0-harmony-preview.1` —— 2026-10-12，**补丁系列 rebase 到官方 v0.21.0**（v0.20.4 之后 273 个提交：Metro DI、preview 构建类型改名 nightly、
  `DownloadJob` / `LibraryUpdateJob` 改 Worker、`AppUpdateDownloadJob` 删除、`DownloadNotifier` 与下载队列 API 重写、签名改读 `storeFile`）。
  功能与 preview.11 相同；0004（busy_timeout）/ 0009（FlexibleAdapter）因上游已含而删除，其余补丁号不变（§5.1 有逐张要点）。
  流水线：解码密钥到文件给 `storeFile`、按源码树自动识别 nightly / preview 构建类型、`assembleNightly`。
  versionCode 3601（上游 36 × 100 + 1），versionName `0.21.0-harmony.1-8157`，包名仍 `app.mihon.debug`，签名不变，可从 v0.20.4 系列直接覆盖（升级前先在 App 里备份，见 README）。
- `v0.21.0-harmony-preview.2` —— 2026-10-12，加入补丁 0014：书架 / 浏览页新增显示模式「全景松散网格」（从 anikku-harmony 0015 + 0020 移植：横版封面按 3:2 画、瀑布流排布、自动列宽 168 dp）。versionCode 3602。
- `v0.21.1-harmony-preview.1` —— 2026-10-12，**定时任务自动发布**：官方 v0.21.1（versionCode 37）出来后 14 张补丁直接套上。功能与 v0.21.0-preview.2 相同，versionCode 3701。用户的 App 没看到它——见下一条。
- `v0.21.1-harmony-preview.2` —— 2026-10-12，加入补丁 0015（显示模式「全景紧凑网格」）、0016（瀑布流快速滚动条拇指不抽搐）、0017（更新器按版本号取最大，修「检查更新一直停在 v0.21.0-harmony-preview.2」）。versionCode 3702。装着 ≤ v0.21.1-preview.1 的用户这一次要手动装，之后更新检查就正常。
- `v0.21.1-harmony-preview.3` —— 2026-10-13，加入补丁 0018（全景格子形状持久化，滑动中不把新形状写进布局，封面横竖同一调用点）。versionCode 3703，versionName `0.21.1-harmony.3-8177`，签名与 preview.2 相同（`4bd90284…ea8a`）。模拟器（AVD harmony34，TCG）验过形状与落盘，掉帧要用户真机确认。
- `v0.21.1-harmony-preview.4` —— 2026-10-13，加入补丁 0019（全景网格连续 300 ms 不滚动才算停下来；浏览页提前学已加载、还没上屏的封面形状）。versionCode 3704，versionName `0.21.1-harmony.4-8178`，签名与 preview.3 相同（`4bd90284…ea8a`）。本轮 Mihon 只编译，没上模拟器（`PanoramaCoverShapes.kt` 与 Anikku 已测的 0027 逐字节相同）。
- `v0.21.1-harmony-preview.5` —— 2026-10-13，加入补丁 0020（瀑布流快速滚动条拇指不再大约每行回跳一下：位置跨帧累加，滚动中冻结总长度，停下后 150 ms 平滑）。versionCode 3705，versionName `0.21.1-harmony.5-8179`，签名与 preview.4 相同（`4bd90284…ea8a`）。正式 run 38424091586（15:47 UTC，target `3d89a0796`），arm64 26,940,093 B、SHA-256 `d9639da6…`；DEX 含新滚动条字段。发出时 `repo` 分支 `releases.json` 第一项是它（当时共 19 条）。**已发布但被 0.21.2 系取代，不要装**：3705 低于同日定时任务发出的 `v0.21.2-harmony-preview.1`（3801），手机提示版本过老拒装。Release 保留未删（更新器取最高版本，不会推给已在 0.21.2 的用户）。
- `v0.21.2-harmony-preview.1` —— 2026-10-13，**定时任务自动发布**。上游 Mihon 2026-10-13 04:27 UTC 发了 v0.21.2；定时 run 38392710194（11:47 UTC，target `f32a21972`，含补丁 0001–0019）套上后发布。versionCode 3801。功能同当时的 v0.21.1-harmony-preview.4（还没有 0020）。用户手机升到了它。
- `v0.21.2-harmony-preview.2` —— 2026-10-13，含补丁 0020，已被 preview.3 取代。同一套 20 张补丁（含 0020）在干净 v0.21.2 树 `/tmp/mihon-verify212` 套用成功（`prepare-source.sh … v0.21.2 2`，versionCode 3802）。跳过单独 dry_run：0.21.2 preview.1 已用前 19 张编过，0020 只改 `VerticalFastScroller.kt`，正式 run 编译失败不会发布。正式 run 38427442080（16:09 UTC，target `3d89a0796`）。`app.mihon.debug` versionCode 3802、versionName `0.21.2-harmony.2-8191`，签名 `4bd90284…ea8a` 不变，arm64 26,956,473 B、SHA-256 `1a9cd9d5…`，DEX 含新滚动条字段。`repo` 分支 `releases.json` 前三项 `v0.21.2-harmony-preview.2`、`v0.21.2-harmony-preview.1`、`v0.21.1-harmony-preview.5`（共 20 条）。拇指顺不顺要用户在这一版上真机确认。0021 起这套估算已删除。
- `v0.21.2-harmony-preview.3` —— 2026-10-13，已被 preview.4 取代。加入补丁 0021（自建全景瀑布流：末尾不再左空、列数变化当帧重排、滚动条用真实内容高度）。versionCode 3803，versionName `0.21.2-harmony.3-8192`，签名与 preview.2 相同（`4bd90284…ea8a`）。开发树 `/tmp/mihon-verify212` `dev-0021` 提交 `08bd109`（底座 v0.21.2 + 0001–0020），流水线 `e5c6c734e`。`:presentation-core:spotlessCheck` `:app:spotlessCheck` 通过，`:presentation-core:testDebugUnitTest` 16/16，`:app:compileNightlyKotlin` 通过。干净 v0.21.2 树套 21 张成功，12 个改动文件 `cmp` 一致。`check_patches` run 38453485932、`dry_run` run 38453484931、正式 run 38454541710 均成功。arm64 26,940,089 B（SHA-256 前缀 `58ea2694f782`），universal 67,249,088 B，DEX 含 `PanoramaMasonryLayout`。`repo` 分支 `releases.json` 第一条即此版，共 21 条。未上模拟器。与 anikku-harmony 0030 同源。
- `v0.21.2-harmony-preview.4` —— 2026-10-14，已被 preview.5 取代。加入补丁 0022（更新页下载：专用客户端重试 + Range 续传，失败在更新说明上方用红字写原因）。versionCode 3804，versionName `0.21.2-harmony.4-8193`，签名与 preview.3 相同（`4bd90284…ea8a`）。开发树 `/tmp/mihon-verify212` 分支 `dev-0022` 提交 `e1a029d`（底座 v0.21.2 + 0001–0021 + 0022），流水线 `779cccafc`。主代理复跑 `:app:spotlessCheck :app:compileNightlyKotlin :app:testDebugUnitTest --tests '*AppUpdateApkDownloaderTest*'` 退出 0，3/3、skipped 0。干净 v0.21.2 以 N=4 套全部 20 张（0001–0022，0004 / 0009 早已删除） → versionCode 3804，与开发树只差版本号。`check_patches` run 38512243044、`dry_run` run 38512260459、正式 run 38513011212 均成功。Release 非 draft、非 prerelease，target `779cccafc`。arm64 26,942,369 B（SHA-256 前缀 `fbcf9c960068`），universal 67,251,368 B，DEX 含 `Update download attempt`、`update.apk`，资源含 `harmony_update_download_timeout`。`repo` 分支 `releases.json` 22 条，第一条即此版。从旧版升到这一版时，点下载的仍是旧代码，第一下可能还会失败，再点即可；从 preview.4 往后的更新才自动重试。Anikku 不适用；Animeko 待确认。
- `v0.21.2-harmony-preview.5` —— 2026-10-14 07:39 UTC，已被 preview.6 取代。加入补丁 0023–0029（返回位置按 key 记、布局世代、封面形状按版本通知、滚动条按下即抓、自动列宽分档、瀑布流滚动条不再每帧重启），与 anikku-harmony 0031–0037 一一对应、同源。versionCode 3805，versionName `0.21.2-harmony.5-8200`，签名与 preview.4 相同（`4bd90284…ea8a`）。流水线 `0066de0e4`。`check_patches` run 38527739609、`dry_run` run 38527787706、正式 run 38529020510 均成功。`app.mihon.debug`，arm64 26,942,369 B（SHA-256 前缀 `1f52f85fbac7`），universal 67,251,368 B。DEX 含 `PanoramaColumns$Tiered`、`holdOpaqueWhileThumbGrabbed`、`PanoramaMasonryContentEpoch`。`repo` 分支 `releases.json` 23 条，第一条即此版。子代理（grok-4.7-high-fast）实现；主代理复跑 `:presentation-core:spotlessCheck :app:spotlessCheck :presentation-core:testDebugUnitTest :app:testDebugUnitTest :app:compileNightlyKotlin --rerun-tasks` 通过（presentation-core 35 个用例，0 失败，2 个门控跳过；app 28 个，0 失败）。干净树 `/tmp/mihon-verify213`（v0.21.2，N=5）套用成功，12 个改动文件与开发树 `cmp` 一致。没有真机 / 模拟器手势测试。`PanoramaMasonry.kt` / `PanoramaMasonryLayout.kt` / `PanoramaMasonryLayoutTest.kt` 与 Anikku 逐字节相同。series 27 张（0001–0029，0004 / 0009 已删）。
- `v0.21.2-harmony-preview.6` —— 2026-10-14 10:31 UTC，已被 preview.7 取代。加入补丁 0030–0032（`PanoramaColumns.Shaped`、形状模式、滚动条热区收回为绘制宽度），与 anikku-harmony 0038–0040 一一对应、同源。versionCode 3806，versionName `0.21.2-harmony.6-8203`，签名与 preview.5 相同（`4bd90284…ea8a`）。流水线 `e8220fba2`。`check_patches` run 38548385048、`dry_run` run 38548395586、正式 run 38549485379 均成功。`app.mihon.debug`，arm64 26,958,753 B（SHA-256 前缀 `e7233bbfcd39`），universal 67,267,752 B。DEX 含 `PanoramaColumns$Shaped`、`PanoramaShapeMode`、`committedShapeVersion`。manifest 无 ui-test 的 ComponentActivity。DEX 里的 `robolectric` 字符串 5 处，与上一版相同，来自第三方库的运行时检测，不是新依赖进包。`repo` 分支 `releases.json` 24 条，第一条即此版。子代理（grok-4.7-high-fast）实现；主代理复跑 `:presentation-core:spotlessCheck :app:spotlessCheck :presentation-core:testDebugUnitTest :app:testDebugUnitTest :app:compileNightlyKotlin --rerun-tasks` 通过（presentation-core 51 个用例，0 失败，2 跳过；app 35 个）。干净树 `/tmp/mihon-verify214`（v0.21.2，N=6）套用成功，18 个改动文件与开发树 `cmp` 一致。没有真机手势测试。三个共享文件与 Anikku 0038–0040 逐字节相同。series 30 张（0001–0032，0004 / 0009 已删）。
- `v0.21.2-harmony-preview.8` —— 2026-10-14 12:01 UTC，已被 preview.9 取代。加入补丁 0034（全景滚动没碰到两端时返回精确 delta），与 anikku-harmony 0042 同源。versionCode 3808，versionName `0.21.2-harmony.8-8205`，签名与 preview.7 相同（`4bd90284…ea8a`）。流水线 `00a9ff810`。`check_patches` run 38558901975、`dry_run` run 38558925925、正式 run 38559877474 均成功。这次 dry_run 成功后才触发正式 run，等待脚本已修好。`app.mihon.debug`，arm64 26,958,753 B（SHA-256 前缀 `79476a3a4758`），universal 67,267,752 B。体积与 preview.7 相同，是对齐填充，分辨版本看 SHA-256 / versionCode。manifest 无 ui-test。`repo` 分支 `releases.json` 26 条，第一条即此版。开发树 `dev-0023` 提交 `be7349e`。`:presentation-core:spotlessCheck :app:spotlessCheck :presentation-core:testDebugUnitTest :app:testDebugUnitTest :app:compileNightlyKotlin` 通过（presentation-core 55 个用例，0 失败，2 跳过；app 35 个）。干净树 `/tmp/mihon-verify216`（v0.21.2，N=8）套用成功，20 个改动文件与开发树 `cmp` 一致。`PanoramaMasonry.kt` 与 Anikku 0042 逐字节相同。0033 的诊断日志保留。series 32 张（0001–0034，0004 / 0009 已删）。
- `v0.21.2-harmony-preview.7` —— 2026-10-14 11:15 UTC，已被 preview.8 取代。加入补丁 0033（全景网格滑动诊断，不改滚动行为），与 anikku-harmony 0041 同源。versionCode 3807，versionName `0.21.2-harmony.7-8204`，签名与 preview.6 相同（`4bd90284…ea8a`）。流水线 `15289c4df`。`check_patches` run 38553790858、`dry_run` run 38553801784、正式 run 38553912820 均成功。`app.mihon.debug`，arm64 26,958,753 B（SHA-256 前缀 `9f97e5d14716`），universal 67,267,752 B。体积与 preview.6 相同，是对齐填充，分辨版本看 SHA-256 / versionCode。DEX 含 `Panorama scroll trace`、`gapLastMove=`、`fling start v=`。manifest 无 ui-test。`repo` 分支 `releases.json` 25 条，第一条即此版。开发树 `dev-0023` 提交 `7b0bddc`。`:presentation-core:spotlessCheck :app:spotlessCheck :presentation-core:testDebugUnitTest :app:testDebugUnitTest :app:compileNightlyKotlin` 通过（presentation-core 54 个用例，0 失败，2 跳过；app 35 个）。干净树 `/tmp/mihon-verify215`（v0.21.2，N=7）套用成功，20 个改动文件与开发树 `cmp` 一致。`PanoramaScrollTrace.kt` / `PanoramaMasonry.kt` 与 Anikku 0041 逐字节相同。series 31 张（0001–0033，0004 / 0009 已删）。不改滑动手感。正式 run 在 dry_run 结束前就触发了（等待脚本把一次 API 报错当成完成）；正式 run 在同一并发组里排队，等 dry_run 成功后才执行，结果无影响。
- `v0.21.2-harmony-preview.9` —— 2026-10-14 12:51 UTC，已被 preview.10 取代。加入补丁 0035（滚动条：按在画出来的拇指上立即抓；拇指旁边 20 dp 要按住 120 ms 不动才抓），与 anikku-harmony 0043 同源。versionCode 3809，versionName `0.21.2-harmony.9-8206`，签名与 preview.8 相同（`4bd90284…ea8a`）。流水线 `143b93517`。`check_patches` run 38564906465、`dry_run` run 38564985618、正式 run 38566077398 均成功（dry_run 成功后才触发正式 run）。`app.mihon.debug`，arm64 26,958,757 B（SHA-256 前缀 `01b7d412a7a6`），universal 67,267,756 B。manifest 无 ui-test。开发树 `dev-0023` 提交 `e1621be`（发版时为 `6d579ec`，之后只改了提交信息里的同源编号，代码相同）。`VerticalFastScroller.kt` 的 Harmony 段与 Anikku 0043 相同（Anikku 多第四根滚动条）。series 33 张（0001–0035，0004 / 0009 已删）。
- `v0.21.2-harmony-preview.10` —— 2026-10-14 13:35 UTC，已被 preview.11 取代。加入补丁 0036（滚动性能记录器：设置 → 高级 →「滚动性能记录（调试）」，左下角「记录」按钮导出脱敏的帧耗时文件），与 anikku-harmony 0044 同源。versionCode 3810，versionName `0.21.2-harmony.10-8207`，签名与 preview.9 相同（`4bd90284…ea8a`）。流水线 `bdcc008e0`。`check_patches` run 38570494789、`dry_run` run 38570546143、正式 run 38572070546 均成功。`app.mihon.debug`，arm64 26,976,657 B（SHA-256 前缀 `0df8d7c4aea7`），universal 67,285,656 B。DEX 含 `harmony_scroll_perf_recorder`、`FrameMetrics 未提供`、`privacy: no titles`、`mark user`，preview.9 没有。manifest 无 ui-test。开发树 `dev-0023` 提交 `9f61aef`（发版时为 `46e8ef9`，代码相同），`:presentation-core:testDebugUnitTest :app:testDebugUnitTest` 通过（presentation-core 59 个用例，0 失败，2 跳过；app 41 个）。发版时 `HarmonyFramePerf.kt` / `PanoramaFrameCounters.kt` / `PanoramaScrollTrace.kt` / `PanoramaMasonry.kt` / `HarmonyFramePerfTest.kt` 与 Anikku 0044 逐字节相同；0037 起 `HarmonyFramePerf.kt` 不再与 Anikku 0044 逐字节相同。分析脚本在归档仓 `tools/scroll-perf-analyze/analyze.py`。series 34 张（0001–0036，0004 / 0009 已删）。发版后 `repo` 分支 `releases.json` 的第一条仍是 preview.9：GitHub「列出 Releases」接口不按创建时间排序，preview.10 排在第 7 位（下标 6）。App 端按版本号取最大，不受影响。`write-release-index.sh` 已改为翻完所有页、按 `created_at` 倒序取 30 条（`1db0e3620`，`release_index` run 38574198250），当时第一条是 preview.10，共 28 条。preview.11 起为 29 条、第一条 preview.11。
- `v0.21.2-harmony-preview.11` —— 2026-10-14 约 16:25 UTC，已被 preview.12 取代。加入补丁 0037–0040（记录器补上被丢掉的 FrameMetrics 报告、各阶段分位数和长按对照开关；滑动中学到的跨档形状等停稳再提交；浏览预取默认只读封面文件头；翻页追加不再整表重排）。versionCode 3811，versionName `0.21.2-harmony.11-8211`，签名与 preview.10 相同（`4bd90284…ea8a`）。流水线 `33568c567`。`check_patches` run 38595775346、`dry_run` run 38595854992、正式 run 38597112426 均成功。`app.mihon.debug`，arm64 27,009,425 B（SHA-256 前缀 `544cefae3f39`），universal 67,318,424 B。DEX 含 `harmony-scroll-perf`、`HarmonyPerfToggles`、`HarmonyFramePerfSampler`、`mark toggle`、`harmony_fade`、`cpu_pool`、`privacy: no titles`。开发树 `/tmp/mihon-verify212` 分支 `dev-0024` HEAD `005f27b`（0037=`400fd6c`，0038=`6a7156b`，0039=`14f48c5`，0040=`005f27b`）。`spotlessCheck`、`:app:compileNightlyKotlin`、`:presentation-core:testDebugUnitTest`、`:app:testDebugUnitTest` 通过（presentation-core 65 个用例，0 失败，2 跳过；app 49 个，0 失败）。干净树 `/tmp/mihon-verify217`（v0.21.2，N=11）套用后，除 `app/build.gradle.kts` 的版本号 / 更新器行外，改动文件与开发树 `cmp` 一致。`HarmonyFramePerf.kt` / `HarmonyPerfToggles.kt` 计划与 anikku-harmony 0044 逐字节同源，**Anikku 侧待移植**。0038 / 0039 / 0040 与 anikku-harmony 0025/0027、0027、0030 同一份做法，Anikku 本轮没改，同病待修。分析脚本在归档仓 `tools/scroll-perf-analyze/analyze.py`（当时认导出格式 `harmony-scroll-perf` 2；0041 起改为 3）。series 38 张（0001–0040，0004 / 0009 已删）。`repo` 分支 `releases.json` 当时 29 条、第一条 preview.11（该索引提交的 SHA 待确认）。约 16:52 UTC 的两份记录把「报帧被丢」排除（drops 全是 0），并看到 0038 / 0039 加重了占位先横后缩，见 §5.1 0041–0045。Animeko 没有全景瀑布流网格，也没有 `HarmonyFramePerf`，不适用。
- `v0.21.2-harmony-preview.12` —— 2026-10-14 约 19:10 UTC，**当前版本**。加入补丁 0041–0045（记录器少读线程并统计已组合格子，导出格式 3；全景占位跟着书架、已放下的格子留在原槽；展开窗口上自动列加宽；浏览格子不再每帧读分页；全景浏览在显示前读封面尺寸）。versionCode 3812，versionName `0.21.2-harmony.12-8216`，签名与 preview.11 相同（`4bd90284…ea8a`）。流水线 `fcd0c73bb`。`check_patches` run 38618709323、`dry_run` run 38618768446、正式 run 38619981541 均成功。`app.mihon.debug`，arm64 27,009,425 B（与 preview.11 相同，是对齐填充；SHA-256 前缀 `3e2012802777`），universal 67,318,424 B。DEX 含 `HarmonyCoverHeaderProbe`、`idle_holes`、`cpu_smpl`、`HarmonyPerfSmpl`、`PanoramaMasonryTailEpoch`。开发树 `/tmp/mihon-verify212` 分支 `dev-0025` HEAD `f1adecd`（0041=`39f004f`，0042=`b25f1fb`，0043=`6122cf3`，0044=`805c66e`，0045=`f1adecd`）。本地 `spotlessCheck`、`:app:compileNightlyKotlin`、`:presentation-core:testDebugUnitTest`、`:app:testDebugUnitTest` 通过（presentation-core 71 个用例，69 通过，2 跳过；app 70 个通过）。干净树 `/tmp/mihon-verify219`（v0.21.2，N=12）套用后，除 `app/build.gradle.kts` 外，改动文件与开发树 `cmp` 一致。grok 子代理在 4 个隔离 worktree 里实现；独立 grok 复核 0 个高、4 个中、3 个低，都已修。`HarmonyFramePerf.kt` 与 anikku-harmony 0044 计划逐字节共用，**Anikku 0041–0045 待移植**。0042 与 anikku-harmony 0025 / 0027 / 0030 同病；0043 与 Anikku 的同一条自动列规则同病。分析脚本在归档仓 `tools/scroll-perf-analyze/analyze.py`（已认 `harmony-scroll-perf` 3，含夹具 `fixtures/scroll_perf_v3_sample.txt`）。series 43 张（0001–0045，0004 / 0009 已删）。`repo` 分支 `releases.json` 30 条、第一条 preview.12（该索引提交的 SHA 待确认）。Animeko 没有全景瀑布流网格，也没有 `HarmonyFramePerf`，不适用。真机是否不再先宽后缩、展开横屏是否 5 列，见 §7。

## 3. 仓库结构

```
patches/series                 # 套用顺序, 每行一个文件名, # 开头为注释
patches/0001-*.patch           # git format-patch 格式, 基于官方 v0.20.4 生成
patches/0002-*.patch
patches/0003-*.patch
patches/0004-*.patch
patches/0005-*.patch
patches/0006-*.patch
patches/0007-*.patch
patches/0008-*.patch
patches/0009-*.patch           # 依赖回迁, 上游稳定版自带后 prepare-source.sh 自动跳过
patches/0010-*.patch
patches/0011-*.patch
patches/0012-*.patch
patches/0013-*.patch           # 0011 的补充: 重试失败章节不算「已在队列」
patches/0014-*.patch           # 显示模式「全景松散网格」(Anikku 0015 + 0020 的移植)
patches/0015-*.patch           # 显示模式「全景紧凑网格」(与 Anikku 0022 同源)
patches/0016-*.patch           # 瀑布流快速滚动条拇指不抽搐 (与 Anikku 0023 同源)
patches/0017-*.patch           # 更新器按版本号取最大而不是列表第一项 (与 Anikku 0024 同源)
patches/0018-*.patch           # 全景格子形状持久化 + 滑动中不改排版 (PanoramaCoverShapes.kt 与 Anikku 0025 逐字节相同)
patches/0019-*.patch           # 全景网格静止判断加 300 ms + 浏览页提前学封面形状 (PanoramaCoverShapes.kt 与 Anikku 0027 逐字节相同)
patches/0020-*.patch           # 瀑布流快速滚动条拇指不再每行回跳 (StaggeredGridEstimate 段与 Anikku 0028 逐字节相同; 0021 起整段删除)
patches/0021-*.patch           # 自建全景瀑布流: 阅读顺序容差 + 列数变化当帧重排 (PanoramaMasonry*.kt 与 Anikku 0030 逐字节相同)
patches/0022-*.patch           # 更新下载: 专用客户端重试 + Range 续传 + 失败原因 (AppUpdateApkDownloader.kt)
patches/0023-*.patch           # 全景自动列适合竖封面; 横封面 ≥3 列时跨两列 (与 Anikku 0031 同源)
patches/0024-*.patch           # 全景滚动锚点按 key 存, 列表加载完整后再恢复 (与 Anikku 0032 同源)
patches/0025-*.patch           # 全景布局世代: 内容不变时跳过逐项计算 (与 Anikku 0033 逐字节相同)
patches/0026-*.patch           # 封面形状表按版本通知, 不再整表订阅 (与 Anikku 0034 同源)
patches/0027-*.patch           # 滚动条按下即抓, 按住不淡出 (列表/网格/瀑布流; 与 Anikku 0035 同源)
patches/0028-*.patch           # 自动列宽按网格宽分档 Tiered (常量在 LibraryComfortableGrid.kt; 与 Anikku 0036 同源)
patches/0029-*.patch           # 瀑布流滚动条单个 LaunchedEffect + snapshotFlow (与 Anikku 0037 同源)
patches/0030-*.patch           # 全景自动列 Shaped: 面积大致恒定, 列宽由主导形状推出 (与 Anikku 0038 逐字节相同)
patches/0031-*.patch           # 形状模式 Tall/Wide/Unknown (PanoramaShapeMode.kt 在 app 层; 与 Anikku 0039 同源)
patches/0032-*.patch           # 滚动条热区收回为绘制宽度 ThumbThickness + endInset (与 Anikku 0040 同源)
patches/0033-*.patch           # 全景滑动诊断: 崩溃日志附最近 400 条轨迹, 不改滚动行为 (PanoramaScrollTrace.kt / PanoramaMasonry.kt 与 Anikku 0041 逐字节相同)
patches/0034-*.patch           # 全景滚动没碰到两端时返回精确 delta (PanoramaMasonry.kt 与 Anikku 0042 逐字节相同; 0033 诊断日志保留)
patches/0035-*.patch           # 滚动条: 按在拇指上立即抓, 拇指旁 20 dp 按住 120 ms 才抓 (与 Anikku 0043 同源)
patches/0036-*.patch           # 滚动性能记录器 + 「记录」按钮导出脱敏文件 (发版时 HarmonyFramePerf.kt 等与 Anikku 0044 逐字节相同; 0037 起格式 2, 0041 起格式 3, 不再逐字节相同)
patches/0037-*.patch           # 记录器补丢帧计数、阶段分位数、封面加载和长按对照开关 (导出 harmony-scroll-perf 2; 0041 起改为 3; HarmonyFramePerf.kt / HarmonyPerfToggles.kt 计划与 Anikku 0044 逐字节同源, Anikku 待移植)
patches/0038-*.patch           # 滑动中学到的跨档形状等网格停稳再提交 (与 Anikku 0025/0027 同一份做法, 本轮 Anikku 没改; 0042 改掉「一律等停稳」, 见下)
patches/0039-*.patch           # 浏览页全景预取默认只读封面文件头 (与 Anikku 0027 同一份做法, 本轮 Anikku 没改; 0042 起滑动中不再暂停预取)
patches/0040-*.patch           # 全景瀑布流翻页追加, 不再整表重排 (此前与 Anikku 0030 逐字节相同的那份文件, 本轮 Anikku 没改)
patches/0041-*.patch           # 记录器少读 /proc 线程、统计已组合格子 (导出 harmony-scroll-perf 3; HarmonyFramePerf.kt 计划与 Anikku 0044 逐字节共用, Anikku 待移植)
patches/0042-*.patch           # 全景占位跟着书架, 已放下的格子留在原槽 (与 Anikku 0025/0027/0030 同病, 待移植)
patches/0043-*.patch           # 展开窗口上自动列加宽 (112/140/176 dp; 与 Anikku 同一条自动规则, 待移植)
patches/0044-*.patch           # 浏览格子不再每帧读分页 (contentType / derivedStateOf / SideEffect, 同病待移植)
patches/0045-*.patch           # 全景浏览显示前读封面尺寸 HarmonyCoverHeaderProbe.kt (同病待移植)
scripts/prepare-source.sh      # 官方源码 → 套补丁 → 改版本号, 每步一个 commit
scripts/write-release-index.sh # Releases 接口返回 → repo 分支的 releases.json / latest.json
.github/workflows/harmony_preview.yml   # 每日构建发布, 最后写 Release 索引
.github/workflows/release_index.yml     # Release 被手动增删改时重写索引 (也可手动触发)
.github/workflows/check_patches.yml     # 补丁可套用性检查
docs/MAINTENANCE.md            # 本文
README.md                      # 面向用户的说明 + 补丁一览
LICENSE                        # Apache-2.0 (沿用上游)
```

旧 fork 布局（`.github/patches/harmony.patch` + workflow 内嵌 Python + 整文件覆盖目录 + `downloader.py`）
已全部折算进 0001–0003 三个标准补丁，不再有「字符串锚点替换」这种脆弱机制。

## 4. 构建流程（`harmony_preview.yml` 做了什么）

1. **解析版本**：`upstream_tag`（为空则调 GitHub API 取 `mihonapp/mihon` 最新稳定版）、`patch_number`（默认 1）。
   `release_tag = <upstream_tag>-harmony-preview.<N>`。
2. **跳过已存在的 Release**（`dry_run` 时不跳过）。这是定时任务不重复编译的关键。同一段「Resolve release version」里，非 `dry_run` 且目标 tag 还不存在时，取本仓所有 `vX.Y.Z-harmony-preview.N`，按「上游版本.N」做 `sort -V`，比已发布最高的旧就 `exit 1`，日志「installs would be a downgrade」。已存在的 tag 仍走原来的 skip，每天定时 run 不会因此变红。
3. **校验四个签名 Secrets 非空**。
4. **拉官方源码**：`git clone --branch <tag> --single-branch`（完整历史，约 80 MB、几秒钟）。nightly 构建的
   `versionNameSuffix` 和 `BuildConfig.COMMIT_COUNT` 来自 `git rev-list --count HEAD`，浅克隆会让它变成个位数。
   同时读出官方 `.github/.java-version` 作为 JDK 版本。
5. **`scripts/prepare-source.sh <src> <tag> <N>`**：
   - 逐个 `git apply --3way patches/<file>` 并 commit；任何一个套不上就失败退出，并打印是哪个补丁。
   - `FORK_REPO` 环境变量（workflow 传 `github.repository`）与默认值 `Xun2202/mihon-harmony` 不同时，
     把更新器指向的仓库改掉——方便别人 fork 本仓库后直接用。
   - `versionCode = 官方 versionCode × 100 + N`，`versionName = "<官方版本>-harmony.<N>"`，提交。
6. **编译**：`./gradlew assembleNightly -Penable-updater`（源码树里有 `create("nightly")` 时；v0.20.4 及更早是 `assemblePreview`，
   workflow 的 `Resolve build type` 步骤按 `app/build.gradle.kts` 自动选）
   - `assembleNightly`：nightly 构建类型（官方 v0.21.0 起的名字，之前叫 preview）→ Private 安装器可见，包名 `app.mihon.debug`，
     产物在 `app/build/outputs/apk/nightly/app-{arm64-v8a,universal}-nightly.apk`。
   - `-Penable-updater`：`BuildConfig.UPDATER_ENABLED = true`，否则 App 不检查更新（0.21 的 `Config.enableUpdater` 仍读这个 flag；
     不传 `-Pdist` 即 LOCAL 发行，不含 Firebase 遥测）。
   - 签名：先把 `SIGNING_KEY` base64 解码到 `$RUNNER_TEMP/harmony.keystore`；`MIHON_GITHUB_RELEASE=true` 时 `app/build.gradle.kts`
     从 `storeFile`（v0.21.0 起，文件路径）/ `storeFileBase64`（v0.20.4 及更早）+ `storePassword / keyAlias / keyPassword` 读取密钥，两种变量都注入。
7. **发布**：APK 重命名为 `mihon-<tag>-{arm64-v8a,universal}.apk`，上传 artifact；非 `dry_run` 时
   `gh release create <tag> --target $GITHUB_SHA`，说明里列出补丁 Subject 和 SHA-256。
   - **不推送 tag 到源码**。默认 `GITHUB_TOKEN` 无权推送含 workflow 文件改动的提交，所以让 `gh release create` 直接在 `main` 当前提交上建 tag。
   - **不要**把 `.sha1` / `.sha256` 之类的文件当作 Release 资产上传：更新器用「文件名含 `-arm64-v8a`」挑 APK，
     `mihon-xxx-arm64-v8a.apk.sha1` 会把下载链接顶掉。校验值只写进 Release 说明。
8. **Release 索引**：`scripts/write-release-index.sh` 把 `gh api --paginate repos/<repo>/releases` 的条目按 `created_at` 倒序取前 30 条存成 `releases.json`（字段原样；接口顺序不按创建时间）、`jq` 取最新正式版存成 `latest.json`，
   连同说明 `README.md` 提交到孤儿分支 `repo`（被并发推送拒绝就重取重写，最多 3 次）。应用内更新器（0008 起）优先读
   `https://raw.githubusercontent.com/Xun2202/mihon-harmony/repo/releases.json`。`GITHUB_TOKEN` 创建的 Release 不触发 `release` 事件，所以必须在这里写；
   手动改 Release 时由 `release_index.yml` 兜底。`repo` 分支不要手改。

## 5. 补丁维护（最常见的工作）

### 5.1 官方出新版，`check_patches` 或 `harmony_preview` 报补丁套不上

```bash
# 1. 拿官方新版源码
git clone --branch v0.21.0 --single-branch https://github.com/mihonapp/mihon.git /tmp/mihon && cd /tmp/mihon

# 2. 逐个套补丁, 停在失败的那一个
git am --3way /path/to/mihon-harmony/patches/0001-*.patch   # 成功
git am --3way /path/to/mihon-harmony/patches/0002-*.patch   # 假设这里冲突

# 3. 解决冲突 (编辑带 <<<< 的文件, 保持补丁意图), 然后
git add -A && git am --continue
git am --3way /path/to/mihon-harmony/patches/0003-*.patch

# 4. 重新导出整组补丁, 覆盖 patches/ 下的旧文件 (文件名要和 series 一致)
git format-patch -o /path/to/mihon-harmony/patches v0.21.0..HEAD
# format-patch 生成的文件名是从 Subject 截断的, 重命名回 series 里的名字, 或者同步更新 series.

# 5. 提交推送到本仓库, check_patches 会自动验证; 然后手动触发 harmony_preview (可先 dry_run)
```

每个补丁的意图写在它的 commit message 里，解决冲突前先读一遍。**当前 series 基于官方 v0.21.0**（2026-10-12 rebase；每张补丁正文末尾
的「Rebased from the v0.20.4 series」段写了与 0.20.4 版的差别）。0.21 的大改动：Metro DI 取代 Injekt（`@Inject` 构造注入 / Worker 里 `graph.inject(this)` 字段注入）、
`preview` 构建类型改名 `nightly`、`DownloadJob` / `LibraryUpdateJob` → `DownloadWorker` / `LibraryUpdateWorker`、`AppUpdateDownloadJob` 删除、
`Downloader.queueChapters()` 改 `suspend` 且启动 Worker 的职责挪到 `DownloadManager.downloadChapters()`。
补丁 0001 和 0003 都改 `Downloader.kt`，上游重构下载器时两者通常要一起重做。
~~补丁 0004~~ 已随 v0.21.0 删除（上游 `DatabaseBindings.kt` 自带 `busy_timeout = 3000` + WAL）；编号不复用。
补丁 0005 触及 `DownloadWorker.kt` / `LibraryUpdateWorker.kt` 的 `setForegroundSafely()` 之后一行、`DownloadWorker.getForegroundInfo()` 的服务类型、
`DownloadPreferences.kt`、`SettingsDownloadScreen.kt`、manifest 和三份 strings.xml；`LibraryUpdateWorker` 多一个 `@Inject lateinit var downloadPreferences`
（0.21 用 Metro 字段注入，不再 `Injekt.get()`）；新文件 `BackgroundKeepAlive.kt` 独立无依赖，rebase 时通常只需重新定位那几行插入点。
补丁 0006 改 `DownloadNotifier.onProgressChange()`（正文重写，签名多了 `remaining: Int`；限流沿用 0.21 自带的 500 ms `@Synchronized` 版本，
0.20.4 系列里自带的 700 ms 限流已去掉；暂停通知是 0.21 的独立通知 `ID_DOWNLOAD_CHAPTER_PAUSED`，不动）和 `Downloader.kt` 三处
（`launchDownloaderJob()` 里 `previousJob?.join()` 之后的 1 Hz 定时器、每页完成后的 `notifier.onProgressChange(download, remainingDownloads())`、
`downloadImage()` 里 `countingInto(DownloadSpeedMeter)`），加 `remainingDownloads()` 辅助函数、三份 `strings.xml` / `plurals.xml`；新文件 `DownloadSpeedMeter.kt` 与 anikku-harmony 0010 的
同名文件逐字节相同，改其中一份要同步另一份。上游若再重写通知器，按 README 补丁表里的统一格式重做即可。
补丁 0007 三处：新文件 `data/updater/AppUpdateApkCleaner.kt`（`updateApk(context)` + `deleteInstalledApk(context)`，清理逻辑与 anikku-harmony 0011 逐字相同；
0.20.4 系列时它在 `AppUpdateDownloadJob` companion 里，0.21 删了那个类）、`App.onCreate` 里 `widgetManager.init(scope)` 之后的 `scope.launch(Dispatchers.IO) { ... }`、
`ui/more/NewUpdateScreenModel.kt` 的 `apkFile` 改为 `AppUpdateApkCleaner.updateApk(context)`（上游只在下载失败时删它）。上游若自己加了启动清理，整个补丁可以删掉。
补丁 0008 只改 `ReleaseServiceImpl`：新增 `listReleases(repository)`（镜像 URL `https://raw.githubusercontent.com/$repository/repo/releases.json`，
`networkService.client.newBuilder()` 三个超时都 10 秒；`CancellationException` 直接抛，其他异常 `logcat(WARN)` 后退回原来的 API URL），`latest()` 改调它。
镜像文件必须保持是接口原样返回，`GithubRelease` 的字段（`tag_name` / `body` / `html_url` / `assets[].name` / `assets[].browser_download_url`）一个都不能少。
与 anikku-harmony 0014 的 `listReleases()` 除 API URL 的 `?per_page=30` 外逐字相同，改一处要同步另一处。
~~补丁 0009~~ 已随 v0.21.0 删除（上游已用 Maven Central 的 `eu.davidea:flexible-adapter:5.1.0`）；编号不复用。`prepare-source.sh` 仍保留「能干净反向套用即视为上游已包含而跳过」的逻辑，
以后回移上游提交的补丁都可以靠它自然退役。
补丁 0010 改五处：`core/common/.../UniFileExtensions.kt`（整文件重写，与 anikku-harmony 0016 的同名文件**逐字节相同**，改一处同步另一处；
对应单元测试 `UniFileExtensionsTest` 8 个用例，上游若动 UniFile 封装先跑 `:core:common:testDebugUnitTest`）、`Downloader.kt`
（`stop()` 用 `fail(reason ?: harmony_download_interrupted)`；`downloadChapter()` 三处 `status = ERROR` 改 `fail(message)`，
`isDownloadSuccessful()` 为假时按页错误 / 目录内容拼原因并 `logcat(ERROR)`，收尾 `retryStorageOperation { tmpDir.renameToOrCopy(chapterDirname, context.contentResolver) }`；
新增 `retryStorageOperation()` 3 次 2 s / 4 s）、`model/Download.kt`（`error` 字段 + `fail()`，`status` setter 置非 ERROR 时清空）、
`ui/download/DownloadHolder.kt`（`notifyDownloadedPages()` 在 ERROR 时右侧显示「Error」、章节名下追加「出错：…」且 `maxLines = 3`；`bind()` 总是调用它）
与 `DownloadQueueViewModel.onStatusChange` 的 ERROR 分支多调一次 `onUpdateDownloadedPages`；四条字符串 `harmony_download_*` 在 `i18n` base / zh-rCN / zh-rTW。
CBZ 模式（0003 的 `finalizeArchive`）没有动：它本来就是单文件复制。
补丁 0011 改 `Downloader.kt`（`queueChapters()` 保持 0.21 的 `suspend`，返回新增的 `data class QueueResult(queued, alreadyDownloaded, alreadyQueued, sourceUnavailable, startDownloader)`——
0.21 原本返回 Boolean 让 `DownloadManager` 决定要不要 `startDownloads()`，这个布尔值现在装在 `startDownloader` 里；
「已下载」改用 `withContext(Dispatchers.IO) { cache.isChapterDownloaded(…) }`（0.21 去掉了 `skipCache` 参数，默认即走缓存），不再用上游新加的 `provider.findDownloadedChapterIds()` 磁盘探测；
`alreadyQueued` 用 id 集合判断；`downloadChapter()` **删掉**上游 0.21 新加的「`mangaDir.findFile(<章节>.cbz / <章节>)` 存在就直接 `cache.addChapter` + DOWNLOADED」早退（它不查完整性），
把临时目录的创建挪到 `try` 里、页列表之后，
先调新函数 `reuseOrRemoveExistingChapter(download, mangaDir, chapterDirname, pageCount)`：`provider.getValidChapterDirNames(...)` 逐个 `mangaDir.findFile`，
`countChapterImages()` 数目录文件或用 `archiveReader(context).useEntries` 数 `.cbz` 条目（规则抽成 `isCountedPageFile()`，与 `isDownloadSuccessful()` 共用），
≥ 页数 → `createNoMediaFile` + `cache.addChapter(name.removeSuffix(".cbz"), …)` + 删 `_tmp` / 私有缓存残留 + 返回 true；否则 `existing.delete()`，删不掉抛 `harmony_download_leftover_delete_failed`）、
`DownloadManager.downloadChapters()`（`result.startDownloader` 为真时 `startDownloads()`，再把 `QueueResult` 返回）、`MangaViewModel.downloadChapters()`（0.21 已是 `suspend`，
`result.skipped > 0` 时拼 Snackbar；因为 0.21 把入队放在 `appScope.launch { … }.join()` 里、之后才弹「加入书架」提示，Snackbar 改在 `viewModelScope.launch` 里弹以免阻塞；
`toggleAllSelection(false)` 0.21 已挪到调用方，补丁里不再调）、
五条字符串 `harmony_download_skipped*` / `harmony_download_leftover_delete_failed`（base / zh-rCN / zh-rTW）。`LibraryUpdateWorker` / `LibraryViewModel` / `UpdatesViewModel` / `ReaderViewModel` / `NotificationReceiver` 忽略返回值。
补丁 0012 改 `CrashLogUtil.kt`（`Runtime.exec(arrayOf("logcat", "*:$priority", "-d", "-v", "year", "-v", "zone"))` 读 stdout，`filterNoise()` 按 `HARMONY_NOISE_MARKERS`
六个子串过滤并计数，`logcatHeader()` 写「--- Logcat (N 卓易通 graphics-layer lines filtered: …) ---」，末尾追加「--- App log (last N lines …) ---」+ `HarmonyLogBuffer.snapshot()`）、
新文件 `util/system/HarmonyLogBuffer.kt`（`object : LogcatLogger`，`ArrayDeque` 600 行，`isLoggable(priority) = priority >= DEBUG`；与 anikku-harmony 0019 的同名文件**逐字节相同**）、
`App.kt`（`LogcatLogger.loggers += HarmonyLogBuffer`）。上游若把 `CrashLogUtil.dumpLogs` 的 logcat 命令改掉，只需保留 `filterNoise` 这段管道即可。
噪音特征取自用户 2026-10-12 的导出（HOP-AL10，701 行里 513 行 `BLASTBufferQueue`、82 行 tag 为包名的 `SurfaceDelegator` / `client is nullptr`、44 行 `HwAssetManagerEx`、38 行 `HwViewRootImpl`、6 行 `Display`）；再出现别的刷屏 tag 往 `HARMONY_NOISE_MARKERS` 里加一行即可。
补丁 0013 只改 `queueChapters()`：`alreadyQueued` 再按 `queuedDownloads[it.id]?.status == ERROR` 拆成 `retried` / `stillQueued`，`QueueResult` 多一个 `retried` 字段（不计入 `skipped`）。

补丁 0014 是 Anikku（KMK 血统）「全景封面」功能的精简移植，只保留网格部分，没有 Anikku 的 `usePanoramaCover` 开关——Mihon 直接多一个显示模式 `LibraryDisplayMode.ComfortableGridPanorama`（序列化 `COMFORTABLE_GRID_PANORAMA`，`values` 变 5 个，`LibraryFlagsTest` 的断言同步改 5）。
`MangaCover.kt` 新增 `Panorama(3f / 2f)` 和 `onCoverLoaded`（coil3 `AsyncImage.onSuccess`）；`CommonMangaItem.kt` 的 `MangaComfortableGridItem` 多 `usePanoramaCover` / `coverRatio` 参数，`coverRatio.floatValue <= 0.75f` 时格子按 3:2（`RATIO_SWITCH_TO_PANORAMA`，与 Anikku 常量同值）；
`LibraryComfortableGrid.kt` 全景模式走 `LazyLibraryStaggeredGrid`（`LazyLibraryGrid.kt` 新增，`columns == 0` 时 `StaggeredGridCells.Adaptive(PanoramaGridMinColumnWidth = 168.dp)`），`rememberCoverRatio(mangaId, usePanoramaCover)` 与 Anikku 0020 同一份逻辑（进程级 `ConcurrentHashMap`，全景模式未知封面默认 `9f / 16f`）；
`presentation-core` 的 `LazyGrid.kt` / `VerticalFastScroller.kt` 新增 `FastScrollLazyVerticalStaggeredGrid` / `VerticalStaggeredGridFastScroller`（与 anikku-harmony 0020 同源；唯一差异是拇指淡出：Mihon 这份文件没有 Anikku 的 `FadeOutAnimationSpec`，所以与同文件的 `VerticalGridFastScroller` 一样用 `.sample(0.1.seconds)` + `delay(ScrollBarVisibilityDuration)` + `ImmediateFadeOutAnimationSpec`）。`rememberCoverRatio` / `PanoramaGridMinColumnWidth` 是 internal（Anikku 0020 里是 private，0021 才挪到 `PanoramaGrid.kt` 共用）。
浏览页：`BrowseSourceViewModel` 拆出 `getColumnCount(orientation)`（0 = 自动），`BrowseSourceContent` / `BrowseSourceScreen` / `MigrateSourceSearchScreen` 多传 `columnCount`，`BrowseSourceComfortableGrid` 全景模式用普通 `LazyVerticalStaggeredGrid`（上游浏览页本来没有快速滚动条，保持一致；Anikku 0021 的浏览页是带快速滚动条的，且列数用 `CountedGridCells` 传——两边实现不同、效果相同）。`BrowseSourceToolbar` 的显示模式菜单多一项，图标与松散网格相同。
字符串 `action_display_comfortable_grid_panorama`：base「Panorama comfortable grid」/ zh-rCN「全景松散网格」/ zh-rTW「全景鬆散格狀」。此补丁由子代理（grok-4.7-high-fast）按 `/workspace/.cursor/rules/orchestration.mdc` 流程完成，主代理复核 diff 并独立重跑 `:app:compileNightlyKotlin spotlessCheck :domain:test`。

补丁 0015「全景紧凑网格」是 0014 的姊妹：`LibraryDisplayMode.CompactGridPanorama`（序列化 `COMPACT_GRID_PANORAMA`，`values` 变 6 个，`LibraryFlagsTest` 断言改 6），`MangaCompactGridItem` 多 `usePanoramaCover` / `coverRatio`，`LibraryCompactGrid` 全景模式走 `LazyLibraryStaggeredGrid`（私有 `LibraryCompactGridItem` 把普通 / 瀑布流两条路径的格子画法合在一起），`BrowseSourceCompactGrid` 多 `usePanoramaCover` / `columnCount`、全景时用 `LazyVerticalStaggeredGrid`；菜单项 `action_display_grid_panorama`：base「Panorama compact grid」/ zh-rCN「全景紧凑网格」/ zh-rTW「全景密集格狀」（zh-rTW 的紧凑网格叫「密集格狀」，跟着上游）。与 anikku-harmony 0022 同源（Anikku 还多改 `RelatedMangasCompactGrid` 和 `BrowseSourceSimpleToolbar`，Mihon 没有这两个界面）。

补丁 0016 只改 `presentation-core/.../VerticalFastScroller.kt` 的 `VerticalStaggeredGridFastScroller`：估算段换成 `StaggeredGridMeasurements`（按索引记高度的 `HashMap` + `heightSum` + 单调递增的 `laneCount`）+ `rememberStaggeredGridEstimate(state)`（`remember(state) { derivedStateOf { … } }`）。要点：
① 满行条目（搜索栏、分区头）按**宽度**识别——比屏上最窄格子宽 1.5 倍以上就不计高度（`LazyStaggeredGridItemInfo` 不暴露 span；子代理最初用 `@Suppress("INVISIBLE_REFERENCE")` 强转 `LazyStaggeredGridMeasuredItem.span`，复核时改掉，内部 API 升级 Compose 就断）；
② `visibleItemsInfo[i].offset.y` 是**相对内容起点**的（Compose `LazyStaggeredGridMeasure.kt` 里 `beforeContentPadding` 只在 `place()` 时加到 `contentOffset`），所以 `scrollOffset` 不加 `beforeContentPadding`、只在 `scrollRange` 里算两头 padding——0014 / Anikku 0020 原来的估算加了，静止时拇指不在最顶；
③ 一次循环同时算 `beforeFirst` / `beforeAll`。`private class StaggeredGridEstimate(` 到 `// Harmony <--` 这一段与 anikku-harmony 0023 **逐字相同**（`diff` 校验过），改一处要同步另一处；两边仍只差拇指淡出那段（见 0014 说明）。

补丁 0017 只改 `data/.../ReleaseServiceImpl.kt`：`latest()` 的 `releases.firstOrNull { 频道 }` 改成 `.filter { 频道 }.maxWithOrNull { a, b -> compareHarmonyVersions(a.version, b.version) }`，companion 里加与 `GetApplicationRelease` 同形的 `HARMONY_VERSION_REGEX` / `parseHarmonyVersion` / `compareHarmonyVersions`（解析不了的排最后）。没有把 domain 层的私有函数公开，是为了让这张补丁只碰一个文件、好重做；上游若把 `latest()` 的签名改了，保留「过滤频道 → 取最大」这两步即可。起因见 §9 2026-10-12：上游 v0.21.1 发布后定时任务自动发了 `v0.21.1-harmony-preview.1`，但镜像 `releases.json`（GitHub API 原样）把 `v0.21.0-harmony-preview.2` 排在它前面，用户的 App 只看得到后者。Anikku 的同病在 `GetApplicationRelease.getLatest()`（0024）；Animeko 0002 本来就是排序取最大。

补丁 0018 修全景网格滑动时资源块排版抽搐、掉帧，以及滚动条的残余抽搐。三条根因，上游若重写网格要一起保住：
① 格子第一次出现时不知道封面横竖，先按默认横版（3:2）排，图片解码完才改成 2:3。瀑布流（`LazyVerticalStaggeredGrid`）一个格子变高会把该列下面全部推下去；快速滑动时每秒几十张图加载完，各触发一次整个瀑布流重测。0014 的比例缓存只在进程内，重启全部重来。
② 横/竖切换时 `MangaCover.Panorama(...)` / `MangaCover.Book(...)` 是两个 Compose 调用点，`AsyncImage` 被销毁重建、图片重新请求、`onSuccess` 再触发一次形状变化。
③ 滚动条残余抽搐是同一件事：可见格子高度在滑动中变，0016 的估算就跳。**0016 的滚动条代码这张补丁没动。**

做法：新文件 `app/src/main/java/eu/kanade/presentation/library/components/PanoramaCoverShapes.kt`，与 anikku-harmony 0025 **逐字节相同**（`cmp` 校验过），改一处要同步另一处。`PanoramaCoverShapes` 用 `SnapshotStateMap` 存已学到的高/宽，持久化到 `filesDir/harmony_panorama_cover_shapes.txt`（每行 `id ratio`，3 位小数；写临时文件再 rename；2 秒防抖；上限 20000 条，超出丢最旧）。`App.onCreate` 里 `init` 异步加载。书架两种全景模式后台 `prefetch`：对未知 id 用 `BitmapFactory` `inJustDecodeBounds` 读封面缓存文件的尺寸，并行度 4，不阻塞列表，挂在 `LibraryViewModel`（Anikku 挂在 `LibraryScreenModel`，这是唯一的挂点差异）。`LocalPanoramaGridSettled` 由瀑布流包装层提供 `{ !state.isScrollInProgress }`，`rememberCoverRatio` 只在网格静止时才把新形状写进布局；横竖已经在同一侧（都 ≤ 0.75 或都 > 0.75）则立即写。`onCoverLoaded` 改为写 `PanoramaCoverShapes.put`。封面改成单一调用点：`val cover = if (wide) MangaCover.Panorama else MangaCover.Book; cover(...)`。浏览页 `BrowseSource*Grid` 同样注入静止判断，但没有文件预取（靠已持久化的形状，加上停下来之后学到的）。不改数据库、不加设置项。

已知局限：从没见过的封面仍会在滑动停下时改一次形状（一次性，之后就在文件里）；浏览页第一次进全景没有预取。拖滚动条中途改形状、浏览页没有预取，由 0019 补上（见下）。掉帧是否消失要用户真机确认——VM 模拟器只有软件加速，测不了帧率。模拟器（本地 `assembleNightly` 的 x86_64 包，AVD harmony34）上用 400 个本地源条目看过：切「全景紧凑网格」后横竖格子形状正确，滑动后文件落盘，`am force-stop` 重启后排版一致。Animeko 没有这套全景网格，不适用。

补丁 0019 补 0018 留下的两处（用户：「现在看 mihon 也会抖，是不是无解了？」）。上游若重写网格要一起保住：
① `LocalPanoramaGridSettled` 原来是 `{ !state.isScrollInProgress }`。拖快速滚动条的拇指是一连串很短的 `scrollToItem`，两次之间 `isScrollInProgress` 为假，学到的形状就在拖的过程中写进布局；两下甩动之间的停顿同样。`rememberPanoramaGridSettled { state.isScrollInProgress }` 改为：一旦在滚就立刻不算静止，连续 300 ms（`SETTLE_DELAY_MILLIS`）没有滚动才算静止。书架瀑布流包装层（`LazyLibraryGrid`）和浏览页两种全景网格都改用它。
② 浏览页每个封面要等格子上屏、`onCoverLoaded` 才学形状。`PrefetchPanoramaCoverShapes(itemCount)` 加在 `BrowseSourceComfortableGrid` / `BrowseSourceCompactGrid`：对分页已经加载、还没上屏的条目，用 Coil 按 128 px（`PREFETCH_SIZE_PX`）、`Precision.INEXACT`、内存缓存关掉去要封面，成功后把高/宽写进 `PanoramaCoverShapes`；下载进磁盘缓存，格子后来读同一份；网格离开时取消这些请求。书架仍走 0018 的文件预取（读已有封面缓存的宽高），这张不重复做。

`PanoramaCoverShapes.kt` 与 anikku-harmony 0027 **逐字节相同**（`cmp` 校验过），改一处要同步另一处。Anikku 的相关作品页也改用这个 300 ms 判断，列表短，没有浏览页这种预取。不改数据库、不加设置项。

已知局限：刚打开的浏览页第一屏，你还没滑、网格处于静止时，仍可能翻一次形状；下载失败的封面保持默认横版。额外网络：已加载、还没看见的那一页封面会比以前早一点下载（滑到时本来就要下）。本轮只跑了 `:app:compileNightlyKotlin :app:spotlessCheck`，没上模拟器；共享文件与 Anikku 在 AVD harmony34 上测过的那份逐字节相同。Animeko 不适用。

补丁 0020 修全景网格往下滑时右侧快速滚动条拇指大约每行回跳一下（用户：「好像还是会抖，比如往下滑动的时候，右侧滑动块可能会有一小段丝滑下滑，然后突然抽动一下向上移动一丝，再移动回来，大概频率是每一行抽动一下，是不是没找到根因呢？」Mihon、Anikku 都是）。0019 修的是格子形状，不是这段。上游若重写 `VerticalStaggeredGridFastScroller` 要一起保住：

根因：瀑布流（`LazyVerticalStaggeredGrid`）各列格子高度不同。旧估算以「屏幕上编号最小的可见格子」为锚、按行公式推位置；这个格子一移出屏幕就换成下一个，而公式对每个格子的偏差不一样，所以大约每行拇指往回跳一下；另外滚动中「总长度」的均值也在变。Python 模拟旧公式：100 行内 141 次往回跳，中位数 3.2 px，最大 9.3 px。

做法：只改 `presentation-core/src/main/java/tachiyomi/presentation/core/components/VerticalFastScroller.kt`。位置改为跨帧累加——记住一个两帧之间都还在屏幕上的锚（可见项中间那个），用它的位移推进；第 0 项可见时用精确值；跳转（拖拇指 / `scrollToItem`）后锚不在了才回退行公式。滚动中（`isScrollInProgress`）冻结总长度，条目数变化时才刷新；停下后拇指用 150 ms 动画平滑移到新位置（`RANGE_SETTLE_MILLIS = 150`）；到底（`!canScrollForward`）时比例为 1。

`private class StaggeredGridEstimate(` 到 `// Harmony <--` 这一段与 anikku-harmony 0028 **逐字节相同**，改一处要同步另一处。开发树 `/tmp/mihon-0211-clean` `dev-0211` 提交 `98ff730`。`:presentation-core:spotlessCheck :app:compileNightlyKotlin` 通过。拇指顺不顺模拟器（只有软件加速）测不了，要用户真机确认。Animeko 没有这套瀑布流快速滚动条，不适用。0021 起 `StaggeredGridEstimate` 整段删除，滚动条改读真实内容高度，见下一条。

补丁 0021 与 anikku-harmony 0030 同源，修两件（用户：「最后一个似乎倾向于高度不是最高的位置开始……左边看起来空出来一块」「折叠到打开时 anikku 从两列变成四列……希望在排布变化的那一刻就优化好」）。不是卓易通平台限制，是 Compose `LazyVerticalStaggeredGrid` 的行为，两边 foundation 版本不同、相关代码逐段相同。上游若重写全景网格，不要再换回 `LazyVerticalStaggeredGrid`，保住下面这套。

根因两条：
① 分列零容差。`LazyStaggeredGridMeasure.kt` 用 `indexOfMinValue`：每一项严格放进底边最小的列，并列取左边。右边只低一丝，下一项也挪过去，左边空出一块。列表中部同样生效，末尾最显眼。
② 列数变化。lane 数一变就 `laneInfo.reset()`，把当前可见项当成新网格的起点，新列填入「最大下标 + 1」的连续项。只有滑动触发的 `misalignedStart` 才从第 0 项重排。停在列表顶部看不出，要先滚到中部再改宽度。没有可绕的公开 API：`StaggeredGridItemSpan` 只有 `FullLine` / `SingleLane`；目标已可见时 `scrollToItem` 只平移偏移，不会从头重排。

做法：自建 `LazyLayout` 瀑布流（`presentation-core/.../components/PanoramaMasonry.kt`、`PanoramaMasonryLayout.kt`）。下一项高为 `H` 时，`limit = 最短列底边 + H × 0.5`，在底边 ≤ limit 的列里取最左一列。`FullLine` 不参与容差，放在所有列底边的最大值处，放完后各列对齐到它下面。列宽照抄 `StaggeredGridCells.Adaptive`，同宽度下列数和原来一致（0 = `Adaptive(168.dp)`）。重算前记下视口顶部那一项的 key（没有 key 用 index）和它顶边的偏移；新矩形算完后在同一次测量里设滚动位置，再夹到合法范围。

格子高度不测量，布局和格子读同一份已提交形状：
- 槽宽先减左右各 4dp。
- 高/宽 ≤ 0.75（含未知，未知默认 9/16）为宽封面，封面高 = 列内宽 × 2/3；> 0.75 为高封面，封面高 = 列内宽 × 3/2。
- 格子高 = 封面高 + 上下各 4dp。松散再加标题 4dp×2 + 2×18sp（`minLines = maxLines = 2`）。
- 垂直间距 4dp。浏览加载行 72dp。Anikku 另有相关作品加载行 56dp，Mihon 没有相关作品页。
- 上游若改了封面阈值或标题行数，同步 `panoramaCoverCellHeightPx`。

与 0020 的关系：0020 的 `StaggeredGridEstimate` 是因为 `LazyVerticalStaggeredGrid` 不给出真实内容高度，只能估算拇指位置。0021 换成自建布局之后，快速滚动条直接读真实内容高度和偏移，估算段删除。Mihon 浏览页本来没有快速滚动条，保持没有。

调用点 5 处：书架紧凑 / 松散的 `LazyLibraryGrid`、浏览紧凑 / 松散。Anikku 是 7 处（另加相关作品紧凑 / 松散）。

共享文件：
- `PanoramaMasonry.kt`、`PanoramaMasonryLayout.kt`、`presentation-core/src/test/.../PanoramaMasonryLayoutTest.kt` 与 Anikku 0030 **逐字节相同**，改一处要同步另一处。
- `VerticalFastScroller.kt` 的 `// Harmony -->` 到 `// Harmony <--` 段相同。整文件不同：Anikku 保留原有不规则滚动条淡出。**行为差异**：Mihon 书架拇指停留从原来的 2 秒变为系统默认约 300 ms；Anikku 没有这一处。浏览页 Mihon 仍无快速滚动条。
- `app/.../library/components/PanoramaCoverShapes.kt` 此前（0018 / 0019 对 0025 / 0027）逐字节相同。0021 起只差阈值常量名：本仓 `RATIO_SWITCH_TO_PANORAMA`，Anikku `RatioSwitchToPanorama` 加一行 import，各 App 原有命名，逻辑相同。重做时不要为了 `cmp` 把常量名改成对方的。
- `presentation-core/build.gradle.kts` 只加了 JUnit（给 `PanoramaMasonryLayoutTest`）。

开发树 `/tmp/mihon-verify212` 分支 `dev-0021` 提交 `08bd109`（底座 v0.21.2 + 0001–0020），流水线提交 `e5c6c734e`。本机 `:presentation-core:spotlessCheck` `:app:spotlessCheck` 通过，`:presentation-core:testDebugUnitTest` 16/16，`:app:compileNightlyKotlin` 通过。干净 v0.21.2 树套 21 张成功（versionCode 3803），12 个改动文件 `cmp` 一致。未上模拟器（Anikku 在 AVD harmony34 上测过同一份布局文件）。

已知局限：没有 key 的书架过滤结果，锚点按 index；标题行高写死 18sp，系统字体更大时标题被裁（格子以算出的高度为准，超出裁切）；`scrollToItem(0, 0)` 不计开头 content padding。验收列数变化必须先滚到中部，再改宽度（360 dp 宽为 2 列，约 733 dp 宽为 4 列）。真折叠屏这轮只用 `wm size` 模拟，而且是在 Anikku 上。Animeko 没有这套全景网格，不适用。

补丁 0022 修更新页「点第一下下载失败，再点就可以」（用户 10-14：「mihon每次更新界面，点一第一下下载会失败，后面再点就可以下了」）。不是卓易通平台限制。根因置信度约七成，海外 VM 未复现：`NewUpdateScreenModel.downloadApk()` 对 GitHub 发布资产（302 → `release-assets.githubusercontent.com`）只用共用客户端（读超时 30 秒、整次 2 分钟）发一次请求。大陆网络第一次连 CDN 常在连上后卡住或被重置，OkHttp 不在同一次调用里重试，异常 → 删 `update.apk` → 按钮「重试」；再点是新的一次调用，通常成功。JVM 复刻 OkHttp 5.5 拦截器链在 VM 上连下两次都成功（991 ms / 215 ms）。调研排除了：ViewModel 被清 / 协程取消（取消不会变「重试」）、启动清理器与下载竞态、302 包进度体、进度回调除零、DoH（默认关）。调研子代理 bc-eab8129c，实现子代理 bc-d54ee94b。

做法：新文件 `app/.../data/updater/AppUpdateApkDownloader.kt`。专用客户端读 60 秒 / 整次 10 分钟，全局 NetworkHelper 不变。最多 4 次，间隔 2/4/8 秒。IOException 与 5xx 重试，416 删文件从 0 重来，其它 4xx 直接失败。Range 续传：206 追加、200 重写。中途不删文件，最终失败才删。再次开始时，能读出 versionCode 的完整旧包删掉重下，半截留着续传。失败在更新说明上方用红字显示原因：下载超时 / 网络中断 / 服务器返回 HTTP N / 存储写入失败。字符串 `harmony_update_download_timeout|network|http|storage`，base + zh-rCN + zh-rTW。主代理另加 `AppUpdateApkCleaner.updateApk`：`externalCacheDir` 为 null 时回落 `cacheDir`（`provider_paths.xml` 有 `cache-path`）。

**重做要点**：0022 依赖 `newCachelessCallWithProgress(request, listener, existingSize)` 与 `ProgressResponseBody` 的 existingSize 语义。上游改这两个时要重做这张补丁，保住「已下字节算进进度、续传从 existingSize 接着写」。单测 `AppUpdateApkDownloaderTest` 3 个（半截断开后续传、416 从头、404 不重试），用 JDK HttpServer，不依赖真网络。

开发树 `/tmp/mihon-verify212` 分支 `dev-0022` 提交 `e1a029d`（底座 v0.21.2 + 0001–0021），流水线提交 `779cccafc`。主代理复跑 `:app:spotlessCheck :app:compileNightlyKotlin :app:testDebugUnitTest --tests '*AppUpdateApkDownloaderTest*'` 退出 0，3/3、skipped 0。干净 v0.21.2 以 N=4 套全部 20 张（0001–0022，0004 / 0009 早已删除） → versionCode 3804，与开发树只差版本号。

同病：Anikku **不适用**。更新下载走上游 `NetworkHelper.downloadFileWithResume`（最多 5 次、Range 续传、416 删文件、指数退避）。读超时仍是 30 秒，但失败会在 worker 内重试，页面保持「正在下载」。Animeko **待确认**。上游 `DefaultFileDownloader.tryDownload` 每个地址只下一次、无续传，失败后自动换 `downloadUrlAlternatives` 的下一个（ABI 包 → universal），用户未反馈。验证方法：大陆网络下点更新，看是否先失败后自动成功。

补丁 0023–0029 与 anikku-harmony 0031–0037 一一对应、同源（用户 2026-10-14：①「我在游览时书架时点进一个资源，退出后会回到书架最顶，没有记忆。其他ui界面也要好好排查下」；②「mihon有2000资源书架，滑动的时候……一旦我高速松开，进入惯性滑动就会感觉一卡一卡的」；③「按住滑动条快速下翻，按住后看到滑动条会变透明，然后识别成我在手指按着资源界面下滑，操作变成了上翻」；④「感觉mihon的自动好像默认有点过宽，我手机上折叠情况下，只有两列……横的是不是可以限制下高度」）。不是卓易通平台限制。用户手机：华为 Pura X Max（折叠 / 展开）、直板机 vivo X100 Pro，要兼顾旋转。屏幕估算见归档仓 `docs/设备屏幕参考.md`。

根因四条：
① `rememberPanoramaMasonryState` 用父组合的 `SideEffect` 把滚动锚点拷进 `rememberSaveable`。滑动不会重组父组合，存下的永远是顶部 0。进详情页（Voyager push）后书架组合被拆掉，返回时按 0 恢复。次因：恢复时按下标而不是按 key，短列表时恢复被一次性消费掉。受影响：书架全景、浏览全景。Anikku 另有相关作品全景。
② `PanoramaCoverShapes` 用 `mutableStateMapOf`，整表都被订阅：任一封面加载完成就整屏重组、整表重测，预取还在 IO 线程写快照。另外，布局缓存命中时每帧仍要对 2000 项调用 `heightOf` 并新建 key 列表；滚动条 `LaunchedEffect(scrollOffset)` 每帧重启。
③ 瀑布流滚动条只在拇指可见（alpha>0）时才挂拖动手势。按住不动、还没超过 touch slop 时不算滚动，拇指照常淡出，手势被摘掉后落到内容上。
④ 自动最小列宽 168 dp：360 dp 宽的屏只有 2 列。

做法，按补丁：
- 0023：自动列改为适合竖封面的宽度；横封面在 ≥3 列时跨两列（`PanoramaSpan.TwoLanesWhenRoomy`）。列宽的具体数字由 0028 分档取代，这张留下跨列。
- 0024：`PanoramaMasonryState.Saver` 按 key 存锚点，列表加载完整后再恢复。
- 0025：布局世代 `PanoramaMasonryContentEpoch`，内容不变时跳过逐项计算。基准（2000 项，120 帧）：每帧 0.323 ms → 0.0082 ms，每帧分配 266,776 B → 56 B。
- 0026：封面形状表改为按版本通知，不再整表订阅。跨 0.75 比例档的变化等所有网格静止 300 ms 后一次提交；写快照放回主线程。
- 0027：`startDragImmediately`，按下即抓；按住期间不淡出、不摘手势（`holdOpaqueWhileThumbGrabbed`），触摸区 32 dp。列表、网格、瀑布流三根滚动条都改了。
- 0028：`PanoramaColumns.Tiered`，按网格自身宽度分档：< 600 dp 最小 112 dp，≥ 600 dp 用 140 dp。网格宽 360 / 420 / 459 dp 为 3 列，664 / 672 dp 为 4 列，800 dp 为 5 列，933 / 939 dp 为 6 列。Pura X Max 折叠竖屏约 459 dp → 3 列，展开横屏约 939 dp → 6 列；vivo X100 Pro 竖屏 360 / 420 dp → 3 列。比较的是网格宽度，不是设备屏宽，分屏也适用。
- 0029：瀑布流滚动条改为单个 `LaunchedEffect` + `snapshotFlow`，不再每帧重启。

**重做要点**（rebase 到新上游时这 7 张）：
- `PanoramaMasonry.kt`、`PanoramaMasonryLayout.kt`、`PanoramaMasonryLayoutTest.kt` 与 Anikku 0031–0037 里对应的三份 **逐字节相同**，改一处要同步另一处。
- `PanoramaColumns.Tiered` 的常量在 `LibraryComfortableGrid.kt`（Anikku 在 `PanoramaGrid.kt`）。不要为了 `cmp` 把常量挪到对方的文件。
- 滚动条的 Harmony 改动用 `// Harmony -->` 到 `// Harmony <--` 包住。上游列表 / 网格滚动条的 `LaunchedEffect(firstVisibleItemScrollOffset)` **不要**改成 `snapshotFlow`：它们在书架以外，改了会落后一帧。
- 封面形状阈值常量名仍是本仓 `RATIO_SWITCH_TO_PANORAMA`（Anikku `RatioSwitchToPanorama`）。0026 改的是通知方式，不是这个名字。
- 共享测试不再依赖 `java.awt` / `com.sun.management`（预览用手写 PNG 编码，分配计数用反射）。不要为了测试再去改 Gradle。

子代理（grok-4.7-high-fast）实现。主代理复跑 `:presentation-core:spotlessCheck :app:spotlessCheck :presentation-core:testDebugUnitTest :app:testDebugUnitTest :app:compileNightlyKotlin --rerun-tasks` 通过（presentation-core 35 个用例，0 失败，2 个门控跳过；app 28 个，0 失败）。干净树 `/tmp/mihon-verify213`（`prepare-source.sh`，v0.21.2，N=5）套用成功，12 个改动文件与开发树 `cmp` 一致。没有真机 / 模拟器手势测试。流水线提交 `0066de0e4`。

同病：Anikku 0031–0037 同轮已修。Animeko：滚动条按住不适用（Android 端是不可拖动的 `LazyListVerticalScrollIndicator`，没有可拖动的快速滚动条）；惯性卡顿 / 自动列宽不适用（没有全景瀑布流，也不学习封面比例）；返回丢位置待确认（另一套导航，要用户在真机上从追番列表进条目再返回看位置）。

补丁 0030–0032 与 anikku-harmony 0038–0040 一一对应、同源（用户 2026-10-14：①「看情况，因为mihon是竖着的漫画多，我偏向展开竖着拿，anikku就是横着的视频多，我偏向横着拿，你看看有没有比较好的逻辑能覆盖一下这个需求，不要生硬写个硬横着几列竖着几列，或者区分mihon，anikku啥的，调研下有没有比较优雅的方案。」②「anikku的默认，我在折叠状态全景紧凑，就只有一列，右边还是空的，是不是算法有些问题，然后mihon的看起来就很不错，但是mihon我发现有时候滑动完惯性滑动消失了，不知道anikku有没有类似问题。」③「我没动滑块，现在有个稳定复现的方法，我在书架界面滑到最下面后，再上滑那一下就会有惯性消失情况」「不只是到底，只是能稳定复现这个现象，只是中间滑是偶尔会这样」）。不是卓易通平台限制。

根因两条：
① 折叠屏 459 dp 按 `Tiered` 分 3 列。横封面跨两列（`TwoLanesWhenRoomy`），两组位置等高时取最左。横封面占多数时，第 3 列永远没有东西可放。与 0023 的跨列规则同源。Mihon 竖封面多，竖封面会填上第 3 列，所以看不出来。
② 0027 把滚动条热区加宽到 32 dp，比画出来的拇指（12 dp）向内容侧多出约 20 dp 的透明区，且 `startDragImmediately` 按下即抓。惯性后拇指仍可见一段时间；到底时拇指停在右下角，正好是右手往回滑的起点，于是被当成拖滚动条：列表按比例跳，松手没有惯性。中间滑时拇指位置不固定，所以偶尔撞上。用户说「没动滑块」，是因为碰到的是透明的那一截。

做法，按补丁：
- 0030：`PanoramaColumns.Shaped`。每张封面的视觉面积大致恒定，列宽由主导形状推出，面积随网格面积的平方根适度放大。`A0 = 23064 dp²`，`refArea = 459 × 552`，`area = A0 × max(1, √(网格面积 / refArea))`，`ideal = clamp(√(area / 高宽比) + 8, 104, 240)`，列数取列宽最接近 ideal 的那个。
- 0031：每个全景网格按自己的条目统计形状。只用已提交的投票；已知数 ≥ min(总数, max(8, 总数/2)) 才判定；宽比例 ≥ 0.60 切 Wide，≤ 0.40 才切回 Tall。只在 settle 时采样；形状文件载入或 `committedShapeVersion` 变化、条目签名（条数 + 五个位置 id 的哈希）变化时重采样。列数变化不 bump `PanoramaMasonryContentEpoch`。Tall → `Shaped(1.5)`，横封面 ≥3 列跨两列；Wide → `Shaped(2/3)`，不跨列；Unknown → 原 `Tiered(112, 140, 600)`。手动固定列数时列数不变，跨列仍按模式。
- 0032：热区改为 `ThumbThickness + endInset`。按在拇指上仍按下即拖。列表、网格、瀑布流三根都改了。

**重做要点**（rebase 到新上游时这 3 张）：
- `PanoramaMasonry.kt`、`PanoramaMasonryLayout.kt`、`PanoramaMasonryLayoutTest.kt` 与 Anikku 0038–0040 里对应的三份 **逐字节相同**，改一处要同步另一处。
- `PanoramaShapeMode.kt` 在 app 层。不要为了 `cmp` 把它挪进上面三个共享文件。
- `committedShapeVersion` 只在主线程写，measure 不读。
- 测试依赖（Robolectric 4.16.1、Compose ui-test、junit-vintage 6.1.3、`isIncludeAndroidResources`、`debugImplementation(ui-test-manifest)`）不进包：发版的 nightly 对库模块回退到 release 变体。manifest 已核对，无 ui-test 的 ComponentActivity。

子代理（grok-4.7-high-fast）实现。主代理复跑 `:presentation-core:spotlessCheck :app:spotlessCheck :presentation-core:testDebugUnitTest :app:testDebugUnitTest :app:compileNightlyKotlin --rerun-tasks` 通过（presentation-core 51 个用例，0 失败，2 跳过；app 35 个）。干净树 `/tmp/mihon-verify214`（`prepare-source.sh`，v0.21.2，N=6）套用成功，18 个改动文件与开发树 `cmp` 一致。没有真机手势测试。流水线提交 `e8220fba2`。

同病：Anikku 0038–0040 同轮已修。Animeko：列数按形状不适用（没有全景瀑布流）；滚动条热区不适用（Android 端是不可拖动的 `LazyListVerticalScrollIndicator`）；惯性不适用，同一原因。

补丁 0033 与 anikku-harmony 0041 同源（用户 2026-10-14 10:53 UTC：「我感觉不是加宽的原因，mihon书架有时候不在底部的时候还是会滑动完没有惯性，之前应该没有的，要有办法定位吗？」）。preview.6 收回热区（0032），只解释「到底往回滑」那一下。书架中间偶发的问题另有原因。没有真机数据，不能定论，因此先发诊断版，不改滑动行为。

读代码，全景网格的惯性只可能这几种原因提前结束：
- 新的滚动请求或按下，打断惯性；
- 某一帧没吃满位移（滚动范围临时变小）；
- 外层（分页器 / 下拉刷新）吃掉松手速度；
- 网格被重建；
- 松手速度本身是 0。

最可疑的是最后一种：Compose 的 VelocityTracker 在「最后一次 move 到 up 的间隔 > 40 ms」时把速度算成 0。卓易通如果触摸事件投递卡顿，就会这样。

做法：
- 新文件 `presentation-core/.../PanoramaScrollTrace.kt`，并改 `PanoramaMasonry.kt`。这两个文件与 Anikku 逐字节相同。
- `CrashLogUtil.kt`：「转储崩溃日志」末尾附「--- Panorama scroll trace (last N events) ---」，最多 400 条，与 `HarmonyLogBuffer`（0012）分开存。
- 每次触摸记 `down` / `up`（`up` 带 `moves`、`dy`、`gapLastMove`、`trackerV`（Compose 速度）、`recentV`（最后 100 ms 自算速度）、`consumed`）。
- 每次惯性记 `fling start v= offset= max=`，结束为 `fling done|stopped|cancelled left= dist= frames= ms= maxGap=`，吃不满的帧记 `short frame asked= got=`。
- `scrollToItem` / `requestScrollToItem` / `scrollToOffset` 各写一行。正式版经过混淆，看不到调用栈，所以每个入口自己写标签。
- offset 被改时记 `measure reason=request|restore|anchor|clamp`；epoch 变化、滚动中 max 变化也记。
- 网格 `enter` / `leave`，以及 `userScrollEnabled=false`。
- 只覆盖全景（瀑布流）网格，普通紧凑 / 舒适网格不记录。

不改滚动行为：惯性包装逐帧原样转发；触摸只在 Initial 阶段旁听、不消费；测量里读 `isScrollInProgress` 用 `Snapshot.withoutReadObservation`，不额外触发重测。

**重做要点**（rebase 到新上游时这 1 张）：
- `PanoramaScrollTrace.kt`、`PanoramaMasonry.kt` 与 Anikku 0041 **逐字节相同**，改一处要同步另一处。`PanoramaMasonryLayout.kt` / `PanoramaMasonryLayoutTest.kt` 本张没动。
- 轨迹不要塞进 `HarmonyLogBuffer` 的 600 行应用日志，分开存，附在转储末尾，最多 400 条。
- 每个滚动入口自己写标签。正式版混淆后没有调用栈。
- 判读：`trackerV=0` 而 `recentV` 很大、`gapLastMove≥40ms` → 触摸投递卡顿；`fling cancelled` 前一行是 `scrollTo…` / `down` / `leave` → 被它打断；`short frame` 或 `fling stopped` → 滚动范围问题；`up` 的 `trackerV` 很大但 `fling start v` 小 → 外层吃了速度。

新测试 3 个（Robolectric）：
- `the scroll trace records the release and how the fling ended`：顺序为 up → fling start → fling done，dist 4462、frames 132。
- `the scroll trace names a jump that cancels the fling`：`scrollToOffset 1000` 之后紧跟 `fling cancelled`。
- `a pause before lifting reads as zero release velocity`：在 4 次 move 后停 60 ms 再松手，得 `gapLastMove=60ms trackerV=0 recentV=-2215`，`fling start v=0`，惯性 0。这说明「停顿后速度归零」的假设在机制上成立。

`:presentation-core:spotlessCheck :app:spotlessCheck :presentation-core:testDebugUnitTest :app:testDebugUnitTest :app:compileNightlyKotlin` 通过（presentation-core 54 个用例，0 失败，2 跳过；app 35 个）。干净树 `/tmp/mihon-verify215`（`prepare-source.sh`，v0.21.2，N=7）套用成功，20 个改动文件与开发树 `cmp` 一致。开发树 `dev-0023` 提交 `7b0bddc`。流水线提交 `15289c4df`。

同病：Anikku 0041 同轮已加诊断。Animeko 没有全景瀑布流，这条日志不适用；若「停顿 >40 ms 速度归零」是卓易通触摸投递问题，属于平台层，Animeko 的 LazyColumn 也可能受影响，等这份诊断日志定性后再看。日志已于 0034 定性，见下。

补丁 0034 与 anikku-harmony 0042 同源。用户 2026-10-14 11:37 UTC 发来 `mihon_crash_logs_318b.txt`（preview.7）：「最后一次滑动卡住，一直往下滑很流畅，最后一次往上滑的时候，卡，没惯性了」。11:39 UTC 发来 `mihon_crash_logs_ab65.txt`：「我连续上滑五次卡」。

日志结论：
- 往下翻（finger up）的 fling 全部正常。
- 一次往回甩之后，连续 5 次往回甩都是 `fling start v=0`。
- 同时 `trackerV` 有 6310–13529，`gapLastMove` 7–12 ms。不是触摸投递卡顿。preview.7 时「>40 ms 速度归零」的猜测被否定。
- 其中几次甩之前已经没有在跑的 fling，是一种持续的状态。
- 出事时 offset 在 76194–129371 之间。

根因：`PanoramaMasonryState` 的 `ScrollableState` 把 `next - current` 当作已消费量。offset 是 Float，超过 65536 px 时精度只有 1/128 px，这个差不等于 delta。每个拖动帧会剩下千分之几像素没消费。书架外层是 Material 3 的 `pullToRefresh`（`PullRefresh.kt`，material3 1.5.0-beta01）。它在 `onPostScroll` 里把这点剩余当成下拉，`distancePulled` 变成非 0。松手时 `onPreFling → onRelease`：只要 `distancePulled != 0` 且速度是往下拉方向（往回甩），就吃掉全部速度，再把 `distancePulled` 清 0。下一次往回拖又会积上，所以连续卡住。往下翻的剩余被 `coerceAtLeast(0)` 截掉，所以只坏一个方向。越往下翻 offset 越大，越容易出事。

已排除：Pager 没有 `onPreFling`；overscroll 只在边缘拉伸时才吃速度；Draggable 的速度每次手势重算。preview.6「到底往回滑没惯性」可能也有这个原因（当时归因于热区，热区确实也会抓），把握不足。

做法：没碰到两端时返回精确的 delta，碰到两端才返回 `next - current`。Compose 自带的 Lazy 列表也是这样做的。0033 的诊断日志保留。两个 App 里只有全景网格是自写的 ScrollableState，其它列表用 Compose 自带的，不受影响。

**重做要点**（rebase 到新上游时这 1 张）：
- `PanoramaMasonry.kt` 与 Anikku 0042 **逐字节相同**，改一处要同步另一处。`PanoramaScrollTrace.kt` 仍与 0033 / 0041 那一份逐字节相同，诊断日志不要删。
- 没被两端截断时必须返回这一帧传入的 delta，不要返回 `next - current`。只有碰到两端才返回 `next - current`。
- 回归测试要包一层 `pullToRefresh`，并把 offset 设到远超过 65536。不包下拉刷新的同一手势是正常的，包了才会把回甩速度吃成 0。

新测试 `return flicks under pull to refresh keep their velocity far down the list`：网格包在 `pullToRefresh` 里，offset 设为 70000，先往下翻 3 次，再往回甩 4 次。修前 fling 起速 `[5120, 5120, 5120, 0, 0, 0, 0]`，修后往回甩为 -5120。先用 Robolectric 探针复现：同样手势不包 pullToRefresh 正常，包了就全 0。

`:presentation-core:spotlessCheck :app:spotlessCheck :presentation-core:testDebugUnitTest :app:testDebugUnitTest :app:compileNightlyKotlin` 通过（presentation-core 55 个用例，0 失败，2 跳过；app 35 个）。干净树 `/tmp/mihon-verify216`（`prepare-source.sh`，v0.21.2，N=8）套用成功，20 个改动文件与开发树 `cmp` 一致。开发树 `dev-0023` 提交 `be7349e`。流水线提交 `00a9ff810`。

同病：Anikku 0042 同轮已修（旧代码上同一条测试同样失败）。Animeko 不适用：它没有自写的 ScrollableState，列表用的是 Compose 的 Lazy 系列，会精确返回 delta。根因不是平台触摸投递。

补丁 0035 与 anikku-harmony 0043 同源。用户 2026-10-14：「好像mihon的惯性消失问题解决了，但是为啥滑动块又很难按到了」。0032 把热区收回到画出来的拇指（12 dp + 边距），误抓往回甩的问题没了，但很难按中。

做法：热区恢复 32 dp + 边距，分两段。
- 画出来的拇指（加边距）：按下即抓，和以前一样，内容收不到这个指针。
- 朝内容一侧的另外 20 dp：`HoldToGrabNode`（`PointerInputModifierNode`，`sharePointerInputWithSiblings() = true`），与内容共享触摸、不消费。手指按住且不超过 touch slop 达 120 ms（`HoldToGrabMillis = 120L`），且内容不在滚动（`contentScrolling` lambda）时才抓。抓住后在 Initial 阶段消费所有变化，y 方向拖拇指，`tryEmit` `DragInteraction` start / stop。
- 快甩先越过 slop，照常滚内容并带惯性；惯性中按下只停住内容，不算抓。
- 重叠的兄弟节点，命中测试到第一个被命中的就停，除非它共享指针输入；所以旁边那段必须 `sharePointerInputWithSiblings() = true`，否则内容收不到事件。原 KDoc 写反了，已更正。
- 列表、网格、瀑布流三根都用同一个 `HarmonyScrollerThumb`。

**重做要点**：
- 两段热区不要合并回一个按下即抓的 32 dp（那就是 0027 / 0035 时代误抓往回甩的原因），也不要只留 12 dp（0032 时代很难按）。
- 120 ms 远小于 500 ms 长按超时。抓住后一移动就取消条目长按；一动不动按满 500 ms 仍会弹长按菜单，这是已知副作用。
- `VerticalFastScroller.kt` 的 Harmony 段与 Anikku 0043 保持一致。

新测试 3 个：`a press and hold beside the thumb grabs it`、`a hold beside the thumb during a coast does not grab it`、`a tap beside the thumb does not move the list`。0032 的 `a downward flick beside the bottom thumb still coasts` 照常通过。

同病：Anikku 0043 同轮已修。Animeko 不适用：Android 上的 `LazyListVerticalScrollbar` / `ScrollStateVerticalScrollbar` 只是 `…ScrollIndicator` 指示器，不能拖。

补丁 0036 与 anikku-harmony 0044 同源。用户 2026-10-14 想记录书架上下滑和惯性时的帧率 / 耗时（「有时候又很丝滑」），要一个临时调试按钮导出脱敏日志，不依赖 IP 或 token。

做法：设置 → 高级 →「滚动性能记录（调试）」，pref `harmony_scroll_perf_recorder`（Mihon 是属性 `scrollPerfRecorder`），默认关。`MainActivity` 里 `HarmonyFramePerf.bind(this, pref.changes())`。打开且 Activity 在前台时，往首次 attach 时分配、关掉就释放的原始类型环形缓冲里写（约 1 MB）：
- FrameMetrics 每帧各阶段，在独立 HandlerThread 上回调；GPU 和 DEADLINE 只在 API 31+ 有，否则写 -1。6000 帧。
- 主线程 Choreographer 帧间隔 6000 个，FrameMetrics 不工作时也有。每个间隔带全景滚动阶段（idle / drag / fling，`PanoramaScrollTrace` 里的 volatile，在 down / up / fling start / fling end 设置），以及 `PanoramaFrameCounters` 的测量次数、测量总耗时和新组合格子数。热路径只有一对 `nanoTime` 和加法，不分配。
- 每 500 ms：GC 次数增量、进程 CPU 增量、刷新率与模式、温控（API 29+）、省电模式。
- attach 后 3 秒没有帧回调（会 invalidate decor 逼一帧）时，导出写「FrameMetrics 未提供」，摘要只用 Choreographer 间隔。

记录时左下角（safeDrawing 内、底栏之上）有 40 dp 半透明「记录」按钮，别处的触摸穿透。点按会在滑动轨迹写 `mark user`，在后台线程生成缓存目录下的 `<app>_scroll_perf_<yyyyMMdd-HHmmss>.txt`，和「转储崩溃日志」一样打开分享面板。

导出由纯函数 `PerfReport` 只用数字生成，末行 `privacy: no titles, urls, extension list or logcat text`。不含 logcat 原文、标题、URL、扩展列表、文件路径、账号和 `HarmonyLogBuffer`。卓易通图形层噪音只按 `HARMONY_NOISE_MARKERS`（`CrashLogUtil` 的 companion 改为 `internal` 以共用）每秒计数。卡顿判据：已知 DEADLINE 时 TOTAL > DEADLINE，否则 > 1.5 个 vsync。

开着时的开销：每帧一次后台 FrameMetrics 回调、每个 vsync 一次 Choreographer 回调（主线程按刷新率唤醒），以及 500 ms 采样。关着时什么都不跑。

**重做要点**：
- 发版时 `HarmonyFramePerf.kt`、`HarmonyFramePerfTest.kt`、`PanoramaFrameCounters.kt`、`PanoramaScrollTrace.kt`、`PanoramaMasonry.kt` 与 Anikku 0044 **逐字节相同**。0037 起 `HarmonyFramePerf.kt` 多了丢帧计数和格式 2，不再逐字节相同，Anikku 待移植；其余几份见 0038 / 0040。
- 字符串在 `i18n` base + zh-rCN + zh-rTW 的 Harmony 段。
- 导出内容只能是数字和固定标签。往里加字段前先想清楚会不会带出书名 / 网址。
- 分析脚本在归档仓 `tools/scroll-perf-analyze/analyze.py`，导出格式变了要一起改。0037 起格式是 `harmony-scroll-perf` 2。

开发树 HEAD 复跑 `:presentation-core:testDebugUnitTest :app:testDebugUnitTest` 通过（presentation-core 59 个用例，0 失败，2 跳过；app 41 个）；发版前另跑了 spotless 和 `:app:compileNightlyKotlin`。

同病：Anikku 0044 同轮已加（仍是格式 1）。Animeko 不适用：用户没报 Animeko 卡顿，它也没有全景网格；需要时可移植 `HarmonyFramePerf`，去掉全景计数器即可。

补丁 0037–0040。用户 2026-10-14 约 14:00 UTC 报告：书架网格顺，浏览页全景网格越甩越卡。记录 `mihon_scroll_perf_20261014-220359`（华为 HOP-AL10，卓易通里的 Android 16，90 Hz）。

记录结论：
- Compose / Choreographer 动画仍约 90 Hz（最长间隔 ≤21 ms）。
- 一次甩动里系统报上来的帧从 22:03:36–38 的 98–99% 掉到 22:03:47 以后的 53–62%。书架甩动仍是 95–100%。
- 报上来的帧都没超过截止时间（p50 6.8→8.9 ms，2560 帧甩动里 0 次 jank）。
- 变卡的那几下进程 CPU 更低（约 43%，顺的时候约 83%）。坏的甩动里没有 GC。温控状态 0。90→60 Hz 只出现在停手的空隙。
- 瀑布流整表重排（布局 16–20 ms）大多发生在还顺或停着的时候，46.774 秒之后就没有了，不是越甩越卡的原因。
- 另外：浏览预取为每一行解码一张 128 px 硬件位图再扔掉，和正在看的封面抢 Coil 仅有的 3 个解码槽。

两种假设本版还分不清，所以 0037 只加测量和对照开关，不把现象标成已修：
- **甲**：合成器 / `BLASTBufferQueue` 回压，HWUI 直接跳帧。22:03:50 之后 BBQ 日志升到每秒 10–41 条。
- **乙**：FrameMetrics 报告被丢（3 个槽的环；旧记录器没写 `dropCountSinceLastInvocation`），看起来像丢帧。

0037 做法：
- 写入 `dropCountSinceLastInvocation`。FrameMetrics 线程优先级 `THREAD_PRIORITY_DISPLAY`。采样挪到独立线程，名字 `HarmonyFramePerfSampler`。
- 每一段滚动和整份记录：全部帧（不只是卡顿帧）的 draw / sync / command / swap / gpu / layout 的 p50 / p90，加上 reported、drops、ticks、missed vsyncs。missed = max(0, round(Δintended / refreshPeriod) − 1 − dropCount)。最近 30 秒另有一行一秒。
- 采样增加：Java heap、native heap、gc-time、blocking-gc；分线程 CPU（main、RenderThread、hwui、`cpu_pool` = DefaultDispatcher 线程池、OkHttp = `cpu_ok`、perf、other）；采样耗时；Coil 计数（data source、硬件位图、errors、starts），经 `App.kt` 里接上的 Coil `EventListener`。
- `BLASTBufferQueue` 拆成三类：max frames / `Faking releaseBufferCallback` / 其它。
- 长按「记录」弹出菜单，循环「封面淡入（开/关）」「硬件位图（开/关）」「预取（读文件头 / 旧解码 / 关闭）」和「导出」。每次改动往轨迹写 `mark toggle crossfade=.. hardware=.. prefetch=..`。文件头在开始和导出时各记一次开关。
- 开关在 `HarmonyPerfToggles.kt`，只在内存里。进程重启回到 crossfade=on、hardware=on、prefetch=bounds。不要写成 DataStore / SharedPreferences。
- 导出格式 `harmony-scroll-perf` 2。

0038 做法：任一网格还在滚时，第一次跨档提交进 `pendingCross`，停稳（300 ms）后一次 epoch bump 提交。刷新合并成主线程 looper 上的一次 post。滑动中用实时 `isScrollInProgress` 探针，不要用可能滞后一帧的快照。

0039 做法：默认 BOUNDS。Coil 把图拉到磁盘；请求级 `decoderFactory` 只读文件头（`imageSource.file()` + `inJustDecodeBounds`），返回 1×1 的 `ColorImage`（`isSampled`，关掉这份请求的内存缓存），跑在 `Dispatchers.IO`，不占那 3 个解码槽，也不做硬件位图。窗口是第一个可见项再往后 30 项，同时最多 2 个，滑动中暂停，落后超过一个窗口就取消，完成的 id 记住，失败重试一次。DECODE 是旧的整图解码路径，OFF 是不预取。`MangaCover` 遵守封面淡入 / 硬件位图开关，并用 `memoryCacheKeyExtra`；两个开关都是默认值时，封面数据与改前一致。

0040 做法：新的一页带着新的 items lambda。形状 epoch 没变、已经排好的 key 前缀对得上，就只追加，并把页脚那一行重新放好；否则整表重建。

**重做要点**（rebase 到新上游时这 4 张）：
- `HarmonyFramePerf.kt` / `HarmonyPerfToggles.kt` 计划与 anikku-harmony 0044 **逐字节相同**。Anikku 本轮没移植，0044 仍是格式 1。
- 0038 与 anikku-harmony 0025 / 0027 同一份做法，0039 与 0027 同一份做法，0040 改的是此前与 anikku-harmony 0030 逐字节相同的 `PanoramaMasonry.kt`。Anikku 本轮没改，同病待修。
- 三个对照开关只放内存。重启必须回到 crossfade=on、hardware=on、prefetch=bounds。
- 导出仍只能是数字和固定标签。`mark toggle` 行只写这三项的开 / 关。
- 分析脚本在归档仓 `tools/scroll-perf-analyze/`，格式 2 的阶段分位数、`mark toggle`、`toggles_at_start`、`cpu_pool`（旧导出写的是 `cpu_coil`）要一起认。
- 独立 grok 复核修过的 8 处不要丢掉：开关的内存缓存 key 附加项（`memoryCacheKeyExtra`）、快照不在主线程读、追加时核对已排版 key 前缀、预取失败重试一次、用 `imageSource.file()` 读文件头、`isSampled`、滑动中的实时 `isScrollInProgress` 探针、`threadCpuBroken` 的作用域和 `cpu_pool`。

作者 Xun2202。分析与实现由 grok-4.7-high 子代理完成，主代理复核，另有一次独立 grok 复核（上面 8 处）。

`spotlessCheck`、`:app:compileNightlyKotlin`、`:presentation-core:testDebugUnitTest`、`:app:testDebugUnitTest` 通过（presentation-core 65 个用例，0 失败，2 跳过；app 49 个，0 失败）。干净树 `/tmp/mihon-verify217`（`prepare-source.sh`，v0.21.2，N=11）套用后，除 `app/build.gradle.kts` 的版本号 / 更新器行外，改动文件与开发树 `cmp` 一致。开发树 `/tmp/mihon-verify212` 分支 `dev-0024` HEAD `005f27b`（0037=`400fd6c`，0038=`6a7156b`，0039=`14f48c5`，0040=`005f27b`）。流水线提交 `33568c567`。

同病：Anikku 的 0038–0040 等价改动同病待修；0037 的 `HarmonyFramePerf.kt` / `HarmonyPerfToggles.kt` 待移植。Anikku 浏览页另外还有调色板解码、400 ms 延迟转圈、每行急切 `stateIn`、浏览页快速滚动条，是否也在拖慢，待确认。Animeko 不适用：没有全景瀑布流网格，也没有 `HarmonyFramePerf`。0041 起导出格式改为 `harmony-scroll-perf` 3，采样线程改为 `HarmonyPerfSmpl`，见下。

补丁 0041–0045。用户在 preview.11 上反馈（2026-10-14 约 16:52 UTC）：浏览页很卡，「像封面一直没加载」；排版怪，格子先占一大块横的，再缩回去。两份记录 `mihon_scroll_perf_20261015-005028`、`mihon_scroll_perf_20261015-005436`，窗口 664×939 dp，展开竖屏。另：展开横屏浏览一排 7 个，竖着 3 个觉得合适。

四路 grok-4.7-high 子代理并行（数据、代码、业界、列数）的结论：
- drops 全是 0。漏掉的 vsync 是真的，0037 要分的「报帧被丢」排除。浏览甩动中位漏 14% 的 vsync，书架 0%。封面淡入 / 硬件位图 / 预取三个开关看不出明显差别。
- 未知封面用 9/16 的宽占位，横跨两列。大约 59 个格子先是这种横块，每次停下后再过大约 310 ms 才翻成竖的。内容高度：20 项 14098→4092，59 项 31008→16957。视口跳 394–1628 px。0038（跨档等停稳）和 0039（滑动中暂停预取）把这件事加重了，是回退。
- 记录器采样大约每 530 ms 花 25–50 ms，约一颗核的 7%。
- 不跳的瀑布流在放下之前就知道宽高：Pinterest、小红书、B站、微博、Unsplash 的接口返回 width/height；Instagram 裁成固定 3:4；Tachiyomi 一家用固定网格。`StaggeredGridLayoutManager` 在 idle 时重排，是同一类问题。
- 结论：形状在第一次放下之前就定死，已经放下的格子不再挪，才有可能不跳。
- 一排 7 个的原因：自动（列数偏好 0）是 `GridCells.Adaptive(128 dp)`，939 dp 横屏 → 7。书架显示表「每行数目」按方向记，浏览页也认，这是已有的手动绕过。

0041 做法：
- `/proc` 每线程 CPU 每 4 次采样读一次（约 2 秒）。tid→类别缓存；新的或复用的 tid 重读 comm。
- 采样线程改名 `HarmonyPerfSmpl`。`cpu_perf` 只含 FrameMetrics 监听线程，`cpu_smpl` 是采样线程。
- segment / stages / 每秒行加上 measures、measure_ms、composed 的合计与 p90。
- 单次 intended-vsync 间隔超过 1 秒记 `idle_holes`，不算 missed。
- 分析脚本把 `fling stopped` 算进去。导出格式 `harmony-scroll-perf` 3。

0042 做法：
- 未知封面默认竖的 3/2、单列占位。占位档在 settle 时跟书架投票 / 多数，宽比例 ≥ 0.60 切宽、≤ 0.40 才切回。Anikku 横封面多时会收到宽档。
- 第一次提交已是同一档：即使还在滑也不重排。
- 跨档而且变的是视口下面的：只重排尾巴。冻结线按当前滚动偏移算。重排范围碰到视口就把锚点放回去。
- 屏幕上和更上面的：比例记下，这一次访问格子留在原槽，格子里裁切。
- 冷启动读形状文件只 bump 一次，不再把排版冻住。
- 预取不再在滑动中暂停。窗口 +60，同时最多 4 个。
- `rememberCoverRatio` 不在组合时写。

0043 做法：自动最小格宽 < 600 dp 用 112 dp，< 840 dp 用 140 dp，≥ 840 dp 用 176 dp。书架和浏览、书形网格和全景都改。459 dp → 3，664 → 4，939 → 5（以前非全景 7、全景 6）。手动 1–10 不变。`PanoramaColumns.Shaped` 的列数被这一档封顶。

0044 做法：浏览格子和加载行带 `contentType`。格子经 `derivedStateOf` 读 `peek`。分页提示走 `SideEffect` 里的 `get()`，另加从 `lastVisibleItemIndex` 来的远端提示。items provider 缓存。`getIndex` 用映射。

0045 做法：新文件 `HarmonyCoverHeaderProbe.kt`。
- `Range: bytes=0-32767`，用图源自己的 OkHttp 客户端和请求头（含 Referer），`Accept-Encoding: identity`，最多读 32 KB。
- 忽略 Range 的 HTTP 200：取消，不把响应体读完。
- JPEG 按段走，跳过 EXIF 缩略图；必要时再跟一次，最多 128 KB。也认 PNG / GIF / WebP / BMP。
- 同时最多 6 个。第一页最多等 400 ms。后面追加的页立刻返回，后台再探（2 秒，列表失效就取消）。
- 只对全景模式和 `HttpSource`。已知 id 跳过。读不出、以及 AVIF / JXL / HEIF，用占位。
- 不记 URL。EXIF orientation 5–8 不应用。

**重做要点**（rebase 到新上游时这 5 张）：
- `HarmonyFramePerf.kt` 计划与 anikku-harmony 0044 **逐字节共用**。Anikku 还没有 0041，0044 仍是格式 1。不要把采样线程改回 `HarmonyFramePerfSampler`，也不要每 500 ms 都读 `/proc`。
- 0042 盖过 0038 / 0039 里加重回退的两处：跨档不要一律等停稳再整表提交；预取不要在滑动中暂停。未知默认是竖的 3/2 单列，不是 9/16 跨两列。屏幕上的格子这一次访问留在原槽。
- 0043 的三档（112 / 140 / 176，分界 600 / 840）书架和浏览、书形和全景一起改。手动 1–10 不要动。`Shaped` 列数被档封顶。
- 0044 的浏览格子不要在组合时读分页状态。`contentType`、`derivedStateOf` 的 peek、`SideEffect` 里的 `get()` 都要留下。
- 0045 只用图源自己的客户端和请求头。不要记 URL。忽略 Range 的 200 取消且不读完。EXIF orientation 5–8 保持不应用。AVIF / JXL / HEIF 保持走占位。
- 导出仍只能是数字和固定标签。格式 3 的 `idle_holes`、`cpu_smpl`、measures / measure_ms / composed 要和归档仓 `tools/scroll-perf-analyze/` 一起认（含 `fixtures/scroll_perf_v3_sample.txt`）。`fling stopped` 要算进甩动结束。
- 独立 grok 复核的 4 个中、3 个低都已修进这 5 张。具体是哪几处，待确认（复核结论只给了严重度计数）。

作者沿用各补丁提交。实现是 grok 子代理，4 个隔离 worktree；独立 grok 复核 0 高 / 4 中 / 3 低，都已修。

本地 `spotlessCheck`、`:app:compileNightlyKotlin`、`:presentation-core:testDebugUnitTest`、`:app:testDebugUnitTest` 通过（presentation-core 71 个用例，69 通过，2 跳过；app 70 个通过）。干净树 `/tmp/mihon-verify219`（`prepare-source.sh`，v0.21.2，N=12）套用后，除 `app/build.gradle.kts` 外，改动文件与开发树 `cmp` 一致。开发树 `/tmp/mihon-verify212` 分支 `dev-0025` HEAD `f1adecd`（0041=`39f004f`，0042=`b25f1fb`，0043=`6122cf3`，0044=`805c66e`，0045=`f1adecd`）。流水线提交 `fcd0c73bb`。

同病：Anikku 0041–0045 待移植（0041 的 `HarmonyFramePerf.kt` 计划逐字节共用；0042 与 0025 / 0027 / 0030 同病；0043 同一条自动列规则）。用户确认后再一起移植。Animeko 不适用：没有全景瀑布流网格，也没有 `HarmonyFramePerf`。漏掉的 14% vsync 在占位不再跳动之后还在不在，待确认。


### 5.2 加新补丁

在套完现有补丁的源码树上直接改代码并 commit（message 写清楚为什么），`git format-patch -1` 导出，
放进 `patches/`，追加到 `series` 末尾，更新 README 的补丁表。

### 5.3 验证改动但不发版

Actions → Harmony Preview → Run workflow，勾选 `dry_run`。构建完成后在该次运行的 Artifacts 里下载 APK，
可以用 `apksigner verify --print-certs` 或任意 APK 签名查看工具确认证书 SHA-256 与现有 Release 一致。

### 5.4 正式出新版

Run workflow，`upstream_tag` 填官方 tag（留空取最新稳定版），`patch_number` 从 1 开始；同一官方版本改了补丁要重发就填 2、3……
同名 Release 已存在会直接跳过。约 7–10 分钟。发版前确认最新上游 tag（定时 run 会自动跟进新上游）。目标 tag 还不存在、且按「上游版本.N」比已发布最高的旧时，workflow 会 `exit 1`（「installs would be a downgrade」），不会发出降级包。

### 5.5 命令行操作（给 AI 助手；token 只放环境变量，不要写进任何文件或 commit）

```bash
export GH_TOKEN='<用户提供的 token>'
gh workflow run harmony_preview.yml --repo Xun2202/mihon-harmony -f upstream_tag=v0.20.4 -f patch_number=4 -f dry_run=true
gh run list --repo Xun2202/mihon-harmony --workflow harmony_preview.yml --limit 3
gh run watch <run_id> --repo Xun2202/mihon-harmony --exit-status
gh run view <run_id> --repo Xun2202/mihon-harmony --log-failed
gh release list --repo Xun2202/mihon-harmony
```

没有 `gh` 时用 REST API：`POST /repos/Xun2202/mihon-harmony/actions/workflows/harmony_preview.yml/dispatches`
（body `{"ref":"main","inputs":{...}}`），`GET /repos/Xun2202/mihon-harmony/actions/runs`。

## 6. 签名密钥

- Secrets：`SIGNING_KEY`（jks 的 Base64）、`KEY_STORE_PASSWORD`、`ALIAS`（`mihon-harmony`）、`KEY_PASSWORD`。
  RSA 4096，有效期 10000 天，2026-09-25 生成。
- 签名证书 SHA-256：`4bd90284699327e1bf135ac394d5e8f9acc6da7257fa0967727ca2bad507ea8a`
  （从 preview.3 和补丁流水线 dry_run 产物的 APK 签名块里读出，两者一致）。验证新产物时对这个值。
- **权威备份**：私有仓库 `Xun2202/keystores` 的 `mihon-harmony/` 目录，含 `signingkey.jks`、
  `signingkey.jks.b64`（即 `SIGNING_KEY` 的值）、`signing.json`（别名、两个密码、证书指纹）和说明 README。
  GitHub Secrets 只能写入不能读出；任何拿到可读该私有仓库 token 的会话都能用仓库里的
  `scripts/set_secrets.py mihon-harmony` 一键恢复四个 Secrets，用 `scripts/verify.py` 校验钥匙。
  旧的单独仓库 `Xun2202/mihon-harmony-keystore` 已于 2026-10-05 归档；
  维护者电脑的本地克隆下另有一份 git 忽略的 `_private/` 副本，非必需。
- **丢失密钥 = 已安装用户无法覆盖升级**。若真的丢了：重新生成密钥、更新四个 Secrets、提醒用户先在 App 内备份数据再卸载重装。

## 7. 已知问题与排错

| 现象 | 原因 / 处理 |
| --- | --- |
| `prepare-source.sh` 报 `Patch 000X ... does not apply` | 官方新版改动了补丁触及的代码。按 §5.1 rebase。先看 zsyou 仓库的 `.github/patches/harmony.patch` 是否已更新，可作参考 |
| 编译报错在 `AppUpdateChecker.kt` / `ReleaseServiceImpl.kt` / `GetApplicationRelease.kt` | 官方改了这几个文件的接口（补丁 0002 是基于 v0.20.4 的近乎整文件改写）。取官方新版文件重新套用 0002 的意图；0008（镜像）/ 0017（取最大版本）也碰 `ReleaseServiceImpl.kt` |
| 「检查更新」拿到的不是最新 tag | 0017 之前 `latest()` 取列表第一项，GitHub / 镜像的顺序不保证按版本。0017 起按 `(主, 次, 补丁, harmony 号)` 取最大；若再现，先 `curl` 镜像 `releases.json` 看 tag 是否符合 `v<x>.<y>.<z>-harmony(-preview).<n>`（不符合的排最后） |
| 编译报错在 `Downloader.kt` | 补丁 0001 / 0003 / 0006 / 0010 / 0011 / 0013 都改它。参考各补丁 commit message 重做；v0.21.0 的 rebase 记录见 §9 2026-10-12 |
| 点「下载」按钮没反应、队列为空也没提示 | 0011 之前的行为：磁盘上已有同名章节目录（收尾被打断的残留）但下载缓存不知道。0011 起会弹「未加入下载队列：…」，残留目录完整则直接登记为已下载，不完整则删掉重下。若仍无提示，看 crash log 末尾的「App log」小节有没有 `Removing incomplete leftover` / `already on disk` |
| 导出的崩溃日志几乎全是 `BLASTBufferQueue` / `SurfaceDelegator` | 卓易通图形层噪音。0012 起会被过滤并在「--- Logcat (N … filtered) ---」里计数；应用自己的日志看末尾「App log」小节。出现新的刷屏 tag 就往 `CrashLogUtil.HARMONY_NOISE_MARKERS` 加子串 |
| `check_patches`「Apply to latest stable」红、每日定时构建失败在 `prepare-source.sh` | 官方出了新稳定版、补丁套不上。需要整体 rebase（§5.1）；在此之前手动发版要指定旧的 `upstream_tag`（例：2026-10-11 v0.21.0 发布后到 10-12 rebase 完成之间，`upstream_tag=v0.20.4`） |
| 闪退 `SQLException: Error code: 5, message: database is locked` | 数据库写入撞锁且无 busy timeout。v0.20.4 系列靠补丁 0004（preview.4 起），v0.21.0 起上游 `DatabaseBindings.kt` 自带；若再现，看上游是否把 `PRAGMA busy_timeout` 去掉了 |
| 升到 v0.21.0 系列后 Release 构建报 `storeFile` 相关错误 / 未签名 | 0.21 的 `app/build.gradle.kts` 读 `storeFile`（文件路径）而不是 `storeFileBase64`。workflow 的 `Decode signing keystore` 步骤负责解码到 `$RUNNER_TEMP/harmony.keystore`，两个变量都注入 |
| `assembleNightly` 找不到 / 产物目录不对 | 构建类型名随上游版本变：v0.21.0+ 是 `nightly`，更早是 `preview`。workflow 的 `Resolve build type` 按 `create("nightly")` 是否存在自动选，产物路径与文件名都带这个名字 |
| 闪退 `ForegroundServiceDidNotStopInTimeException ... type dataSync` | Android 15+ 平台规则：dataSync 前台服务后台累计 6 小时 / 24 小时后系统要求停止。实际触发路径是卓易通把后台进程冻结，下载不走、前台服务却一直挂着，把额度白白耗光。补丁 0005（preview.5 起）用静音音轨 + 唤醒锁阻止冻结，并把下载服务改为 `mediaPlayback` 类型（无时限）；书架更新仍是 dataSync，但不再空转。若用户关闭了「后台保持运行（鸿蒙）」开关则回到官方行为：隔几小时切回前台重置额度 |
| 后台下载停住 / 切回 App 才继续 | 卓易通冻结后台进程。确认 设置 → 下载 →「后台保持运行（鸿蒙）」开着（preview.5 起默认开）；logcat 里应有 `Background keep-alive started`。若鸿蒙后续版本连静音音频也拦，只能等上游 / 系统变化 |
| 下载时其他 App 的音乐被暂停 / 变小声 | 不应发生：keep-alive 不请求音频焦点。若出现，检查 `BackgroundKeepAlive.kt` 是否被改成了 `requestAudioFocus` |
| 更新装完后 `Android/data/app.mihon.debug/cache/update.apk` 还在 | preview.6 及之前的行为，0007 起下次启动会删；若 preview.7+ 仍在，说明文件里的 versionCode 比当前高（下载了新版但还没装），属预期 |
| 下载通知速度一直 0 B/s、或进度不动 | 速度靠 `downloadImage()` 里的 `countingInto(DownloadSpeedMeter)` 计数，进度靠 `Download.progress`（页平均）。上游若改了图片下载路径（不再经 `saveTo`）或页进度模型，0006 要跟着挪；通知本身每秒刷新一次，700 ms 内同章节的重复更新会被丢弃，这是预期行为 |
| 图库里仍能看到漫画图片 | 确认 App「保存为 CBZ」已开启；目录模式无法规避，去图库隐藏该相册。历史遗留的 `_tmp` 目录可手动删除 |
| Release 步骤失败 `refusing to allow a GitHub App to create or update workflow` | 有人把推 tag 的逻辑加回来了。保持 `gh release create --target $GITHUB_SHA`，不要 `git push` tag |
| 定时任务不跑 | 仓库 60 天无提交被 GitHub 暂停，到 Actions 页面手动 Enable |
| App 内检查不到更新 | 确认 Release 不是 draft、tag 含 `-harmony-preview.`、资产文件名含 `-arm64-v8a`，且 `repo` 分支的 `releases.json` 里已有它（0008 起 App 先读镜像，CDN 缓存最多约 5 分钟）；0.20.4 的 `GetApplicationRelease` 没有节流，每次启动都会查一次，也可在「关于」页手动检查 |
| 「检查更新」toast「HTTP error 403」 | 匿名 `api.github.com` 的配额（每个出口 IP 每小时 60 次）被用完，NAT / 代理后面所有人共用；仓库本身公开可访问。等一小时或换网络；preview.8 起先读 `repo` 分支的镜像，一般不会再撞上。仍 403 说明镜像也读不到（被墙 / 超时 10 秒），看 logcat 里的 `Release mirror unavailable` |
| `repo` 分支的 `releases.json` 没更新 / 不存在 | 发版 workflow 的最后一步失败，或 Release 是手动改的而 `release_index.yml` 没跑。到 Actions 手动运行「Release index」；本地也可 `GH_TOKEN=... scripts/write-release-index.sh Xun2202/mihon-harmony` |
| 卓易通里书架不自动更新 | 设置 → 书架 → 智能更新，取消全部限制选项 |
| 通知栏不显示下载进度 | 卓易通通知兼容问题，无解，不影响功能 |
| 本机 `./gradlew` 一直没有输出、`app/build` 不生成，jstack 里 worker 线程全在 `TaskPathProjectEvaluator.scheduleProjectsJustInTime` 等队列 | v0.21.0 起 `gradle.properties` 开了 `org.gradle.isolated-projects=true`，本机加 `--max-workers=2` 时并行配置阶段会空等（10-12 两次复现）。`./gradlew --stop` 后去掉 `--max-workers` 重跑即可；也不要再传 `-Dorg.gradle.jvmargs` 之类覆盖参数 |
| 全景网格滑动时格子高度乱跳、感觉掉帧，滚动条还在抽一下 | preview.2 及之前：比例只在进程内，格子先按 3:2 排、解码完改 2:3，瀑布流整列重测；横竖切换还重建 `AsyncImage`。0018（v0.21.1-harmony-preview.3）起形状写在 `filesDir/harmony_panorama_cover_shapes.txt`，滑动中不把新形状写进布局（同侧立即写），封面单一调用点。0016 的滚动条代码没动，残余抽搐随格子高度稳定而消失。从没见过的封面仍会在停下时跳一次。拖滚动条的间隙和浏览页未上屏封面由 0019 补（下一行）。掉帧要真机确认（模拟器软件加速测不了帧率） |
| 全景网格拖右侧滚动条、或连续甩两下时格子还会跳；浏览页新滑出来的格子第一次形状不对 | preview.3（0018）把「停下」定义成 `isScrollInProgress` 为假。拖拇指是一串 `scrollToItem`，中间为假就把新形状写进布局；浏览页要等上屏才学形状。0019（v0.21.1-harmony-preview.4）起连续 300 ms 不滚动才算停下，浏览页对已加载未上屏的封面按 128 px 提前学形状（`PanoramaCoverShapes.kt` 与 Anikku 0027 逐字节相同）。刚打开的第一屏在静止时仍可能翻一次；下载失败保持默认横版。往下滑时拇指大约每行回跳由 0020 补（下一行） |
| 全景网格往下滑时右侧滑动块大约每一行往回抽一下，再移回来 | preview.4（0019）修的是格子形状，滚动条估算没动。瀑布流各列高度不同，旧公式以「编号最小的可见格子」为锚，这个格子一换，公式偏差就变，大约每行回跳（模拟 100 行 141 次，中位数 3.2 px，最大 9.3 px）；滚动中总长度均值也在变。0020 起位置跨帧累加（可见项中间那个锚），第 0 项可见用精确值，跳转后锚不在才回退行公式；滚动中冻结总长度，停下后 150 ms 平滑；到底比例为 1。可装的是 `v0.21.2-harmony-preview.2`。`v0.21.1-harmony-preview.5` 含同一补丁，被 0.21.2 系取代、不要装。`StaggeredGridEstimate` 段与 Anikku 0028 逐字节相同。0021 起这套估算已删除，滚动条改用真实内容高度（下一行） |
| 全景网格末尾左边空一块；折叠屏展开后最后几项和前面空一格，滑一下才重排 | preview.2 及之前用 Compose `LazyVerticalStaggeredGrid`：零容差放进最短列；列数一变把可见项当新起点，只有再滑才从头排。0021（`v0.21.2-harmony-preview.3`）起自建 `PanoramaMasonryLayout`：放进底边 ≤ 最短列 + 本项高×0.5 的最左列；列数 / 宽度变化同一次测量里重算，用视口顶部项 key 钉住（没有 key 按 index）。快速滚动条用真实内容高度。本轮未上模拟器。与 Anikku 0030 同源。验收要先滚到中部再改宽度 |
| 全景网格格子里的标题被裁掉 | 松散模式标题行高按 2×18sp 写死，另加上下各 4dp。系统字体调大时格子仍按这个高度排，多出来的字被裁。改行高就改 `panoramaCoverCellHeightPx` 里的 18sp，与 Anikku 一起改 |
| 上游改了封面横竖阈值或标题行数，全景格子高矮不对 | 高度不测量、按公式算（`panoramaCoverCellHeightPx`）：槽宽先减左右各 4dp；宽封面 3/2、高封面 2/3；格子高 = 封面高 + 上下各 4dp；松散再加标题 4dp×2 + 2×18sp。阈值常量名本仓是 `RATIO_SWITCH_TO_PANORAMA`，Anikku 是 `RatioSwitchToPanorama`，逻辑相同，不要改成对方的名字 |
| 全景网格右侧拇指松开后很快消失 | 0021 起书架拇指停留从原来的 2 秒改为系统默认约 300 ms。浏览页本来就没有这根滚动条。Anikku 仍是原来的不规则滚动条淡出，没有这一处 |
| 更新页点「下载」失败，按钮变成「重试」 | preview.3 及之前：共用客户端对 GitHub 资产只发一次（读 30 秒、整次 2 分钟），大陆第一次连 CDN 常在连上后卡住或被重置，OkHttp 不在同一次调用里重试，异常就删 `update.apk`。0022（`v0.21.2-harmony-preview.4`）起专用客户端重试最多 4 次并 Range 续传；最终失败在更新说明上方用红字写原因（下载超时 / 网络中断 / 服务器返回 HTTP N / 存储写入失败）。从旧版升到 preview.4 的这一次仍是旧代码在下载，第一下可能还会失败，再点即可；从 preview.4 往后才自动重试。仍失败就看红字。要日志：设置 → 高级打开详细日志，失败后不要划掉进程，设置 → 高级 → 导出崩溃日志，搜 `NewUpdateScreenModel` |
| 全景网格点进条目再返回，回到最顶 | preview.4 及之前：`rememberPanoramaMasonryState` 用父组合 `SideEffect` 把锚点拷进 `rememberSaveable`，滑动不重组父组合，存下的永远是 0；进详情（Voyager push）后组合被拆掉，返回按 0 恢复。次因是按下标恢复，短列表时被一次性消费掉。0024（`v0.21.2-harmony-preview.5`）起 `PanoramaMasonryState.Saver` 按 key 存，列表加载完整后再恢复。书架全景、浏览全景都改了。没有真机手势测试 |
| 2000 项书架高速松开后惯性滑动一卡一卡 | 封面形状表 `mutableStateMapOf` 整表订阅，任一封面加载完就整屏重组、整表重测；布局缓存命中时每帧仍对全部条目 `heightOf` 并新建 key 列表；瀑布流滚动条 `LaunchedEffect(scrollOffset)` 每帧重启。0025 加 `PanoramaMasonryContentEpoch`，内容不变就跳过逐项计算（2000 项、120 帧：每帧 0.323 ms → 0.0082 ms，分配 266,776 B → 56 B）。0026 改为按版本通知，跨 0.75 比例档等所有网格静止 300 ms 后一次提交，写快照放回主线程。0029 把瀑布流滚动条改成单个 `LaunchedEffect` + `snapshotFlow`。可装的是 `v0.21.2-harmony-preview.5`。上游列表 / 网格滚动条的 `LaunchedEffect(firstVisibleItemScrollOffset)` 故意没改：改成 `snapshotFlow` 会落后一帧 |
| 按住滚动条快速下翻时拇指变透明，松手方向变成上翻 | 滚动条只在拇指 alpha>0 时挂拖动手势。按住不动、还没超过 touch slop 时不算滚动，拇指淡出，手势落到内容上。0027（preview.5）起 `startDragImmediately`，按住期间 `holdOpaqueWhileThumbGrabbed`、不摘手势，触摸区 32 dp。列表、网格、瀑布流三根都改了 |
| 全景「自动」在折叠屏只有两列，竖封面过大、横封面过小 | preview.4 及之前自动最小列宽 168 dp，360 dp 宽只有 2 列。0023 起横封面在 ≥3 列时跨两列（`PanoramaSpan.TwoLanesWhenRoomy`）。0028 起 `PanoramaColumns.Tiered`：网格宽 < 600 dp 最小 112 dp，≥ 600 dp 用 140 dp（常量在 `LibraryComfortableGrid.kt`）。360 / 420 / 459 dp → 3 列，664 / 672 dp → 4 列，800 dp → 5 列，933 / 939 dp → 6 列。比较的是网格自身宽度，分屏同样适用。Pura X Max 折叠竖屏约 459 dp → 3 列，展开横屏约 939 dp → 6 列。横封面多时右列空、以及按主导形状定列，见下两行 |
| 横封面多时右列空 | 折叠 459 dp 按 `Tiered` 分 3 列，横封面 `TwoLanesWhenRoomy` 跨两列，等高时取最左，横封面占多数时第 3 列永远空。Mihon 竖封面多所以平时看不出来。0030 / 0031（`v0.21.2-harmony-preview.6`）改为 `Shaped` + 形状模式：折叠竖 + 横书架为 2 列宽封面。形状未学够时先按 Tiered，判定后最多跳一次，锚点保住位置。40–60% 横的混合书架仍按 Tall 处理（跨列），偶尔会有空位。横主导书架里少数竖封面会很高（展开横约 382 dp） |
| 到底往回滑没惯性 | 0027 的热区 32 dp，比画出的拇指（12 dp）向内容侧多约 20 dp 透明区，且按下即抓。到底时拇指停在右下角，右手往回滑的起点被当成拖滚动条，列表按比例跳、松手没有惯性。中间滑偶尔撞上。用户说没动滑块，碰到的是透明的那一截。0032 起热区改为 `ThumbThickness + endInset`。测试：2000 项、40 ms 上滑，修前距右缘 20 dp 起滑 0 px（4 帧），修后 4462 px / 134 帧；滚到底再在拇指高度距右缘 20 dp 向下甩，修前 0 px，修后 247.72 px（中央基线的 100%）。一次 epoch 变化、一次换列表、一次高度变化、`pendingRestore`、外层 HorizontalPager / 下拉刷新都不会让惯性完全停下（各保留 96% 左右或照常衰减）。热区变窄后能否稳稳按住拖，要真机确认。preview.6「到底往回滑没惯性」可能也有下一行的浮点剩余（热区确实也会抓），把握不足。若收回热区之后、不在底部时仍没惯性，见下两行 |
| 书架中间滑完没有惯性 | preview.7 的日志否定了「触摸送慢了、速度被算成 0」。往下翻（finger up）的 fling 全部正常；一次往回甩之后连续 5 次往回甩都是 `fling start v=0`，同时 `trackerV` 有 6310–13529、`gapLastMove` 7–12 ms，不是触摸投递卡顿。其中几次甩之前已经没有在跑的 fling，是持续状态。出事时 offset 在 76194–129371。0033 的轨迹还在「转储崩溃日志」末尾，最多 400 条，只记全景网格。根因与修法见下一行。0034（`v0.21.2-harmony-preview.8`）起没碰到两端时返回精确 delta。若仍复现，立刻转储，最近 400 条会覆盖 |
| 自写 ScrollableState 必须精确返回 delta，否则 pullToRefresh 会吃回甩速度 | `PanoramaMasonryState` 把 `next - current` 当已消费量。offset 是 Float，超过 65536 px 精度只有 1/128 px，差不等于 delta，每帧剩下千分之几像素。外层 Material 3 `pullToRefresh`（`PullRefresh.kt`，material3 1.5.0-beta01）在 `onPostScroll` 里把剩余当下拉，`distancePulled` 非 0；`onPreFling → onRelease` 在 `distancePulled != 0` 且速度往下拉方向时吃掉全部速度，再清 0，下一次往回拖又积上。往下翻的剩余被 `coerceAtLeast(0)` 截掉，所以只坏往回。0034 没碰到两端时返回精确 delta，碰到两端才返回 `next - current`（Compose 自带的 Lazy 列表同样）。新测试 `return flicks under pull to refresh keep their velocity far down the list`：offset 70000，先往下翻 3 次再往回甩 4 次，修前起速 `[5120, 5120, 5120, 0, 0, 0, 0]`，修后往回甩 -5120。两个 App 里只有全景网格是自写的 ScrollableState。以后新写的滚动容器同样要遵守 |
| 发版等待脚本把一次 API 报错当成 dry_run 已完成 | preview.7 的正式 run 38553912820 在 dry_run 38553801784 结束前就触发了。正式 run 在同一并发组里排队，等 dry_run 成功后才执行，结果无影响。等待循环要把取不到 `conclusion` 当作「未完成」。preview.8 的正式 run 38559877474 是在 dry_run 38558925925 成功之后才触发的，等待脚本已修好 |
| 滚动条又很难按到（preview.8 及之前） | 0032 把热区收回为画出来的拇指宽（12 dp + 边距），不再误抓往回甩，但手指很难按中。0035（`preview.9`）起热区恢复 32 dp + 边距，分两段：按在画出来的拇指上立即抓；拇指旁边那 20 dp 与内容共享触摸（`sharePointerInputWithSiblings() = true`，否则重叠的兄弟节点命中测试到第一个就停，内容收不到事件），只有手指按住、不超过 touch slop 达 120 ms，且内容没在滚动时才抓。快甩会更早越过 slop，照常滚内容带惯性；惯性中按下只是停住内容，不会抓。已知副作用：在拇指旁边一动不动按 500 ms 仍可能触发条目长按菜单。与 Anikku 0043 同源 |
| 觉得上下滑 / 惯性时卡，有时又很顺 | 0036（`preview.10`）起：设置 → 高级 →「滚动性能记录（调试）」，默认关。打开后左下角出现半透明「记录」按钮，感觉卡的时候立刻点，分享出来的 `<app>_scroll_perf_<时间>.txt` 发来。文件只有数字：FrameMetrics 各阶段耗时、Choreographer 帧间隔、每帧全景测量次数 / 耗时 / 新组合格子数、每 500 ms 的 GC / CPU / 刷新率 / 温控 / 省电、每秒卓易通图形层噪音行数（只计数）和全景滑动轨迹；不含标题、URL、扩展列表、logcat 原文。分析：归档仓 `tools/scroll-perf-analyze/analyze.py <文件>`。卡顿判据：有 DEADLINE 时 TOTAL > DEADLINE，否则 > 1.5 个 vsync。FrameMetrics 3 秒内没有回调时文件里写「FrameMetrics 未提供」，只看 Choreographer 间隔。开着时每帧一次回调、每个 vsync 唤醒主线程，用完关掉。与 Anikku 0044 同源。0037（`preview.11`）起还会写下被丢掉的报告数、各阶段 p50/p90、封面加载，长按「记录」可以改封面淡入 / 硬件位图 / 预取再各甩一段；当时导出格式 `harmony-scroll-perf` 2，三个对照项只在这次打开 App 期间有效，重启回到淡入开、硬件位图开、预取只读文件头。0041（`preview.12`）起格式改为 `harmony-scroll-perf` 3：每 4 次采样（约 2 秒）才读一次每线程 CPU，采样线程 `HarmonyPerfSmpl`，`cpu_perf` / `cpu_smpl` 分开，segment 行带 measures / measure_ms / composed，间隔超过 1 秒记 `idle_holes` 不算 missed。preview.11 的采样大约每 530 ms 花 25–50 ms（约一颗核的 7%）。浏览页的下一份记录见「浏览页格子先宽后缩」那一行，不用再切三个开关 |
| 浏览页全景网格越甩越卡，书架还顺；格子先占一大块横的再缩 | 2026-10-14 约 14:00 UTC 的 `mihon_scroll_perf_20261014-220359`（华为 HOP-AL10，卓易通 Android 16，90 Hz）里，动画仍约 90 Hz，浏览甩动的已报告帧从 98–99% 掉到 53–62%，书架仍 95–100%；已报告帧都没超时（2560 帧甩动 0 次 jank）；整表重排在 46.774 秒后就没有了。preview.11（0037–0040）加上丢帧计数和三个开关。约 16:52 UTC 的 `mihon_scroll_perf_20261015-005028`、`mihon_scroll_perf_20261015-005436`（窗口 664×939 dp，展开竖屏）：drops 全是 0，报帧被丢排除；浏览甩动中位漏 14% 的 vsync，书架 0%；三个开关看不出差别。未知封面用 9/16 宽占位、跨两列；约 59 个格子先是横块，每次停下后再过约 310 ms 翻成竖的（内容高度 20 项 14098→4092、59 项 31008→16957，视口跳 394–1628 px）。0038 / 0039 把这件事加重了。0042 / 0045（`preview.12`）起未知封面默认竖的 3/2 单列，同一档不重排，屏幕上的格子这次留在原槽，显示前读封面尺寸。漏掉的 14% 在这之后还在不在，待确认。请装 preview.12，按归档仓 README §3 第 44 项看；可选再录一份（书架 10 秒，再进一个没看过的源甩 20 秒），不用切开关。 |
| 展开横屏浏览一排太多（7 个） | 自动（每行数目 0）是 `GridCells.Adaptive(128 dp)`，939 dp 横屏 → 7 列；全景此前约 6 列。竖着 3 个用户觉得合适。已有绕过：书架显示表「每行数目」按方向各记一个数，浏览页也认。0043（`preview.12`）起自动最小格宽 <600 dp 为 112、<840 为 140、≥840 为 176。书架和浏览、书形网格和全景都改。459 dp → 3，664 → 4，939 → 5。手动 1–10 不变。`Shaped` 列数被这一档封顶。展开横屏应看到 5 列。 |
| `repo` 分支 `releases.json` 第一条不是最新版 | GitHub「列出 Releases」接口不按创建时间排序（2026-10-14 mihon-harmony 的 preview.10 排在 preview.9 等 6 个旧版之后）。三个 App 的更新器都按版本号取最大，不受影响；但只取第一页 30 条时，新版可能被挤出去。`write-release-index.sh` 起翻完所有页、按 `created_at` 倒序取 30 条（三个流水线同一改动）。raw CDN 约 5 分钟缓存，要看即时内容用 `gh api "repos/<repo>/contents/releases.json?ref=repo"` |
| 手机提示版本过老 / 降级不给装 | 更新器按版本号取最大。官方 2026-10-13 04:27 UTC 出了 v0.21.2，定时 run 38392710194 自动发了 `v0.21.2-harmony-preview.1`（versionCode 3801）；随后在 0.21.1 上发的 `v0.21.1-harmony-preview.5`（3705）号更小，手机拒装。preview.5 保留未删，更新器不会把它推给已在 0.21.2 的用户。补救是在最新上游上重发：`v0.21.2-harmony-preview.2`（3802，正式 run 38427442080）。workflow「Resolve release version」（提交 `fd1835633`）：非 dry_run 且目标 tag 还不存在时，按「上游版本.N」`sort -V`，比已发布最高的旧就 `exit 1` 报「installs would be a downgrade」。已存在的 tag 仍 skip，定时 run 不会因此变红。发版前先看 Releases 上最新的上游底座。本地用真实 tag 列表测过：0.21.1 的 preview.6 拒绝，0.21.2 的 preview.3、0.21.3 的 preview.1、0.21.10 的 preview.1 放行。CI 上没实际触发过拒绝路径 |

## 8. 不要做的事

- 不要把 token、密钥或密码提交进仓库（这是公开仓库）。
- 不要改 Release tag 格式和资产命名规则（更新器依赖）。
- 不要再往仓库里放 Mihon 源码快照；需要对照源码时在本地或 `$RUNNER_TEMP` 里 clone 官方仓库。
- 不要上传名字里含 `-arm64-v8a` / `-universal` 的非 APK 资产。

## 9. 时间线

- 2026-09-26 fork `zsyou/mihon-harmony`；新增 `harmony_preview.yml`；生成签名密钥并写入 Secrets；发布 preview.1。
- 同日 加入更新器补丁并开启 `-Penable-updater`；发布 preview.2。加入每日定时；禁用作者的其它 workflow。
- 同日 新增 `downloader.py`（CBZ 临时目录移入私有缓存、残留容错）；发布 preview.3。
- 2026-10-03 改为补丁流水线：删除源码快照，旧机制折算为 `patches/0001–0003`，新增 `scripts/prepare-source.sh`、
  `check_patches.yml`、`dry_run` 输入。
- 2026-10-05 签名密钥、密码与恢复说明上传到私有仓库 `Xun2202/mihon-harmony-keystore`；同日所有签名密钥
  统一迁入私有仓库 `Xun2202/keystores`（本项目在 `mihon-harmony/` 目录），旧仓库归档；用迁入后的备份重写
  四个 Secrets 并以 `dry_run` 构建复核签名证书一致（§6）。
- 2026-10-06 用户上报两次闪退（dataSync 前台服务超时、`database is locked`）。前者是平台限制（§7），后者新增补丁 0004
  回移上游 `38e93086c8`（busy_timeout 3000 + 显式 WAL + 1 写 4 读连接池）；`dry_run` 验证后发布 preview.4。
- 同日 用户反馈切后台后下载不走，并推测前者闪退是后台卡住把 6 小时额度耗光所致（成立）。新增补丁 0005 后台保活
  （静音 `AudioTrack` + 唤醒锁，下载服务改 `mediaPlayback`，设置开关）；`dry_run` 验证（versionCode 2905、manifest
  `foregroundServiceType=0x3`）后发布 preview.5。
- 同日 用户要求三个鸿蒙版应用的下载通知统一成 Animeko 的样式（速度 + 进度）。新增补丁 0006（`DownloadSpeedMeter`、
  通知重写、1 Hz 刷新）；`dry_run` 验证（versionCode 2906、新字符串与类都在产物里）后发布 preview.6。
- 同日（晚） 用户问三个 App 更新完的 APK 会不会一直占存储。Mihon / Anikku 此前都不删（Animeko 的 Android 端也不删）。
  新增补丁 0007（启动时删已安装的 `update.apk`，与 anikku-harmony 0011 同一段代码）；`dry_run` 验证后发布 preview.7。
- 同日（深夜） Anikku 用户撞上「检查更新」HTTP 403（匿名 GitHub 接口每 IP 每小时 60 次配额）。三个 App 的更新检查都直接打 `api.github.com`，
  按跨 App 规则统一改：流水线新增 `write-release-index.sh` / `release_index.yml` 把 Releases 接口返回镜像到 `repo` 分支，
  新增补丁 0008 让 App 先读镜像再退回接口；`dry_run` 验证后发布 preview.8（versionCode 2908）。
- 2026-10-11 Anikku 用户反馈「下载 100% 后变 !」，根因是卓易通 SAF 不支持 `renameDocument`、0001 的回退整份复制且失败无提示（anikku-harmony 0016）。
  Mihon 是同一份 `renameToOrCopy`（章节目录改名 = 每页再抄一遍），用户要求「mihon 一块改」。本机冷缓存构建先撞上 JitPack 的 FlexibleAdapter 404
  （CI 一直靠旧缓存）→ 补丁 0009 回迁上游的 Maven Central 坐标，`prepare-source.sh` 加「能反向套用即跳过」；补丁 0010 移植 0016。
  本机 `:core:common:testDebugUnitTest`（8 个用例）与 `:app:assemblePreview` 通过，10 张补丁在干净 v0.20.4 上套用一致；`check_patches` run 38140034698 绿 →
  正式发版 run 38140180515 → `v0.20.4-harmony-preview.9`（versionCode 2909，versionName `0.20.4-harmony.9-7883`，签名 `4bd90284…ea8a`，`repo` 分支 `bb04007`）。
  没跑 `dry_run`（本地整包编译代替）；模拟器（TCG，无 KVM）上 Mihon 走到了 SAF 文件夹 + 下载一章，但界面级的「出错：…」截图没来得及截，用户要求改为真机验证。
- 2026-10-12 用户上报「有个资源点了下载后按钮卡了一下但没开始下载」并附 crash log。日志 701 行只覆盖 5 分钟、690 行是卓易通图形层噪音，Mihon 自己只有 3 行 `PagerPageHolder: JobCancellationException`（正常），
  没有任何 `Downloader` 记录。从代码定位到 `queueChapters()` 对磁盘已有目录的静默过滤（见 §5.1 补丁 0011），用户要求「错误噪音」和下载问题一起修。
  新增补丁 0011 / 0012，本机 `:app:compilePreviewKotlin` 通过，12 张补丁在干净 v0.20.4 上套用后与开发树一致；同一时刻 Mihon 官方发布了 **v0.21.0**（2026-10-11 20:51 UTC，273 个提交），
  `check_patches` 对「最新稳定版」的试套从这次 push 起变红（0001 起就套不上，只有 0012 能套），每日定时构建也会因此失败直到补丁 rebase 到 v0.21.0；preview.10 仍手动指定 `upstream_tag=v0.20.4`。
  `dry_run` run 38205970728 绿 → 正式 run 38206617187 → `v0.20.4-harmony-preview.10`（05:12 UTC，versionCode 2910，versionName `0.20.4-harmony.10-7885`，签名 `4bd90284…ea8a`，
  arm64 26,428,273 B，SHA-256 `8aaf3187…83fe`，`repo` 分支 `02e4861`）。发出后自查：点「!」重试失败章节会被 0011 算成「已在队列中」而弹提示 → 补丁 0013 →
  `dry_run` run 38207395009 绿 → 正式 run 38208441462 → `v0.20.4-harmony-preview.11`（05:38 UTC，versionCode 2911，versionName `0.20.4-harmony.11-7886`，
  arm64 26,428,273 B，SHA-256 `5f73702a…52a5`，签名一致，DEX 含 `HarmonyLogBuffer` / `already on disk as` / `Removing incomplete leftover`，`resources.arsc` 含三种语言的 `harmony_download_skipped*`，`repo` 分支 `0869f50`）。
- 同日（上午） 用户点头「跟」官方 v0.21.0。在 `/tmp/mihon-021`（worktree，`79fc3a0` = v0.21.0）上逐张 `git am -3`：0012 直接套上；0004 / 0009 上游已含，删除；
  0001 / 0003 / 0010 / 0011 / 0013 只改 `Downloader.kt` 的插入点（上游 `queueChapters` 改成 suspend + Boolean，我们改为返回 `QueueResult`，`DownloadManager.downloadChapters` 负责 `startDownloads()`；
  `MangaViewModel.startDownload` 现在在 `appScope` 里 join 入队，Snackbar 改到 `viewModelScope` 里弹）；0002 / 0008 更新器按 Metro 构造注入 + `isNightlyBuildType` 重写；
  0005 保活挂到 `DownloadWorker` / `LibraryUpdateWorker`（字段注入 `graph.inject(this)` 之后）；0006 保留上游 `DownloadNotifier` 自带的 500 ms `@Synchronized` 限流、只加速度 + 进度；
  0007 因上游删了 `AppUpdateDownloadJob` 改成新文件 `AppUpdateApkCleaner`（`NewUpdateScreenModel` 共用其 `updateApk()`）。
  本机验证：`:app:compileNightlyKotlin`、`spotlessCheck`（两处 ktlint 超长行各 fixup 进 0003 / 0010）、`:core:common:testDebugUnitTest` + `:domain:test` 共 104 个用例、`:app:assembleNightly -Penable-updater` 全过；
  干净 v0.21.0 树套 11 张补丁后与开发树只差版本号行。本机 Gradle 9.8.1 + `isolated-projects` 下带 `--max-workers=2` 两次卡死在并行配置阶段（`TaskPathProjectEvaluator.scheduleProjectsJustInTime` 空等），去掉该参数即正常——见 §7。
  推 `main` `9bcbd23f2` → `check_patches` run 38218165595 对最新稳定版（v0.21.0）转绿 → `dry_run` run 38218180863 绿（artifact 解析：`app.mihon.debug`、versionCode 3601、versionName `0.21.0-harmony.1-8157`、签名 `4bd90284…ea8a`、
  manifest 前台服务类型 `0x3` + `0x800`，DEX 含 `HarmonyLogBuffer` / `DownloadSpeedMeter` / `BackgroundKeepAlive` / `renameToOrCopy` / `/repo/releases.json` / `update.apk`，`resources.arsc` 含「未加入下载队列」「正在下载 %1$d 个章节」「后台保持运行」）
  → 正式 run 38219338765 → **`v0.21.0-harmony-preview.1`**（07:48 UTC，target `9bcbd23f2`，非 draft / prerelease；arm64 26,889,289 B，SHA-256 `94c147b4…4344`，universal 67,198,288 B，SHA-256 `88bae6cd…027b`；
  重新下载的 Release 资产包名 / versionCode / 签名复核一致；`repo` 分支 `094ef55`，`releases.json` 第一项即 preview.1，共 12 条）。
- 2026-10-12（晚） 用户：「mihon 能不能也加上全景的选项」+ 要求改用「主代理解析意图、Grok 子代理执行、主代理复核」的流程（`/workspace/.cursor/rules/orchestration.mdc`，本轮首次使用）。
  补丁 0014 由子代理（grok-4.7-high-fast）在 `/tmp/mihon-021` `dev-021` 上写成一个提交 `cdefaae`（19 个文件，+581 / −40，含 i18n 三语）；主代理复核作者 / diff（与 anikku-harmony 0015 + 0020 同源，`// Harmony` 标注完整）并独立重跑 `flock /tmp/gradle.lock ./gradlew :app:compileNightlyKotlin spotlessCheck :domain:test`（不带 `--max-workers`）通过。
  12 张补丁在干净 v0.21.0 上套用后与开发树只差版本号行。推 `main` `f4d55a24f` → `check_patches` run 38270707846 绿 → `dry_run` run 38270706712 绿 → 正式 run 38271885997 → **`v0.21.0-harmony-preview.2`**（15:47 UTC，target `f4d55a24f`，非 draft / prerelease；
  `app.mihon.debug`，versionCode 3602，versionName `0.21.0-harmony.2-8158`，签名 `4bd90284…ea8a`，arm64 26,922,641 B，SHA-256 `0ae2b296…37cc`，universal 67,231,640 B；DEX 含 `ComfortableGridPanorama` / `COMFORTABLE_GRID_PANORAMA` / `VerticalStaggeredGridFastScroller` / `LazyLibraryStaggeredGrid` / `rememberCoverRatio` / `getColumnCount`，
  `resources.arsc` 含「Panorama comfortable grid」「全景松散网格」「全景鬆散格狀」；`repo` 分支 `df4609e`，`releases.json` 第一项即 preview.2，共 14 条）。同轮 Anikku 浏览页 / 相关作品页全景网格为 anikku-harmony 0021（`v0.2.0-harmony-preview.12`）。
- 2026-10-12（深夜） 用户三件事：「能不能加个全景紧凑网络」「上下滑动全景网格时右侧竖列进度条好像会抽搐」「mihon 好像没正常拉到更新，看到最近的版本 12 日下午 8.00 的」。
  第三件的根因：官方 v0.21.1 于 10-12 发布，定时任务 run 38246143227（`schedule`）自动发了 `v0.21.1-harmony-preview.1`（3701），但更新器 `latest()` 取本频道列表第一项，而镜像 `releases.json` 把 `v0.21.0-harmony-preview.2` 排在前面（GitHub `/releases` 顺序不保证按版本）→ 补丁 0017。
  0015 / 0016 由子代理（grok-4.7-high-fast）在 `/tmp/mihon-021` `dev-021` 写成；主代理复核：0016 的「满行条目」判断从 `@Suppress("INVISIBLE_REFERENCE")` 强转内部 `LazyStaggeredGridMeasuredItem.span` 改为宽度启发式，并按 Compose 源码（`LazyStaggeredGridMeasure.kt`：`beforeContentPadding` 只在 `place()` 时加进 `contentOffset`）把 `scrollOffset` 里多加的顶部 padding 去掉，估算段与 Anikku 0023 `diff` 一致；0017 主代理自己写。`flock /tmp/gradle.lock ./gradlew :app:compileNightlyKotlin spotlessCheck :domain:test` 通过。
  17 张补丁在干净 v0.21.1 上套用后与开发树只差上游 0.21.0 → 0.21.1 的改动和版本号行。推 `main` `93c8cbd63`（+ `940acfa51` 改 0016 提交说明）→ `dry_run` run 38280545014（14 张）/ 38283415443（17 张）绿 → 正式 run 38284349214 → **`v0.21.1-harmony-preview.2`**（17:33 UTC，target `940acfa51`，非 draft / prerelease；
  `app.mihon.debug`，versionCode 3702，versionName `0.21.1-harmony.2-8176`，签名 `4bd90284…ea8a`，arm64 26,940,089 B，SHA-256 `85156a26…`，universal 67,249,088 B；DEX 含 `CompactGridPanorama` / `COMPACT_GRID_PANORAMA` / `StaggeredGridMeasurements`，`-harmony(?:-preview)?` 正则出现 2 次（domain + data），`resources.arsc` 含「Panorama compact grid」「全景紧凑网格」「全景密集格狀」；`repo` 分支 `releases.json` 第一项即 preview.2，共 15 条）。同轮 Anikku 0022 / 0023 / 0024 → `v0.2.0-harmony-preview.13`。
- 2026-10-13 用户：「滚动条还是会有些抽搐，我有时候也发现上下滑动的时候，各个资源块的排版也会出现轻微抽搐」「全景下，滑动时也有比较明显的掉帧的感觉」。根因见 §5.1 补丁 0018（格子先按默认横版排、解码完改竖版，瀑布流整列重测；横竖两个 Compose 调用点拆掉重建图片；滚动条残余抽搐是同一件事，0016 没动）。
  子代理（grok-4.7-high-fast）在开发树 `/tmp/mihon-0211-clean` `dev-0211`（v0.21.1 + 17 张）写成提交 `999bfa3`；主代理定根因与方案并复核。`:app:compileNightlyKotlin spotlessCheck :domain:test` 通过。导出 `patches/0018-library-panorama-stable-cell-shapes.patch`（`PanoramaCoverShapes.kt` 与 Anikku 0025 逐字节相同）。干净 v0.21.1 树 `/tmp/mihon-verify18` 套 18 张成功（versionCode 3703），4 个关键文件 `cmp` 一致。
  模拟器（本地 `assembleNightly` 的 x86_64 包，AVD harmony34，TCG 软件加速）：本地源 400 个条目（每 3 个 1 竖 2 横，合成 PNG），浏览页切「全景紧凑网格」后横竖格子形状全部正确；滑动后 `files/harmony_panorama_cover_shapes.txt` 落盘（18 行，竖 `1.500` / 横 `0.563`）；`am force-stop` 重启后再进，排版一致。掉帧测不了（软件加速），要用户真机确认。
  推 `main` `fa0dc1020` → `dry_run` run 38369348892 绿 → 正式 run 38370403634 → **`v0.21.1-harmony-preview.3`**（08:41 UTC，target `fa0dc1020`，非 draft / prerelease；
  `app.mihon.debug`，versionCode 3703，versionName `0.21.1-harmony.3-8177`，签名 `4bd90284…ea8a`（与 preview.2 相同），arm64 26,940,089 B，SHA-256 `8b85d3f0…`，universal 67,249,088 B。**体积与 preview.2 逐字节相同**：APK 有对齐填充，连续几版大小都一样，分辨版本看 SHA-256 / versionCode，不看体积。DEX 含 `PanoramaCoverShapes`（`classes.dex` 1 处 + `classes2.dex` 8 处）；`repo` 分支 `releases.json` 第一项即 preview.3，共 16 条）。同轮 Anikku 0025 → `v0.2.0-harmony-preview.14`。Animeko 不适用。
- 2026-10-13 用户先说 Anikku 全景紧凑仍卡（见 anikku-harmony 0026），接着「现在看 mihon 也会抖，是不是无解了？」。根因见 §5.1 补丁 0019：0018 的静止判断在 `scrollToItem` 的间隙当成已经停下；浏览页要等格子上屏才学形状。
  开发树 `/tmp/mihon-0211-clean` `dev-0211` 提交 `6606b27`。`:app:compileNightlyKotlin :app:spotlessCheck` 通过。导出 `patches/0019-library-panorama-settle-debounce-browse-prefetch.patch`（`PanoramaCoverShapes.kt` 与 Anikku 0027 逐字节相同）。干净 v0.21.1 树 `/tmp/mihon-verify19` 套 19 张成功（versionCode 3704），关键文件 `cmp` 与开发树一致。本轮没上模拟器（共享文件与 Anikku 已测的那份相同）。
  推 `main` `6d70f6e8d` → `check_patches` run 38381657802 绿 → `dry_run` run 38381668615。计划发 **`v0.21.1-harmony-preview.4`**（versionCode 3704）。已发布并核对：正式 run 38382851640（10:28 UTC，target `6d70f6e8d`），`app.mihon.debug` versionCode 3704、versionName `0.21.1-harmony.4-8178`，签名 `4bd90284…ea8a` 不变，arm64 26,940,089 B（体积又与上一版相同，是对齐填充）、SHA-256 `b0c03b8f…`，DEX 含 `PrefetchPanoramaCoverShapes` / `rememberPanoramaGridSettled`；`repo` 分支 `releases.json` 第一项即 preview.4（共 17 条）。同轮 Anikku 0026 / 0027 → `v0.2.0-harmony-preview.15`。Animeko 不适用。
- 2026-10-13（再稍后）用户：「好像还是会抖，比如往下滑动的时候，右侧滑动块可能会有一小段丝滑下滑，然后突然抽动一下向上移动一丝，再移动回来，大概频率是每一行抽动一下，是不是没找到根因呢？mihon，anikku都是」。根因见 §5.1 补丁 0020：0019 修的是格子形状；旧滚动条以编号最小的可见格子为锚，换格时公式偏差变，大约每行回跳。
  开发树 `/tmp/mihon-0211-clean` `dev-0211` 提交 `98ff730`。`:presentation-core:spotlessCheck :app:compileNightlyKotlin` 通过。导出 `patches/0020-presentation-staggered-scroller-stable-thumb.patch`（`private class StaggeredGridEstimate(` 到 `// Harmony <--` 与 Anikku 0028 逐字节相同）。干净 v0.21.1 树 `/tmp/mihon-verify20` 套 20 张（`prepare-source.sh … v0.21.1 5`）成功，关键文件 `cmp` 与开发树一致。拇指顺不顺模拟器（只有软件加速）测不了。
  推 `main` `3d89a0796` → `check_patches` run 38421701462 绿 → `dry_run` run 38421777350 绿 → 正式 run 38424091586 → **`v0.21.1-harmony-preview.5`**（15:47 UTC，target `3d89a0796`），`app.mihon.debug` versionCode 3705、versionName `0.21.1-harmony.5-8179`，签名 `4bd90284…ea8a` 不变，arm64 26,940,093 B、SHA-256 `d9639da6…`，DEX 含新滚动条字段；发出时 `repo` 分支 `releases.json` 第一项即 preview.5（共 19 条）。同轮 Anikku 0028 / 0029 → `v0.2.0-harmony-preview.16`。Animeko 没有这套瀑布流快速滚动条，不适用。这一版随后被 0.21.2 系取代，见下一条。
- 2026-10-13（16:09 UTC）用户：「为啥mihon没在0.21.2继续更新？现在手机提示装的0.21.2那个，0.21.1显示版本过老不给装了」。上游 Mihon 当天 04:27 UTC 发了 v0.21.2，定时 run 38392710194（11:47 UTC，target `f32a21972`，含 0001–0019）已自动发 **`v0.21.2-harmony-preview.1`**（versionCode 3801），用户手机升到了它。15:47 在 0.21.1 上发的 preview.5（3705）号更小，被当成降级。补救：同一套 20 张补丁在干净 v0.21.2 树 `/tmp/mihon-verify212` 套用成功（`prepare-source.sh … v0.21.2 2`，versionCode 3802），跳过单独 dry_run（preview.1 已用前 19 张编过，0020 只改 `VerticalFastScroller.kt`，正式 run 编译失败不会发布）。正式 run 38427442080 → **`v0.21.2-harmony-preview.2`**（16:09 UTC，target `3d89a0796`），versionCode 3802、versionName `0.21.2-harmony.2-8191`，签名 `4bd90284…ea8a` 不变，arm64 26,956,473 B、SHA-256 `1a9cd9d5…`，DEX 含新滚动条字段。`releases.json` 前三项为 preview.2、preview.1、`v0.21.1-harmony-preview.5`（共 20 条）。preview.5 保留未删。
  防降级：`harmony_preview.yml`「Resolve release version」在非 dry_run 且目标 tag 还不存在时，按「上游版本.N」`sort -V`，比已发布最高的旧就 `exit 1`（「installs would be a downgrade」）。已存在的 tag 仍 skip。本地用真实 tag 列表测过（0.21.1 preview.6 拒绝；0.21.2 preview.3、0.21.3 preview.1、0.21.10 preview.1 放行）。CI 上没实际触发过拒绝路径。提交 `fd1835633`（已推 main）。这是发版时没先看最新上游底座的疏漏。
- 2026-10-13（发版）用户两件：① 全景网格末尾一项总进最短列，右边只短一丝也放右边，左边空一块；② 折叠屏展开从两列变四列，最后几项和前面空一格，滑一下才重排。根因见 §5.1 补丁 0021：Compose `LazyVerticalStaggeredGrid` 零容差最短列，列数变化 `laneInfo.reset()` 把可见项当新起点。做法：自建 LazyLayout，放进底边 ≤ 最短列 + 本项高×0.5 的最左列；列数 / 宽度变化同一次测量里重算并用视口顶部项 key 钉住；快速滚动条用真实内容高度，0020 的 `StaggeredGridEstimate` 删除。
  开发树 `/tmp/mihon-verify212` `dev-0021` 提交 `08bd109`（底座 v0.21.2 + 0001–0020）。`:presentation-core:spotlessCheck` `:app:spotlessCheck` 通过，`:presentation-core:testDebugUnitTest` 16/16，`:app:compileNightlyKotlin` 通过。导出 `patches/0021-presentation-panorama-masonry-reading-order.patch`（`PanoramaMasonry.kt` / `PanoramaMasonryLayout.kt` / `PanoramaMasonryLayoutTest.kt` 与 Anikku 0030 逐字节相同；`PanoramaCoverShapes.kt` 起只差阈值常量名 `RATIO_SWITCH_TO_PANORAMA` / `RatioSwitchToPanorama`）。干净 v0.21.2 树套 21 张成功（versionCode 3803），12 个改动文件 `cmp` 一致。未上模拟器。
  推 `main` `e5c6c734e` → `check_patches` run 38453485932 绿 → `dry_run` run 38453484931 绿 → 正式 run 38454541710 → **`v0.21.2-harmony-preview.3`**（target `e5c6c734e`），`app.mihon.debug` versionCode 3803、versionName `0.21.2-harmony.3-8192`，签名 `4bd90284…ea8a` 不变，arm64 26,940,089 B（SHA-256 前缀 `58ea2694f782`），universal 67,249,088 B，DEX 含 `PanoramaMasonryLayout`；`repo` 分支 `releases.json` 第一条即此版（共 21 条）。同轮 Anikku 0030 → `v0.2.0-harmony-preview.17`。Animeko 没有这套网格，不适用。行为差异：Mihon 浏览页仍无快速滚动条；Mihon 书架拇指停留从 2 秒变为系统默认约 300 ms。
- 2026-10-14 用户：「mihon每次更新界面，点一第一下下载会失败，后面再点就可以下了」。根因见 §5.1 补丁 0022：更新页对 GitHub 发布资产（302 → `release-assets.githubusercontent.com`）只用共用客户端发一次（读超时 30 秒、整次 2 分钟）；大陆第一次连 CDN 常在连上后卡住或被重置，OkHttp 不在同一次调用里重试，异常就删 `update.apk`，按钮变「重试」。置信度约七成，海外 VM 未复现（JVM 复刻 OkHttp 5.5 拦截器链连下两次成功，991 ms / 215 ms）。排除 ViewModel 取消、清理器竞态、302 包进度体、进度回调除零、DoH（默认关）。调研子代理 bc-eab8129c，实现子代理 bc-d54ee94b。
  做法：新文件 `AppUpdateApkDownloader.kt`。专用客户端读 60 秒 / 整次 10 分钟（全局 NetworkHelper 不变）；最多 4 次，间隔 2/4/8 秒；IOException 与 5xx 重试，416 删文件从 0 重来，其它 4xx 直接失败；206 追加、200 重写；中途不删文件，最终失败才删；能读出 versionCode 的完整旧包删掉重下，半截续传。失败红字：下载超时 / 网络中断 / 服务器返回 HTTP N / 存储写入失败。`AppUpdateApkCleaner.updateApk` 在 `externalCacheDir` 为 null 时回落 `cacheDir`。重做时保住 `newCachelessCallWithProgress(request, listener, existingSize)` 与 `ProgressResponseBody` 的 existingSize 语义。
  开发树 `/tmp/mihon-verify212` `dev-0022` 提交 `e1a029d`（底座 v0.21.2 + 0001–0021）。`:app:spotlessCheck :app:compileNightlyKotlin :app:testDebugUnitTest --tests '*AppUpdateApkDownloaderTest*'` 退出 0，3/3、skipped 0（JDK HttpServer：半截断开后续传、416 从头、404 不重试）。导出 `patches/0022-updater-retry-and-resume-the-update-download.patch`。干净 v0.21.2 以 N=4 套全部 20 张（0001–0022，0004 / 0009 早已删除） → versionCode 3804，与开发树只差版本号。
  推 `main` `779cccafc` → `check_patches` run 38512243044 绿 → `dry_run` run 38512260459 绿 → 正式 run 38513011212 → **`v0.21.2-harmony-preview.4`**（非 draft、非 prerelease，target `779cccafc`），`app.mihon.debug` versionCode 3804、versionName `0.21.2-harmony.4-8193`，签名 `4bd90284…ea8a` 不变，arm64 26,942,369 B（SHA-256 前缀 `fbcf9c960068`），universal 67,251,368 B，DEX 含 `Update download attempt`、`update.apk`，资源含 `harmony_update_download_timeout`；`repo` 分支 `releases.json` 22 条，第一条即此版。Anikku 不适用（上游 `downloadFileWithResume` 已在 worker 内重试）。Animeko 待确认（每个地址只下一次，失败后自动换 universal；大陆网络点更新看是否先失败后自动成功）。从旧版升到 preview.4 的这一次仍是旧代码在下载，第一下可能还会失败，再点即可。
- 2026-10-14（07:39 UTC）用户四件：① 书架点进资源再退出回到最顶；② 2000 项书架高速松开后惯性滑动一卡一卡（Anikku 同样）；③ 按住滑动条快速下翻，滑动条变透明，被识别成按着内容下滑，变成上翻；④ 自动列在折叠情况下只有两列，横封面偏小。根因见 §5.1 补丁 0023–0029，与 anikku-harmony 0031–0037 一一对应、同源。
  子代理（grok-4.7-high-fast）实现。主代理复跑 `:presentation-core:spotlessCheck :app:spotlessCheck :presentation-core:testDebugUnitTest :app:testDebugUnitTest :app:compileNightlyKotlin --rerun-tasks` 通过（presentation-core 35 个用例，0 失败，2 个门控跳过；app 28 个，0 失败）。干净树 `/tmp/mihon-verify213`（v0.21.2，N=5）套用成功，12 个改动文件与开发树 `cmp` 一致。`PanoramaMasonry.kt` / `PanoramaMasonryLayout.kt` / `PanoramaMasonryLayoutTest.kt` 与 Anikku 逐字节相同。共享测试不再依赖 `java.awt` / `com.sun.management`。没有真机 / 模拟器手势测试。上游列表 / 网格滚动条的 `LaunchedEffect(firstVisibleItemScrollOffset)` 没改。
  推 `main` `0066de0e4` → `check_patches` run 38527739609 绿 → `dry_run` run 38527787706 绿 → 正式 run 38529020510 → **`v0.21.2-harmony-preview.5`**（07:39 UTC），`app.mihon.debug` versionCode 3805、versionName `0.21.2-harmony.5-8200`，签名 `4bd90284…ea8a` 不变，arm64 26,942,369 B（SHA-256 前缀 `1f52f85fbac7`），universal 67,251,368 B，DEX 含 `PanoramaColumns$Tiered`、`holdOpaqueWhileThumbGrabbed`、`PanoramaMasonryContentEpoch`；`repo` 分支 `releases.json` 23 条，第一条即此版。series 27 张（0001–0029，0004 / 0009 已删）。同轮 Anikku 0031–0037 → `v0.2.0-harmony-preview.18`。Animeko：滚动条按住、惯性卡顿、自动列宽不适用；返回丢位置待确认。
- 2026-10-14（10:31 UTC）用户两件：横封面多时全景右列空，以及滑到底再往回甩惯性消失（「我没动滑块」）。根因见 §5.1 补丁 0030–0032，与 anikku-harmony 0038–0040 一一对应、同源。0030 `PanoramaColumns.Shaped`；0031 形状模式（`PanoramaShapeMode.kt` 在 app 层，`committedShapeVersion` 只在主线程写、measure 不读，列数变化不 bump epoch）；0032 热区收回为 `ThumbThickness + endInset`。三个共享文件与 Anikku 逐字节相同。测试依赖不进包（nightly 对库模块回退 release 变体）。
  子代理（grok-4.7-high-fast）实现。主代理复跑 `:presentation-core:spotlessCheck :app:spotlessCheck :presentation-core:testDebugUnitTest :app:testDebugUnitTest :app:compileNightlyKotlin --rerun-tasks` 通过（presentation-core 51 个用例，0 失败，2 跳过；app 35 个）。干净树 `/tmp/mihon-verify214`（v0.21.2，N=6）套用成功，18 个改动文件与开发树 `cmp` 一致。没有真机手势测试。
  推 `main` `e8220fba2` → `check_patches` run 38548385048 绿 → `dry_run` run 38548395586 绿 → 正式 run 38549485379 → **`v0.21.2-harmony-preview.6`**（10:31 UTC），`app.mihon.debug` versionCode 3806、versionName `0.21.2-harmony.6-8203`，签名 `4bd90284…ea8a` 不变，arm64 26,958,753 B（SHA-256 前缀 `e7233bbfcd39`），universal 67,267,752 B，DEX 含 `PanoramaColumns$Shaped`、`PanoramaShapeMode`、`committedShapeVersion`；manifest 无 ui-test 的 ComponentActivity；DEX 里 `robolectric` 字符串 5 处，与上一版相同。`repo` 分支 `releases.json` 24 条，第一条即此版。series 30 张（0001–0032，0004 / 0009 已删）。同轮 Anikku 0038–0040 → `v0.2.0-harmony-preview.19`。Animeko：列数按形状、滚动条热区、惯性都不适用。
- 2026-10-14（11:15 UTC）用户：「我感觉不是加宽的原因，mihon书架有时候不在底部的时候还是会滑动完没有惯性，之前应该没有的，要有办法定位吗？」（10:53 UTC）。preview.6 收回热区（0032）只解释「到底往回滑」那一下。书架中间偶发另有原因。读代码，全景网格的惯性只可能这几种原因提前结束：新的滚动请求或按下打断；某一帧没吃满位移；外层吃掉松手速度；网格被重建；松手速度本身是 0。最可疑的是最后一种：Compose 的 VelocityTracker 在「最后一次 move 到 up 的间隔 > 40 ms」时把速度算成 0。没有真机数据，不能定论，因此先发诊断版，不改滑动行为。根因与做法见 §5.1 补丁 0033，与 anikku-harmony 0041 同源。`PanoramaScrollTrace.kt` / `PanoramaMasonry.kt` 与 Anikku 逐字节相同。轨迹最多 400 条，与 `HarmonyLogBuffer`（0012）分开，附在「转储崩溃日志」末尾。只记全景网格。
  `:presentation-core:spotlessCheck :app:spotlessCheck :presentation-core:testDebugUnitTest :app:testDebugUnitTest :app:compileNightlyKotlin` 通过（presentation-core 54 个用例，0 失败，2 跳过；app 35 个）。干净树 `/tmp/mihon-verify215`（v0.21.2，N=7）套用成功，20 个改动文件与开发树 `cmp` 一致。开发树 `dev-0023` 提交 `7b0bddc`。新测试 3 个：顺序 up → fling start → fling done，dist 4462、frames 132；`scrollToOffset 1000` 之后紧跟 `fling cancelled`；4 次 move 后停 60 ms 再松手，得 `gapLastMove=60ms trackerV=0 recentV=-2215`，`fling start v=0`，惯性 0。
  推 `main` `15289c4df` → `check_patches` run 38553790858 绿 → `dry_run` run 38553801784 绿 → 正式 run 38553912820 → **`v0.21.2-harmony-preview.7`**（11:15 UTC），`app.mihon.debug` versionCode 3807、versionName `0.21.2-harmony.7-8204`，签名 `4bd90284…ea8a` 不变，arm64 26,958,753 B（SHA-256 前缀 `9f97e5d14716`；体积与 preview.6 相同，是对齐填充），universal 67,267,752 B，DEX 含 `Panorama scroll trace`、`gapLastMove=`、`fling start v=`；manifest 无 ui-test。`repo` 分支 `releases.json` 25 条，第一条即此版。series 31 张（0001–0033，0004 / 0009 已删）。正式 run 在 dry_run 结束前就触发了（等待脚本把一次 API 报错当成完成）；同一并发组里排队，等 dry_run 成功后才执行，结果无影响。同轮 Anikku 0041 → `v0.2.0-harmony-preview.20`。Animeko 没有全景瀑布流，这条日志不适用；若是触摸投递卡顿，LazyColumn 也可能受影响，等日志定性后再看。
- 2026-10-14（12:01 UTC）用户 11:37 UTC 发来 `mihon_crash_logs_318b.txt`（preview.7）：「最后一次滑动卡住，一直往下滑很流畅，最后一次往上滑的时候，卡，没惯性了」。11:39 UTC 发来 `mihon_crash_logs_ab65.txt`：「我连续上滑五次卡」。往下翻的 fling 全部正常；一次往回甩之后连续 5 次 `fling start v=0`，同时 `trackerV` 6310–13529、`gapLastMove` 7–12 ms。preview.7「>40 ms 速度归零」的猜测被否定。根因与做法见 §5.1 补丁 0034，与 anikku-harmony 0042 同源。`PanoramaMasonry.kt` 与 Anikku 逐字节相同。没碰到两端时返回精确 delta。0033 的诊断日志保留。
  `:presentation-core:spotlessCheck :app:spotlessCheck :presentation-core:testDebugUnitTest :app:testDebugUnitTest :app:compileNightlyKotlin` 通过（presentation-core 55 个用例，0 失败，2 跳过；app 35 个）。干净树 `/tmp/mihon-verify216`（v0.21.2，N=8）套用成功，20 个改动文件与开发树 `cmp` 一致。开发树 `dev-0023` 提交 `be7349e`。新测试 `return flicks under pull to refresh keep their velocity far down the list`：offset 70000，修前起速 `[5120, 5120, 5120, 0, 0, 0, 0]`，修后往回甩 -5120。
  推 `main` `00a9ff810` → `check_patches` run 38558901975 绿 → `dry_run` run 38558925925 绿 → 正式 run 38559877474 → **`v0.21.2-harmony-preview.8`**（12:01 UTC），`app.mihon.debug` versionCode 3808、versionName `0.21.2-harmony.8-8205`，签名 `4bd90284…ea8a` 不变，arm64 26,958,753 B（SHA-256 前缀 `79476a3a4758`；体积与 preview.7 相同，是对齐填充），universal 67,267,752 B；manifest 无 ui-test。`repo` 分支 `releases.json` 26 条，第一条即此版。series 32 张（0001–0034，0004 / 0009 已删）。这次 dry_run 成功后才触发正式 run，等待脚本已修好。同轮 Anikku 0042 → `v0.2.0-harmony-preview.21`。Animeko 不适用（没有自写的 ScrollableState）。
- 2026-10-14（12:51 UTC）用户：「好像mihon的惯性消失问题解决了，但是为啥滑动块又很难按到了」。精确 delta 已确认修好惯性；收回热区后只剩画出来的 12 dp 拇指可按。补丁 0035（与 anikku-harmony 0043 同源）：热区恢复 32 dp + 边距，拇指本体按下即抓，旁边 20 dp 按住 120 ms 不动才抓，快甩照常滚内容。推 `main` `143b93517` → `check_patches` run 38564906465 绿 → `dry_run` run 38564985618 绿 → 正式 run 38566077398 → **`v0.21.2-harmony-preview.9`**（12:51 UTC），`app.mihon.debug` versionCode 3809、versionName `0.21.2-harmony.9-8206`，签名 `4bd90284…ea8a` 不变，arm64 26,958,757 B（SHA-256 前缀 `01b7d412a7a6`）。dry_run 成功后才触发正式 run。
- 2026-10-14 用户：解锁后第一下滑不动，随后说「要不不加这个解锁后第一下不动了，好像又没有问题了」，诊断提交已撤掉，没有发版。
- 2026-10-14（13:35 UTC）用户：想记录上下滑 / 惯性时的帧率或耗时，「有时候又很丝滑」，要一个调试按钮导出脱敏日志，不依赖 IP 或 token。补丁 0036（与 anikku-harmony 0044 同源）：设置 → 高级 →「滚动性能记录（调试）」，左下角「记录」按钮经分享面板导出只含数字的文件；归档仓新增 `tools/scroll-perf-analyze/analyze.py`。推 `main` `bdcc008e0` → `check_patches` run 38570494789 绿 → `dry_run` run 38570546143 绿 → 正式 run 38572070546 → **`v0.21.2-harmony-preview.10`**（13:35 UTC），`app.mihon.debug` versionCode 3810、versionName `0.21.2-harmony.10-8207`，签名 `4bd90284…ea8a` 不变，arm64 26,976,657 B（SHA-256 前缀 `0df8d7c4aea7`），DEX 含 `harmony_scroll_perf_recorder`、`privacy: no titles`。开发树 HEAD 复跑 `:presentation-core:testDebugUnitTest :app:testDebugUnitTest` 通过（presentation-core 59 个用例，0 失败，2 跳过；app 41 个）。
- 2026-10-14（13:43 UTC）`repo` 分支索引按 `created_at` 倒序（`1db0e3620`，`release_index` run 38574198250）：GitHub 列表接口把 mihon-harmony preview.10 排在 6 个旧版之后，App 按版本号取最大所以不受影响，但只取第一页时新版可能被挤出。三个流水线同一改动。同时更正补丁 0035 正文里的同源编号（原写成 anikku-harmony 0044），只改提交信息，代码不变。
- 2026-10-14（约 14:00 UTC）用户：书架网格顺，浏览页全景网格越甩越卡。记录 `mihon_scroll_perf_20261014-220359`（华为 HOP-AL10，卓易通里的 Android 16，90 Hz）：动画仍约 90 Hz（最长间隔 ≤21 ms），浏览甩动的已报告帧从 22:03:36–38 的 98–99% 掉到 22:03:47 以后的 53–62%，书架仍 95–100%；已报告帧都没超时（p50 6.8→8.9 ms，2560 帧甩动 0 次 jank）；变卡时进程 CPU 约 43%（顺时约 83%），坏的甩动没有 GC，温控 0，90→60 Hz 只在停手空隙；整表重排（布局 16–20 ms）大多在还顺或停着时，46.774 秒后就没有了。两种假设还没分开：合成器 / `BLASTBufferQueue` 回压（22:03:50 后日志每秒 10–41 条），或 FrameMetrics 3 槽报告被丢（旧记录器没写 `dropCountSinceLastInvocation`）。浏览预取还在为每一行解码 128 px 硬件位图再扔掉，和可见封面抢 Coil 的 3 个解码槽。
- 2026-10-14（约 16:25 UTC）补丁 0037–0040（作者 Xun2202；grok-4.7-high 子代理实现，主代理复核，另有一次独立 grok 复核修了 8 处）。0037 记录器补丢帧计数、各阶段 p50/p90、封面加载、分线程 CPU，长按「记录」切换封面淡入 / 硬件位图 / 预取（只在内存，重启回到淡入开、硬件位图开、预取只读文件头），导出格式 `harmony-scroll-perf` 2。0038 滑动中第一次跨档等停稳 300 ms 再一次提交。0039 浏览预取默认只读文件头。0040 翻页追加、不再整表重排。推 `main` `33568c567` → `check_patches` run 38595775346 绿 → `dry_run` run 38595854992 绿 → 正式 run 38597112426 → **`v0.21.2-harmony-preview.11`**（约 16:25 UTC），`app.mihon.debug` versionCode 3811、versionName `0.21.2-harmony.11-8211`，签名 `4bd90284…ea8a` 不变，arm64 27,009,425 B（SHA-256 前缀 `544cefae3f39`），universal 67,318,424 B，DEX 含 `harmony-scroll-perf`、`HarmonyPerfToggles`、`HarmonyFramePerfSampler`、`mark toggle`、`harmony_fade`、`cpu_pool`、`privacy: no titles`。开发树 `/tmp/mihon-verify212` `dev-0024` HEAD `005f27b`。干净树 `/tmp/mihon-verify217`（v0.21.2，N=11）除版本号行外与开发树 `cmp` 一致。本地 `spotlessCheck`、`:app:compileNightlyKotlin`、presentation-core 65 个用例（0 失败，2 跳过）、app 49 个用例（0 失败）。series 38 张（0001–0040，0004 / 0009 已删）。`repo` 分支 `releases.json` 29 条、第一条 preview.11（索引提交 SHA 待确认）。Anikku 本轮没改：0038–0040 同病待修，0037 待移植；Anikku 浏览页另外的调色板解码、400 ms 延迟转圈、每行急切 `stateIn`、浏览页快速滚动条待确认。Animeko 不适用。越甩越卡是否修好，要等按归档 README §3 第 43 项录的对照文件。
- 2026-10-14（约 16:52 UTC）用户在 preview.11 上：浏览页很卡，「像封面一直没加载」；格子先占一大块横的再缩。记录 `mihon_scroll_perf_20261015-005028`、`mihon_scroll_perf_20261015-005436`（窗口 664×939 dp，展开竖屏）。drops 全是 0，漏掉的 vsync 是真的（浏览甩动中位 14%，书架 0%）；三个开关看不出差别。未知封面 9/16 跨两列；约 59 格在每次停下约 310 ms 后翻成竖的（20 项高度 14098→4092，59 项 31008→16957，视口跳 394–1628 px）。0038 / 0039 加重了这件事。采样大约每 530 ms 花 25–50 ms。另：展开横屏浏览一排 7 个（自动 = `Adaptive(128 dp)`，939 dp → 7），竖着 3 个觉得合适。根因与做法见 §5.1 补丁 0041–0045。
- 2026-10-14（约 19:10 UTC）补丁 0041–0045（grok 子代理在 4 个隔离 worktree 里实现；独立 grok 复核 0 高 / 4 中 / 3 低，都已修）。0041 记录器少读线程、统计已组合格子，导出 `harmony-scroll-perf` 3，采样线程 `HarmonyPerfSmpl`。0042 未知封面默认竖的 3/2 单列，占位档跟书架（0.60 / 0.40），已放下的格子留在原槽，预取滑动中不暂停（窗口 +60，同时 4 个）。0043 自动最小格宽 112 / 140 / 176 dp（分界 600 / 840），939 dp → 5 列。0044 浏览格子不再每帧读分页。0045 `HarmonyCoverHeaderProbe` 在显示前读封面尺寸。推 `main` `fcd0c73bb` → `check_patches` run 38618709323 绿 → `dry_run` run 38618768446 绿 → 正式 run 38619981541 → **`v0.21.2-harmony-preview.12`**（约 19:10 UTC），`app.mihon.debug` versionCode 3812、versionName `0.21.2-harmony.12-8216`，签名 `4bd90284…ea8a` 不变，arm64 27,009,425 B（与 preview.11 相同，是对齐填充；SHA-256 前缀 `3e2012802777`），universal 67,318,424 B，DEX 含 `HarmonyCoverHeaderProbe`、`idle_holes`、`cpu_smpl`、`HarmonyPerfSmpl`、`PanoramaMasonryTailEpoch`。开发树 `/tmp/mihon-verify212` `dev-0025` HEAD `f1adecd`。干净树 `/tmp/mihon-verify219`（v0.21.2，N=12）除 `app/build.gradle.kts` 外与开发树 `cmp` 一致。本地 `spotlessCheck`、`:app:compileNightlyKotlin`、presentation-core 71 个用例（69 通过，2 跳过）、app 70 个通过。series 43 张（0001–0045，0004 / 0009 已删）。`repo` 分支 `releases.json` 30 条、第一条 preview.12（索引提交 SHA 待确认）。Anikku 0041–0045 同病待移植，本轮没改。Animeko 不适用。真机看归档 README §3 第 44 项。

## 2026-10-25：紧凑导航与浏览时收起

- 顶栏普通字号采用 56dp，大字号保留 64dp；底部改用官方 64dp 最小高度的短导航组件，文字需要时可增长，保留系统安全区与至少 48dp 触控尺寸。
- 书架、更新、历史、来源/扩展页和源内容列表的标题用 Material3 `enterAlwaysScrollBehavior`，分类/筛选行仍可操作；搜索、多选、屏幕朗读时不自动收起标题。
- 底栏复用既有显示动画，只观察真实用户纵向滚动：向后累计 24dp 收起，反向 8dp 显示；横向切页、惯性与无法滚动的空/短列表不会触发隐藏，不消费位移或惯性。切换标签、选择模式复位，更多页和侧边导航保持可用。
- Mihon 0046 复用 Anikku 0046 的宽度分列算法，避免收起导航改变视口高度时换列；保留 Mihon 的 minLane 限制、局部重排与缓存。Mihon 0047 / Anikku 0048 的 `NavigationChrome.kt`、`NavigationChromeScrollTracker.kt` 及对应测试逐字节相同。
- 组件差异：Mihon 保留 NavigationSuiteScaffold，手机改用 ShortNavigationBarCompact；Anikku 用 ShortNavigationBar/ShortNavigationBarItem，隐藏未选中标签的旧偏好仍保留，投屏连接期间底栏不自动收起；Anikku 相关推荐页也接入标题收起。
- 机器检查覆盖方向阈值、边界/短列表、复位、不吞滚动/惯性以及列数不随高度变化。双应用签名构建与更新索引见归档仓现状；实际手感、字体与系统安全区由用户安装反馈。Animeko 使用独立 AniTopAppBar/多平台导航，不直接移植本次 Tachiyomi 组件。
- 依据：[华为 Pura X Max 官方比例](https://consumer.huawei.com/cn/phones/pura-x-max/specs/)、[Material3 顶栏行为](https://developer.android.com/reference/kotlin/androidx/compose/material3/TopAppBarDefaults)。不根据手机型号或物理像素写死 dp。

## 2026-10-25：整块导航收起、透明系统区域与快速恢复

- Mihon 0048 / Anikku 0049 跟进用户对 preview.13 / preview.26 的反馈：标题、分类、底栏统一使用 surface，标题滚动后也不变色；移除 MainActivity 手工底部遮罩，Android 10+ 关闭系统导航栏对比遮罩。保留时钟、状态图标和系统手势条。
- 浏览 Scaffold 用共同高度与折叠比例收起标题、顶部系统 inset、分类及源筛选行；完全收起后正文可画到透明状态栏下。底部安全 inset 仍作为列表末项滚动空间，避免最后一项被手势条遮住。普通详情/设置页不启用整块收起；搜索、多选和触摸探索仍复位并禁用自动隐藏。
- 底栏在 onPreScroll 首次反向用户拖动就恢复，不再等顶栏消费后的 8dp；仍不消费滚动或惯性。Mihon 用官方 NavigationSuiteScaffoldState.snapTo(Visible)，Anikku 显示 120ms / 隐藏 180ms，保留投屏和标签偏好。
- NavigationChrome.kt 及新增回滑/布局回归在两仓同源；布局回归检查完整收起无顶部空条以及展开恢复。版本、构建和真机状态以档案仓现状为准。
- 一手依据：[Android edge-to-edge](https://developer.android.com/develop/ui/views/layout/edge-to-edge)、[Compose Insets](https://developer.android.com/develop/ui/compose/system/insets-ui)、[Material3 顶栏滚动](https://developer.android.com/develop/ui/compose/components/app-bars)。

## 2026-10-25：同步悬浮导航与阔屏紧凑尺寸

- Mihon 0049 / Anikku 0050 跟进 preview.14 / preview.27 真机反馈：标题和分类不再各自压缩，二者在同一 topBar 容器整体平移；上下导航共用显隐状态和 140ms 动画。
- 首个真实用户向上滚动即收起，首个反向拖动即恢复；去掉隐藏24dp等待，监听不消费滚动/惯性，横向切页、惯性和短列表未消费的拖动不触发隐藏。搜索、多选、触摸探索、更多页及 Anikku 投屏的保护仍保留。
- 导航是悬浮层：Home 手机正文不再因底栏加减 padding，顶部整体平移保持测量高度；书架/分页顶部余量放进列表 contentPadding，可随正常滚动离开。收放动画不改视口或列表 padding，不替用户拖动漫画；末项保留实际导航/投屏和系统区域的滚动余量。
- 通用紧凑规则：字号比例≤1.3，窗口宽高比≥0.65或高度≤480dp时，标题48dp、底部48dp触控行；普通窗口保持56/64dp，大字号顶栏64dp并用官方底栏。分类保持48dp触控，不按设备型号写死。Mihon tablet NavigationSuite rail 保留，Anikku 投屏/标签/徽标保留。
- NavigationChrome.kt、NavigationChromeScrollTracker.kt、CompactNavigationBar.kt 及纯逻辑测试两仓一致；布局回归仅按 Compose 版本选择旧包或 v2 runComposeUiTest，按0/0.5/1确定进度验证正文边界/封面坐标不变、标题与分类距离不变、上下移动进度一致，并独立验证真实动画完成隐藏与恢复；不依赖固定80ms取样。版本和构建结果以归档现状为准。

## 2026-10-25：手势内锁定导航、滑块避让与统一留白

- Mihon 0050 / Anikku 0051 跟进 preview.15 / preview.28：轻微来回拖动不再反复收放。父 Scaffold 在 Initial 阶段只观察触摸，不消费事件；一次按住最多改变一次显隐，所有手指松开或取消后允许下一次手势切换；6dp同向位移确认意图，惯性和横向手势不触发。
- 恢复共用225ms缓出动画；隐藏随触摸速度从175ms缩至100ms，上下仍共用同一进度。保留系统动画缩放、无障碍/搜索/选择保护，正文视口和滚动padding不随动画变。
- List/Grid/Masonry快速滑块轨道与宿主内容padding取最大值，避开固定展开头部/底部安全区，去掉底部重复预留。轨道在导航收放时保持不变，短窗口不足放滑块时隐藏；Anikku独有不规则网格同步处理。
- 新的共享 browsingContentVerticalPadding 沿用窗口/字号规则：紧凑4dp、其他8dp，统一书架、浏览、Anikku相关推荐。48dp标题/分类触控与系统安全区保持；未发现重复顶部inset。Mihon相关推荐宿主不同，保留原有结构。
- 参考：Android [每次手势生命周期](https://developer.android.com/develop/ui/compose/touch-input/pointer-input/understand-gestures)、Material [175/225ms隐藏/恢复](https://github.com/material-components/material-components-android/blob/master/lib/java/com/google/android/material/behavior/HideViewOnScrollBehavior.java)、[Headroom方向容差](https://github.com/WickyNilliams/headroom.js/blob/master/src/Headroom.js)。一次手势锁定是依据用户小红书实测反馈设计，没有声称取得小红书源码。
- 共享NavigationChrome与tracker/spacing两仓一致；回归覆盖同手势反向锁定、松手后再切换、小幅容差、真实触摸事件和正文坐标稳定。版本、构建、产物和真机状态见归档现状。

## 2026-10-26：紧凑单行导航、磨砂背景与滑块联动

- Mihon 0051 / Anikku 0052 跟进 preview.16/29：阔/矮窗口把书架分类或浏览分页放进标题行下拉选择，保留左右Pager和搜索/多选入口；普通窗口保持两行。标题触控48dp，底栏在48dp行上方增加16dp徽标空间。
- 首屏顶部留白未滑走时，导航收起进度受实际第0项位移约束，不先飞走露空条；List/Grid使用含padding区域的第0项offset，避免矮行提前失去首项。中部仍悬浮，不改正文视口/滚动padding；保留一次触摸一次显隐与225ms恢复/速度感知收起。
- 快速滑块随可见导航调整轨道，系统区/FAB额外间距分开保留；按下/拖动冻结直到松手。视觉16dp、直接命中28dp，额外侧区仍短按住抓取，不扩大整条边缘热区。首末钉0/1并实际到达；修规则网格过期范围缓存及Anikku不规则网格先返回导致高度无法初始化。
- 两款列表导航复用Haze 1.7.2（Anikku原已使用）：18dp背景模糊、深浅色半透明tint和轻噪点，正文作为source，图标文字保持清晰。非硬件加速/API<31自动用可读半透明底色；磨砂观感和性能待真机。详情MangaToolbar显式Color.Transparent，不加入磨砂、不随滚动或选择状态变色。
- NavigationChrome/BrowsingGlass/BrowsingScrollInsets/BrowsingScrollGeometry/BrowsingTabSelector/CompactNavigationBar两仓同源。回归覆盖首屏短行对齐、正文不被推拉、气泡原始坐标、分类菜单可达及系统/FAB轨道边界。Anikku独有IrregularGrid与源码Scaffold保留差异。版本/构建/签名/索引以归档现状为准。

## 2026-10-26：标题内横滑分类、底栏与刷新层级

- Mihon 0052 / Anikku 0053 跟进preview.17/30真机反馈：用户认可导航动画；阔屏保留书架/浏览标题，中间恢复14sp横滑分类与2dp选中条。分类视口独立裁剪，两端10dp渐隐，标题和右侧按钮不随分类移动；Pager、计数、搜索/选择及普通窗口两行布局保留。
- 紧凑浏览标题行48→40dp，系统WindowInsets保留，详情顶栏尺寸与始终透明规则不改；大字号沿用宽松高度。
- 底栏总内容高度64→56dp：8dp徽标余量+48dp视觉行均可点击；选中背景覆盖图标和文字，左右各4dp。徽标独立布局，10sp/12sp行高、最大99+，完整数量仍用于无障碍，五项窄窗口与1.3字号检查原始四边坐标及图标/标签居中。
- 书架/扩展/Feed默认刷新指示器原来从y=0绘制，被顶栏盖住。共享Scaffold提供窗口坐标下的可见顶栏下缘，PullRefresh据自身位置避让，并裁剪入场动画；保留更大显式padding，详情/更新等调用一起覆盖。首次测量前不画，防止首帧闪到顶栏后；不抬高整个列表或改变正文padding。
- 用户追加滑块消失太快：统一列表/网格/全景/Anikku不规则网格的停留为2.5秒，随后沿用系统淡出时长；按住保持及再次滚动重置计时不变。FastScrollerVisibility.kt两仓逐字节相同。
- 用户继续追加贴边与窄缝：屏幕左右仅1dp，网格实际封面横纵间距从约12dp收至3dp，列表上下各1.5dp；移除格内重复padding并同步全景高度合同，保留系统横向安全区、标题padding/行高与选中描边。书架/浏览/相关推荐及横向搜索封面行保持一致。
- 滑块使用独立列表兄弟节点作为Haze背景，12dp模糊/浅色高光/细轮廓；避免从包含滑块自身的祖先source采样，老系统或软件绘制回退半透明底。
- 共享组件两仓同源；Anikku自定义Scaffold/侧栏/consumed insets、独有徽标偏好/投屏和其他导航样式保留。回归覆盖横滑选择不移标题按钮、五项气泡边界、内移容器刷新避让与详情显式inset，复用原导航手势/正文稳定测试。Animeko为独立AniTopAppBar，不直接移植；版本与签名证据见归档现状。

## 2026-10-26：阅读提示、首次横屏窗口与列表末尾导航

- Mihon 0053：原“单页式”等模式提示在阅读器入场前通过系统Toast独立窗口显示；用户报告进入章节与旋转时全屏闪烁。本版改为现有Compose阅读器窗口内限宽280dp/限高96dp提示，2秒消失，暂停/销毁清除，保留模式提示偏好与手动切换提示，不拦截触摸。代码已避开系统提示窗口，平台闪屏未真机复现；Anikku无此ReaderActivity。
- 两仓0054：用户明确黑边发生在书架/浏览，路径为杀后台→外屏竖屏启动→首次横屏。主窗口在内容挂载前应用edge-to-edge/cutout策略，实际窗口bounds变化后合并请求新Insets，onResume协调、onDestroy移除监听；不再只依赖主题/状态条改变时的一次Compose effect，不移除必要的内容安全区。共享HarmonyWindowInsets.kt字节一致，真机仍需按原路径验证。Anikku旧Compose测试API使用legacy入口，修正候选40220389336编译测试时发现的v2入口不兼容；生产Kotlin当轮已编译。
- 两仓0055：当前活动List/Grid/Masonry绑定末尾真实剩余滚动距离，最后一段bottom spacer把上下悬浮导航共同带回。触底时将背后动画落定为可见并锁定该手势；即使到端点再开新手势继续推、同指回拉也不藏。短列表/未知布局/离屏Pager/reverseLayout分别处理，正文视口和padding不随动画改变。
- 本地13项方向/几何测试通过；UI回归进一步检查真实列表到底与离开、上下对齐及正文不动。完整构建和真机结果以归档现状为准；已有动画获用户认可，未修改中部正常收放时序。

- 0056修正初始化reset与首次布局注册的竞争：reset不再清空活动列表绑定，由observer离屏/销毁负责释放；布局结束同步尾端状态，直接拖滑块跳底也能联显。Mihon40222400100暴露该路径，Anikku同源预防。气泡边界回归保留四边/居中检查，允许在图标上半角正常重叠，替换无设计依据的固定6dp字体估值。
- 后续运行诊断确认计数Text可能换行成高气泡：0056把Home计数限制单行、不换行；回归使用同样的99+单行文字，保留不遮图标中心断言。
- 补充更正：LEGACY软件测试中徽标坐标位于图标右侧，两者X区间不相交，原先仅比较Y误判遮挡；现改为二维相交合同（横向相交才约束不能越过图标中心），四边/居中/高度检查保留。单行计数策略保留。

## 2026-10-26：历史瀑布卡片与更多页固定磨砂

- 0057：用户要求先发布preview.18/31，再改此批。历史用单个FastScrollPanoramaMasonry承载按时间排序的数据，日期FullLine、卡片SingleLane/Measure；正文/封面点详情，继续阅读或播放独立按钮，保留时间、章集、收藏、删除。外边1dp、行列3dp，至少160dp卡宽；Anikku全景复用Tiered规则：网格宽≥600dp时最小卡宽240dp，否则160dp，保留长按多选、筛选、进度、未读点和灰显。
- Anikku按进入页面时的id形状快照排版，优先既有形状缓存，启用全景的未知封面用宽占位；后续加载只学习比例，下次进入采用，避免逐图重排已有卡片。数据层、日期生成和继续下章逻辑保留。
- 两仓共享PinnedBrowsingGlass：更多页内容作为独立Haze source，给Home底栏提供背景，系统状态栏单独磨砂层；导航由页面生命周期pin为可见，离开释放。仅更多页应用，不改变详情顶栏透明规则；保留API/软件半透明回退。
- 验证使用必要格式检查、补丁完整tree复现与现有正式构建/回归；卡片视觉、触控与磨砂帧率由用户安装反馈。Animeko结构独立且用户指定两款，不直接移植。

## 2026-10-26：手动检查更新强制刷新

- 用户明确Mihon手动检查仍找不到新版，当前r8227(0b7915655)经旧APK确认是preview.18，而服务端已发布preview.19（r8228/ef65a8f3c）。版本元组比较正常；定位到forceCheck虽到达domain，ReleaseServiceImpl却未向HTTP传递，仍用默认max-age=10min和磁盘缓存。真实手机缓存响应不可见，不能把症状归因当作真机复现。
- 0058新增两仓字节一致ReleaseCheckRequest：自动检查原GET不变；手动请求FORCE_NETWORK/no-cache，并追加_harmony_check时间戳改变缓存key，保留已有查询参数。mirror、API回退及Anikku单条latest入口均传forceCheck；保持原超时/取消/失败提示，不通过清除全应用缓存来解决。
- 真实OkHttp磁盘缓存回归：fresh旧响应下自动命中缓存，手动走网络获得新JSON；验证请求no-cache/时间戳及per_page保留。用真实helper加最小GET适配在临时JVM工程跑2项通过（20秒），正式CI再编译。旧已安装包仍可能需等旧缓存过期或覆盖升级一次；安装本修复后才改变后续手动检查。
- Animeko使用独立Ktor HarmonyForkUpdates，也读取raw镜像，但无该forceCheck丢失路径；其CDN/客户端时效需单独证据后适配，本轮不直接移植。版本/签名/更新索引以归档现状为准。

## 2026-10-26：历史长列表回归修复、更新同构与窗口恢复

- 用户安装19/32后反馈历史多记录卡死、详情返回闪退、卡片过宽且无显示选择；定位0057对每条卡片使用PanoramaCellHeight.Measure导致整份列表在主线程compose/measure。0059改原生LazyVerticalStaggeredGrid，只组合视口，日期FullLine，history-id/chapter-id稳定键，原生Saver恢复位置；不截断历史、不禁用封面。真实返回闪退无手机stack，删除旧自定义测量/可变hashCode恢复路径并做保存恢复回归，仍待装包确认。
- 历史与更新共用TimelineGrid/Card/Display：标题叠封面；历史下方时间+继续/收藏/删除一行，已收藏保留禁用图标；更新保留时间/继续/下载、已读/书签/番外标志、多选、Anikku分组展开和滑动动作。三模式（紧凑、全景、列表）及自动/2–6列分别持久化，自动密度沿用书架宽度档，窄窗口将手动列数限制到卡片至少140dp，展开后使用原偏好。详情与继续入口分开。
- 封面比例只对可见卡片读取、随item保存；书架紧凑模式右侧3动作占位48→40dp，24dp图标不变。历史/更新新增原生瀑布滑块复用既有玻璃/手势，进度按条目估算，不测量全部封面。
- Window策略在AndroidX edge-to-edge后重施cutout与透明栏，在resize/Resume/focus恢复刷新；导航visible持久化、初始effect不再无条件reset，实际tab/category变化仍reset，尺寸/字号变化结束旧手势并刷新冻结轨道。未声称卓易通强制letterbox已真机消失。Animeko独立Compose Multiplatform与更新/历史结构，不直接移植。
- 必要检查：轻量SpotlessApply/Check、导航纯逻辑测试；CI新增TimelineGridTest验证10,000条只compose视口、远跳、详情移除/恢复、折叠宽度变化、记录大幅删减。正式CI同时编译签名。此前cache-only20/33两次构建已取消，未发布，0058手动更新缓存修复随本轮一起交付。发布/签名/run/索引以归档现状为准。

## 2026-10-26：时间线全景与书架跨列对齐

- 用户反馈21前/34前历史全景三列等宽、横封面无法正常放大，外屏时间和动作显示不全。前版原生Staggered仅SingleLane/FullLine，没有书架的双列卡片，是确切差异。全景改用书架的panoramaAutoColumns/panoramaCoverSpan和主导形状判定；紧凑/列表继续原生懒布局。主导横封面时使用宽列；竖图主导的混排允许横图跨两列（沿既有书架规则，非按设备型号写死）。
- 不恢复旧的逐条Measure：新增PanoramaCellHeight.TimelineCover，直接按宽度/封面比+36dp footer计算高度；日期行按字号+padding计算。只组合视口卡片/日期，稳定history-id/chapter-id及锚点Saver保留；封面band本页固定、主导模式变化刷新，避免图片逐张到达挤动。最小单列140dp并计入字体缩放，手动列数同样受可读宽度约束。
- 同源TimelineTime强制Locale.ROOT/DecimalStyle.STANDARD的HH:mm纯ASCII数字；History/Updates共用36dp footer，28×36dp动作、18dp图标，时间最少44dp。已收藏实心心形且保留防重复收藏状态。Anikku下载文件大小移到副标题，保留原显示偏好/异步获取/下载操作，避免独立大小文字挤满操作行。
- 检查：时间locale回归覆盖美式12小时环境、阿拉伯locale、午夜/下午/null；Compose新增全景双列宽度、10,000条含日期只组合视口、远跳、详情保存恢复/宽度变化/记录缩短。不扩大到全应用视觉验收；外屏观感仍由用户安装反馈。Animeko独立历史/布局，不直接移植此Tachiyomi规则。版本/运行/签名/索引以归档现状为准。

## 2026-10-26：正文横屏侧边安全区与分类选中动画

- 用户截图中上下导航背景已经铺满，只有书架正文左侧留出约系统状态栏宽的黑边。根因是内层浏览Scaffold默认使用系统安全区的Horizontal部分，再经LibraryContent的start/end padding整体缩进；此前只重设窗口cutout策略不足以消除此正文边距。
- 浏览Scaffold默认正文insets统一为vertical safe区域 + horizontal navigationBars；图片可延伸至侧边摄像头区域，侧面真实系统导航按钮仍留空间。标题/工具栏使用自身安全区，普通详情及显式传入insets不改。Mihon/Anikku分别保留material3包装与自定义Scaffold的实现。新增回归覆盖竖→左横→右横→竖、底部安全区、侧边导航按钮和普通详情显式边距。此为代码几何验证，Pura真机效果待安装反馈。
- 分类选中条从每个tab条件创建，改为单一绘制的2dp选中条；250ms FastOutSlowIn动画穿过各tab真实位置/宽度，滚动偏移直接读取，保留RTL、边缘渐隐和系统动画缩放。新增中途位置/宽度、滚动偏移和未测量lazy tab回归。
- Anikku首次候选编译发现Shaped缺少Mihon已有的minLane参数，补齐可选可读宽度下限，默认104dp保持旧书架行为。先前候选未发布，已将上述修复一并纳入本版；版本/构建结果见归档现状。

## 2026-11-07：快速上滑与悬浮光感胶囊导航

- 用户确认前版总体不错，新增要求快速上滑也可收起、连续快甩不意外弹出，保留此前同一次按住最多切换一次。原tracker只看手指拖动，短促上滑消费不足6dp后进入fling会漏收起；endGesture还会丢掉该手势的选择结果。现在松手仍保留选择结果，onPreFling仅在实际向上消费过且纵向速度≥600dp/s时补齐收起，禁止惯性推翻本手势已做的显示选择；所有位移和速度仍返回0消费。
- 新手势在Initial阶段接住尚未结束的上行fling时，仅这次手势的反向恢复容差6→12dp，抵抗接触抖动；正常静止状态仍6dp，刻意下拉仍能恢复，完成切换后同手势反向仍锁定。搜索/选择/触摸探索/更多/投屏保护及首末尾随内容带出规则保留。
- 用户给小红书深浅色截图并要求胶囊、边距、光效和动态拖拽。新增共享NavigationCapsule：左右16dp，内容内侧6dp、顶部4dp、系统手势区上方8dp，宽屏上限640dp居中；56dp紧凑/64dp常规/大字72dp行。只在胶囊采样一次原有Haze玻璃，透明区域不再铺整片底色，图标/标签/徽标原样保留；更新计数仍有独立8dp空间，底部实际测量高度进入列表尾padding。
- 选中透镜弹簧位移、途经时轻微延展、切换时局部高光；横拖跟手预览、松手仅提交最终tab，取消回弹；点击/重复点当前页仍走原导航操作。支持RTL、深浅色与系统动画倍率，无常驻循环动画。Anikku保留启用tab筛选/标签偏好/投屏mini controller；Mihon保留侧栏，横屏黑条及分类动画既有修复继续生效。
- 参考华为官方沉浸光感组件适配与功耗建议，采用局部悬浮材质和短暂交互反馈：本项目是Android Compose APK实现，并非直接调用ArkUI系统材质。官方：https://developer.huawei.com/consumer/cn/doc/HarmonyOS-Guides/arkts-immersive-light-sense-component-adaptation/ ；https://developer.huawei.com/consumer/cn/doc/HarmonyOS-Guides/arkts-immersive-light-sense-constraints/ 。Animeko使用独立AniTopAppBar，未运行本tracker/胶囊，不直接移植。
- 检查：真实tracker的13项JVM回归通过；正式CI继续跑NavigationChrome系列，新增短上滑/密度/连续快甩/取消/触底与锁定、真实快速触摸、深浅色及320/432/939dp边距与徽标、点击/拖拽提交/取消。最终构建、签名和版本索引以归档现状为准，Pura真机观感由用户安装反馈。

- 本轮自动Check检测到新上游v0.21.3，旧0005在下载设置/偏好/字符串冲突，并非本轮UI补丁。当前用户版本及本轮正式目标仍为v0.21.2；check_patches新增upstream_tag可选输入，与正式构建显式基线一致后再验。默认/定时仍测试最新稳定版，未掩盖v0.21.3待rebase状态；上游升级另行处理，避免扩大本轮UI交付。

## 2026-11-07：纯文字玻璃胶囊、三边等距与双向快甩

- 用户反馈22/35不够玻璃，强调要参考真实沉浸光感组件表现而非单调透明度；要求胶囊只有居中文字、无选中背景框，离屏幕底部更近且左/右/下等距，底部弧线协调。继续追问后确认：往前、往后两个方向的快速甩动都要收起。前版只补负向释放是确切遗漏。
- 参考华为官方沉浸材质视效和FAQ的薄材质折射/光感/反色说明；另读Haze1.7.2材质说明与Robolectric Native RuntimeShader实现。新胶囊背景单独使用API33+AGSL：对实际Haze采样背景按圆角距离场偏移采样形成边缘折射，带方向性Fresnel明暗；上层文字单独绘制、无折射。单次内容采样/模糊，不修改阅读器或播放器。31/32保留模糊与光边，低版本/无硬件加速只保留薄色罩，API/驱动不支持shader时安全回退并记录日志；这是Android视觉实现，不声称调用ArkUI系统材质。
- 胶囊薄材质：8dp模糊、dark0.18/light0.14色罩、fallback0.24，按应用surface亮度判断主题；旧非胶囊顶栏参数保留。外轮廓渐变高光、触摸点宽域光斑与轻微按压形变，停止操作后回落。完全去掉内部选中框/透镜/默认选中底色；不再用每项背景承载状态。
- 胶囊内纯16sp文字：各项严格水平/垂直居中，选中靠字重、轻微缩放和明暗变化，角标不挤偏标题；API29+Difference字色响应实际玻璃底色，保留a11y文字/选中语义及徽标计数。Floating模式始终显示标签；Anikku原标签偏好仍作用于其他导航形态。48dp紧凑/52dp常规/64dp大字触区，点击/重选/横拖预览/松手提交/取消保留。
- 外边距统一gap=max(8dp,真实底部系统inset)，左/右/下只应用这一个gap，移除640dp宽度上限和inset外再叠8dp的旧做法。API31+若报告屏幕底角半径，使用扣除gap后的内轮廓半径并限制到胶囊半高；未报告则对称半高圆角，不硬编码Pura参数。安全区只计一次，实测总高度仍进入列表尾部留白，横屏cutout和更多固定规则保留。
- 快甩两个方向都优先收起：Initial读取瞬时位移速度并结合VelocityTracker，避免首个样本0速度误展开；Post仅在真实纵向消费后快移收起，Pre抑制快速回翻的错误展开，释放时双向快甩同样收起。普通慢拖仍可恢复，同一按住内一旦切换仍锁定；明确快释放时手指已松开可收起。首尾跟随、顶部刷新、短列表、横滑、搜索/选择/触摸探索/更多/投屏保护及0消费保留。
- 检查：15项真实tracker JVM和格式通过；更新真实LazyColumn触摸用例覆盖双向快甩/慢拖，新增实际PanoramaMasonry快甩；胶囊两主题/三宽度三边等距、纯文字/居中/无图标、角标/点击拖拽取消回归；Native Skia编译并执行实际AGSL，验证边缘背景采样偏移而中心内容保留。最终结果/版本/签名/索引见归档现状；设备光学观感仍需安装反馈。
- 官方参考：https://developer.huawei.com/consumer/cn/doc/HarmonyOS-Guides/arkts-immersive-light-sense-common-capability/ ；https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-immersive-light-sense-faq/ 。Animeko为独立导航/渲染架构，本轮不直接移植。

- 首次CI实际抓到3处：Native Skia只认旧sample(shader, point)写法；中心测试误把整数权重分配当成理想小数网格（1.4px差异）；惯性完成后速度残留使直接UserInput恢复被当成快滑。后续兼容补丁优先标准.eval并尝试等价旧语法，Native像素验证不跳过；文字以真实可点击cell中心核验；完成fling只在没有新按住手势时清速度，避免旧惯性取消覆盖新手势速度。未发布失败候选。

- 第二轮手势/居中/三边等距全部通过，Native着色器已编译，但Android BaseCanvas默认拒绝在位图画布使用RuntimeShader；仅测试Canvas显式启用其硬件特性光栅许可以执行真实Skia内核像素检查，生产的SDK/硬件判断不改。文字反差绘制后再去饱和，保持中性黑白灰而非封面补色。

- 第三轮原生像素已执行但中心颜色不符；查Robolectric4.16.1的ShadowNativeRuntimeShader确认primitive float uniform重载是no-op，而数组重载真实实现，故尺寸/半径为0。改用平台等价的float[]重载（Java API是数组而非vararg），中心纹理改为平坦红区排除透镜微缩对条纹边界插值的干扰；继续严格要求中心红色与边缘跨到蓝条，未放宽为仅编译检查。

## 2026-11-07：降低收起敏感度，实心小字与手势条留白

- 用户反馈23/36还未很快就收起、胶囊靠边、字体透明带描边且偏大。普通上滑收起的消费距离6→18dp，快甩阈值600→1400dp/s；只有达到快甩区间才加速动画，仍保留双向真正快甩收起、普通慢拖恢复、同次按住锁定与首尾保护，不消费内容位移/惯性。
- 文字替换为标准Material Text，14sp/18sp行高；删除Difference/Saturation混合、描边与文字缩放。选中用实心onSurface/SemiBold，其他用实心onSurfaceVariant/Medium，角标不挤偏居中标签。背景玻璃折射、按压光效和路由不改。
- 新留白目标为胶囊底边→系统手势短横条上缘≈该上缘→屏幕底边，左右同后一距离；不再要求到物理屏幕的三边总距离相同。Android仅报告导航避让区，没有短横条真实像素矩形，采用max(12dp,底部inset/2)作为光学距离估算，左右各一份、底部两份，不再额外叠加inset；总底距仍不小于系统避让区。不能把布局合同通过当成真实短横条等距，Pura实际对齐待用户截图反馈。
- 两款共享文件保持逐字节一致；16项tracker本地通过，已调整原有真实胶囊几何与连接动画测试，正式CI继续覆盖真实列表/全景快甩及玻璃内核。Animeko独立导航无本tracker/胶囊，不直接移植。发布结果以档案现状为准。

## 2026-11-07：按截图纠正胶囊留白与圆角，选中对比和防点穿

- 用户给Pura X Max外屏截图并指出左右与底部到屏幕的间距应一致、底角应对应、底距稍远；另报选中不明显、偶发点穿和玻璃不足。截图可见位置近似左右33px/底部66px（人工估算，未取得原始图片文件做像素提取），与旧12dp/24dp、假设2.75density相符。新目标三边统一约55px，仅作为截图校准样例，不在运行时代码硬编码机型/分辨率。
- 公共几何函数：统一margin=max(20dp,系统底部保留区－最多4dp光学调整)，仅手势模式松弛；tappableElement非零的按键导航保留完整可交互区。相比截图样例底距66→55px，侧距33→55px。实际手势条上缘不可由Android API精确读取，不再用“底部两份”冒充三边等距；图示/几何合同不等于真机手势安全和光学通过。
- 底角优先RoundedCorner逐侧半径，再读系统rounded_corner_radius_bottom/rounded_corner_radius；缺失用通用40dp屏幕圆角假设。内轮廓半径Rscreen－margin，分别适配左右；允许下角大于半高，上角自动避让，避免强制pill半高破坏同心。极端半径仍受高度限制。截图不含物理角遮罩，不能声称测出了Pura真实屏幕R。Shader改为四角几何并保留旧Skia语法/数组uniform回退。
- 整块可见玻璃由Initial阶段统一拥有DOWN到UP，消费触摸，文字间隙/两端内padding也路由到最近tab；水平拖动仅松手提交，取消/多指/竖拖不选中，胶囊外边距仍可操作正文。子tab保留键盘/读屏selectable语义，防止父子重复点击。新增真实覆盖层点击计数回归及既有拖动取消回归。
- 选中使用实心主题primary/Bold，未选中为预先合成的实心弱字色/Medium，保持14sp且无文字描边/混合/选中框。背景改为4dp薄模糊、0.10色罩；加宽弯曲采样/方向性Fresnel区与内反射，降低外白线强度，用透射亮暗和短暂按压光斑表现厚度；停驻无循环动画。
- 本地格式与19项纯tracker/实际几何通过；正式CI验证真实点击穿透/外边距、两主题选中文字、三边等距/角标、真实列表与全景及Native Skia折射像素。预览是按截图/规格比例的组件示意，不是APK真机实拍；签名/版本/更新索引与设备待验见归档现状。Animeko没有该tracker/胶囊，不直接移植。

- 首次候选两款均只有旧拖动计数断言失败：初始performClick现经统一surface onSelect计数为1，旧断言假定0；几何、真实防点穿、选中对比及Native着色器像素都通过。测试改为记录拖动前基准，继续严格要求按住时不新增、松手只新增1次、取消不新增，未跳过/减弱交互检查。失败候选未发布；正式run见档案。

## 2026-11-07：隐藏玻璃采样优化、光感尾迹、对称圆角与清晰文字

- 胶囊上一批先按用户要求发布Mihon25/Anikku38。用户随后提供Mihon24的11秒性能日志：459×672dp、density2.75、1264×1848@90Hz；惯性大段约87–88fps，仍有24.34ms绘制帧、新单元12.96ms/首批17.04ms的布局尖峰及约22.5ms回调间隔。记录不足以证明所有“特别卡”的原因，不把它当成新版实测。
- 查Haze1.7.2 HazeSourceNode.draw，源无论效果是否已被裁出屏幕都会record完整图层。新增派生可见性边界，完全隐藏后同时摘掉source/effect，滑出动画期间、触底带回、恢复首帧和更多固定场景仍启用；布尔派生避免每个滚动/动画数值引发重组。新日志对比仍需用户真机闭环，未声称定量帧率提升。
- 用户要求上下圆弧一致，取消25版上下不同R；每侧top=bottom=min(max(Rscreen−gap,0),height/2)。正常可容纳的R仍同心，极端R以对称和高度约束为先，不擅自增高导航。55px截图示例三边留白不改。
- 手指中心改为真实x/y，宽晕保留2.8倍行高、亮心0.42，外圈快速衰减为0.065/0.012并渐隐；不松手时亮心保持，松手不跳回标签中心。快速短点按补足峰值，80ms按入、70ms补峰/40ms停驻/320ms淡出，同一FastOutSlowIn曲线族同时控制形变；新按住取消旧淡出任务，无常驻动画。
- 用户明确胶囊所有项目都不要重复选择快捷：当前项tap/语义激活/横拖回当前项仅反馈，不触发LibraryTab设置或其他onReselect。Home胶囊回调与子标签均保护，非胶囊导航原处理不扩改。
- 为文字压住明暗封面，薄玻璃10dp模糊、dark0.18/light0.22色罩；暗色未选字预合成亮度提高，字形仍不透明Fill并加柔和衬影，不恢复旧描边/反差混合或选中框。文字与玻璃各层独立；已保留前版主题强调色/字重区分、完整防点穿与点击/拖动/取消。
- 本地Spotless与19项tracker/几何通过；正式CI新增隐藏采样启停边界、短点按峰值/慢淡出/新按住取消旧尾迹、重复选择无快捷与对称圆角回归。两款共享六份生产文件逐字节一致；Animeko无此自动隐藏Haze链，不直接移植。正式构建/版本/签名/索引见归档现状。

## 2026-11-07：去掉线圈边缘，轻玻璃与更亮按压中心

- 用户反馈字略大、玻璃又偏糊、边缘像一圈线，要求再对照此前小红书截图及加强中心亮度。根因明确有两道闭合Stroke和shader整圈最低亮度，叠成明显描边。删除两道闭合路径，取消全方向rim提亮，改为有方向的折射反光与局部柔反射；不是声称复现了小红书私有材质。
- 仅胶囊字号14→13.5sp，字影2→1.5dp；薄玻璃模糊10→7dp，保留对比色罩/实心字及选择色。接触亮心0.42→0.62、近圈0.26→0.34，远圈0.065/0.012与2.8h半径和时序不改。此前上下对称/三边留白/防点穿/无重选快捷/隐藏停止采样均保留。
- 本地Spotless通过；未改变tracker/几何/时序测试输入，复用上一批19项纯JVM证据，不新增参数镜像测试。正式构建继续覆盖Native shader像素和现有交互、文字、布局回归。两款共享四份文件逐字节一致；Animeko无此材质/胶囊，不直接移植。真实玻璃观感仍由用户安装反馈，版本及核验见档案现状。

## 2026-11-07：滑块采样启停与全景空闲预加载

- 用户preview.27新日志仍感轻卡：恢复书架40.68ms帧中全景measure19.77ms/15新卡，惯性另有21.52ms绘制尖峰。新增可见性派生门控：右侧滑块完全透明或不允许时停止独立Haze source/effect；正常显示、按住及原淡出时长保留。Anikku额外的不规则网格入口同修。
- 全景当前measure/place只处理与视口相交的卡片，屏幕外前后半屏不再同步组合/测量/放置。只向前进方向提交最多一行邻近卡片到Compose自带预加载调度；布局/键/方向窗口变化取消旧请求，销毁释放。可视卡片始终同步保证完整，不跳过必须的布局；复杂度与真实长帧收益待新包真机数据。
- 新增纯数量与inclusive CPU阶段记录源：导航/滑块活跃源数、源绘制、布局规划/卡片测量、可见卡片及预加载请求数。额外计时只在记录器enabled时启用，不记录书名/URL。六份共享helper逐字节一致，主网格和滑块保留两应用已有差异。Animeko不直接移植此Tachiyomi组件。
- Mihon格式4保留旧字段，加真实回调arrival间隔和非正frameTime计数；重复时间戳保持phase共识，work不明确则-1。近30秒最慢60+最新60去重，最多120条；明确inclusive阶段不可相加。长按“记录”新增“玻璃采样”诊断开关（同时关闭blur/refraction/source，保留可读回退）；标记开关时间，关闭录制自动恢复。现有封面A/B默认不变。
- CI新增实际可视放置/跳转返回与采样启停测试、关键惯性回归，并运行app HarmonyFramePerfTest（重复时间戳/phase、最早尖峰保留和禁用计时）。签名构建与版本/hash/更新索引核验见私有归档现状；不以模拟器或平均fps声称Pura已丝滑。

- 0075只更新旧惯性回归的坐标合同：28dp抓取带内20dp应抓住，30dp属于外侧hold-only带，快速甩动应保留惯性；中心/40dp及6dp断言保留。未缩小用户要求的触控区。UI测试先通过再开始APK组装，失败报告扩大到全部实际执行的单测。
- 报告器13项纯模型测试已由真实源码后半段/计数器在独立JVM通过（22s），新增scripts/check-scroll-report.sh从目标源码动态提取同一模型、常量和原测试在CI复验，输出hash绑定；不编另一套App Debug变体。Android接入由目标APK编译，UI回归由presentation-core完成。

## 2026-11-08：窗口捕获资源生命周期、轻量记录与更亮光心

- 用户确认重开恢复丝滑，但从不打开记录也会在折叠/展开后变卡；不能仅归因于日志。Haze 1.7.2尺寸更新保留捕获层，新封装仅在窗口尺寸/密度/宿主变化时通过其公开SourceNode生命周期释放旧层并重建，保留内容组合和滚动位置。导航与滑块同修；这属于针对可疑资源状态的防御修复，未宣称已证实折叠卡顿唯一根因。
- 焦点与绘制监听跟踪原始/迁移后的ViewTreeObserver，重新挂接去重，销毁/停止清理；停止发生在draw分发中则立即阻止交付、延后删除，使用主线程Handler而不依赖旧View重挂接。记录绑定和采样按代次隔离，旧Activity finally不能关闭新窗口记录。低频日志仅记窗口安装/尺寸/销毁及捕获重建，无作品内容。
- 默认轻量记录只观察真实View绘制，2秒普通优先级基础采样，不注册FrameMetrics、不持续请求Choreographer、不遍历线程CPU；关闭移除回调和队列。导出注明draw callback不等于实际呈现FPS，GPU/TOTAL不可用。新增停止/重启/分发中停止/窗口挂接迁移测试及三次尺寸变化释放旧层且保留列表状态测试，沿用已有NavigationChrome CI选择器。
- 胶囊亮心0.62→0.88，增加0.06半径处0.82及0.18处0.50的亮区，再向外衰减；2.8h总半径、淡入淡出/跟手形变、字号、对称圆角/留白和防点穿均保留。不新增参数镜像测试，实际光感由安装反馈。
- Mihon格式5默认draw-callback/light，关闭额外阶段计时与Coil计数，省去大FrameMetrics缓冲；长按记录可显式切换“详细记录（较耗资源，重新开始）”，保留现有详细格式和临时A/B，停止恢复玻璃。默认使用“滚动性能记录（调试）”，先不开记录做折叠检查，仍卡再轻量抓取。真实报告模型14项本地通过，CI动态提取原源码复验，Android接入由目标APK编译。
- Animeko使用独立导航/玻璃实现，无此Tachiyomi记录器或窗口工具，不直接移植；不能据此排除其独立窗口性能问题。签名、版本/hash/更新索引与真机待验以私有归档现状为准。

- 0077只补真实绘制测试步骤：Robolectric的layout idle不保证draw，首次contentLayer仍null。每次先capture实际root再断言分配/释放，保留全部旧layer清理、新area唯一、内容身份与滚动位置检查；生产代码不变。首次候选止于此测试，未发布。

## 2026-11-08：折叠窗口连续性、提交诊断与按压光感

- 用户29反馈开录冷重启仍丝滑，但展开/折回后持续变卡。011952轻量日志确认两次Activity销毁/重建，前后惯性draw回调约89Hz；013940详细日志22秒1277帧，切换首段116.28ms（delay95.65/GPU2.69ms），拖动/惯性deadline jank0。内部帧/回调稳定不能证明卓易通宿主呈现丝滑，未断言唯一根因。
- 仅MainActivity处理orientation/screenSize/smallestScreenSize/screenLayout，避免尺寸切换整页重建。窗口监听发布live Configuration，Main Compose Provider每次重算原平板模式并跟随偏好，不硬编码Pura型号；prepareTabletUiContext仅覆盖smallest断点，不再复制整份尺寸/方向配置而冻结资源。语言/密度/夜间等未声明变更仍可系统重建；阅读/播放Activity策略不变。主界面重建/配置/attach/bounds低频事件可由日志区分。
- 轻量模式在真实draw上最多每500ms注册一个frame commit callback，未回报只保留一个pending，既不自续vsync也不注册FrameMetrics；2秒汇总请求/提交数、draw到提交回调耗时/最大值、pending时长/错误数。停止解绑且迟到回调无效，持有View/VTO为弱引用，无新采样线程。提交不等于GPU完成或屏幕呈现；若仍卡，可进一步定位宿主链而非用回调率反驳体感。
- 胶囊删除短按强行补峰和固定峰值停驻。进度260ms满程、升降按剩余距离同比计时，亮度smoothstep，松手从当前值退下、再按从当前续；无常驻帧。取消旧高亮平台/骤降，缓存65点Gaussian双尺度渐变，3.6h半径向外连续减弱。实际xy、选中反射、字/布局/边距/对称圆角/防点穿/无重选快捷保留，不增加模糊通道，动画只改draw alpha。
- 更新真实组件时钟测试：按住长短对应不同峰值、松手不再上升、反复打断/最终归零及空间连续衰减；新增提交采样的单pending/节流、停止及迟到回调、无硬件三个状态测试。沿用两款原有NavigationChrome选择器，不加另一App构建变体。公共4份core生产文件、窗口工具及两份新测逐字节一致；应用入口/平板策略因DI和Anikku TV保留差异。
- Mihon格式6，保留显式详细模式及临时A/B；本地真实报告模型14项通过，CI仍动态提取同一源码验证。
- 参考官方Android配置连续性与ViewTreeObserver提交回调文档、华为interactive/lightEffect原则；本地260ms/smoothstep/Gaussian是依用户需求选择，非声称原生SDK私有曲线。APK Manifest四个配置标记、版本/完整签名/hash/公开更新索引及真机反馈见归档。Animeko没有本Tachiyomi入口/胶囊/采集器，不直接移植。

## 2026-11-10：自适应导航共用内容，保留折叠前后的列表实例

- 用户提供Mihon30的11-09 11:12:39轻量24秒日志，未附本次体感说明。一个Activity owner贯穿两次配置变化，43次采样提交全部返回、错误0，说明上版窗口连续性生效；这不代表屏幕实际呈现已经通过。新证据是列表g1离开offset36038后g2从0进入，折回g2离开21254后g3也从0进入。
- HomeScreen的侧栏和底部导航分别调用TabContent，切换分支仍会重建整个标签内容。新增共享rememberNavigationContent：按TabNavigator owner缓存一份movableContent，回调用rememberUpdatedState接收最新值；两个宿主移动同一份内容，不改变原导航样式、平板策略、手势或材质。不同导航owner仍创建新内容，避免跨导航实例保留旧状态。与Anikku 0084同源。
- 新增真实Compose回归：普通Box与SubcomposeLayout导航宿主往返6次，内部remember的LazyListState/内容identity不变，滚动37项+9px、挂载1/销毁0；最新内容与LocalBrowsingBottomPadding同时更新。另验导航owner变化会重置并销毁旧内容。两份共享文件逐字节一致，沿用NavigationChrome CI选择器，无截图或额外App构建变体。
- 正常滑动大段回调仍约89Hz；138.76ms是切换附近采样的draw到提交回调延迟，非GPU完成/屏幕呈现。冷启有46.22ms布局与171.62ms采样提交峰值；idle的1200ms空档不能直接当卡死。本轮修已证实的内容生命周期缺陷，持续体感卡仍等用户反馈，不追加无依据的低层渲染修改。日志格式/采样成本保持Mi6、An3。
- Animeko使用独立导航、无本Voyager HomeScreen双分支，不直接移植此helper；没有据此排除其独立折叠性能问题。构建/签名/版本/hash/公开更新索引见私有归档现状。

## 2026-11-10：惯性减速末段诊断

- 用户明确卡感集中在松手后惯性快停下的阶段：冷启动两种屏幕均顺滑，折叠/展开后曾持续变卡；随后玻璃仍开着、不曾切开关就自行恢复，不能据此归因玻璃。31日志同一window/grid跨两次切换，最后提交119/119；整段惯性p90从外屏11.32–11.64ms变成展开11.76–12.01ms、折回11.79–11.96ms，但不能将回调率当实际呈现或18.75ms单点当所有慢尾原因。
- 0080与Anikku 0085同源：轻量/详细记录均追加独立版本1尾段。保留前4次作为基线及最近12次，每次各64步与grid draw，记录原始请求/消费、小数offset、实际布局整数位置、视口与inclusive CPU draw wall time；速度只从delta/dt推算，非物理模型瞬时速度。grid draw可来自捕获层，不是屏幕呈现/GPU完成。
- 固定容量原始数组，无逐帧字符串或新增帧驱动，不改变原fling的速度、消费和返回剩余速度。导出线程格式化；停止清空，旧session token不会写进新记录。原主报告Mi6/An3与默认轻量保留，新尾段独立version1。
- 六个定向回归覆盖关闭/重开与旧回调、环形保留顺序、保留基线、结束后最后draw而不混静止空档、小数/整数/CPU耗时、快照隔离与实际FlingBehavior委托。仍需真机正常→展开→折回各两次快甩到自然停下，约20–30秒导出；此版用于定位尾段，未声称持续卡已修复。Animeko没有本自建PanoramaMasonry/TracedFlingBehavior，不直接移植。

## 2026-11-10：惯性帧时间停滞保护

- 用户确认32新日志展开前顺滑、切换后减速尾段变卡。保留样本内，原始请求delta为0从前段3/256升至展开91/512、折回56/256；消费与请求相同，不是父滚动吃掉；0步后又有非零/较大步。不能只看约90Hz回调就判流畅，位置在动画输出阶段已停顿。
- 实读AndroidX Compose BOM2026.10.00对应foundation/animation 1.13.0-beta01源码：DefaultFlingBehavior用AnimationState.animateDecay，delta=value-lastValue，SplineBasedFloatDecayAnimationSpec按毫秒playTime取位置。因此重复/被clamp为1ns推进的帧时间会产生位移平台。0081与Anikku 0086共用FlingFrameClock：健康帧原样；时间倒退/重复，或实际间隔≥4ms但帧时间推进<1ms时，本次惯性以故障前一帧锚定单调到达时间，直到结束。无新增帧源、不改曲线/原速度/边界消费/取消/剩余速度，下一次惯性重新判断，虚拟测试时钟不按真实时速运行。
- 四项真实runtime JVM时钟测试已本地24秒通过：健康60/90/120与加速虚拟时钟原值、重复/1ns钳制、实际回调停顿、作用域恢复与取消。新增真实默认spline故障复现/修复回归，并验证实际Masonry滚动放置探针；既有触摸中断/滚动条与原始委托回归仍按CI执行。
- 纠正32采集缺口：外层drawWithContent会被Compose缓存，不能当逐帧绘制或掉帧统计。移除该探针/临时state字段，尾段独立格式2增加raw/delivered帧时间、corrected标记、每次实际布局放置/整数offset/视口及measure wall；旧主格式Mi6/An3及默认轻量保持。布局次数也不等于屏幕呈现。
- 新版需真机确认尾段零位移比例和手感是否恢复，以及时钟保护是否触发；32未保存原始帧时间，尚不能将平台帧时间异常当已直接观测的唯一原因。用户安装后保留玻璃，轻量录正常→展开→折回各两次快甩自然停下，约20–30秒。Animeko无本Masonry/TracedFlingBehavior，不直接套用此局部保护。

## 2026-11-10：分类横滑与共用分页优化

- 用户对33反馈“好像很顺滑了”，新问题主要是书架分类左右滑动明显卡；尚未比较冷启动与折叠状态，不假定与前次完全同因。0082与Anikku 0087共用AnimationFrameProtection，沿用原FlingFrameClock，不改其已获正向反馈的算法。
- 当前分类页面的原生PagerDefaults目标惯性、animateScrollToPage点击路径与自定义指示条原先未接保护。新增TargetedFlingBehavior代理，完整转发原始velocity/ScrollScope消费/剩余偏移回调与返回速度；显式分页也接同一按操作作用域的时间保护。覆盖Mihon3个HorizontalPager入口，Anikku5个（额外封面/播放器面板）；不碰播放器解码/阅读器窗口策略。
- LibraryContent改观察settledPage，滑动/跨过中点时不再反复持久化当前分类；指示UI仍随currentPage变化。分类IDs到LibraryItem的列表解析移到原后台分组/排序流水线（Mi Default、An IO）一次生成；State getter直接返回稳定列表，减少页切换/选中状态引发的新列表/下游重组。搜索/过滤/排序/内容变化仍重建数据。
- 自定义分类指示条保留250ms渐变与边缘遮罩，分类条自动/手动滚动、导航位移/按压和滑块渐隐共享保护；FloatAsState沿用conflated channel+Animatable互斥中断语义，保留中间值与快速重定向，不改布局/玻璃样式/手势阈值。
- 新增真实Compose回归：正常分页、快速重定向及仅保存settled分类，左右手势原生吸附，指示条中间值/连续目标合并。原惯性/导航/光效回归继续；实际横滑流畅度需用户更新后确认，未编造FPS收益。
- Animeko实查CollectionPage与详情/日程等也有KMP commonMain Pager，不能标不适用；它采用独立LazyPagingItems/状态和跨平台Coroutine，不能直接引入本JVM System.nanoTime helper。其同类时钟适用性待Android专项证据/平台实现评估，Tachiyomi分类数据改动不直接移植；本轮记录待确认，未额外构建第三款。

- 0083补测试夹具：首轮UI回归的左右横滑/连续切换通过，指示条中间值失败，未进入APK组装/发布。改用真实渲染的State与原生动画并排对照，先推进重组帧再验中间值/最终目标；保留严格中间值断言，生产逻辑不改。

## 2026-11-10：补齐普通滚动模式与设置监听生命周期

- 用户确认分类左右横滑“没啥问题”；新反馈是加筛选、改紧凑显示后折叠／展开仍卡。本轮源码确认两类缺口，不宣称已量出本次真机唯一根因或FPS提升。
- 0084与Anikku 0089复用既有AnimationFrameProtection，遍查app及presentation-core内原生LazyColumn/LazyRow/LazyVerticalGrid/LazyVerticalStaggeredGrid和verticalScroll/horizontalScroll：默认惯性统一接保护，涵盖书架普通紧凑/舒适/仅封面/列表、历史更新普通网格、浏览搜索、详情章节及空筛选分支；原生WheelPicker吸附也包装但不改策略。Scrollbar两个Preview除外，原有分类条/分页和全景保护保留。
- Mihon新增47处默认滚动、Anikku88处（含额外播放器设置/剧集不规则网格等），各加1处原生wheel吸附；只代理现有FlingBehavior，不改曲线、初速度、父级消费、取消或剩余速度，未新增帧源/采样器。解码、传统View阅读器和独立拖动sheet不重写。Anikku原有irregular grid与fork行为保留，共用新测试逐字节相同。
- LibraryViewModel/LibraryScreenModel原getDisplayMode每次组合读取都构造PreferenceMutableState并启动model scope监听；列数getter在方向重建时同样累积。改3个惰性稳定实例，仍响应外部设置变更并随模型结束取消，不更改设置key/持久化。普通列表滚动条padding缓存补direction/density键，避免视口配置变化后用旧像素值。
- 新真实Compose回归覆盖普通列表/快速列表/紧凑网格/时间网格/ScrollState在筛选缩量、双向甩动、宽窄视口、空与单项、恢复后继续滑动；另测通用代理重复时间戳保护、作用域/速度/消费和剩余速度透传。沿用必要CI选择器，原惯性时钟内核未变，不重复旧独立模型验证。
- Animeko commonMain也有原生滚动与分页，但依赖独立Paging/KMP状态，既有JVM保护不可直拷；其Android时钟适用性仍待专项证据，Tachiyomi PreferenceMutableState监听缺口不直接套用。本轮不扩构建第三款。

- 0085修正新增回归对原生时间网格空态的假设：空数据时可保留内部恢复锚点，检查实际layoutInfo空/单项输出，恢复后必须继续推进滚动。不改生产位置、不去掉恢复断言；第一轮其余5项新测试通过，仅此断言失败，未组装或发布。

## 2026-11-10：统一导航状态、面板安全区与折叠分页

- 用户对35反馈“舒服很多”，本轮改UI。补充偏好：多选沿普通书架，左取消/数量、中分类、右紧凑操作；搜索可加分类第二行，但相同组件高度固定、额外行用动画过渡。0086与Anikku 0091共用核心组件与6项Compose回归。
- NavigationTopAppBar统一紧凑窗口40dp、普通56dp、大字号64dp；操作容器随主栏40/48dp统一。搜索单行去掉正文式内边距；多选复用中间分类条并提升LazyRow state，保留选中指示和条内位置。搜索的分类行沿用同一40dp分类组件，以220ms尺寸/位移/透明度展开收回，不挤窄输入框；使用既有帧时间保护。普通长屏原两层栏不强制压成一行。搜索空查询也保留分类布局，非当前标签的残留查询不影响当前管理页高度。
- 图源/插件/迁移管理页通过原共享chrome owner固定导航，具体来源作品列表继续收起；Anikku feed仍可收起，feed批量选择保留中部分类与fork动作。未改已获正向反馈的惯性时钟内核/物理曲线或玻璃着色。
- AdaptiveSheet Dialog按自身窗口edge-to-edge处理，NavigationOverlayScope清主页面胶囊占位、滚动owner与旧窗口刷新坐标。手机面板背景贴底、下角归零，只在内容内加一次系统导航栏/IME联合安全区；保留顶部安全区、平板居中及两款原有BackHandler差异。消除decorFits+面板安全区重复留白及嵌套Scaffold继承主导航空间。
- 新用户复现：横拖分类不松手时折叠，外屏停半页。PagerViewportAlignment覆盖Mi3/An5个原生Pager，宽度变化用PreventUserInput取消旧拖动并更新最近有效整页，初次还原的半页也归整；只改高度（如搜索分类行/键盘）不取消横拖，空页数保护。不会重写惯性/触摸速度或依赖机型比例。
- 新回归实际渲染普通/多选/搜索主栏、分类行中间值/展开收回、面板贴底且底部24px仅一次、72dp主胶囊不继承、管理pin释放、手指仍按住时宽窄变化、原手势不续拖、新手势可用、高度变化不打断以及初始半页还原。机器几何不等于Pura X Max实拍，效果仍由安装反馈。
- 参考官方Compose搜索/布局动画/Insets资料：https://developer.android.com/develop/ui/compose/components/search-bar ，https://developer.android.com/develop/ui/compose/animation/quick-guide ，https://developer.android.com/develop/ui/compose/system/material-insets 。采用分层布局和尺寸+透明度过渡，保留本项目已验证的动画时间保护，并非直接替换成全屏SearchBar。
- Animeko没有本自定义胶囊占位/Toolbar分支；实查有独立Dialog系统栏处理和KMP collection/details Pager。其视口归整可用纯Compose方式独立评估（该helper不依赖JVM），NestedScrollable/窗口切换还需专项确认；不要将本项归整误写成因System.nanoTime不能移植。本轮不扩第三款构建。

- 0087首轮编译差异修复：移除已不使用的菜单图标导入（Mihon core不带该依赖）；共用面板测试改位置参数，兼容Anikku原enableSwipeDismiss命名，横拖测试位移按视口缩放。首轮两款未进入APK组装/发布，保留全部几何与拖动断言；生产布局/归整策略不变。

## 2026-11-10：共用面板进退、高低分页与批量操作栏

- 用户反馈36/49筛选面板遮罩与弹出时机错位、高到低分页突然缩小、下拉关闭距离过大；追加书架长按后的底部操作栏过高且响应慢。0088与Anikku 0093共用核心与7项Compose回归，安装前不声称真机通过。
- 根因：旧隐藏锚点用全窗口高度，短面板先在屏外走一段而原生dim已出现；嵌套列表release走不含距离/速度策略的旧settle路径；原Pager取可见页最大高度、外加animateContentSize只能在高页离场后缩小。新AdaptiveSheetState/Layout按实际面板高度移动，以可见比例同步遮罩，关闭完成才移除窗口；App Dialog关闭系统dim和窗口动画，返回/遮罩/内容按钮使用同一dismiss。平板保留居中淡入淡出，Anikku保留横屏600dp宽度和原API参数名，隐式关闭遵循App enableImplicitDismiss合同。
- 直接拖面板与嵌套内容同用原生FlingBehavior距离/速度判断：位移门槛min(56dp,面板25%)，短快甩也可关闭，小幅慢拖复位；内容未触顶时不抢列表滚动。入口可被用户拖动中断；退场屏蔽旧操作。顶部安全区在宿主、底部系统/IME联合安全区只消费一次，沿用36/49面板贴底与NavigationOverlayScope隔离。
- AdaptiveHeightPager在完整可用窗口约束下测自然高度，当前与目标页随手指位置插值并裁剪，不让测量依赖正在变化的可视高度；保留原保护惯性与宽度变化归整。TabbedDialog统一接入，覆盖筛选/排序/显示等所有调用。
- SelectionActionBar替代书架和章节共用底部操作栏的分散动画：去掉书架显式300ms延迟，180ms过渡，紧凑窗口40dp按钮+上下各4dp，其它48dp+各8dp，大字号独立扩容。保留长按识别、确认标签、1秒触觉/确认含义和系统手势区；退场操作与关联菜单不接受点击。确认权重动画接原帧时间保护。
- 复查全部AdaptiveSheet/TabbedDialog调用及别名；内容关闭回调转为动画请求，不把外部导航替换强行延后。补齐省略括号的原生LazyColumn/LazyRow保护（之前仅查带括号会漏），独立TrackerSearch/SettingsSearch主栏接共用尺寸。Anikku播放器MultiCardPanel的大标题与ExpandedControllerScreen双行标题有明确用途，保持专用设计；不是全部TopAppBar压成同一高度。
- 新回归：手机/居中遮罩-进退-回调时序、80px慢拖关闭、40px快甩关闭、24px慢拖复位、高低双向持指分页中间高度、选择栏64ms内开始且最终48px（不再300ms等待）。已有导航/折叠/惯性用例继续作为必要检查，不改原FlingFrameClock内核或玻璃着色。
- Animeko实查SubjectCommentsSheet/ViewAllSheet为Material3 ModalBottomSheet和独立KMP Dialog，不走本旧全窗口锚点/自绘dim/TabbedDialog最大页高路径，无相同自定义批量操作栏。纯Compose高度插值可按自身需求独立评估，不以JVM为由拒绝移植；其原生Sheet手势和窗口行为待专项复现，本轮不扩大第三款构建。
- 共用UI规则固化在档案docs/rules/apk-shared-ui.md，并从档案与本仓AGENTS触发加载，后续对话可定位共用owner及有意差异。真机验证：面板开关遮罩同步、高低双向持指变化与小距离/快甩关闭、长按批量栏及时且紧凑；确认内容列表仍能正常滚动。

### 同版补充：插件作品列表主栏与顶部恢复（0089）

- 用户追加插件浏览栏高度/玻璃不一、从下方回到顶部不恢复。确认为源码列表顶层Column实色盖住共用玻璃，普通原生LazyColumn/LazyVerticalGrid缺少书架FastScroll的边缘owner，且原只提交底部边界状态、顶部仅瞬时几何封顶。
- 紧凑窗口原热门/最新/筛选/An保存搜索横条并入主栏中间，来源名最大80dp，控件横滑可达，An批量模式以数量替代来源名。使用BrowsingToolbarTitle/FilterRow共用主栏高度和触摸空间；搜索保留完整输入，额外筛选行走AnimatedNavigationRow，长屏保留第二行。滚动位置提升、不删操作。去掉source/global-search在浏览chrome下的实色覆盖；非该上下文保持原实色fallback，不改玻璃shader。
- 普通source列表/网格切已有FastScrollLazyColumn/VerticalGrid，和全景/书架同边缘观察、滚动条与惯性保护；An entries高度/metadata/selection及分页访问保留。顶部与底部实测边界共同提交visible和动画终值，列表回首/程序跳回之后离开padding也不会还原旧hidden目标，继续不消费滚动。
- 首轮两款编译通过，新面板生命周期/高低持指/选择栏用例通过，3个内容拖动测试因Surface合并semantics而找不到body，尚未注入手势；仅定位加useUnmergedTree，保留全部断言。该失败包未发布。新增紧凑header40dp且末项可横滑点击、列表/网格回首离开spacer不回弹3项真实Compose回归；新交互总10项。

### 回归揭示的零速度收起与测试几何修正（0090）

- 第二轮内容慢拖失败是实际策略缺口：官方AnchoredDraggable computeTarget在velocity==0时直接closestAnchor，完全不读取positionalThreshold，因此静止松手仍需半屏。共用SheetFlingBehavior仅该分支按min(56dp,25%height)选目标并在原ScrollScope动画；直接/嵌套共用，非零速度仍原生判断，帧时间保护不变。
- 手势测试先越过实际平台LocalViewConfiguration.touchSlop，再验证80px慢拖/40px快甩/24px慢拖，距离断言保留。列表回首用例原Box仅height导致列表宽0、owner不激活，改实际卡片fillMaxWidth，并加入真实来源的零高prepend-loading slot；list/grid exact-start通过canScrollBackward确认0，避免首槽零高时漏边界。
- Anikku编译补原enableSwipeDismiss flag引用和溢出菜单Alignment导入；不删fork功能或改宽度。首两轮失败产物均未发布，保留全部10项交互回归和旧测试。

- 0091补Mihon TabbedDialog.MoreMenu仍使用的Alignment导入；该处与Anikku同需保留。第三轮182项通过/2项跳过/0失败，后续app编译在此单一导入失败、未发布；只重建Mihon，Anikku未变候选继续，交互实现与断言不改。

## 2026-11-11：筛选面板打开回归与章节操作栏上缘（0092）

- 用户37/50反馈“点筛选按钮都没面板弹出来”，另长按某一集后操作栏上缘希望稍高。共用修复与Anikku 0096同步，实际手机效果待新版本反馈。
- 原LaunchedEffect(drag, height>0, closing)创建于尚未测量的组合，但协程实际启动可能已在布局给出高度之后；旧false-key协程开始入场，readiness重组又取消它，finally令entering=false，隐藏位置observer会把尚未入场当作收起并dismiss。改在单个LaunchedEffect(drag, closing)内snapshotFlow.first等有效高度/offset，测量不重启入场；显式关闭和真正拖动中断、遮罩/距离速度规则保留。
- 新NavigationChromeSheetWindowTest走实际Compose Dialog窗口、与app相同edge-to-edge/dim/animation设置及NavigationOverlayScope；点击筛选按钮后检查可见与最终fraction、未自发关闭，内容关闭后连续再开3次，手机与居中两项。之前仅直接在Activity内容里测核心组件，不能代表真实弹窗首次布局时序；该盲区补齐，原有10项交互及其它必要回归保留。
- 仅MangaBottomActionMenu（章节/剧集选择）上padding+4dp：紧凑8dp、其它12dp；下padding仍4/8dp、按钮40/48dp和无300ms延迟保留。书架LibraryBottomActionMenu继续现有紧凑高度，避免一起抬高。
- Animeko没有此自定义AdaptiveSheet readiness key/observer链，独立Material3/KMP路径的上轮判断复用；本轮不改第三款。规则docs/rules/apk-shared-ui.md现有AGENTS入口继续加载，并补真实Dialog开关/重开验收范围。

## 2026-11-15：插件标题、第二行筛选及自然回首（0093）

- 用户希望插件名字体变大，热门/最近更新放回第二行并与书架第二行同高；自然滑回顶部时导航应随内容带出，避免空带。0093与Anikku 0097同步；本项替代先前插件标题/筛选单行压缩方案。
- BrowseSourceToolbar恢复正常AppBarTitle字号及可用宽度，移除80dp/titleMedium压缩标题。热门/最新/筛选/An保存搜索始终在第二行横滑，搜索和多选仍保持同样结构/高度，滚动状态与动作保留。BrowsingFilterRow与书架独立分类行、LibraryTabs和全局搜索共用browsingSecondaryRowHeight：紧凑40dp、普通48dp；主栏仍原40/56/大字64dp。An原外置分隔线改行内叠放，不额外增加1dp。书架单行分类与选中动画保留。
- 回首根因：插件全景直接调用PanoramaMasonry，旧边缘监听只装在FastScrollPanoramaMasonry；前轮补原生list/grid时误以为所有全景已有监听。现在观察下移到PanoramaMasonry的实际视口，带滚动条wrapper移除重复观察；所有全景随真实leading offset带回标题，顶部提交visible/动画终值，不再露出旧padding空带。普通列表/网格沿用已有保护，不改FlingFrameClock内核或导航手势阈值。
- 更新NavigationChromeBrowseHeaderTest验证正常22sp标题、两行80/104dp及分类/筛选40/48dp一致，末筛选仍能横滑点击。新增NavigationChromePanoramaHeaderTest两项：裸全景与书架fast wrapper在真实指针松开时记录正offset/回甩velocity，之后靠惯性到0，检查导航显示、首封面与header相接、离开顶部不回弹隐藏；不中途暂停指针以免丢失释放速度。旧面板/重开/分页/长按/性能必要回归保留。
- Animeko独立KMP collection/details导航，无本Bare/Fast PanoramaMasonry包装层差异；前轮实际源码判断复用，不照搬本补丁。现有AGENTS触发的档案共享UI规则更新二行策略与底层边缘owner，真机Pura X Max视觉/手感仍由安装反馈。

## 2026-11-15：内容让位、分类过渡与共用滚动条（0094）

- 0094与Anikku 0098同步。用户本轮明确希望导航展开时内容让位，但不要整页重排、消耗拖动或让惯性先慢后快；这项取代此前“内容完全不移动”的要求，仅适用于可收放的浏览视口。`BrowsingContentViewport`保持lazy constraints与scroll offset不变，以graphicsLayer跟随同一导航动画；扣除已有首占位，尾部限于真实剩余量，末项仍可达。固定导航/详情不套用内容位移，快速双向甩动、按次手势意图锁和帧时间保护内核保留。尚不能据机器回归宣称Pura X Max手感通过。
- 参考Chromium Browser Controls文档（https://chromium.googlesource.com/chromium/src/+/main/docs/ui/android/browser_controls.md）：控制栏和内容offset同步、活动滚动期间避免昂贵重排；只借鉴原则，不移植其浏览器多进程架构或消耗scroll delta的规则。结合AndroidX RecyclerView FastScroller及Compose Material3 Scrollbar源码，保留书架48dp可抓取thumb，短详情隐藏，未盲目改成所有页面的被动细线。
- `BrowsingPagerPage`按每页可见宽度合成首尾边缘对共享导航的约束，旧页只在最终settled后提交边缘显示状态；持指跨过半页不会先切内容、落位后才弹导航，取消则恢复。LibraryTab与TabbedScreen不再在settle时另做强制reset；空分类也注册边缘。所有书架显示模式和通用标签页接入。
- 共用list/grid/An irregular/masonry/timeline滚动条保留玻璃、触摸判定与淡出；逻辑位置归一化、同帧投影到实时导航轨道，不为导航动画每帧重启collector或独立追赶。抓住时只冻结输入换算、不冻结视觉轨道；新增分页用200ms残差衰减，普通滚动立即反映，按住时暂停残差动画。时间线使用像素scroll indicator，避免按首项index整格跳。Mihon来源全景补FastScroll wrapper；An来源已复用HarmonyPanoramaGrid，沿用其共用wrapper；普通来源/扩展/迁移/全局搜索共用FastScroll，reverse特殊列表保留原行为。
- 详情滚动条按章节/集数、真实视口与列数估计：章节行本身超过两个视口才启用，长简介不误触发；短详情隐藏、长列表仍可拖。手机/平板和An adaptive/fixed grid均接入，无Pura型号判断。
- 紧凑主栏与第二行统一36dp（原40dp），内嵌分类同步；普通56/48dp、大字主栏64dp保持。顶部安全区最多减2dp且不越displayCutout；正常22sp插件标题、横滑筛选、搜索/多选结构、选中条动画及详情透明色保留。
- 现有`*NavigationChrome*` CI筛选自动包含新增ContentViewport/FastScrollerProgress/PagerTransition测试；验证导航进度与内容位移、滚动状态/视口不变、首尾保护、追加分页连续而实际滚动不滞后、抓取换算、短详情阈值、持指翻页与取消；保留真实松手惯性回首、触摸/面板/性能必要回归。Animeko独立KMP状态/布局不适用本实现，复用前轮实际源码判断，本轮未扩展APK补丁。

### 0095：首轮CI回归补正

首轮未发布即被必要回归拦截：位置恢复时isScrollInProgress为false，新的滚动条没有被唤醒，原有本体grab测试落到了内容；改为仅对真实offset变化发显示信号，包含程序恢复，不因alpha/导航重组反复唤醒。保留原触摸/惯性测试原断言。新增分页测试用同钟对照分离衰减与实际滚动，分页拖动测试以真实viewport origin替代绝对0（Robolectric requiredSize超屏产生-65px起点）。原CI 43708698850失败但没有Release；修正后仍用本轮未发布的preview.40正式验证。

### 0096：限制阅读让位，避免反向快甩被整栏位移抵消

按用户“内容呈现最关键、不要大幅弹动、快甩不能先慢后快”的要求，最终方案采用小幅让位：上限为视口高度4%，最多24dp且不超过实际header；与导航同一曲线，扣首占位、保护尾部，不改变lazy约束/滚动delta/惯性。不是把完整栏高强加给页面，也不承诺完全清空玻璃叠层遮挡。导航完全隐藏/固定时不读取列表几何，避免惯性阶段多余layer更新。几何回归改验半程12dp/全程24dp及矮视口自动12dp。Mi首个修正版preview.40已通过并由正式流程发布（43709272051）；最终Mihon用preview.41/code3841，An第二轮43709243923主动取消且无53 Release，最终仍用53/code853。

## 2026-11-17：导航柔和让位、浏览横滑与详情续读（0097）

- 与Anikku 0101同源。用户反馈41/53导航展开时内容跟随不足、收放偏敏感且僵硬；插件第二行靠下；新增来源内容左右切热门/最新/筛选、首次筛选自动开面板、分页等待不自动开导航、详情左滑续读。本轮一个worker实现两款横滑/快照/历史入口，主代理复核共用逻辑并修导航/边界、接CI、签名核验发布。
- BrowsingContentViewport让位由视口4%/最多24dp调为6%/最多36dp；首占位按同一位移预算的比例扣除，修复近顶部把一段位移直接算成0的空区。仍保持lazy视口/scroll offset/惯性内核不变，首尾保护、隐藏与固定时不读几何；并不宣称完整清除玻璃叠层遮挡。
- 导航改为阻尼0.9的接近临界弹簧，保留已有速度映射并将渲染进度夹在0..1，柔和起步/到位和中途换向；原帧时钟保护不改。普通向下明确展开阈值18dp、接住快甩时24dp（原6/12）；收起18dp、双向快甩、一次手指只改变一次与首尾显露策略保持。
- BrowsingFilterRow只将整行内容上移2dp，36/48dp行高、主栏/下分隔线和横滑筛选触摸保留；来源与全局搜索共用。BrowsingPaginationBoundary以实际Paging append.endOfPaginationReached提供终点；等待、仍有下一页或append错误时tail为Infinity，不误判最终到底，手动展开与确认最终到底仍可用。
- 来源内容区横向松手切Popular/Latest/Filtered，双向且首尾不循环，跳过不支持的入口；搜索/多选/弹窗关闭，纵/斜滑/长按优先，折叠中断不误切。首次到筛选只开原sheet，取消不替换列表；应用才记录独立可变Filter快照，返回复用已应用条件与已访问Paging流，不预先加载别页。key实际LazyPagingItems切换时重置旧查询Lazy位置，避免长列表旧index顶到新短列表尾；An保存搜索/元数据保留。
- 详情左滑只在松手达距时异步查一次当前作品有效最近历史，章节缺失/无历史/读取失败回退原首未读，保留已存页码/播放进度；取消协程不吞，防重复启动。用户选章偏好问题未答时已明确先按“上次位置优先”执行；FAB原策略不变。两侧32dp或真实系统手势区不抢返回；章节行滑动、横向内容条、长按/多选/面板优先。An作为继续观看，沿用内/外部播放器选择，仅Episodes启用，Seasons保留单季入口，不装成漫画阅读器。
- 更新原导航/几何回归，新增SourceBrowseSwipe/DetailContinueSwipe/DetailContinueTarget与FilterSnapshot测试；两款CI增加app的NavigationChrome筛选并打印app失败报告。9份关键共用组件逐字节一致，保留fork适配；Animeko独立KMP架构不适用这些Tachiyomi组件，本轮不扩功能。真机手感与布局仍由用户安装反馈。

### 0098：首轮CI测试适配

首轮正式CI 43909776557未发布：Mihon上游未提供nightly单测任务，app快照测试改用已有testDebugUnitTest，Nightly仍只组装签名包；An保留原Preview测试。旧重建恢复测试仍断言6dp展开，更新为3+3未开、再12到18dp打开；收放端点保留真实Compose自动时钟，柔和起步改用TargetBasedAnimation确定采样，避免target尚未送入前手动推进时钟而误判。补渲染范围约束，不删端点/阈值/新手势测试；原新来源横滑6/详情横滑6/历史目标4/分页边界与其它An回归已通过，app单测在最终轮核对。

## 2026-11-17：真实横向分页与返回位置修复（0099）

- 用户实测上一版来源浏览进入详情再返回丢位置、横滑没有拖动动画。移除依赖临时LazyPagingItems对象的key；来源、模式、query revision作为SaveableStateHolder稳定键，只有新查询重置位置；每个模式复用已访问Paging流，迁移/推荐的单列表接口保留同缓存。
- 来源内容改真实HorizontalPager，和书架共用帧时钟保护的fling、宽度归位和BrowsingPagerPage导航owner；拖动时两页同时移动，松手落位才提交模式，首尾不循环，不可见邻页不发请求。未配置筛选到位后打开原面板并回弹，取消保留原列表，应用后动画进入筛选。
- 详情改真实双页滑动：详情/既有LoadingScreen一起跟手，短拖、取消回弹，落位后才异步选取有效最近历史/首未读并进入原Reader或播放器。保留两侧系统返回边缘、章节行/横向条/长按/多选优先；Activity接管后在stop/return复位，失败不滞留加载页；宽度变化取消半拖。FAB策略不变。
- 与Anikku 0103的共用组件和真实Compose位移/生命周期回归保持逐字节一致。Anikku仅Episodes续播，保留saved searches/metadata/内外播放器；Mihon沿原ReaderActivity转场。Animeko独立KMP架构沿前轮实查，不套用本实现。
- 检查聚焦真实持指位移、松手/取消/筛选以及list/grid/panorama完全离开重建且Paging身份变化后的精确位置恢复。格式检查本地完成，Android编译与回归由现有CI执行，真机手感待安装反馈；版本、run、签名和SHA以档案现状/本轮核验记录为准。

### 0100：可见加载页与完整恢复回归

详情保留原页供返回，但只有邻页确实可见时才绘制既有加载动画，避免屏外无限spinner；可见性用derivedStateOf，不因每个拖动像素重组内容。首轮CI已编译核心，真实来源持指/松手/筛选与详情主要手势通过；为这处修正主动取消且未发版。新增恢复测试三项曾超时，使用与生产cachedIn相同的回放语义重建Paging presenter并加阶段诊断，保留完全销毁/重建和精确index/offset、每模式/新查询断言；生命周期测试显式模拟真实Activity pause接管，另测外部启动没有离开时回到详情，不放宽位移断言。最终以通过CI/签名APK和公开更新索引为准。

### 0101：快速返回再续读与恢复宿主

第二轮CI精确日志定位：详情第一次返回后快速再左滑时，兜底delay阻塞settled observer，可能合并掉中间page0而漏第二次完成事件；兜底改独立可取消job，返回/销毁一并取消，原连续两次启动断言保留。恢复三布局并非Paging为空：诊断为source恢复后整个lazy页未组合（presented为空），fixture先把Android根内容清空使宿主可变0尺寸；现在固定宿主视口模拟真实详情承接，来源子树仍完整销毁/保存/新registry重建，显式等layout后精确验anchor。第二轮失败均无Release，原数据回放推测不替代此阶段诊断。

## 2026-11-17：下载存储恢复与本地HLS兼容（0102）

- 用户在Anikku54的MissAV下载失败/反复重试，日志有loopback /m3u8的ffmpeg INVALIDDATA、分片超时/503，以及.mkv.anikku与.mkv (1).anikku双文件后永久重试。原始含链接的日志不入仓。两款共用UniFile在目标删除失败时停止，不继续create同名制造(1)；以真实复制字节数/目标长度验证，元数据0时保留原文件并报错重试。
- Mihon只同步共用存储安全护栏，既有UniFileExtensionsTest两份成功fake报告实际长度，并将这组必要单测加入正式CI。没有Anikku的FFmpeg/视频代理下载链，不移植视频专用策略。
- 来源完整恢复测试改两款均支持的旧Compose测试入口，保留固定宿主/来源完全销毁、精确anchor和新Paging身份断言；An第三轮编译发现v2 API不存在，未发布55，本次不再假设两款Compose版本相同。Mihon43浏览修复已通过并发布；最终Mihon44包含共用安全护栏，Anikku55合入浏览与下载修复，APK/回归/签名/索引证据见档案。

## 2026-11-17：下载保活与单项恢复（0103）

- 下载工作独占流式静音音轨与唤醒锁，在取消/异常时释放并等待写入结束；负写入/连续零写入重建，稀疏心跳记录亮屏、idle、播放头和唤醒锁状态。原始静态音轨出现超时报错，但日志尚不能确认卓易通熄屏冻结的全部原因，真机熄屏持续下载待验；原共用BackgroundKeepAlive的书架更新路径未改。
- WorkManager请求用APPEND_OR_REPLACE保持当前前台所有者，并接住恰逢退出的继续请求；已运行任务也附着保活。空队列成功退出，避免后继依赖失败；恢复队列完成后再启动。不能将此前REPLACE概括为“每次追加必取消”，旧自动启动还受wasEmpty条件约束。
- 每项独立网络速度、暂停/继续按钮、重新下载菜单；暂停状态持久化。单项控制先cancel/join旧写入，不暂停其他任务；继续更新地址并保留完整缓存，重下仅清理本项可识别临时数据，保留正式下载和未知文件。排序不顺带恢复暂停项，全局开始才恢复全部。新增字符串仅各自base资源。
- 三份音频/速度helper与AudioPump回归在两款逐字节一致。Android编译、必要单测与签名发版走现有CI；实体屏幕关闭、SAF容量、速度和窄屏操作由安装反馈闭环，不用主机测试冒充真机验证。

- Mihon为图片页下载，没有视频FFmpeg链；继续保留已完成编号页并重取页列表，重下绕过章节图片缓存，旧临时页仅在匹配Content-Range且完整时追加，地址更新不拼接不同内容。已完成库内文件不删；首次作品父目录创建短互斥，网络下载仍并行。
- 单项任务以chapterId管理，控制范围外任务继续；取消/删除路径不把其余项目遗留成暂停。新增真实等待写入退出、Range完整性与临时目录保护、速度和暂停持久化回归。Anikku的HLS媒体专用修复不移植，Animeko为独立KMP下载链，本轮不改。

### 0104：并发任务明确按键查找

首轮45的44126090488在生产Kotlin编译时拦下ConcurrentHashMap的`in`运算符（可能调用containsValue）；改明确containsKey，不改变调度语义。该轮未发Release，保留回归断言后重新构建45。

### 0105：暂停持久化夹具适配协程来源查询

第二轮44127172010生产编译通过，在新增测试发现Mihon SourceManager.get为suspend，与Anikku不同；夹具使用coEvery，其余断言保留。未发版45，不改变生产代码。

## 2026-11-18：熄屏反馈后的原生播放保活（0106）

- 用户反馈Anikku59熄屏仍停下载。日志4确认流式音轨与任务仍在、wakeHeld=true，54.424s间播放头仅推进35840帧/4.480s，期间下载日志同步断档，无前台结束/网络阻断记录。可定位到现有保活没防住宿主/音频调度暂停，不能把stream/wakelock显示活动当真机通过；Android侧interactive一直true也不能当未熄屏证据。其他卓易通有声播放用户尚未对比。
- 下载专属保活改由系统MediaPlayer循环本地30秒全零PCM WAVE，准备异步且15秒有界、独立Looper承接媒体回调；native循环不需App每80ms续写。保留唤醒锁，新增MediaSession播放状态、通知token及暂停/停止沿原下载暂停API；不申请音频焦点。可出现系统播控入口，保活停止即释放会话/播放器/接收器/线程。原书架更新BackgroundKeepAlive不改。
- 屏幕开关/解锁广播、batteryExempt、原生playing/position、elapsed/uptime调度间隔进入稀疏日志；长断档醒来立即记录。此为有依据的新候选，尚不能承诺卓易通熄屏限制已绕过。参考Android官方MediaPlayer后台播放/setWakeMode及MediaSession文档，未新增依赖或接入原生鸿蒙API。
- 音频helper与生成器、恢复/WAVE回归在Mi/An逐字节一致；波形检查标准头、完整时长与全零样本，原4项取消/资源释放/重建回归适配native检查。最终必要CI/签名/版本和更新索引见档案；后台效果由真机安装反馈闭环。

- Mihon只同步已确认相同的保活实现；图片下载没有FFmpeg/TS链，不移植媒体封装补丁。Animeko独立KMP/mediamp及静态helper已复核，本次无其同设备新反馈，不强套下载会话。

## 2026-11-18：来源设置弹窗恢复（0107）

- Anikku 61 日志确认 AndroidX 输入弹窗早于来源设置项恢复，Activity 启动绑定时崩溃。Mihon 同样使用 PreferenceFragmentCompat 且异步填充插件设置；与 Anikku 0116 共用存在性和类型保护，在 Activity STARTED 前撤掉已失效的内置弹窗。可用弹窗与已保存配置保留。
- 回归覆盖缺失输入项立即移除、仍可用的对话框保留和非来源弹窗。Anikku 0115 的本地视频分片留存仅适用于其 HLS 下载，Mihon 的漫画图片队列沿用现有路径。

### 首页胶囊与列表底部（0108）

手机首页首帧就按胶囊内容高度、系统手势区域与外边距预留列表末尾空间。侧边导航和全屏子页面由各自的布局处理。回归覆盖滚到底后进入设置并返回，以及已有父级安全区时调整胶囊高度。Anikku 的同源适配为 0128。

### SyncYomi v2 漫画书架（0109）

漫画同步的冲突处理在专用的 SQLite 快照、变更时间记录和事务恢复中实现。已读和页码作为阅读进度一起更新，书签单独比较时间。普通文件备份继续调用上游恢复入口。漫画和 Anikku 视频分别使用各自的 SyncYomi API 密钥，请勿清空旧密钥的数据来测试。

签名构建前运行 `MangaSync*` 和 `SyncYomi*` 测试。端到端用例通过 `scripts/with-test-syncyomi.py` 启动仅监听本机的 SyncYomi 1.7.4，让两套独立的 Mihon SQLite 书架往返同步。测试结束自动清理临时服务和数据。

## 2026-12-15 适配 Mihon v0.21.3

- 按 series 应用 108 张补丁。0005 在保存 CBZ 开关后插入卓易通保活设置。上游已移除下载时切长图的选项和实现。
- 上游用 Compose 的 DownloadQueueList 替代 DownloadHolder 和 XML 布局。0010 直接收集条目状态，显示失败原因。0103 把单项暂停、继续、重新下载及网速接入新列表，拖动排序后仍按章节 ID 操作。下载器沿用原有暂停存储和断点恢复流程。
- 0057 与后续时间线补丁共同保留历史卡片的 24 小时时间，0084 适配 WorkerInfoScreen 的上游改动。
- 发布基线为 v0.21.3。用同一份补丁对稳定版浅克隆和完整历史分别执行 prepare-source.sh，版本提交前的源码树一致。上游 main 另有下载缓存改动，0001 仍在预警。
- 0110 在数据库事务内收集分批备份流，导出来源时传入去重后的 ID 集合。回归测试覆盖 101 本漫画跨两个批次的快照，保留真实双书架同步测试。
