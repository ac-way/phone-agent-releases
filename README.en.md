[中文](README.md) | **English**

# PhoneAgent

**A native AI agent built to run on your actual daily-driver iPhone.**

Most phone AI agents only work in lab demos — trapped on Android emulators, ADB cables, jailbroken test phones, or a tethered laptop. **PhoneAgent** runs natively on an unjailbroken everyday iPhone:

- **No jailbreak** — no AssistiveTouch dot, no floating mouse cursor
- **Just one tiny Bluetooth chip** — custom BLE hardware digitizer delivers native single-finger physical touch
- **Native iPhone support** — multi-model calibration built right into iOS
- **Zero computer needed** — runs standalone in your pocket, no Mac/PC tethered during daily use
- **Bring your own LLM plan or API** — sign in with your ChatGPT subscription plan or connect Gemini / OpenAI / Qwen API keys
- **Built-in voiceprint verification** — on-device owner-verified voice control with clear safety boundaries

---

## Unbroken Real-Device Demos

All 3 clips below are **100% unbroken one-takes** recorded on an unjailbroken daily iPhone (zero jump cuts, real-time elapsed clock & speed badges on screen):

### 1. Cross-App Execution: YouTube → Live Web Research → Chat App (111s)
Opens the first YouTube video and sets 2.0× speed via native Bluetooth touch; then reads the playing screen with **0 taps (read-only)** to research the podcast guest online and speak the bio aloud; finally handles a **mid-speech voice barge-in** to summarize in 100 words, switch to the chat app, and send.

https://github.com/user-attachments/assets/67d7cee3-541f-4edf-b8b0-04d9cb873e8b

### 2. Objective Memory Side-by-Side: 25.1s → 4.5s (5.5× Faster)
Same iPhone, same command (*"Set to 2x speed"*): **Left (Memory OFF)** takes 3 cloud screenshot loops (**25.1s**); **Right (Memory ON)** wakes faded controls and hits 2.0× locally in **4.5s**. Zero hardcoded coordinates, fresh-frame verification before every tap, self-healing on app redesigns, and fully browsable/editable/undoable on-device.

https://github.com/user-attachments/assets/5deba831-ab53-4811-bebc-0c66626c07f6

### 3. Live Mid-Task Redirection + Dynamic Island + One-Sentence Memo (70.8s)
Starts searching Beijing → Shanghai flights, then interrupts mid-execution (*"Skip Shanghai — I want to go to Sanya instead"*). Dynamic Island reacts live, preserving tomorrow's date and origin without restarting, lands on Beijing → Sanya results, and archives the full-res screen + voice quote to Memos in one sentence.

https://github.com/user-attachments/assets/ee849331-f0f7-4203-9dae-8f93105af0e5

---

## Downloads & Version

Current version: `v0.0.1 (build 396)` · **iOS 27.0+ iPhone only** · Recommended install method: **Sideloadly**

