## 2026-12-30 23:34
- 改了什么：上传源码仓库到 GitHub，地址 https://github.com/FuFeng2011/fufeng-toolbox（公开，main 分支，55 个文件 / 0.79 MB）。中文名「扶风工具箱」在账号下已被占用，故用拼音名 `fufeng-toolbox`，仓库简介、README 与关键词完整写入「扶风工具箱、硬件检测、离线工具箱、Win7/Win11、C# WPF、不联网」等中文搜索词，并加 10 个主题标签。仅上传源码、清单、24 张图标、构建/安装脚本与文档；不含 tools 第三方工具、安装包、便携版、运行库离线包与旧 Python 产物。
- 为什么：用户要求传到 GitHub 建仓库，并符合中国人搜索逻辑。
- 验证：`gh api` 创建仓库、提交 tree/commit 与更新 main 引用成功，API 核对 55 个文件；因 github.com:443 直连被重置，改用 GitHub REST API 上传。未创建 Release、未上传安装包。

## 2026-12-30 23:24
- 改了什么：`ToolsView.xaml.cs` 把双击启动从依赖 WPF/系统的 `e.ClickCount` 改为工具箱自判：同一张卡片在 600 毫秒内连续两次抬起左键即触发启动，使用项目既有的 64 位计时函数 `Native.Ticks()` 兼容 .NET Framework 4.8；点不同卡片、超时或首次点击不触发。自检新增双击判定用例。
- 为什么：用户实机反馈双击软件没有任何反应。原实现依赖系统上报的 ClickCount，在部分鼠标/触摸板或双击速度设置下可能始终为 1，导致启动事件从未触发。
- 验证：Release 0 警告 0 错误，自检 63 项通过（同卡片 300ms 内 true，不同卡片、超过 600ms、首次点击均 false）；`build-release.ps1` 退出码 0，猫耳主题与英文默认语言断言通过，归档目录 `release\扶风工具箱_v2.0.0_20261230-2324`，桌面副本 `扶风工具箱_v2.0.0_安装程序_20261230-2324.exe`。按不抢鼠标约束未做物理双击验证。

