# Android 远程控制系统服务端

`server/` 是 Android 自动化控制系统的服务端和 Web 控制台运行目录。当前实现以 Flask + Flask-SocketIO 为入口，负责设备连接、命令转发、任务同步、表格数据加载、截图保存和 RPC 调用。

## 当前架构

### 入口和运行模式

- 入口脚本：`server/scripts/SMain.py`
- Windows 启动脚本：仓库根目录的 `server.bat`
- HTTP 与 Socket.IO 端口：默认 `5000`
- 调试模式：设置 `DEBUG_MODE=1` 时使用 `threading`；默认使用 `eventlet`
- 静态页面：`server/static/`
- 页面模板：`server/templates/`
- 运行数据：`server/data/`

### 主要代码路径

| 路径 | 作用 |
| --- | --- |
| `Server.py` | 注册 Socket.IO 事件，处理设备登录、截图、日志、任务更新和前端 RPC |
| `SMain.py` | 创建 Flask 应用、初始化数据库、注册 Socket.IO 和命令 |
| `SDevice.py` / `CDevice.py` | 服务端和客户端设备对象，维护连接状态、任务和 App 列表 |
| `SDeviceMgr.py` | 服务端设备管理器，按设备名、sid 和 id 查找设备 |
| `Base.py` / `_ModelBase.py` | 字典数据模型基类，提供属性更新、脏标记、提交和表格刷新 |
| `SModels.py` / `SDatabase.py` | MySQL 数据访问层和数据库上下文 |
| `RPC.py` / `RPCHandler.py` | RPC 方法注册、实例定位、类型转换和统一返回格式 |
| `_Tools.py` / `CoordinateConverter.py` | Android 操作工具与 OCR 坐标到点击坐标的转换 |
| `SCmds.py` / `CCmds.py` | 服务端指令和客户端指令注册 |

## 运行和配置

### PowerShell 启动示例

```powershell
cd <项目目录>
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r server\requirements.txt
$env:MYSQL_HOST = "127.0.0.1"
$env:MYSQL_PORT = "3306"
$env:MYSQL_USER = "root"
$env:MYSQL_PASSWORD = "<数据库密码>"
$env:MYSQL_DATABASE = "SGG"
python server\scripts\SMain.py
```

也可以直接运行：

```powershell
.\server.bat
```

### 配置约束

- 数据库配置从 `server/scripts/SConfig.py` 读取，优先使用环境变量覆盖。
- 不要把真实数据库密码写入文档、命令历史或提交内容。
- `server/data/` 保存运行时数据，例如日志、截图和数据库相关文件。
- 如果端口 `5000` 被占用，`SMain.py` 会尝试在 Windows 上用 `netstat` 和 `taskkill` 释放端口；无法释放时需要手动处理。

## 通信和数据流

### 设备连接流程

1. Android 客户端用 `device_id` 作为查询参数连接 Socket.IO。
2. `Server.onConnect()` 通过 `deviceMgr.getByName(deviceName, True)` 获取或创建设备。
3. `CDevice.login()` 发出 `C2S_Login`，服务端进入 `SDevice.onLogin()`。
4. 服务端返回 `taskList`、`appList` 和设备 `data`，客户端用这些数据初始化本地任务与应用状态。

### 命令执行流程

1. 前端或服务端命令进入 `deviceMgr.onCmd()`。
2. 服务端设备调用 `SDevice.sendClientCmd()`，通过 `S2C_DoCmd` 发送到客户端。
3. 客户端 `CDevice.onS2C_DoCmd()` 调用 `CmdMgr().do(cmd)` 执行指令。
4. 有返回值的调用通过 Socket.IO callback 传回服务端。

常用方向：

- `B2S_*`：浏览器到服务端
- `S2B_*`：服务端到浏览器
- `C2S_*`：客户端到服务端
- `S2C_*`：服务端到客户端

### RPC 调用约定

- 需要远程调用的方法使用 `@RPC()` 标记。
- `Server.initSocketIO()` 会调用 `initRPC()` 注册 RPC 类和方法。
- 前端入口事件是 `B2S_RPC_Call`，最终由 `RPCHandler.handleServerRPCCall()` 转给 `g.handleRPC()`。
- RPC 参数中带 `id` 时，`RPC.getInst()` 会按类名定位实例：
  - `SDevice_` / `CDevice_` / `_Device_` 定位设备
  - `STask_` / `CTask_` / `Task_` 定位任务
  - `_App_` / `SApp_` 定位应用
