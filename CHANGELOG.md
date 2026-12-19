# 更新日志（CHANGELOG）

Aurora Music 的所有重要改动都会记录在这里。
格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

## [未发布]

### 仓库维护（不改变软件功能）

- 2026-10-29：仓库呈现全面升级：极光头图、新版 README、文档中心、Issue / PR 模板、仓库简介与话题标签
- 2026-10-29：内部优化：IPC 发送方校验补强、本地保存失败时给出提示并记录诊断、密钥存储方式如实标注、远程媒体令牌改为随机生成、列表选中性能优化、依赖小版本更新
- 2026-10-31：README 大优化：新增项目信息面板与「版本特色」专区（五个版本逐版特色卡），下载区同步至 v0.4.0 稳定版，功能亮点补齐 v0.3.1 / v0.4.0 条目，文档中心补齐 v0.3.1 / v0.4.0
- 2026-12-19：仓库同步至 v6.0.0 / v5.0.0：README 下载区、版本表、项目信息与文档中心更新，package.json 版本号对齐 6.0.0
- 2026-11-02：仓库同步至 v0.4.2：新增 [0.4.2] / [0.4.1] 条目，README 项目信息、下载区与「版本特色」专区补齐两个新版本（共七个版本逐版特色卡），文档中心补齐 v0.4.1 / v0.4.2 附带文档

## [6.0.0] - 2026-12-19