## 2026-12-30 23:18
- 改了什么：`scripts\build-release.ps1` 末尾新增第 6 步，按构建时间 `yyyyMMdd-HHmm` 建立 `release\扶风工具箱_v2.0.0_<时间>\` 归档安装包与便携版，并在桌面放带时间的安装器副本，不再只覆盖同名文件。本次最新产物已归档到 `release\扶风工具箱_v2.0.0_20261230-2318\`，桌面新增 `扶风工具箱_v2.0.0_安装程序_20261230-2318.exe`。
- 为什么：用户指出重建后应把安装包放在新路径下，之前一直覆盖同名文件，难以分辨哪一份是最新构建的。
- 验证：归档目录内安装包与便携版哈希同源文件一致，桌面带时间副本与归档包一致；未重复编译，仅复制归档并修正发布脚本。

## 2026-12-30 22:50
- 改了什么：`MainWindow.xaml.cs` 在本地程序启动成功返回后显示轻提示「<软件名>已启动」（`ShowToast(tool.Name + "已启动")`），与最初版本一致；网页入口仍显示「已在浏览器打开「<名称>」」，失败提示不变。
- 为什么：用户要求软件启动成功时给出明确反馈，便于确认双击确实已触发启动。
- 验证：Release 0 警告 0 错误，`build-release.ps1` 退出码 0，自检 62 项通过，便携版 671.3 MB 与安装器 714.1 MB 编译成功，桌面安装器哈希一致。按不抢鼠标约束未做物理双击验证。

## 2026-12-30 22:42
- 改了什么：修复安装器安装 .NET 4.8 时报错「CreateProcess 失败，错误代码 740（请求的操作需要提升）」。`installer\扶风工具箱.iss` 两处修复：① 修正此前被转义损坏的注册表检测路径为 `SOFTWARE\Microsoft\NET Framework Setup\NDP\v4\Full`，正确识别已装 .NET 4.8；② 把内置离线包从 [Run] 直接启动改为在 `CurStepChanged(ssPostInstall)` 中用 `ShellExec('runas', ...)` 单独提权执行（仅未安装时触发，安装器本体仍为普通用户权限），提权失败给中文提示。重新编译安装器并覆盖桌面副本。
- 为什么：用户实机安装时弹出 740。根因一是检测路径损坏导致误判为未安装、即使已装也强行触发运行库安装；根因二是 .NET 4.8 离线包需要管理员权限，普通权限安装器直接 CreateProcess 必然失败。
- 验证：Inno Setup 6.7.4 编译成功（61.2 秒，714.1 MB），桌面安装器哈希一致；本机注册表 Release=534296（≥528040），修复后检测为真，不会再触发运行库安装。未在他那台报错的电脑上重跑安装器。

## 2026-12-30 01:49
- 改了什么：`ToolsView.xaml` / `ToolsView.xaml.cs` 将工具卡片启动改为双击（`OnCardMouseUp` 判断 `ClickCount >= 2`），单击不再启动；回车/空格仍可启动以保留键盘可用性，点卡片右下「…」或右键不会误启动。`scripts\build-release.ps1` 按 `DiskInfo.ini` / `DiskMark64S.ini` 的实际配置恢复猫耳猫娘主题 `ShizukuLightAnimalEars~TenmuShinryuusai`（并保留暗色猫耳版），同时继续保留必需的 `English.lang` 与简体中文；增加四项必需资源断言，避免再次误删。README 同步双击说明。
- 为什么：用户要求「点两下启动软件」，并指出之前 CrystalDiskInfo / CrystalDiskMark 用的猫娘主题被误删。根因是上一轮精简只按通用热门主题保留，未读取工具配置里指定的 `ThemeShizuku`。
- 验证：Release 0 警告 0 错误，自检 62 项通过；发布目录精简 325.5 MB，猫耳主题与英文默认语言四项断言通过，清单引用的 74 个随附程序 0 缺失；便携版 671.3 MB（7z 完整通过）、安装器 714.1 MB，桌面安装器哈希一致。按不抢鼠标约束未做物理双击验证。

## 2026-12-30 01:41
- 改了什么：修复精简语言包导致 CrystalDiskInfo 弹「Not Found 'English'」的问题。`scripts\build-release.ps1` 与 `installer\扶风工具箱.iss` 把正式资源目录改为 `release\扶风工具箱_v2.0.0_ready`；CrystalDiskInfo 与 CrystalDiskMark 的语言目录除简体中文外必须保留 `English.lang`（这两个程序启动时会按配置查找 English，缺失即报错）。因用户当时开着 DiskInfo64S 占用旧发布目录，改为在 ready 目录完整重建，避免关闭或打断用户窗口；桌面正式快捷方式改指 ready 目录，桌面安装器与便携版已重出并覆盖。
- 为什么：上一轮按用户要求删多国语言包时把这两个工具必需的英文默认文件一并删掉，运行 CrystalDiskInfo 报错。
- 验证：ready 目录两份 English.lang 均在，清单引用的 74 个随附程序 0 缺失，tools 1586 文件 / 908.8 MB；便携版 zip 7z 完整性通过（650.3 MB），安装器 693.2 MB、桌面副本哈希一致，隔离自检 62 项通过。未关闭用户正在运行的 DiskInfo64S；旧残缺目录 `release\扶风工具箱_v2.0.0` 待用户关窗后可删除。

## 2026-12-30 01:33
- 改了什么：按用户要求瘦身正式包。`scripts\build-release.ps1` 新增发布目录精简步骤（只作用于 `release\扶风工具箱_v2.0.0`，不改源 `tools`）：CrystalDiskInfo 只留 Default、Dark、Simplicity、FlatSquare、Shizuku 五个主题，CrystalDiskMark 只留 Default、Dark、DarkRed、Green、Digital8、LegendOfGreen、LegendOfOrange、Shizuku 八个主题；AIDA64、CrystalDiskInfo、CrystalDiskMark、DDU、Dism++ 等语言目录只留简体中文。保留 32 位程序副本以维持 32/64 位兼容。重新生成便携版与安装器并覆盖桌面安装器副本。
- 为什么：用户反馈正式包超过 1 GB 太大，要求「主题只保留最火的几个，语言包删了」。
- 验证：`build-release.ps1` 退出码 0，自检 62 项通过；工具目录由 2665 文件 / 1255.2 MB 降为 1584 文件 / 908.7 MB，少 346.5 MB；便携版由 983.1 MB 降为 650.3 MB，安装器由 1022.8 MB 降为 693.2 MB。清单引用的 74 个随附程序全部存在，24 张图标与 112 条清单齐全，便携版 7z 完整性通过，桌面安装器哈希一致。未实际执行安装覆盖本机。

## 2026-12-30 01:22
- 改了什么：用户明确要求进入正式版，按约定升版并发布 v2.0.0。`src\FufengBox\FufengBox.csproj` 与 `Catalog.cs` 定为 `2.0.0` / `2.0.0.0`；`installer\扶风工具箱.iss` 改为 2.0.0、移除 64 位限制以覆盖 32/64 位、加入微软官方 `ndp48-x86-x64-allos-enu.exe` 离线包（仅未安装 .NET 4.8 时静默安装）、简中语言包改用项目内 `installer\ChineseSimplified.isl`，升级提示文案改为保留本机设置/自定义工具/分类名称。新增 `scripts\build-release.ps1` 一键发布、`docs\CHANGELOG.md` 顶部 v2.0.0 记录；桌面「扶风工具箱.lnk」改指正式独立目录，桌面放置安装器副本；删除之前误做的 Beta 便携压缩包。
- 为什么：用户先说「打包吧」，随后澄清「进入正式版」，构成正式发版授权。
- 验证：`.NET 8 SDK` 编译 Release 0 警告 0 错误，隔离自检 62 项通过；正式目录主程序版本 2.0.0，112 条清单、21 个网页入口、24 张图标，tools 2665 文件 / 1,316,205,229 字节与源完全一致且非目录链接；便携版 zip 7z 完整性测试通过（2693 文件，1,030,827,743 字节）；Inno Setup 6.7.4 编译成功（80.7 秒，1,072,464,101 字节，版本 2.0.0），编译日志确认已打包微软签名 .NET 4.8 离线包 4.8.4115.0；桌面安装器副本哈希一致。未实际执行安装器覆盖本机已装 v1.9.0，未上传 GitHub。旧 Python 1.9.0 根目录文件与旧正式快捷方式的历史产物保留作退路。

## 2026-12-30 01:04
- 改了什么：补上「新建分类」。`Catalog.cs` 新增 `user_categories.json` 单独保存自建分类，提供 `AddCategory`、`DeleteUserCategory`、`IsUserCategory`；自建分类可以改名、可以连同其中卡片记录一并删除（不动程序文件），拒绝重名、空名与超过 24 字的名称。`MainWindow.xaml.cs` 在侧栏右键菜单加入「新建分类…」（首页也有），并显示空的自建分类；自建分类右键额外提供「删除分类」。添加工具弹窗与扫描归类弹窗自动列出自建分类。
- 为什么：用户指出上一轮只有重命名与删除，没有新建分类选项。
- 验证：Release 0 警告 0 错误，`build-beta.ps1` 退出码 0，自检 62 项通过（新建生效、重名/空名/超长拒绝、重启保留、改名持久化、带工具删除分类并清除记录、原 112 项与其余流程不变）。155 对语义配色对比度未受影响。按不抢鼠标约束未做物理右键与弹窗点击验证；构建脚本保留用户当前窗口，新程序已放到原入口 226,304 字节。

## 2026-12-30 01:01
- 改了什么：按用户明确要求重做分类管理。
  - `MainWindow.xaml`：移除侧栏「自定义」旁的 X 号，改为在导航项上直接绑定 `PreviewMouseRightButtonDown="OnNavRightDown"`，与卡片一致走主窗口自绘圆角菜单；右键菜单对全部分类提供「重命名分类…」，仅「自定义」额外提供「删除自定义分类」。
  - `Catalog.cs`：新增 `category_names.json` 单独保存用户改过的分类显示名，提供 `CategoryDisplayName`、`RenameCategory`（校验非空、≤24 字、仅允许已有分类，保存后才刷新内存与卡片标签）；设置文件仍只含动画偏好。
  - `AppDialogs.cs`：新增 `PromptWindow`（分类改名输入框）与 `ScanAssignWindow`（扫描归类窗口，逐项显示程序名和路径加分类下拉框，不预选、不自动建类）；`ShowScanAssign` 返回用户选定的「程序→分类」配对。
  - `MainWindow.xaml.cs`：`ScanTools` 改为先弹出归类窗口，只按用户选择的分类 Upsert，未选分类的不加入，不再默认塞进「自定义」；`RebuildNav` 显示改名后的分类名。
- 为什么：用户指出不该在侧栏直接放 X 号，要求侧栏和右侧卡片一样右键出菜单、所有分类可改名，且扫描 tools 文件夹后应询问每个软件归到哪个分类，而不是自动创建分类。
- 验证：Release 0 警告 0 错误，`build-beta.ps1` 退出码 0，自检 56 项通过（新增改名持久化、重启保留、空名/超长/无效分类拒绝、扫描按所选分类入库且不出现自定义分类）。155 对语义配色对比度复跑退出码 0；源码检索确认侧栏已无 X 号。构建脚本未结束用户正在运行的窗口，新程序已放到原入口 222,720 字节；按不抢鼠标约束未做物理右键与弹窗点击验证。

## 2026-12-30 00:54
- 改了什么：`MainWindow.xaml` 在左侧导航项里为「自定义」分类加 40×40 的删除按钮（`DataTrigger` 仅 `cat-custom` 可见，阻止冒泡误选导航）；`MainWindow.xaml.cs` 新增 `OnDeleteCustomCategoryClick`，中文确认后逐条移除该分类下的卡片记录并刷新导航，写失败时保留其余记录并提示。侧栏导航只在分类下有工具时显示，所以清空后「自定义」自然消失；以后添加或扫描工具时会自动重新出现。
- 为什么：用户澄清此前说的「这个分类只能加不能删」指左侧导航里的「自定义」分类本身，而不是工具卡片；此前几次修的是卡片右键菜单，方向错了。
- 验证：Release 0 警告 0 错误，`build-beta.ps1` 退出码 0，自检 52 项通过（含自定义记录逐条移除与持久化）。构建脚本未结束用户正在运行的窗口，新程序已放到原入口 216,576 字节；按不抢鼠标约束未做物理点击验证。

## 2026-12-30 00:52
- 改了什么：不再只依赖右键。`Models.cs` 新增 `MenuButtonVisible`（仅本机文件卡片可见，内置与网页入口隐藏）并随状态刷新通知；`ToolsView.xaml` 把卡片右侧的箭头换成 40×40 的「更多操作」按钮，点击直接打开主窗口自绘菜单并阻止误启动工具；`ToolsView.xaml.cs` 新增 `OnCardMenuClick`，向上找到所在卡片作菜单锚点，复用 `RaiseToolMenu`。右键入口保留。自检增加按钮可见性断言。
- 为什么：用户连续反馈右键没有反应。为避免继续依赖不可靠的右键事件链，提供确定可见、可直接点击的菜单入口；同时保留右键作为辅助。
- 验证：Release 0 警告 0 错误，`build-beta.ps1` 退出码 0，自检 52 项通过；桌面快捷方式指向的新程序已更新为 215,552 字节。按不抢鼠标约束未做物理点击验证；菜单命令本身复用既有自绘菜单与移除保存链路（自检覆盖移除与持久化）。

## 2026-12-30 00:51
- 改了什么：放弃依赖 WPF 的 ContextMenuOpening，改为在工具卡片上直接绑定 `PreviewMouseRightButtonDown="OnCardRightDown"`；菜单键与 Shift+F10 也直接调用同一个 `RaiseToolMenu`，不再依赖空 ContextMenu 资源或 `_keyboardMenu` 状态。右键菜单锚定在卡片下方（`PlacementMode.Bottom`），不依赖系统真实鼠标位置。
- 为什么：用户反馈上一次「挂空 ContextMenu」后右键依然没反应。WPF 对无菜单项 ContextMenu 的 ContextMenuOpening 触发并不可靠，根因仍在事件链；直接处理鼠标右键按下是确定路径。
- 验证：Release 0 警告 0 错误，`build-beta.ps1` 退出码 0，自检 51 项通过；全源码检索确认无上游处理器拦截右键。按不抢鼠标约束，未用物理鼠标模拟；Window PostMessage 无法可靠驱动 WPF 命中测试，故不作为验证依据。新版已部署到原入口，关闭旧窗口重开后生效。

## 2026-12-30 00:44
- 改了什么：`ToolsView.xaml` 给工具卡片挂一个空的 `CardContextMenu` 资源，使右键能触发 `ContextMenuOpening`；事件内照旧 `e.Handled = true` 并转交主窗口自绘圆角菜单，空菜单不显示。
- 为什么：用户反馈自定义分类「只能加不能删」。根因是卡片的 Button 没有设置 ContextMenu 对象，WPF 右键不会触发 ContextMenuOpening，导致「从工具箱移除」等菜单项在普通右键下出不来，只剩长按路径可用。
- 验证：Release 0 警告 0 错误，`build-beta.ps1` 退出码 0，自检 51 项通过（含扫描条目与自定义工具移除、保存、重启保留）；构建脚本未结束用户正在运行的窗口，新程序已放到原入口。按不抢鼠标要求未用真实右键点击验证，属代码层根因修复。

## 2026-12-30 00:31
- 改了什么：给新增的 10 个官网入口补齐随包彩色图标，保存在 `app\assets\tool_icons\web-*.png`，随构建复制到测试版目录，总数由 14 张增至 24 张。全部取自各软件官网公开的图标或标志：7-Zip 由官网 7ziplogo 裁出方形标志、OBS 取官网 96×96 图标、FileZilla 取官网标识图、IrfanView 取官网高清 favicon，其余取官网 favicon。程序运行时仍只读本地 PNG，不联网取图标。
- 为什么：用户反馈新增入口只显示通用外链图标，和原有彩色图标不一致。
- 验证：逐张生成 5×2 预览核对，十张清晰可辨，替换了最初 16×16 放大发虚的 7-Zip、OBS、IrfanView。`scripts\build-beta.ps1` 退出码 0，构建 0 警告 0 错误，自检 51 项通过；源目录 24 张与部署目录一致，10 张新图标无缺失。未启动窗口、未模拟鼠标键盘。

## 2026-12-30 00:26
- 改了什么：`tools.json` 末尾追加 10 个常用软件官网入口，原有 102 项（87 本机文件、4 内置、11 链接）顺序与内容未改，现共 112 项、21 个网页入口。新增：7-Zip、Everything、Notepad++、Visual Studio Code、VLC media player、OBS Studio、GIMP、FileZilla、Microsoft PowerToys、IrfanView，均归「常用软件」，沿用 `open` 矢量图标，只在你点击时由默认浏览器打开原官网。`FufengBox.SelfTest` 更新总数与新增 ID 顺序断言；AGENTS、README 同步数量说明。
- 为什么：用户要求再补充几个常用软件的官网链接。
- 验证：逐个检索并核对官网域名，八项经网页读取返回 200，Everything 与 Notepad++ 由搜索结果确认为各自官方站点（抓取超时，未据超时判断失效）。清单 JSON 解析通过；`scripts\build-beta.ps1` 退出码 0，构建 0 警告 0 错误，自检 51 项通过；部署目录清单与根目录哈希一致。未启动窗口、未模拟鼠标键盘、未点击任何外链。

## 2026-12-30 00:20
- 改了什么：优化最大化/贴边时的全屏排版。`MainWindow.xaml.cs` 在铺满状态保留主题底色到屏幕四边，不再把交互控件直接摆在边缘：内层四周留 16 像素安全边距，左侧导航与右侧顶栏成为带 10 像素圆角的独立浮层，之间留 8 像素间隙；还原普通窗口时原圆角、阴影、边距全部复位。`MainWindow.xaml`、`HomeView.xaml`、`ToolsView.xaml` 给侧栏列命名并把首页、工具页、通知条的最大内容宽度约束为 1600，超宽屏上居中，标题与工具栏仍保留在顶栏内。`ToolsView.xaml.cs` 改为按受限后的实际内容宽度计算两列卡片宽度，避免大屏上卡片溢出。
- 为什么：用户反馈最大化后界面显得紧贴屏幕边缘。2560 宽屏上原内容铺满 2312 像素可用宽度，四张统计卡和长条信息卡拉得过开，导航、标题和窗口按钮也缺少呼吸空间。调整依据界面设计的分组层次、安全边距与可读行宽，让外层满幅承担窗口边界、内层承担操作区域。
- 验证：Release 0 警告 0 错误，`build-beta.ps1` 退出码 0，自检 50 项通过。实际启动测试版仅用系统窗口命令最大化到 2560×1440，截图核对：外圈为完整主题底色无透明缝，导航与顶栏完整圆角浮层，统计卡和本机信息居中且两侧留白；再用系统还原命令回到 690,316–1870,1076，普通窗口的透明外边、圆角、阴影与原布局正常。颜色令牌未改，既有对比度结论不变；未模拟鼠标键盘，测试进程已关闭。

## 2026-12-30 00:14
- 改了什么：`MainWindow.xaml.cs` 重写最大化后的标题拖动起点。改用鼠标当前屏幕坐标（从设备像素换算为界面单位）、原抓取点相对当前宽度的比例及已保存的小窗口尺寸计算还原位置，纵向保持原抓取偏移；还原后的窗口再约束在鼠标所在屏幕工作区内，避免系统最大化不可见边框造成负坐标。拖动期间暂停位置记录与贴边样式重排，释放后再同步一次，防止拖动中布局变化干扰窗口。提取纯计算供回归自检。
- 为什么：用户反馈全屏后拖成小窗口时主窗口到处飞。原逻辑把系统最大化状态下的旧窗口坐标当还原起点，和真实指针位置不一致；拖动中的贴边检测还可能改变布局。
- 验证：Release 0 警告 0 错误，`build-beta.ps1` 退出码 0，自检 50 项通过；新增最大化中左、中、右抓取点对应的还原坐标与纵向锚点数值检查，误差小于 0.001。按不抢鼠标要求未用真实鼠标拖拽；用户正在运行的窗口由构建脚本保留，新程序已写入原快捷方式入口。

## 2026-12-30 00:11
- 改了什么：`MainWindow.xaml.cs` 将系统原生窗口状态纳入自绘边框管理。新增正常位置记录、系统最大化状态和贴边状态；`OnStateChanged` 捕获 Win+↑、拖到顶端等系统最大化，立即去掉透明外留白、阴影、圆角并切换为还原按钮，还原时恢复普通样式。系统原生最大化下的还原按钮、标题双击和标题拖动统一走原生还原再到拖动；正常窗口被系统贴到半屏、四角或竖列时也去掉外边缝隙，拖离后恢复普通圆角。提取整屏/半屏/角落贴边判定供自检。
- 为什么：用户反馈使用 Windows 自带贴边窗口后四周有缝且无法拖动。根因是自绘无边框窗口只在自建最大化按钮中切换边框，系统原生最大化设置 WindowState 后视觉与拖动状态没有同步。
- 验证：Release 0 警告 0 错误，`build-beta.ps1` 退出码 0，自检 49 项通过（新增整屏、左右半屏、四角、竖列识别及普通/极小窗口不误判）。以系统命令最大化自有测试实例，窗口从 690,316–1870,1076 变为系统最大化，界面四边无透明缝隙；系统还原后矩形回到 690,316–1870,1076，测试实例已关闭，无残留进程。未模拟鼠标键盘或人工拖动；拖动使用还原后原有 DragMove 路径。

## 2026-12-30 00:05
- 改了什么：`Hardware.cs` 的硬件快照新增物理核心数，后台采集时从处理器核心字段汇总；处理器信息行由「型号（16 线程）」改为「型号（8核16线程）」。核心数读不到或不合理时退回只显示线程数，不把超线程数冒充物理核心；不调整界面配色或布局。`FufengBox.SelfTest` 增补核心/线程格式及异常回落检查。
- 为什么：用户要求 CPU 显示为「X核X线程」。
- 验证：Release 0 警告 0 错误，自检 48 项通过；只读实机采集确认系统报告 8 个物理核心、16 个逻辑线程，实际行输出为「AMD Ryzen 7 9850X3D 8-Core Processor（8核16线程）」。构建脚本退出码 0；用户运行中的窗口（PID 2204）保持响应，未移动鼠标、未注入键盘，新程序已放到原快捷方式入口。

## 2026-12-29 23:57
- 改了什么：
  - `Models.cs`、`Catalog.cs` 恢复读取 `tools.json` 的全部条目，取消对 `type=link` 的过滤并保留其 `url`；下载入口不参与缺失程序判定。`Launching.cs`、`MainWindow.xaml.cs` 恢复点击后由默认浏览器打开原地址，只接受有效的 http/https，地址缺失或浏览器打不开时给中文提示；不记录点击历史。
  - 恢复链接项原有图标支持与后备矢量；`tests\FufengBox.SelfTest\Program.cs` 改为验证原清单 102 项（87 本机文件、4 内置、11 下载入口）、十个常用软件的名称与原顺序、链接安全校验。
  - `scripts\build-beta.ps1` 增加运行中安全换文件：不结束正在使用的测试版，旧映像改名暂存，新程序放回原入口；下次构建清理已解锁旧文件。AGENTS 与 README 改为必须保留原清单全部条目。
- 为什么：用户反馈不应删减原工具箱内容。此前我自行过滤了 11 个原清单条目，导致常用软件由原来的 10 项只剩 2 项；现按用户要求原样恢复，不再替用户筛选。原始 `tools.json` 与工具文件本身未改。
- 验证：Release 构建 0 警告 0 错误；自检 47 项通过，包括 102 项总数、11 个链接均为安全 http/https、常用软件十项顺序，以及原有的动画设置迁移、硬件品牌等检查；`build-beta.ps1` 退出码 0。部署清单与原文件指纹一致，11 个链接图标无缺失，新主程序 211,968 字节。用户当时打开的旧进程（PID 19728）全程保持运行，未关闭窗口、未移动鼠标、未注入键盘；没有实际点击外链去启动浏览器。新版已写入快捷方式指向的入口，关闭旧窗口重新打开后生效。

## 2026-12-29 02:09
- 改了什么：
  - `src\FufengBox\Theme.cs` 改为只读跟随 Windows 的应用深浅色（`AppsUseLightTheme`：0 深色、1 浅色；Win7/8 缺失、异常或损坏一律回落浅色），新增主题变化通知供已打开弹窗同步。
  - `MainWindow.xaml` 删除浅色、深色两颗手动按钮及主题区，左下「外观」只剩过渡动画开关和说明「浅色或深色跟随 Windows」；`MainWindow.xaml.cs` 启动应用系统主题、窗口显示期间每 2 秒核对系统值，退出时停表，并删除手动换色事件；提示条改用动态主题资源。添加工具弹窗的下拉列表与弹窗文字也在系统换色时刷新。
  - `Catalog.cs` 删除手动主题字段、读取与写回；设置只保存动画偏好。旧设置里的 `theme` 被忽略并在启动时迁移掉，原动画选择保留。`App.xaml.cs` 启动配色改为系统模式；自检同步更新，AGENTS 与 README 说明改正。
- 为什么：用户明确要求「外观默认跟随系统，不要有手动切换选项」。
- 验证：Release 构建 0 警告 0 错误；`scripts\build-beta.ps1` 退出码 0，部署版本仍为 1.9.0-Beta 01。自检 44 项通过：0→深色、1→浅色、缺失/非法→浅色，设置仅含 `motion`，旧 `theme` 被迁移且保留原动画偏好；源码检索无手动主题入口。155 对语义配色对比度复测 0 失败。为遵守不操作鼠标键盘的要求，本轮未启动测试窗口、未模拟系统主题切换；实际系统值只读核对为浅色（1）。

## 2026-12-29 00:24
- 改了什么：
  - `src\FufengBox\Hardware.cs`：独显改为从 PnP 实例补取子系统厂牌，恢复「耕升 NVIDIA…」这类板卡品牌；核显仍只标芯片品牌。显示器修复 EDID 厂牌 5 位码偏移和物理尺寸字节误读，补常见厂牌中文名，显示「小米 …（英寸）」。操作系统补微软厂牌，内存无厂名时按已知料号前缀补品牌，硬盘扩充常见存储厂牌并区分东芝与铠侠。
  - 声卡用设备自身产品名替换泛化的「USB Audio Device」，品牌中文化，实机认出「迈从 V9 Pro 2」；读不到品牌时如实标注，不猜测。网卡品牌中文化，并过滤「Remote NDIS」「UsbNcm Host Device」等非实体网卡。
  - `tests\FufengBox.SelfTest\Program.cs`：新增 11 条显卡、显示器、声卡、网卡、内存、硬盘数据整理检查；`--show-hardware` 仅供开发自检输出本机条目，不写入磁盘。
- 为什么：用户反馈硬件概览很多条目缺品牌。核对旧正式版后确认新架构在迁移时简化了品牌识别，独显板卡厂、显示器尺寸和 USB 音频产品名因此丢失；以本机只读字段补回，并保留系统确实未提供品牌时的说明。
- 验证：Release 构建 0 警告 0 错误；`scripts\build-beta.ps1` 退出码 0，自检 41 项通过，部署版本仍为 1.9.0-Beta 01。只读实机采集显示：独显「耕升 NVIDIA GeForce RTX 5060 Ti · 8 GB」、显示器「小米 Mi Monitor（27.2 英寸）」、声卡 AMD/瑞昱/英伟达/迈从、网卡仅英特尔与瑞昱两条实体设备；其余品牌行保持正常。155 对语义配色对比度复跑退出码 0。验证过程未移动鼠标、未注入键盘、未启动可见界面。

## 2026-12-29 00:12
- 改了什么：
  - 按用户批准的新约束从零建立 C# + WPF + HandyControl 3.5.1 的 .NET Framework 4.8 新架构，源码集中在 `src\FufengBox`：保留雾蓝灰/深灰蓝分层、左侧分类、一体顶栏、两列工具卡；改为纯 WPF 自绘圆角、托管缓动，提供手动浅/深色与关闭动画，默认浅色。
  - 迁入 91 项可用内容（87 项本地程序/文件 + 4 项内置检测），主动剔除清单中的 11 个推广/跳转网页条目；保留分类搜索、添加、扫描、覆盖、恢复、移除、缺失标记、需放行工具的单独中文确认和只读硬件信息。硬件显示已按实机修正系统版本、独显/核显显存与显示器 EDID。
  - 新增 `tests\FufengBox.SelfTest` 隔离自检、`scripts\build-beta.ps1` 一键构建部署、新开发约定；桌面仅将「扶风工具箱（测试版）」改指新独立目录，旧正式快捷方式和 Python 1.9.0 成品作为退路保留。
  - `Theme.cs`、`Styles.xaml` 调整滚动条、控件描边和未选中动效开关轨道；`App.xaml.cs`、`MainWindow.xaml.cs` 清理技术异常外露、移除会抢占其他软件的全域 Ctrl+F，并把快捷键限制在本工具窗口。
- 为什么：用户要求不再使用 Python，必须面向 Win7 SP1 至 Win11 的 32/64 位并保持工具箱隐私承诺；批准路线 A，重写期间版本仍为测试版、只出独立测试版，不生成安装包。
- 验证：Release 构建 0 警告 0 错误；隔离自检 30 项通过，覆盖筛选、主题与动效持久化、添加/去重/覆盖/恢复/移除、扫描、缺失与损坏记录。官方对比度脚本逐对实测 155 对全部通过（文字最低浅 4.77:1、深 4.60:1；控件最低 3.08:1），退出码 0。
- 实机仅在本机 Win11 验证：首页实时 CPU/内存/开机时长/磁盘与本机硬件，浅深外观及设置持久化，分类搜索和不存在路径中文校验，屏幕纯色六轮、键盘主键/组合键/清空、鼠标各键/侧键/滚轮/归零、网络安全校验/Ping/ipconfig/停止均通过。最终部署目录自带真实 tools（2665 文件、1,316,205,229 字节，与源一致，无目录链接）、14 张图标、清单、运行库 DLL；单命令构建退出码 0。最终从桌面测试版入口全新启动成功，主程序 205,312 字节，工作集约 131 MB，退出后无应用进程、无测试设置残留。
- 边界：未在 Win7 SP1 / 8 / 8.1 / 10 或 32 位真机运行，只以 net48 目标与所调用接口的兼容范围作静态约束；本轮未用 Inno Setup、未升正式版、未生成安装器。

## 2026-12-28 01:31
- 改了什么：
  - `app\sysinfo.py`：把 SMBIOS Type 17 解析收进 `_parse_smbios_memory`。按实际表结构，0x7FFF 扩展容量从条目偏移 `0x1C` 读 32 位 MB 数，不再随 SMBIOS 版本误读；支持 KB 单位与 32 位扩展容量，屏蔽高位标志；配置内存频率从偏移 `0x20` 读取并校验合理范围，避免把未知值当成实际频率。清理假厂商并安全解码字符串。
  - `app\store.py`：JSON 保存改为同目录临时文件写完再 `os.replace`，异常时清理临时文件并返回 `False`；添加、移除、改路径、记录最近使用、保存动效偏好只有在写盘成功后才更新内存，保存失败不再造成“界面显示成功、重启丢失”。补齐自定义分类去重、最近使用去重与 12 条上限；增加 `is_overridden()` 供恢复默认路径菜单判断。
  - `app\widgets.py`：卡片忽略长按回车/空格的自动重复；拖动超过 `TAP_SLOP` 不触发启动；默认工具被改过路径后可右键“恢复默认路径”；保存失败保留原设置并给出可重试提示；通知条动作绑定代次，旧通知按钮不能触发新动作，每个动作只执行一次。
  - `app\dialogs.py`：键盘测试统一从窗口事件过滤器记录按键，单独修饰键显示为 Ctrl/Shift/Alt/Win，修复组合键名称中的异常字符；网络检测增量解码 GBK 输出，进程异常时恢复按钮，关闭对话框先结束子进程。
  - `app\main_window.py`：加固后台图标预热、启动线程与关闭流程——预热线程先结束时不会遗留错误状态；重复启动会有提示并跟踪进行中的启动；保存失败时不刷新图标或清缓存，提示重试或另选路径；扫描部分失败保留成功条目，全失败不写入；关窗先隐藏并停止计时器，等待在途线程退出后再真正结束，避免退出时后台对象已销毁。
  - `scripts\test_integrity.py`：新增无第三方测试框架的完整性回归，覆盖 SMBIOS 四类容量/频率/清洗、原子保存与失败回滚、扫描去重、通知代次、卡片输入、快捷键、鼠标侧键、网络解码、后台线程和关闭流程，以及真实 150% 缩放下九处命中与拖动。版本设为测试版 `1.9.0-Beta 01`，在桌面恢复指向源码的「扶风工具箱（测试版）」快捷方式。
- 为什么：继续对现有测试版做完整性复查，修掉会导致硬件信息误读、保存失败却提示成功、界面卡死或退出时崩溃的边界问题；把关键修复固化为可重复运行的回归检查。按约定这是测试版工作，不打包、不覆盖正式 v1.9.0 产物，版本号只标 Beta。
- 验证：使用项目自带 `runtime\python.exe`，全部源码与回归脚本 `py_compile` 退出码 0。`test_integrity.py` 60 项通过 / 0 失败；`test_full.py` 28 项通过 / 0 失败；`test_adaptive.py` 的 150% DPI、触屏、桌面、异步四组全部通过（慢调用 0.80s 时界面心跳最大间隔 0.026s）；`test_icons.py`（98 个原生软件、4 个内置矢量、14 个随包 PNG）、`test_click.py`、`test_builtins.py` 全部通过。实机内存读到海盗船 16GB DDR5 6000MHz、华硕 ROG STRIX B850-G GAMING WIFI S 与 AMD B850 芯片组；低对比度检查 52 对语义色全过。经测试版快捷方式真实启动，标题为「扶风工具箱 1.9.0-Beta 01」，响应正常，正常关闭后进程退出，全程无新增 `crash.log`。正式 exe、桌面正式快捷方式、正式变更记录与安装脚本未改。

## 2026-12-28 00:59
- 改了什么：正式发布 v1.9.0。`app\__init__.py` 的版本由 `1.8.4-Beta 01` 全新定为 `1.9.0`；同步 `installer\扶风工具箱.iss`（`MyAppVersion "1.9.0"`、`VersionInfoVersion=1.9.0.0`）、`docs\CHANGELOG.md` 顶部的 v1.9.0 条目，以及 `README.md` 的版本徽章、安装包与便携版文件名、自动跟随系统主题的说明和变更日志路径。用 `pwsh -NoProfile -File scripts\build.ps1` 完成 PyInstaller → deploy → make_release → Inno Setup 全流程，产出 `release\扶风工具箱_v1.9.0_安装程序.exe`（605,326,907 字节，577.3 MB）和 `release\扶风工具箱_v1.9.0_便携版.zip`（680,967,199 字节，649.4 MB），安装程序已复制到桌面。正式发布后从桌面移除指向源码的「扶风工具箱（测试版）.lnk」，保留原来的正式程序快捷方式与新安装包。
- 为什么：用户要求打包，打包即进入正式版，不能把带 Beta 的版本直接改成旧正式号覆盖已发布 v1.8.4；本轮微软商店风格重构、自动主题、首页精简、一体顶栏与自绘圆角属于大更新，按版本规则从正式 v1.8.4 升版到 v1.9.0。
- 验证：`test_full.py` 28/28 PASS、`test_icons.py` OK（98 native / 4 builtin / 14 bundled）、`test_click.py` PASS、`test_builtins.py` ALL PASS、`test_adaptive.py` ALL PASS。`build.ps1` 退出码 0，Inno Setup 编译成功；release 的安装程序与桌面副本 SHA-256 一致（F7D9F1FB78A9C5D4…），根目录 exe 与发布目录、便携版 zip 内 exe 的 SHA-256 三者一致（1F9FFC8467AAA7F3…）。便携版 zip 完整性检查通过、1123 条目、内含 tools.json 102 个工具、文档版本为 v1.9.0；安装程序文件版本 1.9.0.0。打包后的根目录 exe 实际启动 5 秒标题为「扶风工具箱 1.9.0」且 Responding=True，正常关闭退出码 0，无 crash.log。未实际执行安装包覆盖本机已装版本。

## 2026-12-28 00:46
- 改了什么：`app\main_window.py` 侧栏品牌区删除橙色箱子图标与「Beta 01」徽标，只保留 `APP_NAME`「扶风工具箱」五个字（30px 高垂直居中）；窗口开启 `WA_TranslucentBackground`，自绘半径 12px 抗锯齿圆角表面与 1px 外轮廓，`paintEvent` 按侧栏/顶栏/内容区分别铺色，`showEvent` 在 Win11 关闭 DWM 原生再次裁角（Win7/10 无该属性时忽略），最大化/全屏恢复直角满铺；`_apply_theme` 末尾 `update()` 让圆角轮廓跟随换色；`app\theme.py` 把 `QMainWindow#主窗` 及 root/content/sidebar/navBody/topbar/navScroll 的方形实底改为透明，颜色交给圆角表面绘制，QDialog 仍保持原不透明底。`scripts\test_full.py` 新增「侧栏只保留扶风工具箱五个字」「窗口四角抗锯齿圆角」两条断言。
- 为什么：用户截图圈出品牌区要求只留五个字，并反馈 UI 太方正、四角要圆润。符合 HIG 的圆角形状语言：圆角只给窗口外轮廓，内部卡片半径保持 8px 不放大，避免抢层级；外轮廓与浅色雾蓝灰分层共同收束整个界面。
- 验证：`test_full.py` 28/28 PASS（离屏抓图像素：四角 alpha=0、弧边有半透明抗锯齿过渡、四角内侧实心；侧栏 QLabel 仅一个 text=扶风工具箱 的 brand，无 pixmap/徽标）；`test_icons.py`、`test_click.py`、`test_builtins.py`、`test_adaptive.py`（DPI150/触屏/桌面/异步）全 PASS；重启实机 `pythonw` 截图确认侧栏只有「扶风工具箱」、窗口四角圆润、卡片与背景分层正常，无 crash.log。未打包、未改 CHANGELOG/iss（测试版规则）。

