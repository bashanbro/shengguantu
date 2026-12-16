<div align="center">
  <img src="docs/images/logo.png" width="128" alt="升官图游戏图标">
  <h1>升官图</h1>
  <p>从白丁起步，在一局明代官场棋局中步步升迁。</p>
  <p><strong>Windows 桌面游戏 · Python 3.10 · PyQt6</strong></p>
</div>

## 游戏画面

![升官图游戏主界面](docs/images/gameplay.png)

## 项目简介

《升官图》是一款以传统官阶晋升为主题的桌面棋盘游戏。玩家从「白丁」开始，每回合掷出结果，在棋盘上沿不同仕途路线前进；选择版本、施策和使用道具，争取登阁或抵达「荣归」。

游戏使用 Python 和 PyQt6 编写，提供 Windows 单文件发行版。游戏界面、棋盘、道具和配乐资源由项目作者制作。

## 游戏特色

- **五种仕途规则**：循序科举、功名取士、品学兼优、纵横仕途、乱世求存，各自采用不同的官职进退表。
- **六种掷骰结果**：德、功、才、脏、良、柔；当前官职和所选规则共同决定每种结果的去向。
- **施策与道具**：查看局势推演，调整策略倾向；在结算前使用谋略或道具，改变结果或规避风险。
- **官场经营**：处理银两、税赋、俸禄、国库、贷款、衙门打点与随机事件。
- **单人及多人玩法**：配置真人或电脑玩家；多人在线模式使用主机与加入者直连。
- **个性化体验**：多款游戏主题、背景图片与背景音乐设置，棋盘支持缩放和平移。
- **存档与记录**：保存和恢复对局，查看仕途经历、排行榜与游戏进度。

## 开始游戏

### Windows 发行版

1. 打开本仓库的 **Releases** 页面。
2. 在最新版本的附件中下载 `shengguan.exe`。
3. 双击运行。

发行版是 Nuitka 打包的单文件 Windows 程序，不需要另行安装 Python。程序包内含道具、字体、官职图和应用图标；**背景图片与背景音乐不随 EXE 打包**，可在游戏的设置中自行选择。

如果 Windows 提示缺少运行库，请安装适用于 x64 的 [Microsoft Visual C++ Redistributable](https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist) 后再启动。

### 从源码运行

需要 Windows 和 Python 3.10。打开 PowerShell，在项目目录执行：

```powershell
py -3.10 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python shengguan.py
```

若 PowerShell 阻止激活虚拟环境，也可以不激活，直接运行：

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe shengguan.py
```

## 基本玩法

1. 选择游戏模式、规则版本和策略，配置玩家后开始新局。
2. 点击 **听天命**，转盘给出「德、功、才、脏、良、柔」之一。
3. 查看结果对应的官职去向；开启策略模式时，可在结算前施策或使用可用道具。
4. 点击 **谢主隆恩** 结算本回合，管理资源并继续仕途。
5. 抵达「荣归」、满足其他胜利条件，或进行回合数结算。

五种规则版本简介：

| 版本 | 风格 |
| --- | --- |
| 循序科举 | 平衡稳健，适合初次游玩 |
| 功名取士 | 重视功勋与晋升速度 |
| 品学兼优 | 强调德行与清名 |
| 纵横仕途 | 注重权谋与路线博弈 |
| 乱世求存 | 机遇与风险并存 |

### 操作提示

| 操作 | 功能 |
| --- | --- |
| 点击「听天命」 | 掷出本回合结果 |
| 点击「谢主隆恩」 | 结算当前结果 |
| 空格 / 回车 | 在允许投掷时快速掷骰 |
| Ctrl + 鼠标滚轮 | 缩放棋盘 |
| 在棋盘上拖动 | 平移棋盘视图 |
| 点击玩家头像 | 查看玩家详细状态 |

### 多人在线

多人在线模式采用 TCP 主机—加入者连接方式，不依赖公共匹配服务器。主机选择「作为主机」，其他玩家选择「加入主机」，并填写主机可访问的 IP 地址、端口和玩家座位。默认端口为 `39527`；跨网络连接时，需要由主机自行配置防火墙和路由器端口转发。

## 构建 Windows 单文件程序

发行构建要求 Windows x64、Python 3.10 和 Python Launcher。在 PowerShell 中运行：

```powershell
.\build_release.ps1
```

构建脚本会安装固定版本的 PyQt6 与 Nuitka、运行回归测试，并生成：

```text
dist\shengguan.exe
```

首次构建需要联网，以便 Nuitka 下载 MinGW64 编译器。单文件包内置道具图片、字体、官职图、`logo.bs`、奔马动画素材及 EXE 图标；背景图片和背景音乐不打包。更多发布细节见 [RELEASE.md](RELEASE.md)。

运行测试：

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
```

## 项目结构

```text
shengguantu/
├── shengguan.py           # 游戏主程序与界面
├── version.py             # 官职进退规则表
├── itemClass.py           # 道具定义
├── netplay.py             # 多人在线连接
├── audio_generator.py     # 音频资源处理
├── assets/
│   ├── audio/             # 背景音乐与音效（源码运行时使用）
│   ├── daoju/             # 道具图像资源
│   ├── fonts/             # 游戏字体
│   ├── 官职表/             # 官职图像资源
│   └── logo.ico           # 应用图标
├── docs/images/           # README 展示图片
├── tests/                 # 回归测试
├── requirements.txt       # 运行依赖
└── build_release.ps1      # Windows 单文件构建脚本
```

## 数据与资源说明

- 游戏设置、进度和排行榜保存在当前 Windows 用户的应用数据目录中。
- 源码运行时可使用 `assets/audio/` 中的音乐；发行版不预置背景音乐或背景图片。可在 **设置 → 外观** 中选择自己的文件。
- `assets/daoju/`、`assets/fonts/` 和 `assets/官职表/` 中的资源用于游戏运行和发行构建。

## 反馈与许可

欢迎通过 GitHub Issues 报告问题或提出改进建议。

作者说明本软件可免费获取和使用。当前仓库未附 `LICENSE` 文件，因此代码和素材的复制、修改、商用及再分发权限尚未由仓库许可证明确；请勿仅凭「免费」推断其为开放许可。
