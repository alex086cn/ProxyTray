---
AIGC:
    Label: "1"
    ContentProducer: 001191440300708461136T1XGW3
    ProduceID: 620a61115277f091df61c4abf7cecc3e_bd89c477e71711f184bd52540072b1e8
    ReservedCode1: +bGBqyCbFvHXd9scXU0TZvpKfA1oAY1Z+nOesIIYybbQc7Az3zRUJ1P877+Ex1WXyeFOrSbAIO0nX7NVigOwOJZazO0yvTMjsVKsYUnqLQwrheRPzKHPubIA8mVwWH/Mzdr5ixLh12TGoQ2+MM7X0+bw6EqYC9fFdiN/f12ojx2FhZ+e4tsIzdFKzss=
    ContentPropagator: 001191440300708461136T1XGW3
    PropagateID: 620a61115277f091df61c4abf7cecc3e_bd89c477e71711f184bd52540072b1e8
    ReservedCode2: +bGBqyCbFvHXd9scXU0TZvpKfA1oAY1Z+nOesIIYybbQc7Az3zRUJ1P877+Ex1WXyeFOrSbAIO0nX7NVigOwOJZazO0yvTMjsVKsYUnqLQwrheRPzKHPubIA8mVwWH/Mzdr5ixLh12TGoQ2+MM7X0+bw6EqYC9fFdiN/f12ojx2FhZ+e4tsIzdFKzss=
---

# 更新日志

本项目遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

## [2.1.0] - 2026-12-17

### 新增
- 开机自启强制断开：启动项改为 `"<exe>" --autostart`，开机启动时直接把系统代理置为断开，不再沿用关机前状态；旧版不带参数的启动项在首次运行时会自动补齐参数。
- 代理状态双重校验：写入后既读回注册表 `ProxyEnable` / `ProxyServer`，也向 WinINet 查询 `INTERNET_OPTION_PROXY` 的实际访问类型（3=走代理，1=直连），确认真实生效。
- 局域网绕过保护：每次写代理前自动补齐 `ProxyOverride`——`localhost;127.*;10.*;172.16.*~172.31.*;192.168.*;<local>`，对应系统「本地地址不使用代理服务器」开关，并保留用户已有自定义项。
- 状态行与托盘提示改为可感知异常：显示「未生效」「待系统生效」「局域网绕过缺失」；开关失败时弹出气泡告警。

### 变更
- `Proxy.Set(bool)` 返回 bool（是否确认生效），`Proxy.Verify` 增加绕过表校验，新增 `Proxy.ForceOff`、`Proxy.EffectiveOn`、`AutoStart.Normalize`。

## [2.0.0] - 2026-11-23

### 新增
- 全新托盘图标：深蓝黑圆角底板 + 青绿/珊瑚红渐变圆环，开启态为电源符号，关闭态叠加斜杠。
- 图标按 16/20/24/32/44/48/64/96/128/256 十档尺寸逐帧绘制，小尺寸自动精简细节层，保证任务栏清晰度。
- 新增 `src/tools/MakeIcon.cs`，可重复生成多尺寸 ICO（`assets/proxytray.ico`）。
- 构建脚本 `build.ps1`，一条命令产出可直接分发的 exe。

### 修复
- 修复开机自启状态在菜单中不可见的问题：根因是 `ShowImageMargin=false` 使勾选标记无渲染位置，改为自绘图标 + 文字后缀「已开启 / 未开启」，并在每次菜单 `Opening` 时重读注册表真实值。
- 修复子菜单样式设置报 `CS1061`：`DropDown` 实际类型为 `ToolStripDropDownMenu`，需先 `as` 转换再设置 `ShowImageMargin`、`ShowCheckMargin`、`ImageScalingSize`、`Padding`、`BackColor`。

### 变更
- 右键菜单结构重排：状态行「已开启 / 已关闭 · 线路名」→ 开启/关闭代理 → 切换线路 → 开机自启 → 退出。
- 编译产物统一输出至 `dist\`，仓库不再保留中间 exe。

## [1.0.0] - 2026-11-23

### 新增
- 首个可用版本：托盘一键开关系统代理，`InternetSetOption` 即时生效。
- 多线路保存与切换（`routes.txt` / `current.txt`）。
- 开机自启（`HKCU\...\Run`）。
- 单实例互斥体 `ProxyTray_v2_single_instance`。
*（内容由AI生成，仅供参考）*
