# Easy Calendar 多功能学生日历

Easy Calendar 是一个使用 Python 和 PyQt5 开发的 Windows 桌面日历。项目面向学生日常使用，将公历、农历、节气、法定节假日、教学周、天气和日程提醒集中在一个 800 x 600 的桌面界面中。

<p align="center">
  <img src="docs/images/main-window.png" alt="Easy Calendar 主界面" width="800">
</p>

## 功能特性

- **日期信息**：按年、月查看 1901-2100 年的公历、农历、星期、二十四节气和法定节假日。
- **教学周**：设置学期开始日期与周数，在主界面显示并高亮当前教学周。
- **天气信息**：查询城市的当前温度、最高/最低温度、天气图标和生活提示，并可修改默认城市。
- **日程管理**：添加、查看、修改、删除日程，以关键字搜索标题或内容，并在日历中标记已有日程的日期。
- **附件支持**：为日程添加图片或视频，并在日程详情中预览图片、播放视频。
- **提醒与重复**：设置提前提醒，以及每天或按星期重复的提醒规则；到期后弹窗并播放提示音。
- **个性化设置**：切换内置背景，修改默认天气城市和教学周配置，并支持重置本地数据。

<p align="center">
  <img src="docs/images/feature-overview.png" alt="Easy Calendar 功能结构图" width="620">
</p>

## 环境要求

- Windows 10 或 Windows 11
- Python 3.9（推荐；项目源自 Python 3.6/3.9 环境）
- 800 x 600 或更高分辨率
- 网络连接（仅天气查询需要）

项目依赖 PyQt5、OpenCV、NumPy、Requests 和 pywin32。`requirements.txt` 还包含 `winshell`，供打包后的桌面快捷方式脚本使用。

## 快速开始

使用 SSH 克隆仓库：

```powershell
git clone git@github.com:jianglei1111/calendar.git
cd calendar
```

创建虚拟环境并安装依赖：

```powershell
py -3.9 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

从 `code` 目录启动程序：

```powershell
cd code
python mainwindow.py
```

> [!IMPORTANT]
> 当前源码使用 `../static` 和 `../event` 形式的相对路径，因此运行时工作目录必须是 `code`。直接在项目根目录执行 `python code/mainwindow.py` 会导致资源文件无法找到。

## 使用说明

### 浏览日期

- 单箭头按月切换，双箭头按年切换。
- 点击日期区域旁的切换按钮，可在搜索框中输入 `2026年7月` 形式的年月并跳转。
- 日期下方优先显示节假日或节气，否则显示农历日期。

### 管理日程

1. 点击日历中的某一天。
2. 在弹出的日程列表中选择已有日程，或点击添加日程。
3. 填写标题、类型、起止时间和描述；按需添加图片、视频与提醒规则。
4. 保存后，该日期右上角会出现日程标记。

主界面搜索框默认按关键字查询日程标题和正文。

### 配置教学周与天气

- 在设置窗口中填写开学第一周内的日期和学期周数，然后应用设置。
- 天气默认城市保存在本地配置中，也可以通过主界面搜索框临时查询其他城市。
- 天气功能依赖第三方在线接口；接口不可用、城市名称无效或网络异常时，天气信息可能无法加载。

## 项目结构

```text
calendar/
├─ code/
│  ├─ mainwindow.py       # 主窗口、日历切换、天气和提醒调度
│  ├─ window.py           # 设置、日程、重复规则、提醒和搜索窗口
│  └─ tools.py            # 日期、教学周、天气、事件和媒体辅助逻辑
├─ event/
│  └─ event.json          # 本地日程数据
├─ static/
│  ├─ img/                # 界面图片资源
│  ├─ calendar.txt        # 1901-2100 年日历静态数据
│  ├─ city.json           # 城市与天气接口代码映射
│  ├─ setting.json        # 背景、城市和教学周等设置
│  └─ 提示音.mp3          # 日程提醒音
├─ docs/images/           # README 图片
├─ requirements.txt       # Python 依赖
└─ start.py               # 打包版本的 Windows 快捷方式生成脚本
```

日程图片和视频会分别保存到 `event/images/<事件ID>/` 与 `event/videos/<事件ID>/`。这些目录属于本机用户数据，默认不会提交到 Git。

## 核心模块

| 模块 | 主要职责 |
| --- | --- |
| `mainwindow.py` | 构建主界面，渲染日期与教学周，查询天气，切换年月，扫描并触发提醒。 |
| `window.py` | 实现设置窗口、日程编辑器、重复规则、提醒弹窗和搜索结果列表。 |
| `tools.py` | 封装日期/月份/事件对象，以及配置读写、天气查询、媒体预览等工具函数。 |

项目采用本地文件存储，不需要数据库：设置和日程使用 JSON，日期基础数据使用 GBK 编码的 TXT 文件。

## 已知限制

- 依赖 Windows API 和 pywin32，当前不能直接在 macOS 或 Linux 上运行。
- 天气服务使用第三方 HTTP 接口，服务状态和数据准确性不由本项目控制。
- 本地 JSON 文件没有并发写入保护，不适合多个进程同时运行。
- `start.py` 面向包含 `mainwindow/mainwindow.exe` 的打包目录；源码运行请使用 `code/mainwindow.py`。
- 项目暂未提供自动化测试，当前校验以静态语法、数据文件格式和原课程设计中的手工用例为主。

## 资料来源

README 中的主界面截图和功能结构图提取自项目原始课程设计报告；报告原件包含个人信息，因此未提交到仓库。

## 许可证

本仓库暂未提供开源许可证。未经版权所有者明确许可，不应将代码用于再分发或商业用途。
