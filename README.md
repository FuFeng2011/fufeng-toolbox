# 扶风工具箱（FufengBox）

> **v2.0.0 正式版说明**：当前正式版已改为 C# / WPF，目标 .NET Framework 4.8。桌面「扶风工具箱」指向 `release\扶风工具箱_v2.0.0\扶风工具箱.exe`，桌面另有 `扶风工具箱_v2.0.0_安装程序.exe`；安装器内置微软官方 .NET 4.8 离线包，简体中文界面。下文安装包、Python 与自动主题等旧说明仅属于保留的 Python 1.9.0 历史成品。新版的浅色与深色自动跟随 Windows，不提供手动切换；左下「外观」只管理过渡动画，本机只记住动画偏好、分类改名和自定义工具，旧版手动选择的主题会被忽略。左侧分类与工具卡片都可右键出菜单：可新建分类、全部分类可改名，「自定义」与自建分类可删除；扫描 tools 文件夹后会先问每个程序放进哪个分类，不会自动建类。原工具箱清单的 102 项全部保留，另追加 10 个常用软件官网入口（共 112 项），其中 21 个网页入口只在你点击后用默认浏览器打开；最近使用不再保留。下方安装包、Python 与自动主题等说明仅属于保留的旧正式 1.9.0 成品，不适用于新测试版。

> 开发构建：`pwsh -NoProfile -File scripts\build-beta.ps1`。新架构约定见项目 `AGENTS.md`，变更与验证见 `DEVLOG.md`。

仿照「图吧工具箱」的本地硬件工具箱：微软商店风格的两栏界面，浅灰白 / 深色主题
自动跟随 Windows，硬件概览搭配两列工具卡片。**完全离线、无广告、不联网。**

