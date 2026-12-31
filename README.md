# 赵阿姨（上海铂金月嫂 / 育婴师）个人展示主页

适合微信转发、手机端秒开的纯静态个人展示页（零外部 CDN 依赖，在国内网络与微信内打开无卡顿风险）。

## 目录结构
- `index.html`：主页面（包含全部样式、数据、交互逻辑与个人配置区）
- `assets/avatar.jpg`：赵阿姨职业形象照
- `assets/meals-1.jpg`：月子餐与炖汤实拍拼图
- `assets/meals-2.jpg`：一日三餐两点月子餐实拍拼图

## 如何快速更新联系方式、二维码与档期
打开 `index.html`，搜索 `PROFILE_CONFIG`，按注释修改即可：
1. **填写微信号 / 手机号**：修改 `wechatId` 与 `phone`。
2. **添加微信二维码**：将二维码图片放进 `assets/wechat-qr.jpg`，并将 `wechatQrImage` 改为 `'./assets/wechat-qr.jpg'`。
3. **更新每月档期**：修改 `schedule` 数组中对应月份的 `status`（`open` 可预约 / `limited` 余少量档期 / `booked` 已满档）及提示文字。

## 如何分享给宝妈 / 微信转发
- **本地预览**：直接双击 `index.html` 即可在浏览器查看；按 `Ctrl + P` 也可直接打印/另存为清爽的 PDF 文件。
- **公网部署（免费）**：将整个 `zhao-ayi-homepage` 文件夹拖入 Cloudflare Pages / Vercel / Netlify / GitHub Pages，几秒钟即可获得可直接在微信里打开的公网网址。
