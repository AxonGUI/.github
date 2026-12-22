<p align="center"><a href="README.en.md">English</a> · <b>简体中文</b></p>

<p align="center">
  <a href="https://axongui.github.io/"><img src="https://img.shields.io/badge/%E6%96%87%E6%A1%A3-%E5%9C%A8%E7%BA%BF%E9%98%85%E8%AF%BB-3451b2" alt="文档"></a>
  <a href="https://axongui.github.io/en/"><img src="https://img.shields.io/badge/docs-English-2ea44f" alt="docs"></a>
  <img src="https://img.shields.io/badge/python-3.12%2B-3451b2" alt="python">
  <img src="https://img.shields.io/badge/license-MIT-3451b2" alt="license">
</p>

---

**Axon** 是一个宿主可插拔的混合桌面框架：用 Python、Rust 或 Go 写宿主，用任意 Web 前端写界面。

同一份页面代码可以跑在四种宿主上，页面侧不用改：

| 宿主 | 宿主语言 | 窗口 / WebView |
| --- | --- | --- |
| PySide6 | Python | Qt WebEngine |
| pywebview | Python | 系统 WebView（WebKitGTK / WKWebView / WebView2） |
| Tauri 2 | Rust | 系统 WebView（wry） |
| MyGo | Go | 系统 WebView |

宿主和页面各写一行，就是一次跨进程调用：

```python
from axon import AxonController

@AxonController("MainView")          # 窗口名
class Calc:
    def add(self, a, b):
        return a + b
```

```javascript
import { Axon, AxonInit } from "axon-gui";

await AxonInit();
await Axon.Calc.add(2, 3);            // → 5，参数和返回值走 JSON
```

页面侧始终是同一套 `axon-gui` 前端 API，不同宿主通过各自的传输层实现同一份协议。
两个方向都能像调本地对象一样调对方：`Axon("MainView").DocsJS.someFunc(...)`、双向事件、
跨窗口共享的 key-value Store、多窗口，以及按需加载大块数据。宿主能力通过 caps 如实声明，不做静默降级。

外观层 `AxonShell` 是单独的包：只要框架能力，可以不要它。

## 这里有什么

| 入口 | 是什么 |
| --- | --- |
| [**Axon**](https://github.com/AxonGUI/Axon) | 框架本体：Python / Rust / Go 宿主、Python / Rust / Go 内核、前端运行时、打包脚本 |
| [**AxonShell**](https://github.com/AxonGUI/AxonShell) | 可选窗口外观层：无边框窗口、自绘标题栏、菜单、右键菜单、缩放手柄（Qt 宿主） |
| [**templates**](https://github.com/AxonGUI/templates) | 10 套应用模板：PySide6 / pywebview / Tauri 2 × Vue 3 / React 19 / Angular 22 |
| [**文档站**](https://axongui.github.io/) | 每个示例都有宿主侧 / 页面侧写法；在 Tauri 客户端里可以逐个点着跑 |
| [**Releases**](https://github.com/AxonGUI/axongui.github.io/releases) | 文档客户端（Windows / macOS / Linux）与 `axon-gui` 的 wheel/sdist |

## 三分钟跑起来

```bash
uv tool install axon-gui
axon-gui init myapp
cd myapp
uv sync
cd web && npm install && npm run build && cd ..
python main.py
```

`axon-gui init` 默认生成 PySide6 + Vue 3；`-t pywebview-vanilla` 可换 pywebview 宿主，`-t react` / `-t angular` 可换前端框架。
详细步骤与安装选项见[快速开始](https://axongui.github.io/guide/quickstart)，宿主能力差别见[宿主能力矩阵](https://axongui.github.io/guide/hosts)。

## 状态

个人项目，接口还在调整，不建议直接压在生产核心链路上。改动要求和验证读数见[验证记录](https://axongui.github.io/notes/verified)。
