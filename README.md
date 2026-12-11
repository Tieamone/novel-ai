# novel-ai

![Python](https://img.shields.io/badge/Python-3.10-blue)
![License](https://img.shields.io/badge/License-MIT-green)
![最后提交](https://img.shields.io/github/last-commit/Tieamone/novel-ai)

本地运行的 AI 网文写作系统。只需提供小说名称、类型、关键词和少量人名，就能自动完成从策划、写作、审稿到章节导出的整个流程，提供命令行和浏览器工作台两种使用方式。

## 项目简介

写一部长篇网文，需要反复进行策划、写作和检查。novel-ai 把这些步骤串成一条流水线：程序在本机运行，每本小说的数据保存在本地 SQLite 数据库中；生成文本时需要联网调用阿里百炼或小米 Mimo 的模型接口。

| 阶段 | 做什么 |
| --- | --- |
| 策划 | 生成总大纲、世界观、人物档案和每章的任务卡，并规划全书的伏笔 |
| 写作 | 按任务卡逐章写作，参考前文摘要、人物状态和本章要处理的伏笔 |
| 审稿 | 责任编辑检查剧情与伏笔，读者视角评价可读性，两关都通过才定稿 |
| 导出 | 清理定稿章节中的格式残留，按章导出为 txt 文件 |

## 功能特性

- **全流程自动写作**：生成大纲、世界观、人物档案和章节任务卡，再逐章写作并导出。
- **双重审稿**：责任编辑审稿和读者视角审稿都通过后才定稿，未通过时自动修改重写。
- **大纲伏笔管理**：预先规划伏笔，按章节安排埋入和兑现，并跟踪状态。
- **长篇记忆**：自动保存章节摘要，章节增多后自动压缩，保证前后连贯。
- **断点恢复**：写作中断后可以从异常章节继续，不必从头再来。
- **多种写作风格**：内置 9 种预设风格，也可以自定义。
- **多模型支持**：可使用阿里百炼和小米 Mimo 的模型，并为写作、审稿分别选择模型。
- **浏览器工作台**：在本机浏览器里管理小说、发起生成并查看进度。

## 快速开始

### 环境要求

- Windows，Python 3.10，Node.js（构建工作台界面用）
- 阿里百炼或小米 Mimo 的 API 密钥

### 安装

在 PowerShell 中执行：

```powershell
git clone https://github.com/Tieamone/novel-ai.git
cd novel-ai
python -m venv venv
.\venv\Scripts\python.exe -m pip install -r requirements-web.txt
npm.cmd --prefix web ci
npm.cmd --prefix web run build
```

只用命令行时，安装 `requirements.txt` 即可，不需要 Node.js 和 npm 命令：

```powershell
.\venv\Scripts\python.exe -m pip install -r requirements.txt
```

### 配置密钥

复制 `.env.example` 为 `.env`，等号后直接填入密钥，不加引号。用到哪个服务商就填哪个：

```
DASHSCOPE_API_KEY=sk-你的密钥
MIMO_API_KEY=你的密钥
```

`.env` 已被 Git 忽略，不会提交到仓库。

### 启动

```powershell
.\venv\Scripts\python.exe main.py          # 浏览器工作台
.\venv\Scripts\python.exe main.py --cli    # 命令行
```

## 使用说明

### 命令行

`python main.py --cli` 进入主菜单，可以新建小说、继续已有小说、删除小说和配置模型。

新建小说有两种方式：按向导依次输入信息，或者按 `newbook_template.txt` 的格式填写 `newbook.txt` 后导入。策划完成后进入章节菜单，常用操作包括：

- 自动生成下一章，或批量生成
- 导出所有已审核章节
- 查看和手动编辑章节任务卡
- 管理大纲伏笔，查看伏笔健康度
- 恢复审稿失败的章节，处理异常任务

### 浏览器工作台

运行 `python main.py` 会启动工作台，并自动打开 [本机工作台](http://127.0.0.1:8765)。端口被占用时可追加 `--port 8766`，不想自动打开浏览器时可追加 `--no-browser`。`run_workbench.cmd` 也可以作为快捷入口。

工作台与命令行使用同一个小说库和同一份密钥。生成、审稿和策划在本机后台执行，右下角可以查看进度、提交确认或请求停止。浏览器刷新后可以重新接入正在运行的任务。需要停止服务时，先停止正在执行的任务，等状态更新后在启动窗口按 Ctrl+C。

Windows 下，使用系统 Python 启动时，如果项目里已有 `venv`，会自动使用其中的解释器。

工作台各页面对应命令行的哪些功能，见 [工作台说明](docs/WORKBENCH.md)。

## 配置说明

`config.yaml` 是全局配置文件，分为四节：

| 配置节 | 作用 | 常用配置项 |
| --- | --- | --- |
| `model` | 模型选择与接口节点 | `author`、`reviewer`、`reader_reviewer` 分别指定写作、责任编辑和读者视角使用的模型；`api_region` 指定阿里百炼的接入节点，中国大陆使用 `beijing` |
| `temperature` | 各类任务的生成温度 | 写作、修订、策划等任务分别设置 |
| `novel` | 写作与审稿规则 | `chapter_word_target` 章节目标字数；`max_retry` 每章最多重试次数；`on_review_exhausted` 审稿不达标时停止还是强制通过；`chapter_polish_enabled` 是否启用轻量打磨 |
| `paths` | 数据目录 | `data_dir` 保存小说数据，`output_dir` 保存导出的章节 |

## 项目结构

```text
novel-ai/
├── main.py               # 程序入口：默认启动工作台，--cli 进入命令行
├── run_web.py            # 工作台启动脚本
├── config.yaml           # 全局配置
├── .env.example          # 密钥配置模板
├── core/                 # 写作核心：策划、写作、审稿、记忆、导出
├── workbench/            # 工作台后端接口（Flask）
├── web/                  # 工作台前端页面（Vue）
├── tools/                # 验收与维护脚本
├── tests/                # 离线测试
├── .githooks/             # 提交前检查脚本
├── docs/                 # 项目文档
├── data/                 # 小说数据，每本小说一个子目录
└── output/               # 导出的章节文件
```

## 开发与测试

测试使用模拟的模型响应：

```powershell
.\venv\Scripts\python.exe -m pip install pytest
.\venv\Scripts\python.exe -m pytest
```

`pytest` 运行时会断开网络连接。没有安装 `pytest` 时，可以使用 Python 自带的 `unittest`：

```powershell
.\venv\Scripts\python.exe -B -m unittest discover -s tests -v
```

修改前端页面后，运行 `npm.cmd --prefix web run build` 重新构建。根目录的 `test_mimo_models.py` 会调用真实模型，可能产生费用，需要显式运行。

## 相关文档

- [CHANGELOG.md](CHANGELOG.md)：变更日志
- [工作台说明](docs/WORKBENCH.md)：工作台各页面对应的功能，以及任务和接口
- [开发说明](docs/DEVELOPMENT.md)：模型额度、写作规则和真实模型验收
- [项目白皮书](docs/PROJECT_PROFILE.md)：模块接口、数据库表和配置项的详细说明

## 参与贡献

欢迎提交 Issue 和 Pull Request。

- **报告问题**：提交 Issue 时写明现象、复现步骤和 Python 版本。
- **提交修改**：先 Fork 仓库并新建分支，修改后运行上面的测试命令，再提交 Pull Request 并说明改动内容。
- **提交信息**：使用中文，并以 `feat:`、`fix:`、`docs:` 等前缀标明改动类型。
- **提交前检查**：克隆仓库后执行一次 `git config core.hooksPath .githooks`，之后提交时会自动拦截密钥和个人数据。

## 许可证

本项目采用 [MIT 许可证](LICENSE)。

## 免责声明

- 生成的文本由大模型产生，发布前请自行核实内容，并遵守发布平台的规定。
- 使用阿里百炼、小米 Mimo 等模型服务时，需要遵守对应平台的服务条款，费用以平台账单为准。
