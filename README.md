# 照片过关 · PhotoPass

免费的离线报名照片规格工具。No sign-up, no upload, no server. A small, open-source browser utility to crop and compress photos for applications with explicit pixel and file-size requirements.

## 使用

1. 下载本项目（ZIP 或 Release），解压后用浏览器打开 `index.html`。
2. 选择现有照片，输入报名页面要求的宽高和最小/最大文件大小。
3. 拖动预览、调节缩放，点击生成。校验通过后下载 JPG。

- 固定像素尺寸时保留该尺寸，不偷偷降低分辨率；默认拒绝放大不足分辨率的原图。
- 没有固定像素要求时，先尝试 JPEG 质量调整，必要时等比缩小。留空两项尺寸即可。
- JPEG 重新编码，不复制原照片的 EXIF/GPS 元数据。不保存照片或上传文件，不包含分析追踪、第三方依赖和 API 调用。
- 快捷规格仅为示例。全国计算机等级考试所用 20–200 KB JPG 示例来自[常州工学院 2026-12-23 公告](https://www.czu.cn/2026/1223/c6a181891/page.htm)，不同地区、年度及机构以实际报名要求为准。295×413 为尺寸示例而非官方审核标准。
- 不生成假证件照，不改变本人面貌，不替代官方审核。照片内容、背景和姿势需自行核对。不为满足最小大小而添加伪造的填充字节。

## 兼容与限制

使用现代浏览器 Canvas API；建议 Chrome、Edge、Safari 的较新版本。输入格式以实际浏览器解码能力为准（例如 HEIC 支持不统一）。不处理动画或 PDF。上限 30 MB、4000 万原图像素；输出最大边 4096 px。新版浏览器通常支持拖放或粘贴；移动端可直接从文件或相册选择。

## 开发

零运行时依赖：`index.html`、`styles.css`、`app.js`。下载即用。测试：安装 Node.js 和 Playwright，`npm install && npx playwright install chromium && npm test`；可独立运行 `npm run test:core` 验证真实 JPEG 编码和大小边界。测试只使用代码生成的模拟图，无真人隐私信息。

## 反馈

欢迎提出兼容性和精确尺寸/大小方面的错误报告；请仅附模拟或脱敏样例，不要发布身份证、本人证件照或任何人的个人数据。本项目目前是初版，不保证特定报名系统接受，不承诺维护进度。
