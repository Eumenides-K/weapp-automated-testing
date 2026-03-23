# 微信小程序自动化测试 Skill

[![Install on ClawHub](https://img.shields.io/badge/ClawHub-Install_Skill-blue?logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0xMiAyQzYuNDggMiAyIDYuNDggMiAxMnM0LjQ4IDEwIDEwIDEwIDEwLTQuNDggMTAtMTBTMTcuNTIgMiAxMiAyem0tMSAxNXYtNEg4bDQtNnY0aDNsLTQgNnoiLz48L3N2Zz4=)](https://clawhub.ai/Eumenides-K/weapp-automated-testing)

一个 Agent Skill，让 Agent 能够控制微信开发者工具，对微信小程序进行自动化测试。

## 功能概述

本 Skill 提供了微信小程序自动化测试能力，包括：

- **启动/关闭开发者工具** — 通过 CLI 控制微信开发者工具的启动与关闭
- **页面导航** — 自动跳转到指定小程序页面
- **元素交互** — 模拟点击、文本输入、滚动等用户操作
- **截图** — 对当前页面进行截图，支持 UI 回归测试
- **控制台日志读取** — 读取和分析小程序运行时的控制台日志
- **性能监控** — 采集页面性能指标
- **预置测试场景** — 提供冒烟测试、导航流程测试、表单提交测试、UI 回归测试、用户旅程测试等开箱即用的测试模板

## 前置条件

1. **安装 Node.js 依赖**

   ```bash
   npm install -g miniprogram-automator
   ```

2. **开启微信开发者工具的服务端口**

   打开微信开发者工具 → 设置 → 安全设置 → 开启「服务端口」

3. **将小程序项目导入开发者工具**

   确保你要测试的小程序项目已经导入到微信开发者工具中。

## ⚠️ 关于 CLI 路径

**本 Skill 中微信开发者工具的 CLI 路径是硬编码的**，默认值为：

| 平台 | 默认路径 |
|------|----------|
| Windows | `C:\Program Files (x86)\Tencent\微信web开发者工具\cli.bat` |
| macOS | `/Applications/wechatwebdevtools.app/Contents/MacOS/cli` |

**如果你的微信开发者工具没有安装在默认目录**，需要手动修改以下文件中的路径：

- `scripts/weapp_launcher.py` — 修改 `DEFAULT_CLI_PATH` 变量
- `scripts/weapp_automation.py` — 修改 `_default_cli_path()` 函数的返回值

或者在代码中初始化时手动指定 `cli_path` 参数：

```python
launcher = WeappLauncher(cli_path=r"D:\你的自定义路径\cli.bat")

config = AutomationConfig(
    project_path=r"你的小程序项目路径",
    cli_path=r"D:\你的自定义路径\cli.bat"
)
```

## 安装方式

将本项目文件夹放置在你使用的 AI 编程助手的 skills 目录下。以 Claude Code 为例：

```
~/.claude/skills/weapp-automated-testing/
```

其他工具请参考各自的 Skill 安装文档。安装完成后，当你提到微信小程序自动化测试相关的需求时，AI 助手会自动调用本 Skill。

## 使用方式

### 通过自然语言对话

安装后，你可以直接用自然语言描述你的测试需求，例如：

- "帮我对小程序首页做一次冒烟测试"
- "截图小程序的首页和个人中心页面"
- "测试从首页到商品详情页的导航流程"
- "读取小程序的控制台错误日志"
- "对登录表单做一次自动化测试"

AI 助手会自动编写并执行测试脚本。

### 核心 API

#### WeappTestRunner（推荐，链式调用）

```python
import sys
sys.path.insert(0, r"~/.claude/skills/weapp-automated-testing/scripts")
from weapp_automation import AutomationConfig, WeappTestRunner

config = AutomationConfig(
    project_path=r"你的小程序项目路径",
    ws_endpoint="ws://localhost:9420"
)

runner = WeappTestRunner(config)
results = (runner
    .navigate("pages/index/index")
    .wait(2)
    .screenshot("home.png")
    .click(".category-item")
    .wait(1)
    .screenshot("after_click.png")
    .get_results())

print(runner.get_summary())
```

#### 可用的链式方法

| 方法 | 说明 |
|------|------|
| `.navigate(page_path)` | 导航到指定页面 |
| `.click(selector)` | 点击元素 |
| `.input(selector, text)` | 在输入框中输入文本 |
| `.screenshot(filename)` | 截图 |
| `.scroll(selector, direction, distance)` | 滚动元素 |
| `.get_wxml(selector)` | 获取 WXML DOM 结构 |
| `.get_data(path)` | 读取页面数据 |
| `.wait(seconds)` | 等待指定时间 |
| `.run()` | 执行所有排队的操作 |
| `.get_results()` | 执行并返回结果列表 |
| `.get_summary()` | 返回通过/失败汇总 |

### 其他 API

| 模块 | 说明 |
|------|------|
| `WeappAutomation` | 单步操作 API，适用于单次操作 |
| `WeappLauncher` | 启动/关闭微信开发者工具 |
| `ConsoleReader` | 读取和分析控制台日志 |
| `PerformanceMonitor` | 采集性能指标 |
| `TestScenarios` | 预置测试场景模板 |

详细的 API 参考文档见 [references/api_reference.md](references/api_reference.md)。

## 常见问题

### 连接被拒绝 (`ECONNREFUSED`)

1. 确认开发者工具已打开且项目已加载
2. 检查安全设置中的「服务端口」是否已开启
3. 确认 WebSocket 端口一致（默认 9420）

### 找不到元素

1. 在操作元素前添加 `.wait(2)` 确保页面加载完成
2. 使用 `.get_wxml("page")` 检查 DOM 结构，确认选择器正确
3. 确认元素在当前页面可见

### 截图为空

1. 确保截图目录存在且可写
2. 在截图前添加 `.wait(1)` 确保渲染完成

## 许可证

本项目采用MIT许可证。