## 2026-12-28 00:37
- 改了什么：`app\theme.py` 浅色主题调色为冷调雾蓝灰分层——页面底 `#e4eaf2`、侧栏/顶栏 `#f0f4f9`、卡片保留 `#ffffff`；分隔线 `#d9e1ea`、深边框 `#c3cedb`、次要文字 `#5b6573`、蓝色文字 `#0b62ab`、导航悬浮 `#e3e9f1`、选中 `#dbe9f9`、进度条轨道 `#dde4ed`、滚动条 `#b9c5d3`。`scripts\test_full.py` 把对比度断言扩到 52 对语义色并校验浅色底不再是纯白；深色主题未动。
- 为什么：用户反馈整个 UI 底色太白，会和其他纯白软件混在一起。按 HIG `color.md`「背景色按层级区分：整体视图 → 分组 → 组内内容」，用更深的冷灰作窗底、稍浅的侧栏、白色卡片形成三层。
- 验证：`test_full.py` 26/26（全部语义色对最低 4.72:1，底-卡片分层 1.21:1）；`contrast.mjs` 六组关键色对退出码 0；`test_icons.py`、`test_click.py`、`test_builtins.py`、`test_adaptive.py` 全 PASS；重启实机看过首页与工具页，底色为雾蓝灰、卡片分明，无 crash.log。未打包、未改 CHANGELOG/iss（测试版规则）。