![版本](https://img.shields.io/badge/version-1.9.0-blue) ![平台](https://img.shields.io/badge/Windows-7%20%7C%2010%20%7C%2011-success)

版本迭代记录见 [CHANGELOG.md](CHANGELOG.md)。

## 功能

- **首页概览**：系统 / 处理器占用 / 内存 / 开机时长实时显示，存储空间卡片启动即显示各硬盘容量（每 2 秒刷新）
- **本机信息**：型号、系统版本、内存条品牌频率、显卡显存品牌、显示器型号尺寸、磁盘型号、
  声卡网卡等详细信息直接展示在首页（SMBIOS / EDID / 注册表解析，Win7 ~ Win11 通用）
- **工具卡片**：按分类浏览、搜索、点击即启动；缺失的工具显示「未找到」标记
- **内置小工具**（无需下载任何东西）：
  - 屏幕检测 —— 全屏纯色循环，检查坏点 / 漏光
  - 键盘测试 —— 按键显示与连击记录
  - 鼠标测试 —— 左中右键 / 双击 / 滚轮 / **侧键1、侧键2（前进后退）** 计数
  - 网络检测 —— Ping 测试 + ipconfig 本机网络信息
- **第三方工具已内置**：CPU-Z、Core Temp、HWiNFO、GPU-Z、FurMark、nvidiaInspector、
  MemTest64、CrystalDiskInfo、CrystalDiskMark、DiskGenius、HD Tune、Geek Uninstaller、
  Dism++、BlueScreenView、DirectX 修复工具已打包在 `tools\` 里，开箱即用
- **系统工具**：任务管理器、资源监视器、设备管理器、磁盘管理、注册表等一键直达
- **自定义**：「添加工具」把任意 exe 加入工具箱；「扫描 tools 文件夹」批量添加

## 怎么用

**方式一：一键安装程序（推荐发给朋友）**
双击 `release\扶风工具箱_v1.9.0_安装程序.exe`，像微信 / QQ 一样下一步下一步即可：
可选安装目录、自动创建桌面和开始菜单快捷方式、自带卸载程序（控制面板可卸载）。
默认装到 `%LOCALAPPDATA%\Programs\扶风工具箱`（无需管理员权限）。

**方式二：便携版（解压即用）**
解压 `release\扶风工具箱_v1.9.0_便携版.zip`，双击文件夹里的 `扶风工具箱.exe`。
整个文件夹可放 U 盘 / 任意盘任意位置，绿色无残留，删文件夹即卸载。

**方式三：开发目录直跑**
双击项目根目录的 **`扶风工具箱.exe`**；绿色软件布局，exe 和 `_internal`、`tools.json`、
`tools\` 四样必须待在一起——拷贝时请整文件夹一起拷。

通用说明：双击卡片启动对应工具，单击卡片右下「…」可改名分类或移除工具；想再补充工具，把绿色版解压到 exe 旁边的 `tools\`
子文件夹，在「添加工具」菜单点「扫描 tools 文件夹」；或在卡片上右键「指定程序路径」。
浅色与深色外观自动跟随 Windows 的「应用模式」，无需手动切换。

## 生成发布包

```
cd /d D:\Tool-FufengBox
runtime\python.exe -m PyInstaller --noconfirm --clean 扶风工具箱.spec
runtime\python.exe scripts\deploy.py          # exe+_internal 挪到根目录并精简无用组件
runtime\python.exe scripts\make_release.py    # 生成 release\扶风工具箱\ 和便携版 zip
"D:\Tool-Inno Setup 6\Inno Setup 6\ISCC.exe" installer\扶风工具箱.iss   # 编译一键安装程序
```

发版时记得改 `app\__init__.py` 的版本号、`docs\CHANGELOG.md` 记一条，并同步
`installer\扶风工具箱.iss` 里的 `MyAppVersion`（及 README 徽章）。

## 更换图标

应用图标以项目根目录的 **`fufeng.ico`** 为唯一来源（exe 文件图标在打包时嵌入，
窗口 / 任务栏 / 侧边栏 Logo 在运行时从该文件读取）。换图标只需：

1. 用新图替换 `fufeng.ico`（建议多尺寸 ICO，含 16 / 32 / 48 / 256）
2. 重新打包（exe 图标需要重打包才更新；窗口 / 侧边栏图标重启即生效）

保护机制：`scripts\make_icon.py`（默认图标生成脚本）检测到 fufeng.ico 已存在时
会自动跳过，不会把自定义图标重置回默认 Logo；确需恢复默认图标才用 `--force`。

## Win7 兼容性（重点）

本程序 **不依赖 WebView2 / Edge / 任何浏览器内核**，界面是 PyQt5 原生控件绘制
（Qt 5.15.2 是官方支持 Win7 的最后一个 Qt 5 版本），Win7 裸系统（未装任何运行库）可直接运行。

exe 用项目内置的 Python 3.8.10（最后支持 Win7 的 Python 版本）+ PyInstaller 打包，
把 `dist\扶风工具箱\` 整个文件夹拷到 Win7 机器上即可用：

| 目标系统 | 要求 |
| --- | --- |
| Windows 7 SP1 64 位 | 直接双击 `扶风工具箱.exe` |
| Windows 7 32 位 | 需换 32 位运行时重新打包（见下方注意事项） |
| Windows 10 / 11 | 直接双击 `扶风工具箱.exe` |

**Win7 32 位**：下载 [python-3.8.10-embed-win32.zip](https://mirrors.huaweicloud.com/python/3.8.10/python-3.8.10-embed-win32.zip)，
删除 `runtime\` 后解压为新的 `runtime\`，编辑 `runtime\python38._pth` 加入
`Lib\site-packages` 和 `import site` 两行，再把 `Lib\site-packages` 整个文件夹
从 64 位版拷过来（PyQt5 的纯 Python 部分通用，但 sip 的 pyd 不通用，建议用
`runtime\python.exe -m pip install -i https://mirrors.aliyun.com/pypi/simple/ PyQt5` 重装一遍）。

### 注意事项

- Win7 需已安装 SP1；若报缺少 `api-ms-win-crt` 运行库，装一下
  [Visual C++ 2015 运行库](https://www.microsoft.com/zh-cn/download/details.aspx?id=48145)（绝大多数 Win7 已有）
- 主题、最近使用记录保存在 exe 旁的 `app_state.json`，自定义工具保存在 `user_tools.json`，删除即重置
- 如果程序行为异常，查看 exe 旁是否生成了 `crash.log`（程序已内置异常钩子，意外错误会记录而不是闪退）

## 重新打包 exe

改完代码后想重新出 exe，用项目自带的 3.8 运行时执行（**不要**用 Win10/11 上装的新版
Python 打包——那样打出的 exe 在 Win7 上跑不了）：

```
cd /d D:\Tool-FufengBox
runtime\python.exe -m pip install pyinstaller pillow -i https://mirrors.aliyun.com/pypi/simple/
runtime\python.exe scripts\make_icon.py
runtime\python.exe -m PyInstaller --noconfirm --clean --windowed --onedir --name 扶风工具箱 --icon fufeng.ico main.py
runtime\python.exe scripts\deploy.py
```

`scripts\make_icon.py` 只在图标改动时需要重跑；`scripts\deploy.py` 会把 exe 和 `_internal`
挪到项目根目录、并剔除 QML/软件 OpenGL 等 40MB 用不到的 Qt 组件（老设备冷启动更快）。
`scripts\make_release.py` 生成的 `release\扶风工具箱\` 是编译安装包的暂存目录
（约 600MB），编译完安装程序后可整目录删除，下次发版会自动重新生成。

## 目录结构

```
Tool-FufengBox\
├── 扶风工具箱.exe         ★ 双击启动（根目录即软件）
├── _internal\             exe 的运行库（Python 3.8 + Qt 5.15，必须和 exe 同目录）
├── tools.json             内置工具清单（可自行编辑增删）
├── tools\                 已内置 CPU-Z / GPU-Z / CrystalDiskInfo 等官方版工具
├── main.py                源码入口（重新打包用）
├── app\                   源码：界面与逻辑
├── runtime\               便携版 Python 3.8.10 + PyQt5 + PyInstaller（仅重新打包时用）
├── fufeng.ico             程序图标（exe / 窗口 / 侧边栏 Logo 都读它，直接替换即可换图标）
├── 扶风工具箱.spec         PyInstaller 配置
└── scripts\               图标生成 / 预览 / 回归测试（开发用）
```

## 技术说明

- 界面：PyQt5 5.15.11（Qt 5.15.2），QSS 深浅双主题，SVG 矢量图标自适应着色
- 硬件信息：纯 ctypes + winreg 读取（GetSystemTimes / GlobalMemoryStatusEx / 注册表显卡类设备），
  Win7 ~ Win11 通用，不依赖 wmic（Win11 24H2 已移除 wmic）
- 高分屏：启用 Qt HighDPI 缩放；Win10/11 下标题栏自动跟随深色主题