- 方法返回普通值时会包装为 `{ "result": ... }`；返回值已包含 `result` 或 `error` 时保持原样。
- 有类型注解的参数会尝试自动转换，目前重点支持字符串日期转 `datetime`。

## 模型和持久化

- `Base_` 只接收 `dict` 初始化数据，非字典会抛出异常。
- `setDBProp()` 会写入 `data` 字典并设置脏标记。
- `_ModelBase_.commit()` 将脏数据提交给对应的 `DeviceModel_`、`TaskModel_` 或 `AppModel_`。
- `_ModelBase_.refresh()` 会向前端发送 `S2B_sheetUpdate`，目前覆盖 `devices` 和 `tasks`。
- `SModel_` 用字段声明生成基础 SQL，提交时按 `id` 判断更新或插入。

新增或修改模型时注意：

1. 字段声明必须是 `('type', default)` 形式。
2. 写入日期字段前优先转成统一字符串格式。
3. 服务端模型需要明确 `modelClass`，否则 `commit()` 会失败。
4. 前端表格需要展示的数据放在 `toSheetData()`，客户端同步数据放在 `toClientData()`。

## 坐标转换

OCR 截图坐标和无障碍点击坐标不是同一个坐标系，点击前必须经过统一转换。

当前入口：

- `Tools.convertScreenToWindow(screenX, screenY)`
- `Tools.clickPos(pos, offset)` 会自动调用坐标转换
- 客户端命令 `坐标转换`、`精确点击` 也走统一转换路径

转换顺序：

1. 优先使用 `CoordinateConverter_`。
2. `CoordinateConverter_` 通过 Android 层 `PythonServices.getScreenParams()` 获取屏幕宽高、状态栏、导航栏和窗口尺寸。
3. 截图坐标先按截图缩放比例换算到真实屏幕坐标。
4. 当前点击修正逻辑是 `windowY = realY + statusBarHeight`，并做屏幕边界裁剪。
5. 如果新转换器不可用，回退到 `_Tools.py` 的手动修正比例。
6. 如果没有可用修正，返回原坐标。

排查点击偏移时优先检查：

- Android 层 `getScreenParams()` 是否返回 `error`。
- 日志里的屏幕尺寸、状态栏高度和导航栏高度是否合理。
- 是否调用过 `updateScreenshotScale()` 设置截图缩放比例。
- 是否误把已经转换过的窗口坐标再次传给 `clickPos()`。

## 常见问题

### 设备已连接但前端没有刷新

- 检查设备是否完成 `C2S_Login`，只连接未登录时任务和应用列表不会同步。
- 检查 `_ModelBase_.refresh()` 是否被调用。
- 检查浏览器是否正在监听 `S2B_sheetUpdate`。

### RPC 返回“方法不存在”

- 确认目标方法带有 `@RPC()`。
- 确认 `initRPC()` 在 `Server.initSocketIO()` 中执行过。
- 确认前端传入类名能被 `_G_.toClassName()` 转成实际类名。

### 任务更新后数据库没有变化

- 确认对象继承 `_ModelBase_` 且 `modelClass` 不为空。
- 确认更新流程设置了脏标记。
- 检查 `SDatabase.Database.sql()` 是否已经初始化 Flask app。

### 截图保存失败

- `C2S_Screenshot` 必须携带 `data:image` 开头的 base64 字符串。
- 截图会保存到 `server/data/screenshots/<设备id>/`。
- 目录由 `_G_.dataDir()` 自动创建；如果运行账号没有写权限，需要调整目录权限。

## 历史更新日志

### 2023年10月15日

- 修复了命令历史显示顺序的问题，现在最近的命令显示在最下面。
- 优化了设备状态的同步逻辑，避免了不必要的数据库提交。
- **新增**：支持服务器端命令。现在可以通过 `@` 开头的命令直接在服务器端执行。

### 2023年12月27日

- **合并功能**：文件服务器功能已合并到主服务器中，现在可以通过单一入口启动所有服务。
- **连接测试**：手机终端测试连接服务器成功，确保了客户端与服务器的稳定通信。

