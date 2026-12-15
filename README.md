# Hello World

一个安卓小 App：郑州天气 + 上证指数实时分时走势。

- 下载 APK（国内快）：https://cnb.cool/goldmel/hello-world/-/git/raw/main/download/HelloWorld.apk
- 下载 APK（GitHub）：https://github.com/jinxuzheng/hello-world/releases/latest/download/HelloWorld.apk
- 代码：https://cnb.cool/goldmel/hello-world 、https://github.com/jinxuzheng/hello-world
- 天气数据：Open-Meteo（免费，无需密钥）
- 行情数据：东方财富公开分时数据，交易时间每 5 秒刷新

页面在 `app/src/main/assets/index.html`，App 只是一个加载它的 WebView。每次推送到 main，GitHub Actions 自动编译并发布到 Releases。