## 2026-12-28 00:24
- 改了什么：`app\main_window.py` 删除侧栏「工具分类」分组标题；`app\theme.py` 删除对应 `QLabel#navHeading` 样式；`scripts\test_full.py` 新增「侧栏无工具分类标题」断言。
- 为什么：用户截图圈出该标题要求删掉。
- 验证：`test_full.py` 25/25 PASS，无 crash.log。未打包、未改 CHANGELOG/iss（测试版规则）。

## 2026-12-28 00:21
- 改了什么：`app\main_window.py` 侧栏删除「全部工具」「最近使用」入口，`HomePage` 只留「硬件概览」「本机信息」「存储空间」三块并删除首页分类磁贴与最近使用区；`HomePage.__init__` 直接调用 `_start_disk_worker()`，存储空间启动即显示 C:/D:/F: 进度条（原先要等 30 秒才首次刷新）；`ToolsPage._select` 去掉 recent 分支；`app\widgets.py` 删除已无引用的 `Tile` 类；`scripts\test_full.py` 新增两条断言（侧栏无两项、磁盘条启动即显示）。
- 为什么：用户反馈「把"全部工具"和"最近使用"删了吧 用不上 另外这个存储空间怎么还是啥也没有 首页概览只保留"本机信息" "硬件概览" "存储空间"」。
- 验证：`test_full.py` 24/24、`test_icons.py`、`test_click.py`、`test_builtins.py`、`test_adaptive.py` 四模式全 PASS；离屏诊断确认 3 个磁盘进度条数值正确（C 73% / D 71% / F 70%）；无 crash.log。未打包、未改 CHANGELOG/iss（测试版规则）。

