**中文** | [English](README.en.md)

# PhoneAgent

**真正跑在你每天都在用的主力 iPhone 上的原生手机 Agent。**

绝大多数手机 Agent 都停留在实验室演示里——要么依赖安卓测试机和 ADB，要么需要越狱，或者必须一直连着一台电脑。**PhoneAgent** 直接装在未越狱的日常 iPhone 上：

- **不用越狱**：没有辅助触控小白点，也没有漂浮鼠标光标
- **仅需一颗蓝牙芯片**：基于低功耗蓝牙（BLE）硬件触控模块，直接输出原生单指物理触控
- **原生支持 iPhone**：多机型自动校准，直接装在主力机上日常使用
- **日常完全不需要电脑**：放进兜里独立运行，告别数据线与电脑端中控
- **支持大模型 Plan 账号或 API 登录**：直接登录 ChatGPT 订阅套餐，或接入自己的 Gemini / OpenAI / Qwen API Key
- **内置声纹校验护航**：本地离线声纹识别与校验，隐私与操作边界全程可控

---

## 真实一镜到底演示

以下 3 段均为未越狱主力 iPhone 上的一镜到底实录（零跳切，含实时计时与倍速标尺）：

### 1. 跨 App 连续执行：操控 YouTube → 看屏联网检索 → 聊天软件发送总结（111 秒）
先语音打开 YouTube 视频并调至 2.0× 倍速；随后**零触控只读看屏**识别播客受访者并联网检索、语音播报背景；播报中途直接语音打断，自动切入聊天软件写好百字摘要并发送。

<!-- 将 post2_youtube_research_crossapp.mp4 拖入 GitHub Issue 后得到的链接替换下方这行（独立成行） -->
(https://github.com/user-attachments/assets/67d7cee3-541f-4edf-b8b0-04d9cb873e8b)

### 2. 「客观记忆」同屏 A/B 对比：25.1 秒 → 4.5 秒（提速 5.5 倍）
同一台 iPhone、同一句「调成二倍速」：左屏无记忆经历 3 轮云端往返耗时 **25.1 秒**；右屏记忆生效，控件已淡出也能本地唤出并连续点选 2.0×，仅用 **4.5 秒**。不存脆弱死坐标，动作前新鲜帧核验，App 改版自动自愈，支持在手机内查看、编辑与一键撤销。

<!-- 将 post3_memory_ab_comparison.mp4 拖入 GitHub Issue 后得到的链接替换下方这行（独立成行） -->
https://github.com/user-attachments/assets/<替换为-post3-视频ID>

### 3. 执行中途语音改口 + 灵动岛即时响应 + 一句话存图文备忘（70.8 秒）
查询「明天北京到上海机票」中途直接插话「不去上海了，去三亚」——无需强杀重启，保留日期与出发地、只改目的地并加载出航班结果；在同一页补一句「存到备忘里」，直接归档高清截图与语音原话。

<!-- 将 post4_flight_redirect_interrupt.mp4 拖入 GitHub Issue 后得到的链接替换下方这行（独立成行） -->
https://github.com/user-attachments/assets/<替换为-post4-视频ID>

---

## 下载与版本

当前版本：`v0.0.1 (build 396)` · 仅支持 **iOS 27.0+ iPhone** · 推荐使用 **Sideloadly** 安装

- **下载 iOS 安装包**：[PhoneAgent.ipa](https://github.com/ac-way/phone-agent-releases/releases/latest/download/PhoneAgent.ipa)
- **下载蓝牙固件（可选）**：[phoneagent-xiao-sense.uf2](https://github.com/ac-way/phone-agent-releases/releases/latest/download/phoneagent-xiao-sense.uf2)
- **全部版本与校验值（SHA-256）**：[GitHub Releases](https://github.com/ac-way/phone-agent-releases/releases)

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

## 5. 蓝牙控制器刷机与配置（自动操控手机时需要，按下述步骤执行完即可使用）

### 5.1 硬件准备
- 开发板：**Seeed Studio XIAO nRF52840 Sense**（务必购买带板载麦克风的 **Sense** 版，勿买普通版）。
- 供电与线材：刷机配对用支持数据传输的 USB-C 线；日常脱机可接 iPhone USB-C 口，或使用带**小电流模式**的充电宝。

### 5.2 烧录固件（`.uf2`）与配对
👉 **[打开网页版蓝牙烧录、配对与激活助手（需电脑 Chrome / Edge）](https://ac-way.github.io/phone-agent-releases/pair.html)**

### 5.3 iPhone 辅助功能与可选功能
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
| 报「请通过 USB 完成 APP_ENABLE」或 Zoom 触摸未通过 | 按 **5.2 节**通过网页助手完成 `APP_ENABLE`；按 **5.3 节**确认开启 Zoom 1x 正常比例、关闭辅助触控、手机竖屏。 |
| 换手机无法配对开发板 | 固件最多绑定 1 台手机；请先在手机蓝牙「忽略此设备」，再通过网页助手执行 `UNPAIR` 后重配。 |
| 提示不允许采屏或共享立刻中止 | 检查「屏幕使用时间 → 内容和隐私访问限制」允许屏幕录制；选择器中须选「整个屏幕」且不勾选麦/摄像头。 |
