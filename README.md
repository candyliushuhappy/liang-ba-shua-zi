# 原来，我也有两把刷子

一个免费小产品：用三分钟，从一件别人谢过你的小事里，找出一项可以帮助别人的能力，再试着发出一次产品邀请。

- **产品名**：原来，我也有两把刷子
- **版本**：免费小产品版
- **版本日期**：2026-12-29
- **线上体验**：<https://drov0thswu.feishu.cn/page/ZxcemCUg9dhJNsa8qBecO5FwnGc>
- **作者**：刘姝

## 这一版的特征

- 免费小产品，首页与分享长图已去掉年会标识。
- 报告署名刘姝，末尾「作者寄语」有知识星球「刘姝AI 生生之易」二维码、按钮和付费说明。免费体验无需加入星球。
- 答题框下有「🎤 语音输入」，中文语音转文字，转成文字后可以修改，最多 200 字。首页没有独立录音按钮。
- 快速演示：「先看一份示例」→「用这份示例开始」→ 确认后生成说明书。
- 报告给出可以帮助的人、小产品、今天的第一步和邀请话术。

## 技术说明

- 单页应用，纯前端，无构建步骤：`index.html` + `assets/qrcode.min.js`（二维码在浏览器本地生成）。
- 报告由 `reportFromAnswers()` 在本机按规则生成（`DEMO_MODE = true`），不连接任何 AI 服务，不上传用户输入。
- 用户回答只存在浏览器 `sessionStorage`，关闭页面即清除。
- 语音输入用浏览器原生 `webkitSpeechRecognition`（`lang=zh-CN`），在微信 / 抖音内置浏览器不可用时自动降级为键盘输入并给出中文提示。
- 托管在飞书妙搭（Miaoda）创意模式应用，仓库内 `routes.json`、`package.json`、`.spark/meta.json` 是妙搭工程文件，保留以便重新发布。

## 本地运行

直接双击 `index.html`，或在本目录起一个静态服务器：

```bash
python3 -m http.server 4173
# 打开 http://127.0.0.1:4173/
```

用本地服务器打开时，长图下载等浏览器行为更接近线上。

## 文件清单

```
index.html            应用全部页面、文案与逻辑
assets/qrcode.min.js  二维码生成库（本地）
routes.json           妙搭路由（/ → index.html）
package.json          妙搭工程描述
package-lock.json     妙搭工程锁文件
.spark/meta.json      妙搭应用元信息（stack: design-html）
.gitignore
```

## 来源与同步

源码快照于 2026-12-30 从线上妙搭应用（`app_17mvrhu14se`）导出，与线上版本一致。
线上修改需要人工同步回本仓库；仓库不会自动部署。

## 可见性

当前仓库为 **private**。是否转为公开需要老板确认。