没有新功能，改的是一处接缝：渲染层与桌面桥之间的边界收成唯一注入点，桌面行为逐字不变。完整说明见 [v6.0.0 发布页](https://github.com/virtux712-beep/Aurora-Music/releases/tag/v6.0.0)。

### 改进

- **桥接注入点收拢**：渲染层 8 个文件、32 处直连 `window.aurora` 收成 `src/renderer/src/services/aurora.ts` 一处；补齐 cache / database / backup / diagnostics / httpApi / update 六个服务，设置页 16 处直连全部改走服务
- **新增静态检查**：`pnpm check:bridge` 锁住「只有注入点能碰桥」，`pnpm check:shared` 禁止 shared 层出现 node/electron/process/Buffer 等；两条均以种违规文件验证会被拦下
- **移植结构准备**：音源访问策略下沉 `src/shared/sourcePolicy.ts`（安全边界全宿主共用一份判断）；平台能力表 `src/shared/capabilities.ts` 收敛散落的平台判断，Windows 页面逐字不变

### 质量

- 打包套件 310/310 一条未改全绿；smoke 297 条 / 12 组；vue-tsc、tsc(node)、eslint、check:bridge 全过

### 发布资产

- 安装版 `Aurora-Music-Setup-6.0.0-x64.exe`（83.1 MB）、便携版 `Aurora-Music-Portable-6.0.0-x64.exe`（82.6 MB）、完整包 `aurora-6.0.0.zip`（168 MB，含源码包 2.49 MB 与使用手册 / 发布说明 / 版本对比文档）
- 附 `SHA256SUMS.txt`（覆盖完整包内全部 8 个文件）与发布包 `README.md`

## [5.0.0] - 2026-12-19

正式大版本（同日先于 v6.0.0 发布）：在 v0.4.2 可靠性基础上补完界面体系与内容入口，三套沉浸视觉接到真实音频分析。完整说明见 [v5.0.0 发布页](https://github.com/virtux712-beep/Aurora-Music/releases/tag/v5.0.0)。

### 新增

- **UI 2.0 设计系统**：独立设计令牌层 `ui2.css` 统一圆角、间距、表面、发丝线、舞台色、玻璃层级
- **主题编辑器**：设置 → 主题中心 → 编辑当前主题，可改名称 / 强调色 / 页面背景 / 面板色 / 正文色，保存为新自定义主题并立即切换
- **全局快捷键**：播放 / 暂停、上一首、下一首，支持录制组合键、冲突检测、Esc 取消、恢复默认、持久化
- **桌面歌词高级排版**：左 / 中 / 右对齐、双行开关、逐字动画开关、描边强度 0–3px，实时同步无需重启
- **歌单导入**：JSON / 文本文件与 LX 分享链接，导入前预览可匹配与缺失数量，单曲失败不拖垮整单
- **在线批量下载**：音源歌单页、榜单页「下载全部」逐首进入真实下载队列
- **窗口状态记忆**：位置、尺寸、最大化状态持久化，恢复时校验落在可见屏幕内

### 修复

- 频谱「先开页面、后播放」时空白；频谱 attach 并发覆盖；胶片颗粒暂停后仍抖动；唱片暂停时仍宣称实时数据
- 主题编辑器把 rgba 主题色存成黑色；桌面歌词字体 / 背景不透明度 / 始终置顶三项设置无入口；桌面歌词进度条冻结

### 质量

- 包体回归 308/308；运行时依赖 0 增 0 删 0 升级；覆盖安装保留曲库、收藏、歌单、历史、主题与设置

### 发布资产

- 安装版 `Aurora-Music-Setup-5.0.0-x64.exe`（83.1 MB）、便携版 `Aurora-Music-Portable-5.0.0-x64.exe`（82.6 MB）、完整包 `aurora-5.0.0.zip`（168 MB，含源码包 2.47 MB 与使用手册 / 发布说明 / 版本对比文档）
- 附 `SHA256SUMS.txt`（覆盖完整包内全部 8 个文件）与发布包 `README.md`

## [0.4.2] - 2026-11-02

升级版 · 无界沉浸版。基于 v0.4.1，把注意力放到最后一层边界——窗口本身：窗口控制默认消失、需要时浮现，窗口区域与播放空间融为一体。完整说明见 [v0.4.2 发布页](https://github.com/virtux712-beep/Aurora-Music/releases/tag/v0.4.2%E5%8D%87%E7%BA%A7%E7%89%88)。

### 新增

- **无界窗口控制**：移除原生 `titleBarOverlay`，由 renderer 接管顶部 36px 全宽透明热区；播放详情页默认隐藏最小化 / 最大化 / 关闭按钮，鼠标移入热区 180ms 淡入、移出淡出，键盘 focus 同样可见；按钮 46 × 36px，关闭按钮 hover 使用 Windows 红色 `#c42b1c`
- **自定义窗口拖动**：顶部热区保持 `no-drag` 以免吞掉 hover；pointerdown 记录屏幕坐标，pointermove 经受信任 IPC 移动窗口并以 requestAnimationFrame 节流，主进程按当前显示器 workArea 限制边界；双击顶部空白最大化 / 还原，最大化状态实时同步图标，关闭仍走关闭到托盘逻辑
- 发布附带文档：`USER-GUIDE-0.4.2.md`、`RELEASE-NOTES-0.4.2.md`、`SHA256SUMS.txt` 随发布页提供

### 改进

- **播放详情页质感**：顶部歌曲信息胶囊加宽，标题 14px / 650 字重、歌手副标题 11px；右侧制作人员名单最大阅读宽度 720px、行高 1.85；播放栏歌名 13px、歌手 / 专辑 11px 并提供完整 tooltip；进度条、音量条增加键盘焦点环；`undefined / null / 空字符串` 统一中文兜底
- **色彩统一**：窗口区域、播放详情页、底部播放栏共享同一套 night-stage 色彩逻辑，不再是三种深色拼接
- 完整保留 v0.4.1 的在线音乐、真实歌单与快速切歌守卫等全部能力，支持从 v0.4.1 直接覆盖升级

### 质量

- 窗口控制专项 3/3 通过：renderer 接管三按钮与热区、IPC 真实最大化并还原、歌词页按钮默认隐藏且热区移入淡入 / 移出淡出
- 包体 smoke 套件共 301 项；最终复跑 300/301，唯一剩余项为歌词自动滚动位置的环境采样波动，功能断言全部通过
- smoke:theme 91/91、smoke:visual 88/88、check:a11y 8/8、release:verify 6/6；typecheck、lint、build 通过

## [0.4.1] - 2026-11-02

稳定版。以「在线音乐体验」和「播放可靠性」为核心的质量升级：在线音乐页从“能搜索”升级为可浏览、可发现、可进入歌单的入口。完整说明见 [v0.4.1 发布页](https://github.com/virtux712-beep/Aurora-Music/releases/tag/v0.4.1%E7%A8%B3%E5%AE%9A%E7%89%88)。

### 新增

- **在线音乐页发现 / 榜单双模式**：紧凑工具栏集中标题、搜索框、模式切换、搜索模式与平台 Tab，移除在线页不需要的全局 Header；发现模式以自适应卡片网格浏览各平台实时榜单（宽屏 3 列、1180px 以下 2 列、760px 以下单列），点击卡片进入对应榜单
- **双筛选**：按音源筛选（全部音源 + 五家平台）与按榜单类型筛选（飙升 / 热歌 / 新歌 / 原创 / 热评 / 抖音，及华语 / 粤语 / 欧美 / 韩语 / 日语 / ACG / 说唱 / 电音 / 古典），支持跨平台比较同类榜单
- **真实音源歌单**：发现页读取已安装音源的真实 `SourcePlaylist`，卡片展示封面、创建者、曲目数、播放量；点击进入歌单详情，支持播放全部与 TrackList 播放 / 下一首 / 收藏 / 加歌单 / 下载；音源没有歌单能力时自动回退平台榜单
- 发布附带文档：`USER-GUIDE-0.4.1.md`、`RELEASE-NOTES-0.4.1.md`、`SHA256SUMS.txt` 随发布页提供

### 改进

- **快速切歌守卫**：新增 `playToken` + `loadedTrackId` 双守卫，旧 `element.play()` 的失败不再把错误写到新曲目上；旧 deck 的 `error / ended / pause / waiting / playing / timeupdate` 事件全部校验当前曲目，不会串到新曲目
- **播放详情页色彩统一**：新增共享舞台色变量（`--stage-accent / --stage-ink / --stage-surface / --stage-text / --stage-muted / --stage-line`），顶部、舞台、标签、底部播放栏统一 night-stage 色系，封面同色系光晕与标签收色
- **可读性与兜底**：平台别名增加真实服务名 tooltip；热门曲风与搜索历史分组展示并补空状态；TrackList 与播放栏对 `undefined / null` 标题、歌手、专辑做中文兜底并提供完整 tooltip；播放进度条扩大可点击热区并补充焦点反馈

### 质量

- smoke:app 298 项全量通过，新增在线页断言（发现卡片存在、发现 / 榜单切换）
- 在线页实测渲染发现卡片 40 张

## [0.4.0] - 2026-10-31

稳定版。基于 v0.3.1 的质量与稳定性升级：播放可靠性、音源并发、歌词一致性、安全边界与性能诊断收口。完整说明见 [v0.4.0 发布页](https://github.com/virtux712-beep/Aurora-Music/releases/tag/v0.4.0%E7%A8%B3%E5%AE%9A%E7%89%88)。

### 新增

- **播放倍速**：0.5× / 0.75× / 1.0× / 1.25× / 1.5× / 2.0× 六档；双 deck 同步倍速、保持音高，重启后保留
- **睡眠唤醒恢复**：系统睡眠时暂停，只有睡眠前正在播放才在唤醒后恢复，原本暂停不会自动播放
- **输出设备恢复**：输出设备断开后自动回退系统默认输出并持久化
- **单实例运行**：第二实例聚焦已有窗口并退出
- 发布附带文档：`USER-GUIDE-0.4.0.md`、`RELEASE-NOTES-0.4.0.md` 随发布页提供

### 改进

- **聚合搜索**：单音源截止时间，单个音源不返回时给出 TIMEOUT 结果行，不再拖死整个搜索；同一音源搜索结果自动去重，重复项补齐缺失封面、音质和播放地址；渲染层平台与音源结果同步去重
- **歌词一致性**：快速切歌增加 request-token + track id 双守卫，旧歌曲歌词不会落到新歌曲下；导入保存期间切歌不会采纳旧结果
- **音频链路**：修复 CORS / Range / WebAudio analyser 读不到音频能量的问题，频谱在跨域场景不再恒为 0

### 安全与性能

- 依赖升级：music-metadata 11.15.0 → 11.16.0、source-map-js 1.2.1 → 1.2.2；`npm audit --omit=dev` 为 0 vulnerabilities（v0.3.1 时有 2 个已知漏洞）
- IPC sender 增加 renderer URL allowlist（此前只校验顶层 frame）
- 帧计数按 rAF serial 去重；帧率 / 焦点变化立即同步诊断镜像；频谱、唱盘暂停后释放 rAF

### 质量

- 源码回归 295/295 × 3 轮
- smoke:sources 150/150、smoke:media 26/26、smoke:audio 69/69、smoke:lyrics 84/84
- check:idle 5/5、check:focus 13/13、check:maintenance 35/35、check:a11y 8/8、check:icons 18/18
- typecheck、lint 通过；npm audit 0 vulnerabilities

## [0.3.1] - 2026-10-31

基于 v0.3.0「视觉与主题 2.0」的体验收口版本：不扩大功能边界，重点把页面动效、沉浸歌词、频谱 / 唱盘、设置页、主题中心和状态组件做一致、做完整、做可验证。完整说明见 [v0.3.1 发布页](https://github.com/virtux712-beep/Aurora-Music/releases/tag/v0.3.1)。

### 新增

- **动效令牌体系**：列表 / 设置 / 歌词三套动效节奏（fade + rise、fade + scale、独立 Teleport 入场）；动效时长与缓动统一迁移到 `--dur-*` / `--ease-*`；新增 `check:motion` 禁止裸写动效时长和缓动；真实路由切换采样单帧 ≤ 120ms、无 long task
- **语义阴影与状态组件**：新增 `--shadow-panel` / `--shadow-float` / `--shadow-player` / `--shadow-dialog`；统一 `EmptyState` / `LoadingState` / `ErrorState`；42 项 UI 属性迁移到语义 token
- **设置页分区导航**：5 组 sticky 分区、14 个锚点
- **主题中心诊断**：新增「复制为自定义主题」；主题卡提示缺少 token / 氛围配方缺失 / 对比度低，坏主题可展开查看具体原因；新增 `check:accent` 主题色使用审计

### 改进

- **沉浸页与歌词**：顶部只保留一个「更多」入口；页内控制新增可拖动进度条；已唱 / 当前 / 未唱层级重做；逐字填充改用音频元素连续时钟，不再受 4Hz `timeupdate` 阶梯影响；seek 后当前行、逐字填充和滚动位置保持一致
- **频谱与唱盘**：频谱改对数频段（低频增益 1.28 → 高频 0.78）、快起慢落 + 峰值保持；唱盘新增 lead-in groove、locked run-out 与标签印刷，唱针短线性过渡、暂停自动抬起；暂停 / 低能耗释放 rAF
- **可访问性**：歌词导入等动态弹窗接入焦点捕获、Tab 循环、关闭后焦点归还；主要路由自动审计 8/8 通过；核心控件统一 SVG 图标和可访问名
- **侧栏 / 顶栏 / 播放栏 / 队列 / 弹窗**：圆角、间距、阴影统一到 token

### 质量

- smoke:app 290/290 × 3 轮
- smoke:theme 90/90、smoke:visual 88/88、smoke:lyrics 83/83
- check:a11y 8/8、check:icons 18/18、check:features 9/9（52/52）
- check:motion、check:accent 通过；release:verify 6/6

## [0.3.0] - 2026-10-30

视觉与主题 2.0。完整说明见 [v0.3.0 发布页](https://github.com/virtux712-beep/Aurora-Music/releases/tag/v0.3.0)。

> 发布时状态：0.3.0 候选版（当时最终 3 轮 `smoke:app` 尚未全绿）。该状态已结束：v0.3.1 完成视觉一致性收口（smoke:app 290/290 × 3），v0.4.0 已发布稳定版。

### 新增

- **主题系统 2.0**：10 套内置主题（极光、星河入梦、晚秋拾叶、潮汐晨光、烟雨江南、落日长歌、深海回声、晨雾森林、霓虹雨夜、纸上月光）；Theme Schema v2（动效配方、玻璃 / 阴影层级、歌词默认效果、胶片显示参数、图标色调、布局密度）；旧 v1 用户主题继续兼容；主题中心支持实时迷你播放器预览、正文对比度不足提示、导出当前主题、复制主题 JSON、用户主题导入 / 删除
- **统一 SVG 图标**：播放栏、侧栏、顶栏、曲库行、队列、歌词页、搜索页、迷你播放器、桌面歌词、曲目工具、批量标签、歌单选择、下载、收藏、歌单、toast；不再依赖 `▶ ⏮ ⏭ ✕ ♡` 等 Unicode 字形表达核心操作
- **胶片模式**：独立开关，不依赖主题；胶片颗粒、暗角、上下遮幅、暖色 / 冷色 grade、轻微门闪、24 / 30fps 视觉节奏；暂停时冻结，低能耗自动关闭颗粒与门闪
- **歌词效果**：新增「霓虹」预设；用户可覆盖歌词效果（跟随主题 / 聚焦 / 纸张 / 水波 / 水墨 / 胶片字幕 / 霓虹）

### 改进

- **动效与 UI**：统一设计令牌（间距、阴影、玻璃层级、时长、缓动）；页面进入动效（opacity + translate）尊重 `prefers-reduced-motion`，低能耗模式自动降级；全局按钮按压缩放、焦点环统一；1060px 以下播放栏压缩次要元素；主要弹窗焦点捕获 / Tab 循环 / 关闭后焦点归还
- **沉浸播放页**：顶部显示当前歌曲 / 歌手；歌词 / 频谱律动 / 拟真唱片视图切换迁入顶部栏；1060px 以下切换为「压缩封面 + 全宽舞台」布局；页内播放控制（上一首 / 播放暂停 / 下一首 / 当前时间 / 总时长）
- **歌词**：当前行按主题缩放；reduced-motion / 关闭动画档取消入场动画

### 质量

- typecheck、lint 通过
- smoke:theme 85/85、smoke:visual 84/84、smoke:lyrics 83/83
- check:a11y 8/8、check:icons 18/18、check:features 9/9（52/52）
- release:verify 6/6 一致

## [0.2.0] - 2026-10-29

### 新增

- **迷你播放器窗口**：独立置顶小窗，显示封面 / 歌名 / 歌手 / 进度，提供上一首 / 播放暂停 / 下一首；与主窗口共享同一份播放状态，不维护第二份队列；窗口位置、尺寸、置顶状态持久化。在「设置 → 迷你播放器」中开启

### 改进

- **可访问性**：主要路由自动审计 7/7 通过；播放栏、图标按钮、弹窗补齐可访问名；曲库行与队列行支持键盘聚焦、Enter 播放、Delete 移除

### 质量

- 新增控制台未处理异常断言
- 新增 1060 / 1280 / 1440 三档宽度横向溢出检查
- 完整端到端套件扩展到 278 项检查，功能状态达到 **52 / 52**

## [0.1.0] - 2026-09-18

首个公开版本。完整说明见 [发布说明 v0.1.0](docs/RELEASE-NOTES-0.1.0.md)。

### 新增

- **本地音乐库**：文件多选导入 / 文件夹递归扫描（带进度），music-metadata 读取元数据、内嵌封面自动缓存，万首级曲库虚拟滚动，排序 / 筛选 / 定位文件
- **播放**：列表循环 / 单曲循环 / 随机 / 顺序，队列拖动排序、重启自动恢复；系统托盘、任务栏缩略图按钮、全局媒体键、Media Session
- **歌词**：同目录 `.lrc` / 内嵌标签 / 手动导入三级来源，逐行 / 逐字同步、点击跳转；独立桌面歌词窗口可锁定，F11 沉浸模式
- **音源系统**：内置五家平台搜索（酷我 / 网易云 / QQ / 酷狗 / 咪咕，仅搜索与元数据）；声明式 JSON 清单音源零代码接入；JS 脚本音源（含洛雪风格兼容）在隔离沙箱中运行、联网按主机授权，管理即时生效
- **下载**：队列并发、断点续传、暂停 / 继续 / 重试，文件名模板，MP3 自动写入 ID3 标签（含封面）
- **管理**：收藏、播放历史、歌单（JSON 导入导出）、音乐统计、完整备份 / 恢复；可选的本机只读 HTTP API（默认关闭，仅 127.0.0.1 + 令牌）

[未发布]: https://github.com/virtux712-beep/Aurora-Music/compare/v6.0.0...HEAD
[6.0.0]: https://github.com/virtux712-beep/Aurora-Music/releases/tag/v6.0.0
[5.0.0]: https://github.com/virtux712-beep/Aurora-Music/releases/tag/v5.0.0
[0.4.2]: https://github.com/virtux712-beep/Aurora-Music/releases/tag/v0.4.2%E5%8D%87%E7%BA%A7%E7%89%88
[0.4.1]: https://github.com/virtux712-beep/Aurora-Music/releases/tag/v0.4.1%E7%A8%B3%E5%AE%9A%E7%89%88
[0.4.0]: https://github.com/virtux712-beep/Aurora-Music/releases/tag/v0.4.0%E7%A8%B3%E5%AE%9A%E7%89%88
[0.3.1]: https://github.com/virtux712-beep/Aurora-Music/releases/tag/v0.3.1
[0.3.0]: https://github.com/virtux712-beep/Aurora-Music/releases/tag/v0.3.0
[0.2.0]: https://github.com/virtux712-beep/Aurora-Music/releases/tag/v0.2.0
[0.1.0]: https://github.com/virtux712-beep/Aurora-Music/releases/tag/v0.1.0
