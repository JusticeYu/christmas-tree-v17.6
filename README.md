# 🎄 Grand Luxury Tree v17.6.5

单文件 `index.html` 的 Three.js 粒子圣诞树，支持 MediaPipe 手势控制。

## 在线预览

https://justiceyu.github.io/christmas-tree-v17.6/

## 功能

- 金色粒子圣诞树 + UnrealBloom 泛光
- 聚合 / 散开形态切换（`SPACE` / `Z` / `X`）
- MediaPipe 手势控制（需摄像头，HTTPS 下可用；无摄像头自动降级为鼠标/按钮控制）
- 祝福语、字体、配色、背景音乐、粒子密度、雪花、照片上传等场景定制
- 全屏、隐藏界面

## 本地运行

直接打开 `index.html`；如需摄像头手势功能，请在本地起 HTTP 服务：

```bash
python3 -m http.server 8123
```

然后访问 http://127.0.0.1:8123/

## 外部依赖

首次打开需联网加载 Three.js 0.160.0、MediaPipe Tasks Vision 0.10.3、Google Fonts 及手势识别模型。

## 来源

基于 [Hwescon/christmas-tree-v17.6](https://github.com/Hwescon/christmas-tree-v17.6) / [jaycheng1118/christmas-tree-v17.6](https://github.com/jaycheng1118/christmas-tree-v17.6) 的 v17.6.5 单文件版本。