- **Download iOS App**: [PhoneAgent.ipa](https://github.com/ac-way/phone-agent-releases/releases/latest/download/PhoneAgent.ipa)
- **Download Bluetooth Firmware (Optional)**: [phoneagent-xiao-sense.uf2](https://github.com/ac-way/phone-agent-releases/releases/latest/download/phoneagent-xiao-sense.uf2)
- **All Releases & Checksums (SHA-256)**: [GitHub Releases](https://github.com/ac-way/phone-agent-releases/releases)

---

## 1. Requirements & Device Compatibility

- **iOS Device**: iPhone running **iOS 27.0 or later** (iPad is not supported). At least 1 GB of free storage is recommended.
- **Recommended Models**: iPhones with ≥ 8 GB RAM and Dynamic Island (iPhone 17 series, iPhone 16 / 16 Plus / 16 Pro / 16 Pro Max, iPhone 15 Pro / 15 Pro Max).
- **Computer & Cable**: macOS or Windows PC + a **data-capable USB cable** (the `.ipa` is ~250–300 MB; do not use Wi-Fi for the initial install).
- **Apple ID**: Any personal Apple ID (free Apple ID signatures expire every **7 days** and can be refreshed in place; paid Apple Developer accounts remain valid for 1 year).

> [!WARNING]
> **Feature Scope in the Current Build**  
> Hardware-free features (text/voice Q&A, web search, voice memos, and on-screen Q&A after manually starting full-screen sharing) work on **all iOS 27.0+ iPhones**.  
> **Automated Bluetooth touch control and automatic screen-sharing startup** currently support **iPhone 17 Pro Max** and **iPhone 16 Plus** (iOS 27.0+, Standard Display Zoom) only.

---

## 2. Install the IPA with Sideloadly

1. Download and install [Sideloadly](https://sideloadly.io/) on your computer.
   - **Windows Users**: Install the **official Apple web versions** of **iTunes** and **iCloud** beforehand (**do not** use the Microsoft Store versions).
2. Connect your iPhone via USB, unlock it, and tap **Trust This Computer**.
3. Open Sideloadly, drag `PhoneAgent.ipa` into the window, and verify your iPhone appears under `iDevice`.
4. Enter your personal Apple ID in the `Apple ID` field.
5. Expand **Advanced Options** and verify:
   - Keep `Signing Mode` set to `Apple ID Sideload` (Normal Install).
   - Keep the embedded `VoiceActivity` extension (**do not check `Remove PlugIns`** — it is required for Dynamic Island status and task result alerts).
   - Leave Bundle ID auto-renaming enabled.
6. Click **Start**, enter your Apple ID password and 2FA code when prompted, and wait ~1–3 minutes until Sideloadly shows `Done`.

---

## 3. First-Time Trust & iOS Permissions

1. **Trust the Developer Certificate**: On your iPhone, go to `Settings → General → VPN & Device Management` → select your Apple ID certificate → tap **Trust** (requires an internet connection).
2. **Enable Developer Mode**: Go to `Settings → Privacy & Security → Developer Mode`, turn it on, restart your iPhone as prompted, and confirm after reboot.
3. **Verify Local Voice Models**: Launch PhoneAgent from the Home Screen, wait a few seconds, and confirm `Settings` (`设置`) shows **Voice models ready (`语音模型已就绪`)**.
4. **Grant Permissions**:
   - **Live Activities (Dynamic Island)**: Ensure `Settings → PhoneAgent → Live Activities` is enabled. *(The app must be in the **foreground** the first time you start listening or the Screen Assistant.)*
   - **Microphone & Bluetooth**: Tap **Allow** when prompted during first use.

---

## 4. In-App Model Setup (All You Need Without Hardware)

In PhoneAgent, open `Settings → Model & Keys` (`设置 → 模型与密钥`):

- **Option A: ChatGPT Account (Recommended)**
  1. Choose `OpenAI` as the provider and `ChatGPT Account` (`ChatGPT 账号`) as the auth mode.
  2. Tap the sign-in button and complete authorization in the web sheet.
  3. Tap **Refresh Available Models (`刷新可用模型`)** and select your model.
- **Option B: API Key (Gemini / OpenAI / Qwen)**
  1. Select your provider, model, and reasoning settings, then paste your API key.
  2. **Tap Test Connection (`测试连接`) first** and wait for the green confirmation, then tap **Save to Keychain (`保存到 Keychain`)**. *(Changing any model or parameter after testing requires re-testing before saving.)*

> [!TIP]
> **Available Without Bluetooth Hardware**: Text Q&A and web search (OpenAI / Gemini), on-device offline speech transcription and memos, and on-screen voice Q&A after manually tapping **Screen Assistant (`屏幕助理`)** to share your screen and switching to another app.

---

## 5. Bluetooth Controller Flashing & Setup (Required for Automated Phone Control)

### 5.1 Hardware Requirements
- **Board**: **Seeed Studio XIAO nRF52840 Sense** (must be the **Sense** variant with the onboard microphone — do not buy the non-Sense board).
- **Cable & Power**: Use a data-capable USB-C cable for flashing and pairing. For daily portable use, power the board from your iPhone's USB-C port or a power bank that supports **low-current mode**.

### 5.2 Flash Firmware (`.uf2`) & Pair
👉 **[Open the Web Flashing, Pairing & Activation Tool (Desktop Chrome / Edge required)](https://ac-way.github.io/phone-agent-releases/pair.en.html)**

### 5.3 iPhone Accessibility & Optional Features
- **Digitizer Touch Mode (Required)**: Enable `Settings → Accessibility → Zoom`, ensure the screen is at **1x normal scale** (not zoomed or panned — triple-tap with three fingers to reset), **turn OFF `AssistiveTouch`**, and keep the iPhone in portrait orientation.
- **Voice Screen Lock (Optional)**: In the iOS **Shortcuts** app, create a shortcut named exactly `PALock` containing only the **Lock Screen** action.
- **Lock-Screen Voice Wake (Optional)**: Enroll your voiceprint and enable voiceprint verification under `Settings → Voiceprint & Recordings` (`设置 → 声纹与接收录音`).

---

## 6. 7-Day Refresh & App Updates (Free Apple IDs)

> [!CAUTION]
> **Do NOT uninstall the existing app!**  
> Before the 7-day signature expires or when updating to a newer `.ipa`, simply drag the `.ipa` into Sideloadly and reinstall **over the existing app using the exact same Apple ID**. Uninstalling or switching Apple IDs will erase your Keychain API keys, ChatGPT login, memories, memos, and voiceprint profiles.

---

## 7. Troubleshooting

| Symptom / Error | Cause & Fix |
|---|---|
| `DeviceOSVersionTooLow` or unsupported device during install | Requires an **iPhone running iOS 27.0+**. Older iOS versions and iPads are not supported. |
| Sideloadly reports `maximum number of App IDs (10)` or `3 apps` limit | PhoneAgent uses **2 App IDs** (main app + `VoiceActivity` extension), and free Apple IDs allow at most 3 active sideloaded apps per device. Remove other sideloaded apps and avoid repeatedly changing Bundle IDs within 7 days. |
| Dynamic Island not showing / no background task alerts | 1) `Remove PlugIns` was checked in Sideloadly (uncheck and reinstall); 2) Live Activities is disabled in iOS Settings; 3) Listening or Screen Assistant was first started while the app was in the background. |
| ChatGPT OAuth sign-in hangs or times out | OAuth callback listens on local `127.0.0.1`. Ensure your VPN/proxy bypasses `127.0.0.1` (direct connection) and do not switch away from the login sheet while authenticating. |
| Save to Keychain disabled / Qwen error without controller | Run **Test Connection** without changing parameters before saving. Hardware-free Q&A supports OpenAI and Gemini only; memory consolidation supports ChatGPT Account or Gemini API only. |
| Prompted to run `APP_ENABLE` via USB, or Zoom touch check fails | Complete `APP_ENABLE` using the web tool in **Section 5.2**; verify `Zoom` is ON at 1x scale, `AssistiveTouch` is OFF, and the phone is in portrait mode (**Section 5.3**). |
| Cannot pair the controller with a different iPhone | The firmware bonds with 1 host at a time. Tap **Forget This Device** in iOS Bluetooth settings, run `UNPAIR` via the web tool, then pair again. |
| Screen capture unavailable or stops immediately | Check `Settings → Screen Time → Content & Privacy Restrictions` to ensure Screen Recording is allowed. In the system picker, select the **entire screen** and keep microphone/camera off. |
