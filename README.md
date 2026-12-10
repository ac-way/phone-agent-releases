# PhoneAgent 安装与使用手册

当前版本：`v0.0.1 (build 394)` · 仅支持 **iOS 27.0+ iPhone** · 推荐使用 **Sideloadly** 安装

- **下载 iOS 安装包**：[PhoneAgent.ipa](https://github.com/ac-way/phone-agent-releases/releases/latest/download/PhoneAgent.ipa)
- **下载蓝牙固件（可选）**：[phoneagent-xiao-sense.uf2](https://github.com/ac-way/phone-agent-releases/releases/latest/download/phoneagent-xiao-sense.uf2)
- **全部版本与校验值**：[GitHub Releases](https://github.com/ac-way/phone-agent-releases/releases)

---

## 1. 环境与机型要求

- **手机系统**：iPhone，**iOS 27.0 及以上**（不支持 iPad），建议剩余存储空间 ≥ 1 GB。
- **推荐机型**：内存 ≥ 8 GB 且带灵动岛的 iPhone（iPhone 17 全系、iPhone 16 / 16 Plus / 16 Pro / 16 Pro Max、iPhone 15 Pro / 15 Pro Max）。
- **电脑与线材**：macOS 或 Windows 电脑 + **支持数据传输的 USB 数据线**（安装包约 250–300 MB，首次安装不要用 Wi-Fi）。
- **Apple ID**：任意个人 Apple ID（免费账号每次签名有效 **7 天**，到期覆盖续签；付费开发者账号有效 1 年）。

> [!WARNING]
> **当前版本功能边界提示**  
> 无蓝牙硬件功能（文字/语音问答、联网搜索、语音备忘、手动开启整屏共享后的看屏问答）支持所有 iOS 27.0+ iPhone；  
> 当前版本的**蓝牙自动操作手机与自动开启共享**暂仅适配 iPhone 17 Pro Max / iPhone 16 Plus（iOS 27.0+、标准显示缩放）。

---

## 2. 使用 Sideloadly 安装 IPA

1. 电脑下载并安装 [Sideloadly](https://sideloadly.io/)。
   - **Windows 用户必看**：须提前安装 Apple 官网版 **iTunes** 和 **iCloud**（**切勿**安装 Microsoft Store 商店版）。
2. 用 USB 数据线连接 iPhone，解锁手机并点「**信任此电脑**」。
3. 打开 Sideloadly，将 `PhoneAgent.ipa` 拖入窗口，确认 `iDevice` 已识别到目标 iPhone。
4. 在 `Apple ID` 栏填入你的个人 Apple ID。
5. 点开 **Advanced Options** 核对设置：
   - `Signing Mode` 保持 `Apple ID Sideload`（Normal Install）。
   - 保留内嵌的 `VoiceActivity` 扩展（必须，否则灵动岛与任务结果提示将完全失效，**不要勾选 `Remove PlugIns`**）。
   - Bundle ID 保持默认允许自动改写。
6. 点击 **Start**，按提示输入 Apple ID 密码和双重认证验证码，等待约 1–3 分钟显示 `Done` 即安装完成。

---

## 3. iPhone 首次信任与系统权限

1. **联网信任证书**：打开 iPhone `设置 → 通用 → VPN与设备管理` → 点选对应 Apple ID 证书 → 点击「**信任**」（手机须联网）。
2. **开启开发者模式**：打开 `设置 → 隐私与安全性 → 开发者模式` → 开启并按提示重启手机，重启后再次确认开启。
3. **检查语音模型**：从桌面打开 PhoneAgent，稍候几秒在 `设置` 页确认显示「**语音模型已就绪**」。
4. **授权权限**：
   - **实时活动（灵动岛）**：确认 `设置 → PhoneAgent → 实时活动` 已开启（首次点击「开始接收」或「屏幕助理」时 App 须在**前台**）。
   - **麦克风 / 蓝牙**：首次使用时按系统弹窗点「允许」。

---

## 4. App 内模型配置（无硬件用户到此即可使用）

进入 `设置 → 模型与密钥`：

- **方式 A：ChatGPT 账号（推荐）**
  1. 模型服务选 `OpenAI`，认证方式选 `ChatGPT 账号`。
  2. 点击「继续使用 ChatGPT 并授权任务使用套餐」，在弹出的网页内完成登录。
  3. 登录后点「刷新可用模型」并选择模型。
- **方式 B：API Key（Gemini / OpenAI / Qwen）**
  1. 选好服务商、模型与推理参数，输入 API Key。
  2. **先点击「测试连接」**并看到绿色成功提示，再点击「**保存到 Keychain**」（测试后修改参数需重测）。

> [!TIP]
> **无硬件即可使用的功能**：文字问答与联网搜索（限 OpenAI / Gemini）、本地离线语音转写与备忘、手动点击「屏幕助理」同意整屏共享后切到其他 App 进行看屏语音问答。

---

## 5. 蓝牙控制器刷机与配置（仅自动操控手机时需要）

### 5.1 硬件准备
- 开发板：**Seeed Studio XIAO nRF52840 Sense**（务必购买带板载麦克风的 **Sense** 版，勿买普通版）。
- 供电与线材：刷机配对用支持数据传输的 USB-C 线；日常脱机可接 iPhone USB-C 口，或使用带**小电流模式**的充电宝。
- 引脚提示：`D8` 为物理急停引脚，日常保持悬空，**切勿短接到 GND**。

### 5.2 烧录固件（`.uf2`）
1. USB-C 连电脑，**快速双击**板载 `RESET` 按钮。
2. 电脑挂载 `XIAO-SENSE` U 盘后，将 `phoneagent-xiao-sense.uf2` 拖入 U 盘（写入完成会自动重启并弹出盘符）。
3. 如 macOS Finder 拖入报错，可改用终端复制：
   ```sh
   cp -X ~/Downloads/phoneagent-xiao-sense.uf2 /Volumes/XIAO-SENSE/
   ```

### 5.3 首次蓝牙配对与串口激活👉 [建议打开网页版蓝牙配对与激活助手（需电脑 Chrome / Edge）](https://ac-way.github.io/phone-agent-releases/pair.html)
1. 开发板保持 USB 连电脑，打开设备串口（如 macOS 终端 `screen /dev/cu.usbmodem* 115200`）。
2. 在 iPhone `设置 → 蓝牙` 点击 `PhoneAgent Touch Lab`（基础版为 `PhoneAgent Actions`）发起配对。
3. 手机弹出 6 位配对码后，在串口输入并回车（替换为实际 6 位数字）：
   ```text
   PAIR 123456
   ```
4. 看到 `EV PAIR_COMPLETE_BONDED 1` 后，继续输入并回车开启 App 远控权限：
   ```text
   APP_ENABLE
   ```
   看到 `OK REMOTE_ARM_ENABLED` 即可拔掉电脑，回到 PhoneAgent `设置 → 连接开发板`。

### 5.4 iPhone 辅助功能与可选功能
- **Digitizer 触摸模式（必配）**：开启 `设置 → 辅助功能 → 缩放 (Zoom)`，确保画面为 **1x 正常比例**（三指双击可还原，未放大未平移），同时**关闭「辅助触控 (AssistiveTouch)」**，保持竖屏。
- **语音锁屏（可选）**：在系统「快捷指令」App 中新建名为 `PALock`、仅含「锁定屏幕」动作的快捷指令。
- **锁屏语音唤醒（可选）**：在 App `设置 → 声纹与接收录音` 录入声纹并开启声纹校验。

---

## 6. 7 天续签与版本升级（免费 Apple ID 必看）

> [!CAUTION]
> **严禁先卸载旧版 App！**  
> 每 7 天到期前或升级新版 `.ipa` 时，直接用**同一个 Apple ID** 在 Sideloadly 拖入 `.ipa` 覆盖安装即可。卸载或更换 Apple ID 会导致本地 API Key、ChatGPT 登录态、记忆库、备忘和声纹全部丢失。

---

## 7. 常见问题排查

| 现象 / 报错 | 原因与解决办法 |
|---|---|
| 报 `DeviceOSVersionTooLow` 或设备不支持 | 最低要求 **iOS 27.0+ 的 iPhone**，不支持低版本系统或 iPad。 |
| Sideloadly 报 `App IDs (10)` 或 `3 apps` 上限 | PhoneAgent 含主 App 与扩展共占 **2 个 App ID**，免费账号单机最多 3 个侧载 App；请清理手机其他侧载应用。 |
| 灵动岛不显示 / 后台无任务结果提示 | ① 误勾了 `Remove PlugIns`（取消勾选后重装）；② 系统设置未开实时活动；③ 首次启动收音/任务时 App 不在前台。 |
| ChatGPT 账号登录授权无响应或超时 | 回调监听本机 `127.0.0.1`，请确保手机代理对 `127.0.0.1` 走直连，且登录过程中不要切后台。 |
| 「保存到 Keychain」灰显 / 无硬件选 Qwen 报错 | API Key 须先「测试连接」通过且不改参数才能保存；无硬件问答仅支持 OpenAI / Gemini；记忆整理仅支持 ChatGPT 套餐或 Gemini API。 |
| 报「请通过 USB 完成 APP_ENABLE」或 Zoom 触摸未通过 | 按 5.3 节执行串口 `APP_ENABLE`；按 5.4 节确认开启 Zoom 1x 正常比例、关闭辅助触控、手机竖屏。 |
| 换手机无法配对开发板 | 固件最多绑定 1 台手机；请先在手机蓝牙「忽略此设备」，再通过串口对开发板发 `UNPAIR` 后重配。 |
| 提示不允许采屏或共享立刻中止 | 检查「屏幕使用时间 → 内容和隐私访问限制」允许屏幕录制；选择器中须选「整个屏幕」且不勾选麦/摄像头。 |

---

## 文件校验值（SHA-256）

```text
PhoneAgent.ipa:            30bf6e5db0da46920929120f0bfbe59d06ce211114efe8bdd64f45ad35914aa2
phoneagent-xiao-sense.uf2: 0b9b86478b0b65704519695b43fb8a9d06c704e51c78a0bbe846e91e9d987952
```
