# AGENTS.md — DAP Flash Tool 开发指南

本文面向在本仓库中工作的开发者和编码代理。目标是先保护烧录主链路与前后端契约，再逐步完成真实硬件验证。修改代码前应先阅读相关模块，不要只依据 README 或历史审查文档判断现状。

## 1. 项目定位与当前状态

这是一个 **Windows 桌面端 DAP-Link 固件烧录工具**：

- Flutter + Material 3：页面、交互和 Riverpod 状态管理。
- Python 3.11 + gRPC：设备、烧录、Pack、文件预览和历史记录服务。
- PyOCD / OpenOCD：目标芯片连接、烧录、擦除和复位。
- Protobuf：前后端唯一的接口契约。
- PyInstaller：将后端打包为 `server.exe`，随 Flutter Windows 应用发布。

项目仍处于开发阶段，**不能把“静态检查和单元测试通过”视为“真实烧录可用”**。目前测试主要使用 fake driver、临时文件和 Widget smoke test，尚未证明真实 DAP-Link + MCU 的端到端烧录可靠。

当前代码已经包含真实流式进度、显式成功/失败状态、CMSIS-Pack 解析、在线 Pack 搜索、固件预览、历史持久化和后端进程握手等实现。`docs/review/` 中记录的部分旧问题已经修复；处理审查项前必须回到当前代码复现，避免重复修复或引入回归。

## 2. 架构与关键调用链

```text
Flutter Pages
    ↓ watch/read
Riverpod Providers（业务状态、异步操作、错误状态）
    ↓
lib/services/（Dart gRPC 封装）
    ↓ insecure gRPC，127.0.0.1
backend/server.py::DapFlashService
    ├─ DeviceServiceMixin → BaseDriver → PyOCDDriver / OpenOCDDriver
    ├─ FlashServiceMixin  → 当前 active driver + 实时进度队列 + 历史记录
    ├─ PackServiceMixin   → PackManager / Keil pidx / 下载与安装
    └─ FileServiceMixin   → BIN / HEX / ELF 信息与十六进制预览
```

### 启动链路

1. `flutter_app/lib/pages/home_page.dart` 首次显示后调用 `BackendManager.ensureRunning()`。
2. `backend_manager.dart` 优先查找发行目录下的 `backend/server.exe`；开发模式则从可执行文件目录向上寻找仓库根目录及 `backend/server.py`。
3. 后端绑定 `127.0.0.1`，启动成功后向 stdout 输出 `READY <port>`。
4. 前端读取握手并更新 `GrpcClient` 的端口；不要退化为“端口能连通就认为后端正确”。
5. 自定义标题栏关闭窗口时会调用 `BackendManager.stop()`，新增退出路径也必须清理子进程。

### 烧录链路

1. 页面通过 `DeviceNotifier.connect()` 选择探针、目标、驱动、协议和频率。
2. `FlashNotifier.startFlash()` 调用 Dart `FlashService`，消费服务端流式 `ProgressUpdate`。
3. Python `FlashServiceMixin` 在工作线程执行驱动，通过 `queue.Queue` 将进度送回 gRPC generator。
4. 最后一个更新通过 `success` / `error` 明确表达结果；前端不得通过消息文本猜测成败。
5. 后端负责记录持久化历史，前端仅刷新历史视图，不能再建立第二份历史数据源。

## 3. 目录导航

| 路径 | 职责 |
|---|---|
| `proto/dap_flash.proto` | 所有 RPC 与消息的唯一契约 |
| `backend/server.py` | gRPC 服务组装、localhost 绑定、READY 握手 |
| `backend/drivers/base.py` | 驱动抽象、单位与进度回调契约 |
| `backend/drivers/pyocd_driver.py` | PyOCD 探针、连接、烧录、擦除和复位 |
| `backend/drivers/openocd_driver.py` | OpenOCD 子进程与 TCL 通信 |
| `backend/services/` | 按领域拆分的 gRPC mixin |
| `backend/parsers/` | BIN / HEX / ELF 解析及预览 |
| `backend/pack/` | PDSC 解析、本地 Pack 索引与扫描 |
| `backend/test_*.py` | 无硬件后端测试 |
| `flutter_app/lib/pages/` | 主页面、设备、Pack、历史、预览和设置页面 |
| `flutter_app/lib/providers/` | Riverpod `StateNotifier` 状态与业务操作 |
| `flutter_app/lib/services/` | Dart gRPC 封装和后端进程管理 |
| `flutter_app/lib/l10n/app_strings.dart` | 中英文 UI 文案 |
| `flutter_app/lib/widgets/` | 标题栏、进度、日志和卡片组件 |
| `flutter_app/lib/proto/` | 生成的 Dart protobuf/gRPC 代码 |
| `backend/proto/` | 生成的 Python protobuf/gRPC 代码 |
| `scripts/` | Windows 初始化与发行构建脚本 |
| `.github/workflows/ci.yml` | 后端测试、proto 一致性、Flutter 测试和 Windows 构建基线 |
| `docs/compose/` | 设计目标与历史实施计划 |
| `docs/review/` | 历史问题清单与修复计划，不代表当前代码状态 |

