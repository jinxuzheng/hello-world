# Hello World

一个安卓小 App，三个页面：Hello World；可选城市的天气（当前 + 7 天）；酒类指数 K 线（贵州茅台、五粮液、山西汾酒前复权日线等权合成，起点 1000，含 MA5/MA20 和成交额）。

- 下载 APK（国内快）：https://cnb.cool/goldmel/hello-world/-/git/raw/main/download/HelloWorld.apk
- 下载 APK（GitHub）：https://github.com/jinxuzheng/hello-world/releases/latest/download/HelloWorld.apk
- 代码：https://cnb.cool/goldmel/hello-world 、https://github.com/jinxuzheng/hello-world
- 天气数据：Open-Meteo（免费，无需密钥）
- 行情数据：腾讯证券公开日线（备用东方财富）。仅供展示，不构成投资建议

页面在 `app/src/main/assets/index.html`，App 只是一个加载它的 WebView。每次推送到 main，GitHub Actions 自动编译并发布到 Releases。
