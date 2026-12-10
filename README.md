<img width="1280" height="720" alt="大满贯" src="https://github.com/user-attachments/assets/1b1ad45e-3925-44e0-891a-a69fff4e59d2" /># 德州扑克游戏|德州扑克金币大厅源码｜Unity + Lua UI 与 C++ 登录回调
Texas Holdem Game Source Code · 德州源码 · 德州撲克源碼 · Poker Lobby Source Code

### 简体中文 | 繁體中文 | English | 图文产品页

Texas Holdem Game Source Code · 德州源码 · 德州撲克源碼 · Poker Lobby Source Code

这是一个面向德州扑克金币大厅、移动端登录和玩法入口的源码与架构资料库。本项目公开了 Unity C# / Lua 的 UI 适配器、签名工具、C++ 异步登录与用户状态回调，以及完整的产品界面截图。

无论你是想研究德州扑克大厅的 UI 桥接架构、Unity 与 Lua 的高效混合开发模式，还是 C++ 服务端的异步回调机制，本仓库提供的代码片段和设计文档都能为你提供极具价值的参考。

德州扑克金币大厅活动界面

### 📖 目录导航 (快速开始)
建议按照以下顺序阅读核心资料：

### 游戏产品与 UI 形态：查看产品截图
UI 桥接与业务扩展：查看 LuaUIObject.cs 与 LuaOSAListAdapter.cs。
客户端安全工具：查看 SignatureTool.cs。
服务端登录回调：查看 external/AsyncLoginCallback.cpp 及相关回调。
架构全貌：阅读 SOURCE-MAP.md 了解每个文件的职责。
(注：当前仓库为可阅读的源码与产品资料集合，并非包含全部 Unity Assets 或完整服务集群的一键部署工程。完整构建范围请参阅 BUILD-SCOPE.md。)

### 🚀 核心参考价值
Unity + Lua UI 架构：通过 C# Adapter 连接 Lua 业务界面，非常适合作为大厅列表、牌桌列表和活动页面扩展的参考。
C++ 异步服务回调：提供登录、登出、用户信息、用户状态和服务器映射的完整回调参考实现。
大厅与多玩法入口：展示了金币场、SNG、MTT、私人局和俱乐部等产品入口与买入档位设计。
真实产品截图：公开登录、金币大厅活动和 SNG 选场界面，便于评估产品风格与交互结构。
### 🏗️ 技术架构
Unable to render rich display

Lexical error on line 8. Unrecognized text.
...[C++ 异步登录与用户回调]客户端：基于 Unity 引擎，使用 C# 编
---------------------^

For more information, see https://docs.github.com/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams#creating-mermaid-diagrams