## 4. 开发环境与启动

### 推荐环境

- Windows 10/11，启用 Flutter Windows desktop 支持及 Visual Studio C++ 桌面工具链。
- **Python 3.11**：CI 使用 3.11。虽然部分旧文档写 Python 3.9+，当前源码含 `str | None` 等 Python 3.10+ 语法，应以 3.11 为准。
- Flutter **3.47.x**：与 CI 保持一致。
- `protoc` 25.1、`protoc-gen-dart` 22.5.0（重新生成 Dart 代码时需要）。
- 只有选择 OpenOCD 驱动时才需要额外的 `openocd` 可执行文件；当前初始化脚本不会安装它。

### 初始化

在仓库根目录的 `cmd.exe` 中执行：

```bat
scripts\setup_dev.bat
```

该脚本安装 Flutter/Python 依赖并重新生成两端 proto 代码。只想安装依赖、不希望触碰已提交的生成文件时，手动执行：

```bat
cd flutter_app
flutter pub get
cd ..\backend
python -m venv venv
venv\Scripts\python.exe -m pip install -r requirements.txt
cd ..
```

### 开发运行

通常只需启动 Flutter，前端会自动拉起后端：

```bat
cd flutter_app
flutter run -d windows
```

需要单独观察后端日志时，先手动启动：

```bat
cd backend
venv\Scripts\python.exe server.py 50051
```

然后在另一个终端启动 Flutter。默认端口为 `50051`；传入 `0` 可让后端选择空闲端口并打印 `READY <port>`，便于独立 smoke test。不要绑定 `0.0.0.0` 或 `[::]`：服务无认证，且提供文件与烧录操作。

## 5. 修改规则

### Protobuf 与生成代码

- 修改 RPC/消息时，首先修改 `proto/dap_flash.proto`，同时更新 Python 服务、Dart service/provider 和测试。
- **不要手改生成文件的普通业务逻辑**；以下文件必须由生成器产出：
  - `backend/proto/dap_flash_pb2.py`
  - `backend/proto/dap_flash_pb2_grpc.py`
  - `flutter_app/lib/proto/dap_flash.pb*.dart`
- 保持向后兼容：不复用字段编号，不随意改变已有字段语义；流式 RPC 的形状变化必须同时检查前端消费逻辑。
- `grpcio` 与 `grpcio-tools` 当前精确锁定为 `1.83.0`，升级生成器时必须一起升级、重新生成并提交全部相关差异。
- Python 生成后必须把 `dap_flash_pb2_grpc.py` 的包内导入改为 `from . import dap_flash_pb2 ...`，否则现有 `from proto import ...` 启动方式会失败。
- CI 会重新生成并执行 `git diff --exit-code`，因此两端生成结果必须一并提交。

重新生成的权威流程见 `scripts/setup_dev.bat` 和 `.github/workflows/ci.yml`。核心命令为：

```bat
python -m grpc_tools.protoc -I proto --python_out=backend/proto --grpc_python_out=backend/proto proto/dap_flash.proto
protoc --dart_out=grpc:flutter_app/lib/proto -I proto proto/dap_flash.proto
```

运行第一条命令时使用已安装 `requirements.txt` 的虚拟环境；运行第二条命令前确保 `protoc-gen-dart` 在 PATH 中。

### Python 后端

- 遵循现有服务拆分：领域 RPC 放在 `services/*_service.py`，硬件差异放在 `drivers/`，不要把 PyOCD/OpenOCD API 泄漏到页面或 proto 层。
- `BaseDriver.connect(..., frequency, protocol)` 的频率单位统一为 **Hz**；OpenOCD 驱动内部再转换为 kHz。
- 进度回调契约为 `callback(progress, message, bytes_written, total_bytes)`，`progress` 为 0.0–1.0；无法提供字节数时使用 `-1`。
- `start_address` 只决定裸 BIN 的基址；HEX/ELF 使用文件内地址。不要在驱动中写死某一型号的擦除范围。
- Pack 管理归属 `PackManager`，不要重新耦合到已连接的驱动。
- gRPC 使用 10 个工作线程。历史、Pack 索引、活动连接等共享状态必须考虑锁、会话竞争和并发操作。
- 烧录/擦除结果必须显式设置最终 `success` 和 `error`。不要用正常结束的流或 `message` 前缀代替错误状态。
- 保留 localhost 限制、固件扩展名校验、下载 URL scheme 白名单和目标文件名净化。新增文件/网络 RPC 时按同样标准审查路径穿越与本地文件暴露风险。
- 后端测试从 `backend/` 目录运行；新增测试使用 fake driver、临时目录和 mock，不得在默认测试中访问真实硬件或用户主目录。

