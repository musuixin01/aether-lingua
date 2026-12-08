# aether / Lingua

成人英语音标与语感逻辑空间（纯静态零依赖单文件应用）。

## 目录结构

- `index.html`：完整离线可用的网页应用（含 48 音标肌肉动作实验室、10 组易混对立词、听音盲测、20 组自然拼读映射、重音 `/ə/` 与连读实验室、空间介词与镜头思维模型）。
- `audio/phonemes/`：可选的本地 48 音标纯单音 MP3 存放目录。

## 本地使用

1. 直接双击 `index.html`（推荐用 **Edge** 或 **Chrome** 打开）。
2. 默认采用国内直连真人美/英音词典接口，断网时自动回退系统 TTS 语音。
3. 若需 48/48 全纯单音，可将开源单音 MP3（如 `qiyoumin/phonetic2word`、`shepherdwitty/ipa_assistant` 等）放入 `audio/phonemes/` 目录，或点击网页右上角 `US · 1.0x` 胶囊中的「导入本地 48 音标文件夹」直接加载。

## 分享与部署

- **直接发文件**：将 `index.html` 发给国内好友，在电脑浏览器或手机外部浏览器（Safari / Edge / Chrome）打开即可。
- **静态部署**：将本目录推送至 GitHub Pages 或 Cloudflare Pages，即可获得长期在线访问地址。
