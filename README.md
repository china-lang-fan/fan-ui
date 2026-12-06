# fan-ui

凡语言原生桌面 GUI 库。用凡语言自身编写，经 FFI（`外部接口/动态库`）驱动系统安装的
[IUP](https://www.tecgraf.puc-rio.br/iup/) C 工具包，提供窗口、控件、布局与事件回调能力。
同一套源码在 Linux（GTK 后端）、macOS（Cocoa 后端）、Windows（Win32 后端）运行，
Rust tree、Rust VM、Go 三个引擎行为一致。

## 特性

- **纯凡语言实现**：不含任何宿主原生代码，不改 fan-rust / fan-go，三引擎天然一致。
- **原生窗口控件**：基于 IUP，本地观感，单线程同步事件回调（复用 FFI 回调能力）。
- **独立 Git 包**：经 `fan 模块` 从 Git 安装，不并入标准库 fan-sdk。

## 前置：安装 IUP

fan-ui 不随包分发 IUP 动态库，需先在系统安装：

| 平台 | 安装方式 |
| --- | --- |
| Linux（Debian/Ubuntu） | `sudo apt install libiup-dev`（或按发行版软件包安装 IUP/GTK 后端） |
| macOS | Homebrew 或 IUP 官方 dmg，确保 `libiup.dylib` 在库搜索路径 |
| Windows | 安装 IUP 官方二进制包，把 `iup.dll` 放入程序目录或加入 PATH |

库缺失时 fan-ui 会返回带安装指引的中文错误，不会崩溃。

## 安装

在凡项目根目录：

```
fan 模块 init 我的gui程序
fan 模块 add fan-ui https://github.com/china-lang-fan/fan-ui.git
```

依赖被物化到项目的 `依赖/fan-ui/`，并生成 `fan.toml` / `fan.lock`。

## 最小示例

```凡
导入 "依赖/fan-ui/界面/生命周期" 作为 生命周期
导入 "依赖/fan-ui/界面/控件" 作为 控件
导入 "依赖/fan-ui/界面/容器" 作为 容器
导入 "依赖/fan-ui/界面/属性" 作为 属性
导入 "依赖/fan-ui/界面/事件" 作为 事件

函数 点击问候(任意 按钮, 任意 参数)
    属性.设置属性(按钮, "TITLE", "你好，凡语言！")
    返回 事件.默认
结束

生命周期.打开界面()
变量 按钮 = 控件.创建按钮("点我")
事件.注册事件(按钮, "ACTION", 点击问候)
变量 盒 = 容器.纵向盒([按钮])
变量 窗体 = 控件.创建窗口(盒)
属性.设置属性(窗体, "TITLE", "凡语言 GUI")
控件.显示(窗体)
生命周期.进入主循环()
生命周期.关闭界面()
```

## 目录结构

```
fan-ui/
├── fan.toml        # 包清单，供 fan 模块 消费
├── 界面/           # 库源码（底层绑定 + 中文 API 分层）
├── 示例/           # 可运行示例
└── 测试/           # 库缺失安全跳过的对拍测试
```

## 测试

```
fan 测试 ./测试
```

不依赖外部库的纯逻辑用例全平台运行；依赖真实 IUP 的集成用例在库或显示服务缺失时安全跳过。
Linux 无头环境可用 `xvfb-run` 提供虚拟显示。