### Flutter 前端

- 页面不直接拼 gRPC 调用：按 `pages → providers → services → GrpcClient` 分层。
- 沿用 Riverpod `StateNotifier` 和不可变 state。`copyWith` 需要清空可空字段时，使用现有的 `clearXxx` 标志模式，避免 `null` 被解释为“不修改”。
- 所有流式操作都要处理显式失败、gRPC 异常、重复点击和操作完成后的状态归位。
- 异步 `await` 后使用 `context` 或调用 `setState` 前检查 `mounted`。
- 新增可见文案同时更新 `AppStrings` 的中英文词条；不要继续增加页面内硬编码中英文混排。
- Windows 自定义窗口与 `bitsdojo_window` 行为需在 Widget 测试中 mock；测试环境不得启动真实后端进程。
- 不绕过 `BackendManager` 另建进程启动逻辑，发行版和开发版路径都必须可用。

## 6. 验证命令

### 后端

在 `backend/` 下执行，与 CI 保持一致：

```bat
venv\Scripts\python.exe test_import.py
venv\Scripts\python.exe test_parsers.py
venv\Scripts\python.exe test_pack.py
venv\Scripts\python.exe -m pytest test_drivers.py test_flash_service.py -v
venv\Scripts\python.exe server.py 0
```

最后一条看到 `READY <port>` 后用 Ctrl+C 结束。修改服务启动逻辑时，还应实际建立一次 gRPC/TCP 连接，而不只是检查进程存在。

### Flutter

在 `flutter_app/` 下执行：

```bat
flutter analyze --no-fatal-infos --no-fatal-warnings
flutter test
flutter build windows --release
```

依赖已安装且不希望命令隐式更新依赖时，可在本地使用 `--no-pub`。发布构建还需运行根目录的：

```bat
scripts\build_windows.bat
```

该脚本生成 `backend/dist/server.exe`、构建 Flutter Release，并组装到根目录 `dist/`。修改 `server.spec` 或打包布局后，必须对打包后的 `server.exe` 做启动和 gRPC smoke test，不能只验证源码版后端。

### 改动对应的最低验证范围

| 改动 | 必做验证 |
|---|---|
| proto / 生成器版本 | 两端重新生成、后端导入测试、Flutter analyze/test、检查生成物 diff |
| 驱动或烧录服务 | 后端全部测试；成功、失败、取消、进度顺序测试；真实硬件回归 |
| Pack / 下载 | 真实或高保真 PDSC fixture、非法 URL/路径测试、断网与失败下载测试 |
| Provider / 页面 | Flutter analyze/test，补充对应状态转换或 Widget 测试 |
| 后端生命周期 | READY 握手、端口冲突、进程退出、窗口关闭和打包产物 smoke test |

## 7. 当前优先事项与已知边界

1. **真实硬件端到端验证优先于继续扩 UI。** 至少覆盖探针发现、连接、BIN/HEX/ELF 烧录、失败上报、全片/扇区擦除和两种复位；记录 PyOCD、OpenOCD、目标芯片和固件版本。
2. **OpenOCD 仍需重点验证。** `OpenOCDDriver.list_probes()` 当前恒为空，探针枚举主要依赖 PyOCD；TCL 配置、目标 cfg 名称和实际烧录行为不能由现有无硬件测试证明。
3. **Pack 的“解析/索引成功”不等于 PyOCD 已能使用该目标。** 自有 Pack 目录为 `~/.dap_flash_tool/packs`，目标连接则走 PyOCD `target_override`；修改此链路时必须验证目标是否真正被烧录驱动识别。
4. **补足测试真实性。** Flutter 当前只有基础启动/smoke 覆盖；后端驱动测试大部分只验证接口和错误分支。应增加真实厂商 Pack fixture、proto 往返、provider 成败状态和后端进程生命周期测试。
5. **不要盲信历史文档。** `README.md` 是功能目标概览，`docs/compose/` 是设计/计划，`docs/review/` 是某一时刻的审查快照。冲突时以当前代码、proto 和 CI 为准，并更新过时文档。

## 8. 协作注意事项

- 开始修改前检查 `git status`，保留用户已有的未提交改动，尤其是生成代码和平台注册文件。
- 将改动限制在当前任务相关文件；不要顺手重新生成平台工程、升级全部依赖或格式化整个仓库。
- 修复一个问题时同步补回归测试。无法访问真实硬件时，明确写“未做硬件验证”，不要声称烧录功能已完整验证。
- 发现文档与实现不一致时，在改动说明中列出证据；不要为了匹配旧审查报告而回退已经修复的实现。