## 2026-12-28 00:05
- 改了什么：`app\theme.py` 新增 `sys_theme()`（读 `HKCU\...\Themes\Personalize\AppsUseLightTheme`，Win7 无此键默认浅色）与 `current()`；`app\main_window.py` 删除侧栏「切换外观」按钮与 `_toggle_theme`，`_apply_theme` 只由主题跟随逻辑调用，`_tick` 每 2 秒比对系统主题有变化就切换；`app\widgets.py` 的 `ToolCard` / `Tile` 改用 `theme.current()`；`app\store.py` 删除 `_theme`、`theme()`、`set_theme()`，`app_state.json` 不再保存 theme；`scripts\test_full.py` / `test_icons.py` 同步断言。
- 为什么：用户认为没人会手动切颜色，要求删掉切换按钮、改为跟随系统。
- 验证：当前系统 `AppsUseLightTheme=1`，实机界面为浅色且侧栏无切换按钮；`test_full.py` 22/22、`test_icons.py`、`test_click.py`、`test_builtins.py`、`test_adaptive.py` 四模式全 PASS；无 crash.log。未打包、未改 CHANGELOG/iss（测试版规则）。

## 2026-12-28 00:01
- 改了什么：`app\main_window.py` 去掉系统标题栏，改为一体顶栏（品牌、页面标题、搜索、添加工具、最小化/最大化/关闭同一行），用 `nativeEvent` 处理无边框缩放与标题栏拖动命中，删除 `_dark_titlebar`；「本机信息」改回单列并保留在「硬件概览」下方；「存储空间」由孤立小标题改为自带标题的卡片，磁盘行去掉双层卡片边框。`app\theme.py` 新增窗口按钮与 `diskRow` 样式。`scripts\test_full.py`、`scripts\test_adaptive.py` 断言由原生窗口改为一体顶栏（含拖动命中与最大化/还原）。
- 为什么：用户指出系统标题栏与应用顶栏仍是两条、不够一体；本机信息要一列；存储空间标题孤零零。
- 验证：真实窗口截图确认单行顶栏、单列本机信息、存储空间卡片与磁盘进度条；`test_full.py` 22/22、`test_icons.py`、`test_click.py`、`test_builtins.py`、`test_adaptive.py` 四模式全 PASS；crash.log 无新增。未打包、未改 CHANGELOG/iss（测试版规则）。