### 2023年12月28日

- **新增**：在 `ScriptEngine` 中添加 `uninit` 方法，用于在应用退出时调用 `main.py` 的 `End` 方法进行清理。
- **更新**：在 `MainActivity` 的 `onDestroy` 方法中调用 `ScriptEngine` 的 `uninit` 方法。

### 2023年12月29日

- **重构**: 将日志相关功能从 Tools 类移至 Device 类,实现更合理的职责划分
- **优化**: 统一了日志输出机制,支持Android和命令行两种环境
- **新增**: 服务器命令支持忽略大小写的模糊匹配
- **新增**: 添加 @echo 命令用于测试日志输出

### 2023年12月30日

- **重构**: 整合文件服务器到主服务器,简化系统架构
- **优化**: 移除命令行控制台,统一使用 Web 界面进行操作
- **改进**: 所有服务集成到单一进程,提高系统稳定性

### 2023年12月31日

- **重构**: 重新设计日志系统
  * 统一客户端和服务器的日志接口(Device.i/w/e)
  * 支持日志实时显示和历史记录
  * 日志按时间倒序显示，最新的显示在底部
  * 日志分级显示(INFO/WARN/ERROR)，使用不同颜色区分
- **优化**: 改进设备类的单例实现
  * 修复设备ID初始化问题
  * 优化参数传递机制
  * 添加设备状态管理
- **改进**: Web界面交互优化
  * 添加日志自动滚动功能
  * 支持历史日志分页加载
  * 优化日志显示样式

### 2024-03-xx

#### 热更新机制重构
1. 改进模块重载流程
   - 使用 importlib.util.find_spec 实现强制重新加载
   - 自动更新模块间的引用关系
   - 完善了模块加载前后的状态处理

2. 命令系统状态保持
   - 添加模块级别的 OnPreload/OnReload 回调
   - 通过 sys.modules 保存命令注册状态
   - 确保热更新后命令系统正常工作

3. Android 环境检查优化
   - 添加 requireAndroid 装饰器
   - 统一 Android 环境判断逻辑
   - 提供友好的错误提示

#### 代码改进
1. tools.py
   - 重构模块重载逻辑
   - 优化模块引用更新机制
   - 移除未使用的导入

2. logger.py
   - 添加 requireAndroid 装饰器
   - 优化 Android 环境检查
   - 完善装饰器属性保持

3. CmdMgr.py
   - 添加模块级别热更新回调
   - 优化命令注册状态保存
   - 完善命令注册机制

4. Cmds.py
   - 统一使用 Log().Android() 接口
   - 添加 requireAndroid 装饰器
   - 优化命令执行逻辑

## 使用说明