flowchart LR
    A[Unity 客户端] --> B[C# UI 适配器]
    B --> C[Lua 业务界面]
    A --> D[签名工具]
    C --> E[金币大厅 / SNG 选场 / 活动]
    E --> F[C++ 异步登录与用户回调]

客户端：基于 Unity 引擎，使用 C# 编写底层框架与适配器，结合 Lua 编写高频迭代的业务界面。

服务端：使用 C++ 处理高并发的异步登录验证与用户状态回调。


## 📂 公开源码地图
路径	内容说明
LuaUIObject.cs	Lua UI 对象桥接核心类
LuaOSAListAdapter.cs	Lua 列表适配器（用于大厅列表、牌桌列表等）
LuaOSATableAdapter.cs	Lua 表格适配器
SignatureTool.cs	客户端签名与安全辅助工具
external/AsyncLoginCallback.cpp	C++ 异步登录回调实现
external/AsyncGetUserCallback.cpp	用户信息异步回调
external/AsyncUserServerMapCallback.cpp	用户服务器映射回调
完整说明见 SOURCE-MAP.md。


## 产品截图

<img width="1280" height="720" alt="shop" src="https://github.com/user-attachments/assets/d33b8076-37a9-41c5-a142-d0705659b67b" />
<img width="1281" height="720" alt="paizuo" src="https://github.com/user-attachments/assets/e8d39553-6622-40be-b333-d230080404d3" />
<img width="1280" height="720" alt="mtt" src="https://github.com/user-attachments/assets/2ac57cc0-1116-42f2-8a42-ce971734f67a" />
<img width="1280" height="720" alt="jingdian" src="https://github.com/user-attachments/assets/e1f12763-46cd-4423-acc8-ce4b4dc448a9" />
<img width="1276" height="722" alt="heguang" src="https://github.com/user-attachments/assets/e4791f75-b970-4c91-9fef-ac4a2487897d" />
<img width="1280" height="720" alt="dating" src="https://github.com/user-attachments/assets/b7a7b18e-5414-4cc5-b0dd-35ebcd383834" />
<img width="1280" height="720" alt="action" src="https://github.com/user-attachments/assets/55675cc7-f523-4973-be53-86155076ec7e" />
<img width="1280" height="720" alt="sng" src="https://github.com/user-attachments/assets/a9989f60-f1b5-4476-a3ce-ad621952ae65" />
<img width="1280" height="720" alt="04" src="https://github.com/user-attachments/assets/1b436055-19b4-4b49-9ef4-abc34247321c" />
<img width="1280" height="720" alt="新手训练营" src="https://github.com/user-attachments/assets/7425d853-f66a-4b64-b316-182ff245ee72" />
<img width="1280" height="720" alt="多座竞标赛1" src="https://github.com/user-attachments/assets/851d9eb7-01a5-4b9a-9a40-d728aa7314a0" />
<img width="1280" height="720" alt="大转盘01 (1)" src="https://github.com/user-attachments/assets/aa9e9ba5-d29e-4c5f-b47b-c613bd841377" />
<img width="1280" height="720" alt="大厅01" src="https://github.com/user-attachments/assets/6683bd70-9288-48f1-845b-5a123b4cd907" />
<img width="1280" height="720" alt="保险3" src="https://github.com/user-attachments/assets/fcd18bb2-6e8e-4694-acf7-91eebe26321b" />
<img width="1280" height="720" alt="sng05" src="https://github.com/user-attachments/assets/5fd7f150-cbd5-4238-b476-409acade5839" />


## 公开源码地图

| 路径 | 内容 |
|---|---|
| [`LuaUIObject.cs`](LuaUIObject.cs) | Lua UI 对象桥接 |
| [`LuaOSAListAdapter.cs`](LuaOSAListAdapter.cs) | Lua 列表适配器 |
| [`LuaOSATableAdapter.cs`](LuaOSATableAdapter.cs) | Lua 表格适配器 |
| [`SignatureTool.cs`](SignatureTool.cs) | 客户端签名辅助工具 |
| [`external/AsyncLoginCallback.cpp`](external/AsyncLoginCallback.cpp) | C++ 异步登录回调 |
| [`external/AsyncGetUserCallback.cpp`](external/AsyncGetUserCallback.cpp) | 用户信息回调 |
| [`external/AsyncUserServerMapCallback.cpp`](external/AsyncUserServerMapCallback.cpp) | 用户服务器映射回调 |

完整说明见 [SOURCE-MAP.md](SOURCE-MAP.md)。

## 适合谁阅读

- 研究 Unity 德州扑克大厅 UI 的开发者。
- 需要了解 C# 与 Lua UI 适配方式的客户端工程师。
- 需要参考 C++ 异步登录和用户状态回调的服务端工程师。
- 评估金币大厅、登录流程和 SNG 入口的产品人员。

## 开始阅读


git clone https://github.com/niubideren111/Texas-Holdem-Game-Source-Code.git
cd Texas-Holdem-Game-Source-Code
建议先查看截图，再依次阅读 LuaUIObject.cs、两个 OSA Adapter 和 external/AsyncLoginCallback.cpp。构建前请阅读 BUILD-SCOPE.md。

### 公开范围说明
当前公开仓库是可阅读的源码与产品资料集合，并非包含全部 Unity Assets、完整服务集群、数据库脚本和生产配置的一键部署工程。因此不承诺通过 Docker、CMake 或单条命令即可启动完整游戏。具体构建条件请查阅 BUILD-SCOPE.md。

本项目仅用于软件工程学习、架构研究和合法二次开发。涉及线上服务、支付或用户数据时，请遵守适用法律、平台规则和隐私要求。

与其他项目的区别
本仓库：金币大厅、登录、SNG 入口、Unity/Lua UI 与登录回调。
德州私人局与朋友局源码：私人房间和朋友组局。
德州俱乐部源码：俱乐部、联盟和牌桌。
德州锦标赛源码：MTT、SNG 和比赛资料。
常见问题
这是完整可运行的德州扑克项目吗？
公开仓库包含 UI 适配器、工具类、服务端回调片段和产品截图。可独立构建范围以 BUILD-SCOPE.md 为准。

### 这是德州俱乐部源码吗？
本仓库主要展示金币大厅和玩法入口。俱乐部需求请访问上方独立仓库，以减少同账号项目间的关键词竞争。

文档、许可与联系
源码地图
公开范围与构建条件
贡献说明
安全说明
许可证
### 📬 联系方式
Telegram: @fox_lovemyself


### 关键词：德州扑克源码, 德州源码, 德州撲克源碼, Texas Holdem Source Code, Poker Lobby, Unity Lua, C++ Async Callback
