> [!IMPORTANT]
> **This repository has been archived and unified into [`badmark/QAI`](https://github.com/badmark/QAI).**
> All active development (Pixel 11 Pro, Pixel 9 Pro, Galaxy S25, generic ARM64 Android, Wear OS, and C11 cluster engine) now lives in the single unified repository using runtime `QaiDeviceProfile` auto-detection.

---

<p align="center">
  <img src="assets/qai-logo.png" width="140" alt="Q AI Logo" />
</p>

# QAI-S25 — Studio On-Device Qwen4-35B-A3B Assistant for Samsung Galaxy S25 (Snapdragon 8 Elite)

**QAI-S25** is the **Samsung Galaxy S25** fork of [`github.com/badmark/QAI-P11`](https://github.com/badmark/QAI-P11), engineered specifically for the **Qualcomm Snapdragon 8 Elite (SM8750-AC)** with:
- **Qualcomm Hexagon HTP NPU** (`libQnnHtp.so` / `libQnnSystem.so` / `libcdsprpc.so` via QNN)
- **Qualcomm Oryon V2 CPU** (`-march=armv8.2-a+dotprod+fp16+i8mm`, pinned `--cpus 6,7,0,1,2,3` for 2× 4.47 GHz Prime + 4× 3.53 GHz Performance cores)
- **12 GB LPDDR5X One UI LMKD-Safe RAM Budget** (`[24, 64]` hot experts in RAM + UFS 4.0 flash streaming)

---

## Features (v2.2.0)

- **Studio 4-Tab OLED UI (`Chat · Voice · Tools · Studio`)**: Clean obsidian interface with electric cyan/blue/violet accents, tactile ripple cards, and a custom **animated Q AI neural orb** that responds live to microphone RMS amplitude, orbits while thinking, and shimmers while speaking.
- **Local Qwen4-35B-A3B Chat**: Runs the 40-layer hybrid DeltaNet + QSA MoE model directly on-device with One UI LMKD-safe `MemAvailable` RAM sizing + UFS 4.0 streaming + MTP speculative decoding.
- **Full Voice Assistant (Replace Gemini / Bixby)**: On-device Speech-to-Text (`🎙`), neural Text-to-Speech (`🔊`), and full Android `VoiceInteractionService` / `ACTION_ASSIST` support—select **QAI-S25** under *Settings → Apps → Choose default apps → Digital assistant app*.
- **Wear OS Companion App (`QAI-WearOS.apk`)**: Standalone round-screen watch app with tap-to-speak **Q** orb, TTS replies, and **`_qai._tcp.` NSD auto-discovery**. Your watch queries the local Qwen4-35B-A3B model and triggers device actions directly on your Galaxy S25 (kept alive by `QaiForegroundService`).
- **On-Device Tool Calling (13 Android Actions)**: Supports both LLM `<tool_call>` JSON and instant voice commands:
  `toggle_flashlight`, `set_timer`, `set_alarm`, `set_volume`, `open_app`, `get_device_status`, `get_time`, `open_settings`, `send_sms`, `make_call`, `web_search`, `create_note`, and `generate_image`.
- **Offline CPU Image Generation**: Bundled `stable-diffusion.cpp` (`arm64-v8a` NEON DotProd + FP16) with persistent selector and one-tap download for **SDXS-512** (683 MB, 1-step) and **SD-Turbo** (1.85 GB, 4-step), `/imagine` inline chat rendering, per-image **Save Copy**, and configurable auto-save folders.
- **Chat Export (`.md` & `.pdf`)**: Export full conversations (including generated images and tok/s metadata) to Markdown or multi-page native PDFs.
- **OpenAI-Compatible HTTP API**: Built-in server supporting `GET /health`, `GET /v1/models`, `POST /v1/chat/completions` (SSE streaming & JSON), `POST /v1/images/generations`, `GET /v1/wear/status`, and `POST /v1/wear/query` with optional Bearer API key auth.

---

## Install & Run from Release Download

### 1. Install the Phone APK
Download `QAI-S25-arm64.apk` from [Releases](https://github.com/badmark/QAI-S25/releases/latest) and install directly on your Galaxy S25, or via ADB:

```bash
adb install -r QAI-S25-arm64.apk
adb shell appops set com.qs25ai.app MANAGE_EXTERNAL_STORAGE allow
adb shell pm grant com.qs25ai.app android.permission.RECORD_AUDIO
adb shell pm grant com.qs25ai.app android.permission.POST_NOTIFICATIONS
```

### 2. Install the Wear OS Watch APK (Optional)
Download `QAI-WearOS.apk` from [Releases](https://github.com/badmark/QAI-S25/releases/latest) and install onto your paired Wear OS watch over wireless/USB debugging:

```bash
adb install -r QAI-WearOS.apk
```

On the phone, open **Studio → Start API & Wear Bridge**. Your watch will auto-discover the phone on the same Wi-Fi/hotspot/Tailscale network (or tap **Phone Setup** on the watch to enter the IP manually).

### 3. Place the Qwen4-35B-A3B Model Pack (~24 GB)
Download the quantized Qwen4-35B-A3B phone pack from Hugging Face (`off-grid-ai/qwen4-35b-a3b-phone`) into:

```text
/sdcard/Download/QAI-S25/qwen4-pack/
```

Required files: `trunk-slim.gguf`, `qwen4-experts-nvq2-v3hi.nvq`, `nvq-rank-chat.bin`, `nord-mtp-h4s300.gguf`, `mtp2-exp-q2r.gguf`, `router-e256.gguf`, `d4-hc.gguf`, `d-qkv-iq4.gguf`, `dense-qkv.gguf`, `nord-draft-vocab.bin`.

### 4. Use the OpenAI-Compatible API

```bash
curl http://<s25-ip>:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"qwen4-35b-a3b","stream":true,"messages":[{"role":"user","content":"Hello Galaxy S25!"}]}'
```

*(Add `-H "Authorization: Bearer YOUR_KEY"` when an optional API key is set in the **Studio** tab.)*

---

## Building from Source & Running Tests

```bash
# Run full automated E2E suite (C11 engine + Java runtimes + HTTP API + APK manifest checks)
./tests/e2e_test.sh

# Build signed Galaxy S25 APK & Wear OS watch APK
./scripts/build_apk_s25.sh
./scripts/build_wear_apk.sh
```

You can also open the `android/` directory directly in **Android Studio** and click **Run** on your Galaxy S25.