## 2026-12-27 23:50
- 改了什么：`app\main_window.py` 把「本机信息」从首页底部移到「硬件概览」之下，并改为按整组边界分两列显示（避免磁盘/声卡多行被拆散）；内容区顶栏设 `objectName="topbar"`，与侧栏品牌区共用同一底色与底边框。`app\theme.py` 新增 `QWidget#topbar` 样式。
- 为什么：用户指出顶部栏左右割裂、不是一体，且「本机信息」放在硬件概览下面才直观；两列化避免 13 行信息把「工具分类」挤出首屏。
- 验证：真实窗口截图确认顶栏贯通、本机信息紧随硬件概览、分组完整、工具分类仍在首屏可见；`test_full.py` 22/22、`test_icons.py`、`test_click.py`、`test_builtins.py`、`test_adaptive.py` 四模式全 PASS。未打包、未改 CHANGELOG/iss（测试版规则）。

## 2026-12-27 23:35
- 改了什么：微软商店风格界面收尾与 1.8.4-Beta 01。`app\theme.py` 修正 `QToolButton#primary` 残留选择器为 `QPushButton#primary`（「添加工具」按钮恢复强调蓝底+白色加号），删除 `iconBtn` 死规则，触屏导航 `min-height: 44px`、滚动条 14px，badge 字号 11px；`app\widgets.py` 矢量占位 `VECTOR_SIZE` 20 使 2x 图标恰好填满 40px 图标位；`app\main_window.py` 侧栏版本徽标在 Beta 版本下显示 `Beta 01` 避免挤掉「扶风工具箱」五字；`app\__init__.py` 版本号改为 `1.8.4-Beta 01`；`tools.json` 去掉 VC++ 运行库描述里的「AV 免杀」术语；`scripts\` 下 `test_full.py`、`test_icons.py`、`test_adaptive.py` 同步新界面，删除 `test_dblclick.py` / `test_redesign.py` / `test_frameless.py` / `preview.py`，新增 `test_click.py`。
- 为什么：用户要求按 Microsoft Store 风格重做界面（原生窗口边框、浅灰白/深色双主题、首页硬件概览+分类磁贴+两列大卡片、单击启动、后台线程），默认使用者不懂 IT、文案要直白，界面动效与触控适配，且测试版不打包、桌面已有指向 `main.py` 的「扶风工具箱（测试版）.lnk」会自动运行最新版本。
- 验证：`test_full.py` 22/22 PASS（含 WCAG AA 最低 6.17:1、原生窗口、单击与 Enter 启动）、`test_icons.py` OK（98 native / 4 builtin / 14 bundled）、`test_click.py` PASS、`test_builtins.py` ALL PASS、`test_adaptive.py` 四模式 ALL PASS（dpi150 / touch / desktop / async）；真实窗口截图确认浅色与深色主题、蓝色主按钮、侧栏品牌与 Beta 徽标完整无裁切，启动约 90 MB 内存，crash.log 无新增。按用户要求未打包、未改 CHANGELOG / iss（正式发布时再同步）。

## 2026-12-27 15:16
- 改了什么：v1.8.4 合入 5 个搞机工具。原样复制 `D:\新建文件夹\搞机工具\实用工具` 中的四个 exe 与 `鸿合PPT助手.exe` 到 `tools\numkbd-off`、`tools\drv-master`、`tools\drv-genius`、`tools\net-iconfix`、`tools\honghe-ppt`（逐文件 SHA-256 与源一致，未复制 desktop.ini）；`tools.json` 追加 `screen-numkbd-off`（屏幕外设）、`sys-driver-master` / `sys-driver-genius`（系统工具，带 `av: true`）、`net-iconfix`（网络）、`app-honghe-ppt`（常用软件）；同步版本号到 1.8.4（`app\__init__.py`、`installer\扶风工具箱.iss`、`docs\CHANGELOG.md`），同步 `scripts\test_icons.py`、`scripts\test_full.py`、`scripts\test_redesign.py` 的工具数量与需放行数量。
- 为什么：用户要求把「实用工具」文件夹内全部工具和鸿合 PPT 助手一并合入工具箱。驱动大师与驱动精灵原文件名即注明退出杀毒后打开，因此卡片保留「需放行」标记与提示条；5 个工具都按本地 exe 的真实图标显示，未手绘替代图标。
- 验证：`test_icons.py` → `OK icons: 98 native software, 4 builtin vector, 14 bundled PNG`；`test_full.py` → 21 项通过 / 0 失败（102 个工具全部命中，需放行 7 个）；`test_adaptive.py` → ALL PASS；`test_redesign.py` → 20 项全 PASS。`pwsh -NoProfile -File scripts\build.ps1` 退出码 0：`release\扶风工具箱_v1.8.4_便携版.zip` 649.4 MB、`release\扶风工具箱_v1.8.4_安装程序.exe` 577.3 MB，构建日志确认压缩了五个新工具，桌面 `扶风工具箱_v1.8.4_安装程序.exe` 与 release 版本哈希一致。发布目录五个文件逐个哈希等于源文件，便携版 zip 五个条目长度等于源文件且内含 tools.json 102 条；打包 exe 离屏启动 4 秒稳定、Responding=True、crash.log 无新增。仅做登记与启动路径验证，未实际运行驱动安装/系统修复类工具，避免修改本机设置。

## 2026-12-27 13:45
- 改了什么：v1.8.3 工具真实图标。`app\icons.py` 新增 `bundled_icon_pixmap` / `shell_icon_pixmap` / `native_tool_pixmap`，`app\widgets.py` 的 `ToolCard.update_theme` 改为 30pt 透明直出真实图标、仅无原生来源时回退强调色矢量；新增 `app\assets\tool_icons\` 14 张官方图标；`tools.json` 的 `other-heu` 加 `icon_path` 指向自带的 `HEU_KMS_Activator_v64.0.0.exe`；`扶风工具箱.spec` 打包图标目录；同步 `app\__init__.py`、`installer\扶风工具箱.iss`、`docs\CHANGELOG.md` 到 1.8.3，新增 `scripts\test_icons.py`。
- 为什么：用户要求工具卡片显示软件本身的图标，不再用统一线性图标代替。97 个条目中 93 个外部软件全部用原生图标：82 个本地程序直接提取，链接类软件、设备管理器、系统服务、磁盘管理使用内置的官方品牌/系统资源图标；唯屏幕、键盘、鼠标、网络 4 个工具箱自带功能保留线性矢量。Windows 旧式 32px 图标走 Explorer 外壳兜底，`.msc` 与 `.cmd` 不再缺图或显示白页。
- 验证：`scripts\test_icons.py` 输出 `OK icons: 93 native software, 4 builtin vector, 14 bundled PNG`；旧回归 `test_full.py` 21 项通过 / 0 失败，`test_adaptive.py` 四模式 `ADAPTIVE RESULT: ALL PASS`。`pwsh -NoProfile -File scripts\build.ps1` 退出码 0（首次 deploy 因遗留 v1.8.2 测试进程占用 exe 失败，正常关闭后重跑成功）：根目录 exe、`release\扶风工具箱_v1.8.3_便携版.zip`（468.8 MB）、`release\扶风工具箱_v1.8.3_安装程序.exe`（400.8 MB）已更新，安装包已复制到桌面。根目录、release 目录和便携版 zip 均含 14 张 PNG；打包 exe 离屏启动 4 秒进程稳定、Responding=True、无新增 crash.log。

## 2026-12-23 23:35
- 改了什么：`scripts\build.ps1` 取版本号时显式把项目根目录加入嵌入 Python 的导入路径，修复打包已经成功但脚本无法 `from app import APP_VERSION` 的报错。
- 为什么：`runtime\python.exe -c` 不自动把当前目录加入 `sys.path`，一条命令必须在最后交付步骤也返回成功。
- 验证：重跑 `pwsh -NoProfile -File scripts\build.ps1` 退出码 0；产物 `扶风工具箱.exe`、`release\扶风工具箱_v1.8.2_便携版.zip`（491313717 字节）、`release\扶风工具箱_v1.8.2_安装程序.exe`（419946257 字节）全新生成，安装程序已复制桌面。以 `QT_FONT_DPI=144`、`QT_AUTO_SCREEN_SCALE_FACTOR=1` 启动打包后的 exe：标题 `扶风工具箱 v1.8.2`、进程响应正常、窗口 1846×1263 位于 (358,84) 未占满 2560×1440 桌面，主窗口可正常关闭，未产生 crash.log。测试期间旧诊断遗留的 CPU-Z / GPU-Z 已各用主窗口正常关闭。

## 2026-12-23 23:29
- 改了什么：v1.8.2 适配修复。`main.py` 启动前用 PassThrough 像素取整并允许未处理触摸合成鼠标；`app/theme.py` 检测触屏并放大导航、启动按钮、顶栏按钮、搜索框、菜单项及滚动条；`app/widgets.py` 接入 QScroller 惯性滚动；`app/main_window.py` 按可用桌面面积确定初始窗口并居中、保留最小 800×420 可调尺寸，工具 ShellExecute 改后台 STA 线程，完成后回主线程更新最近使用或弹失败提示，重复点击只提示正在启动。同步 1.8.2 版本号与变更日志，新增 `scripts/test_adaptive.py` 四模式回归、`scripts/build.ps1` 与 `AGENTS.md` 一条命令发布流程。
- 为什么：触屏无法用惯性滚动且点击区域偏小；1920×1080@150% 等非整数缩放下 Qt 默认把缩放向上取整，导致窗口按错误逻辑尺寸创建并占满屏幕、标题栏命中坐标偏移、拖动与实际指针不一致，贴边也不生效；部分硬件工具初始化或等待 UAC 时同步 ShellExecute 阻塞 GUI 线程，表现为打开几个工具后主程序卡死。
- 验证：`test_adaptive.py` ALL PASS — 150% 离屏子进程 dpr=1.5、1707×928 可用区下窗口 1231×842、可调至 860×500、四边四角命中 10–17/标题 2/客户区 1、最大化客户区 2560×1392、还原 1000×560；触屏模式三处滚动区已绑定 QScroller，启动按钮最小 76×36；后台启动模拟慢调用 800ms 时启动调用 1ms 返回、事件循环最大间隔约 23ms、重复触发不重复执行；真实 STA 线程 ShellExecuteW `cmd /c exit 0` 完成信号约 0.15s。旧回归 `test_full.py` 21/21、`test_builtins.py`、`test_dblclick.py`、`test_frameless.py` 全部通过，无新 crash.log。修改完成后用一条命令重打 exe、便携版与安装程序并复制桌面，见下一次验证记录。

## 2026-12-13 23:50
- 改了什么：installer/扶风工具箱.iss —— 加升级安装检测。[Setup] 显式 UsePreviousAppDir=yes + CloseApplications=yes；[Code] 读 HKCU/HKLM Uninstall key 的 DisplayVersion，InitializeSetup 检测到旧版时弹「将以升级模式覆盖原目录」提示，CurStepChanged 写 "Upgrade install from X to Y" 日志。docs/CHANGELOG.md 记 1.8.1 并把版本号规则改为用户新规（大更新 +0.1.0、小更新 +0.0.1）。版本号同步 1.8.1（app/__init__.py、iss 的 MyAppVersion/VersionInfoVersion）。
- 为什么：用户要求「本地有已安装的先前版本时，运行新安装包是在已有基础上安装，而不是另外装一个」。实测确认 Inno 同 AppId 默认就会覆盖原目录，痛点是向导零提示；另发现安装时旧版若在运行会文件占用失败，CloseApplications 解决。
- 验证：test_full.py 21 项全过（v1.8.1）；新安装包在本机 1.8.0 上 /SILENT 重装，日志输出 "Upgrade install from 1.8.0 to 1.8.1 completed"、目录仍是 C:\Users\扶风\AppData\Local\Programs\扶风工具箱。调试中踩过的坑：[Code] 字符串里的 AppId { 不能用 {{（ExpandConstant 才展开），RegQueryStringValue 直接收普通字符串；MsgBox 第三参用 mbInformation；无效的 UpdateReadyMemo/NextButtonClick 覆盖会编译报错，已删。

## 2026-12-14 00:05
- 改了什么：release\扶风工具箱\ 发布目录副本删冗余（不改 tools\ 源目录、不改任何代码）：CrystalDiskInfo CdiResource\themes 删 35 个非默认主题留 Shizuku（DiskInfo.ini 的 ThemeShizuku 指定项）230.4MB；CrystalDiskMark CdmResource\Themes 删 41 个留 ShizukuLightAnimalEars~TenmuShinryuusai 101.4MB；aida64\Language 删 42 个非中文语言文件留 ulang_cn.txt（英文为内置默认）12.3MB；多架构副本（iss 为 x64compatible 用不到）HWiNFO_ARM64/HWiNFO32/cpuz_x32/Dism++ARM64/Plugin.arm64.dll/ventoy\altexe/linx\32-bit/DiskInfo32S/DiskMark32S/DiskSpd32 共 23.8MB。
- 为什么：用户要求极限压缩安装包体积，前提是不改动文件、保证文件完整性。
- 验证：删前对发布目录做逐文件基线快照（release\_payload_baseline.txt，2788 条「相对路径|字节数」），删后核验：kept 1104 全部字节数与基线一致（mismatch=0）、deleted 1684 全部落在删除清单前缀内（out-of-plan=0）。ISCC 重编 743.2MB → 400.5MB（-46.1%）。注意 Test-Path 对含 [] 的文件名（如 thaiphoon 的 [Rev.1.03].hwp）会把方括号当通配符导致误报缺失，核验必须用 -LiteralPath。

## 2026-12-14 00:15
- 改了什么：scripts/make_release.py 把发布目录精简固化为 prune_stage()（copytree 完成后自动执行）：PRUNE_THEME_DIRS 按 ini 的 ThemeShizuku 指定项各留一个主题（CDI 留 Shizuku、CDM 留 ShizukuLightAnimalEars~TenmuShinryuusai）、PRUNE_LANGS 的 aida64 Language 只留 ulang_cn.txt、PRUNE_FILES/PRUNE_TREES 删 ARM64/32 位副本。修掉初版「两个主题目录共用一份 keep 名单导致 CDI 多留 CDM 主题」的 bug（改为每目录独立 keep）。
- 为什么：直接删 release\扶风工具箱\ 会被 make_release.py 第 51 行的 rmtree 全量重建吞掉，删减必须写进打包脚本才能持久。
- 验证：make_release.py 输出 pruned 369.1 MB；便携版 zip 818 → 468.5MB（1104 files）、安装程序 743.2 → 400.5MB；全新安装 CDI/CDM 主题各 1 个、冒烟启动正常、卸载清机确认。
