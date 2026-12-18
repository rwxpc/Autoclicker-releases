# 自动点击工具 · 公开发布仓

本仓库**仅用于分发版本信息（版本号、更新日志）与 exe 安装包**，不含任何源码。
源码维护在私有仓库 `rwxpc/Autoclicker`，不对匿名访问开放。

## 仓库内容

| 路径 | 用途 |
| --- | --- |
| `version.json` | 机器可读的最新版本信息：版本号、tag、发布日期、更新日志摘要、exe 文件名/大小/哈希与下载地址 |
| `CHANGELOG.md` | 人可读的完整更新日志（按版本倒序） |
| `README.md` | 本说明：下载方式、版本信息约定、与源码仓的协作方式 |
| `.gitignore` | 排除本地 exe 与临时文件，保证仓库只留文本版本信息 |
| **Releases** | 每个版本一个 tag + Release：正文即该版更新日志，V5.17 起每版附两个专用附件 `AutoClicker_Vx.y.exe`(for-win10) 与 `AutoClicker_Vx.y_Win7.exe`(for-win7) |

> exe **不提交到 git 树**（单文件约 46 MB，且无源码级版本管理价值），一律通过 Release 附件分发。
> 程序内「🔄 检查更新」请求的是本仓库的 `releases/latest` API，因此本仓库的 Release 是版本分发的**唯一权威来源**；`version.json` / `CHANGELOG.md` 是与之同步维护的镜像，供人工查阅与将来扩展使用。

## 下载

- 最新版：https://github.com/rwxpc/Autoclicker-releases/releases/latest
- 版本列表与更新日志：https://github.com/rwxpc/Autoclicker-releases/releases
- 单文件免安装，启动时自动请求管理员权限。**按系统选择附件**：
  - `AutoClicker_Vx.y.exe` — **for-win10** 版，适用于 Windows 10/11；
  - `AutoClicker_Vx.y_Win7.exe` — **for-win7** 版，适用于 Windows 7 SP1（需已安装 KB2533623 / UCRT）。
- 两个版本功能一致但运行时不同：for-win10 版内嵌 Python 3.13，for-win7 版内嵌 Python 3.8（最后一个支持 Win7 的 CPython）。程序内「检查更新」会自动挑选与自身匹配的附件，不会跨平台误装。
- 附件名统一为 ASCII 形式（GitHub 会规范化中文/全角括号文件名），下载后可重命名为「自动点击工具（图识别与坐标点击）Vx.y.exe」或带 `for-win7` 的中文名。

## 与私有源码仓的协作

```
rwxpc/Autoclicker (private)            rwxpc/Autoclicker-releases (public)
┌──────────────────────────┐          ┌────────────────────────────────┐
│ 自动点击工具V3.1_源码.py  │          │ version.json / CHANGELOG.md    │
│ _build_release.py         │  构建→   │ README.md / .gitignore         │
│ README / 说明 / docs      │  ──────> │ Releases: tag + 更新日志 + exe │
│ tag v5.8 / v5.9 (历史)    │  发布→   │ tag v5.10 ... v5.17            │
│ v5.17 for-win10 / for-win7   │
└──────────────────────────┘          └────────────────────────────────┘
       仅开发者可见                          匿名可读、程序可读
```

- 源码只在私有仓提交与打 tag；私有仓**不再对外分发 exe**（改私有后其历史 Release 匿名不可访问，仅保留作内部归档）。
- 发布仓不建分支、不放源码，只接收「版本信息文本 + Release 附件」两类内容；每次发版由本地构建脚本产出 exe 后，通过 GitHub API 上传为 Release 附件，并同步更新 `version.json` / `CHANGELOG.md`。
- 程序里写死的两个常量指向发布仓：
  `UpdateCheckDialog.API_URL = https://api.github.com/repos/rwxpc/Autoclicker-releases/releases/latest`、
  `RELEASES_URL = https://github.com/rwxpc/Autoclicker-releases/releases`。
  源码仓改名/换地址不影响更新检测；发布仓若改名则必须升版并重新构建 exe。

## 版本信息约定

- tag 形如 `v5.17`，与 exe 文件说明中的 `Vx.y`、版本资源 `x.y.0.0` 一致；同一 tag 下用 `for-win10` / `for-win7` 区分两个专用附件，Win7 版 exe 的标题、托盘、互斥锁与文件说明也带 `for-win7`。
- 程序用 tag 的 `tag_name` 归一化为 `(主, 次)` 与本机窗口标题里的 `Vx.y` 比对；相等显示「已是最新版」，不等显示「有新版本」。
- 下载链接优先取 Release `assets` 中与自身版本匹配的 `.exe` 的 `browser_download_url`：Win7 专用版只取含 `_Win7` 的附件，主线只取不含 `_Win7` 的原版附件；若无匹配附件则回退到 Release 页面 `html_url`。
- 请求带 10 秒超时，子线程执行 + 信号回主线程，不阻塞界面；失败显示「检查更新失败，点击重试」。

## 版权

任我行电脑工作室 · RWXPC8