- 运行 `server.bat` 或 `python MyServer.py` 启动服务器
- 通过 Web 界面(http://localhost:5000)进行所有操作
- 使用 `@` 开头的命令执行服务器操作
- 所有日志和操作历史都在 Web 界面显示

## 贡献指南

- 提交代码时，请确保所有更改都经过测试。
- 使用 `master` 分支进行提交。

## 最新更新

### 热加载功能优化
1. 重构了模块重载逻辑
   - 分离了重载流程为多个独立函数
   - 添加了 OnPreload 和 OnReload 回调
   - 优化了错误处理和状态管理

2. 改进了连接机制
   - 优化了 Socket.IO 连接配置
   - 添加了设备 ID 冲突检测
   - 提供了更友好的错误提示

3. 代码结构优化
   - 重构了 Tools 类，职责更清晰
   - 优化了日志系统的初始化流程
   - 改进了平台判定机制

### 主要改动
1. tools.py
   - 拆分复杂的重载逻辑为多个函数
   - 添加了详细的函数文档
   - 优化了错误处理流程

2. CDevice.py
   - 改进了 Socket.IO 连接配置
   - 添加了更多的连接选项
   - 优化了错误提示信息

3. logger.py
   - 优化了日志目录处理
   - 改进了平台判定逻辑
   - 统一了日志输出格式

### 使用说明
1. 热加载模块时会自动调用：
   - OnPreload: 重载前的状态保存
   - OnReload: 重载后的状态恢复

2. 设备连接注意事项：
   - 设备 ID 必须唯一
   - 同一设备 ID 不能重复连接
   - 连接失败时会提供具体原因

### 连接错误修复
- 添加 CORS 支持，允许跨域请求
- 优化 WebSocket 连接配置
- 添加连接错误处理和日志记录
- 规范化命名风格，移除下划线命名

### 使用说明
1. 确保服务器端口 5000 未被占用
2. 检查设备 ID 格式是否正确
3. 连接 URL 格式: http://localhost:5000?device_id=设备ID

### 连接故障排查
1. 确认服务器状态
   - 检查服务器是否正常运行
   - 确认端口 5000 未被占用
   - 查看服务器日志是否有错误信息

2. 检查设备连接参数
   - 设备ID格式是否正确
   - URL格式: http://localhost:5000?device_id=设备ID
   - 确保设备ID在URL中正确编码

3. 常见错误解决
   - 跨域问题：确认CORS配置正确
   - 连接超时：检查网络状态和防火墙设置
   - 命名空间错误：确保客户端和服务器使用相同的命名空间

# 重要更新日志

## 平台判定和文件系统优化
1. 重构了平台判定逻辑
   - 将平台判定统一到 Tools 类中管理
   - 简化了 Android 平台检测机制
   - 移除了重复的平台判定代码

2. 优化了文件系统访问
   - 添加了 PythonServices.getFilesDir() 方法获取应用私有目录
   - 修复了 Android 平台日志文件路径问题
   - 确保日志文件存储在应用私有目录中

3. 代码结构优化
   - 移除了 CmdMgr 中的 Android 相关代码
   - 统一使用 Tools 类管理平台相关功能
   - 简化了初始化流程

4. 错误处理改进
   - 优化了日志系统初始化流程
   - 添加了更详细的错误提示
   - 改进了平台兼容性处理

## 主要文件变更
1. tools.py
   - 添加了单例模式实现
   - 添加了 Android 平台判定和接口访问功能
   - 优化了方法命名和代码结构

2. logger.py
   - 修改日志目录获取逻辑
   - 优化了初始化流程
   - 添加了调试日志输出

3. PythonServices.kt
   - 添加了 getFilesDir 方法
   - 优化了文件路径处理

4. client.py
   - 优化了初始化流程
   - 使用 Tools 类进行平台判定

## 遗留问题
- AutoServiceUnavailableException 问题需要进一步处理
- 需要完善无障碍服务的初始化和状态检查

## 注意事项

1. 设备ID必须唯一，同一时间内不能有两个客户端使用相同的设备ID连接服务器
2. 如果收到"设备ID已被使用"的提示，请更换一个新的设备ID后重试
3. 建议使用有意义的设备ID，便于识别和管理

### 命令执行流程优化

1. 简化了服务端命令发送逻辑
   - 移除了服务端的命令历史预创建
   - 命令历史记录改为在收到响应时创建

2. 完善了命令响应数据
   - 响应数据新增命令文本
   - 响应数据新增发送者和目标设备信息
   - 支持完整的命令执行记录追踪

3. 改进了命令历史管理
   - 统一在响应处理时创建历史记录
   - 确保命令和响应信息的完整性
   - 优化了历史记录的创建时机

### 部署说明

1. 目录结构
- server目录为应用根目录
- data目录存放所有运行时数据：
  * logs: 日志文件
  * screenshots: 设备截图
  * devices.db: 数据库文件

2. 部署步骤
- 创建部署目录，如 /opt/autoapi/server
- 复制整个server目录到部署位置
- 确保data目录有写入权限
- 运行 python run.py 启动服务器

3. 注意事项
- 所有文件路径都相对于server目录
- 确保data目录有足够磁盘空间
- 建议使用virtualenv隔离Python环境

### 目录结构说明

1. 静态资源
- app/static/: 存放所有前端静态资源
  * css/: 样式文件
  * js/: JavaScript文件
  * images/: UI图片
  * screenshots/: 设备截图存储目录

2. 运行时数据
- data/: 存放运行时数据
  * logs/: 日志文件
  * devices.db: 数据库文件

## 2024-01-09 设备状态显示优化

### 功能更新
1. 设备卡片显示优化
   - 顶部显示设备ID和得分统计（昨日/今日）
   - 底部显示当前任务信息和进度
   - 使用圆形进度条直观显示任务完成度
   - 显示任务预期得分

2. 任务管理优化
   - 添加任务预期得分计算
   - 实时更新任务进度
   - 优化任务状态同步机制

3. 数据统计功能
   - 按天统计设备得分
   - 实时更新得分显示
   - 支持历史得分查询

## 2024-01-09 任务管理系统优化

### 功能更新
1. 任务持久化
   - 添加任务进度持久化
   - 支持任务恢复数据存储
   - 自动加载未完成任务

2. 任务进度更新优化
   - 改为由客户端触发进度更新
   - 实时同步任务状态
   - 支持任务恢复数据传递

3. 任务管理改进
   - 优化任务状态同步机制
   - 完善任务恢复流程
   - 提供任务执行历史记录

### 2024-03-21

- **重大更新**: 数据库从SQLite迁移到MySQL
  - 添加了MySQL数据库支持
  - 新增数据库配置文件
  - 支持开发和生产环境配置
  - 使用环境变量管理数据库连接信息

### 数据库配置说明
1. 安装MySQL数据库
2. 创建数据库: `CREATE DATABASE android_auto CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;`
3. 配置环境变量或修改config.py:
   - MYSQL_HOST: 数据库主机地址
   - MYSQL_PORT: 数据库端口
   - MYSQL_USER: 数据库用户名
   - MYSQL_PASSWORD: 数据库密码
   - MYSQL_DATABASE: 数据库名称

### 数据迁移步骤
1. 初始化迁移: `flask db init`
2. 创建迁移脚本: `flask db migrate -m "init mysql Database"`
3. 应用迁移: `flask db upgrade`

### 2024年1月1日

- **修复**: 解决了客户端连接服务器后立即断开的问题
- **优化**: 改进了socketio连接配置，增加了命名空间支持
- **增强**: 增强了命令执行错误处理，确保错误信息能正确返回给服务器

### 2024年1月2日

- **修复**: 解决了设备连接后立即断开的问题
  * 增强了设备状态刷新过程中的错误处理
  * 改进了设备信息序列化逻辑
  * 确保连接过程中的异常不会导致连接断开
- **优化**: 改进了日志记录，提供更详细的错误信息
- **增强**: 增加了设备状态更新的稳定性

### 2024年1月3日

- **修复**: 解决了向控制台发送事件失败的问题
  * 修复了 `emit2B` 方法中的集合不可下标错误
  * 改进了事件发送机制，支持单独发送到每个控制台
- **修复**: 解决了连接处理函数参数不匹配的问题
  * 更新了 `handle_connect` 函数签名，支持认证参数
  * 增强了设备ID获取逻辑，支持从多个来源获取
- **优化**: 改进了错误处理和日志记录

### 2024年1月4日

- **优化**: 关闭了 Socket.IO 详细日志，减少日志输出
  * 将 Engine.IO 和 Socket.IO 日志级别设置为 WARNING
  * 关闭了客户端和服务器端的详细日志
  * 保留了关键的连接和错误日志
- **性能**: 减少了日志输出，提高了系统性能
  * 降低了日志文件的增长速度
  * 减少了控制台输出的信息量
  * 保持了关键信息的可见性

### 2024-01-20
- 新增纯Java文件同步功能
  * 支持scripts和configs目录同步
  * 基于版本号的增量更新机制
  * 多线程并行下载
  * 自动维护本地版本信息
- 移除依赖：
  * 删除Python文件同步相关代码
  * 移除assets预置脚本

## 2023-11-15 功能更新

### 命令历史功能修复
- 修复了命令历史缓存中客户端指令前缀">"丢失的问题
- 确保在使用上下箭头浏览历史记录时保留命令原始格式
- 优化了命令解析逻辑，支持多种命令格式

### 2024-06-16

#### 子页面事件功能优化
1. 通过事件系统实现子页面功能
   - 新增支持 "P-页面名" 格式的事件，用于触发子页面
   - 使用子页面的match()方法判断是否满足条件
   - 执行子页面前可执行预处理动作

2. 优化页面管理流程
   - 简化子页面配置方式，无需使用childs属性
   - 统一页面跳转逻辑，提高代码复用性
   - 改进页面事件处理机制

3. 使用说明
   - 事件格式: "P-页面名": "预处理动作"
   - 预处理动作可选，如不需要可留空
   - 子页面匹配成功后自动执行