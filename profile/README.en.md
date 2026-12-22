<p align="center"><a href="README.md">简体中文</a> · <b>English</b></p>

<p align="center">
  <a href="https://axongui.github.io/en/"><img src="https://img.shields.io/badge/docs-English-2ea44f" alt="docs"></a>
  <a href="https://axongui.github.io/"><img src="https://img.shields.io/badge/%E6%96%87%E6%A1%A3-%E4%B8%AD%E6%96%87-3451b2" alt="中文文档"></a>
  <img src="https://img.shields.io/badge/python-3.12%2B-3451b2" alt="python">
  <img src="https://img.shields.io/badge/license-MIT-3451b2" alt="license">
</p>

---

**Axon** is a hybrid desktop framework with a pluggable host: write the host in Python, Rust, or Go, and the interface in any web frontend.

The same page code runs on four hosts without changing anything on the web side:

| Host | Host language | Window / WebView |
| --- | --- | --- |
| PySide6 | Python | Qt WebEngine |
| pywebview | Python | system WebView (WebKitGTK / WKWebView / WebView2) |
| Tauri 2 | Rust | system WebView (wry) |
| MyGo | Go | system WebView |

One line on the host and one on the page make a cross-process call:

```python
from axon import AxonController

@AxonController("MainView")          # the window name
class Calc:
    def add(self, a, b):
        return a + b
```

```javascript
import { Axon, AxonInit } from "axon-gui";

await AxonInit();
await Axon.Calc.add(2, 3);            // -> 5, arguments and results travel as JSON
```

The page side always uses the same `axon-gui` front-end API; each host implements the same protocol behind its own transport.
Both directions call each other like local objects: `Axon("MainView").DocsJS.someFunc(...)`, events in both directions,
a key-value Store shared across windows, multiple windows, and on-demand large payloads. Host capabilities are declared
honestly through caps — nothing degrades silently.

`AxonShell` is a separate optional package for window chrome: skip it if all you need is the framework.

## What is here

| Entry | What it is |
| --- | --- |
| [**Axon**](https://github.com/AxonGUI/Axon) | the framework: Python / Rust / Go hosts, Python / Rust / Go kernels, the web runtime, packaging scripts |
| [**AxonShell**](https://github.com/AxonGUI/AxonShell) | optional window chrome: frameless windows, custom title bar, menus, context menus, resize handles (Qt host) |
| [**templates**](https://github.com/AxonGUI/templates) | 10 app templates: PySide6 / pywebview / Tauri 2 × Vue 3 / React 19 / Angular 22 |
| [**Docs**](https://axongui.github.io/en/) | every example shows the host side and the page side; open it in the Tauri client to run each one |
| [**Releases**](https://github.com/AxonGUI/axongui.github.io/releases) | the docs client (Windows / macOS / Linux) and `axon-gui` wheel/sdist |

## Up and running in three minutes

```bash
uv tool install axon-gui
axon-gui init myapp
cd myapp
uv sync
cd web && npm install && npm run build && cd ..
python main.py
```

`axon-gui init` defaults to PySide6 + Vue 3; `-t pywebview-vanilla` switches to the pywebview host, `-t react` / `-t angular` switch the front-end framework.
See [Quickstart](https://axongui.github.io/en/guide/quickstart) for details and install options, and the
[host capability matrix](https://axongui.github.io/en/guide/hosts) for what each host can do.

## Status

A personal project; the API is still moving, so please don't put it on a production critical path yet.
See the [verification notes](https://axongui.github.io/en/notes/verified) for change requirements and readings.
