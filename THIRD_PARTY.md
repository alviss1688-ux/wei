# 第三方组件

| 组件 | 位置 | 用途 | 许可 |
| --- | --- | --- | --- |
| sherpa-onnx v1.13.8（JNI 库与 Kotlin 接口 `Speaker.kt`、`SpeakerEmbeddingExtractorConfig.kt`、`OnlineStream.kt`） | `app/src/main/jniLibs/arm64-v8a/libsherpa-onnx-jni.so`、`app/src/main/java/com/k2fsa/sherpa/onnx/` | 声纹提取 | Apache-2.0，https://github.com/k2-fsa/sherpa-onnx |
| ONNX Runtime（随 sherpa-onnx 发布） | `app/src/main/jniLibs/arm64-v8a/libonnxruntime.so` | 模型推理 | MIT |
| 3D-Speaker CAM++ 中文声纹模型 `3dspeaker_speech_campplus_sv_zh-cn_16k-common.onnx` | `app/src/main/assets/voice/campplus_zh.onnx` | 说话人声纹 | Apache-2.0，https://github.com/modelscope/3D-Speaker（经 sherpa-onnx 发布页下载） |
| Concentus 1.0.2 | `app/libs/concentus-1.0.2.jar` | 纯 Java Opus 解码 | BSD-3-Clause（Opus 许可），https://github.com/jaredmdobson/concentus |
| 高德 Android 3D 地图 SDK 11.3.300 | `app/libs/AMap3DMap_11.3.300.jar`、`app/src/main/jniLibs/arm64-v8a/libAMapSDK_MAP_v11_3_300.so`、`libapssdk.so` | 原生底图、坐标转换、轨迹和停留点显示 | 高德开放平台服务协议及隐私政策，非开源组件；https://lbs.amap.com/api/android-sdk/download 、https://lbs.amap.com/pages/privacy/ |

## v0.10.0 本地推理组件和模型

| 组件/模型 | 用途与来源 | 许可 |
| --- | --- | --- |
| sherpa-onnx v1.13.8 SenseVoice OfflineRecognizer 接口 | 本地语音识别；https://github.com/k2-fsa/sherpa-onnx/tree/v1.13.8 | Apache-2.0 |
| llama.cpp b9148 | 本地文字推理；https://github.com/ggml-org/llama.cpp/tree/b9148 | MIT，见 assets/licenses/llama.cpp-license.txt |
| LiteRT-LM Android 0.18.1 | 本地原音理解；https://github.com/google-ai-edge/LiteRT-LM | Apache-2.0，原许可及依赖声明见 assets/licenses/litert-lm-*.txt |
| SenseVoice INT8 | FunAudioLLM；通过 csukuangfj/sherpa-onnx-sense-voice-zh-en-ja-ko-yue-2024-07-17 获取 | Apache-2.0，https://github.com/FunAudioLLM/SenseVoice |
| Qwen3.5-2B Q4_K_M | Qwen / Alibaba；GGUF 量化发布者 bartowski；https://huggingface.co/Qwen/Qwen3.5-2B | Apache-2.0 |
| Gemma 4 E2B IT LiteRT | Google DeepMind；LiteRT 发布者 litert-community；https://ai.google.dev/gemma/docs/core/model_card_4 | Apache-2.0（Gemma 4，不是旧版 Gemma Terms） |

三个模型的精确版本、字节数、下载地址和 SHA-256 在 `app/src/main/assets/local/models.json`。
Apache 2.0 全文随 APK 和离线模型包附带。权重文件未修改。SenseVoice 词表随 APK 提供。
本项目修改：`tools/llama-qwen35-trunk.patch` 为固定 Qwen3.5-2B GGUF 兼容补丁，正常生成仅使用 24 个主干层，跳过未使用的 MTP 预测头；主干的必需张量和数量校验保留。补丁与源代码归档哈希记录在 `assets/local/model-provenance.json`。

本地文字引擎另附通用、ARM dotprod、ARM i8mm 三个相同许可的 CPU 构建，由安全的 armv8-a 引导库检测系统能力后选择；不修改模型权重。语音速度测试使用随包的合成中文测试句，不使用用户录音。

| Silero VAD v4（sherpa-onnx 导出） | 本地语音活动检测，`app/src/main/assets/local/silero_vad.onnx`，SHA-256 `9e2449e1087496d8d4caba907f23e0bd3f78d91fa552479bb9c23ac09cbb1fd6`；模型 Apache-2.0，https://github.com/snakers4/silero-vad；接口 https://github.com/k2-fsa/sherpa-onnx/tree/v1.13.8 |
