# paper-promo

「纸上笔记」15 秒产品介绍动画，用 [HyperFrames](https://github.com/heygen-com/hyperframes) 把 HTML 合成渲染成 1080p MP4。

- 手机/本地：编辑 `index.html`，浏览器直接预览
- GitHub Actions：推送后自动渲染 MP4，产物见 Actions artifact 或 Release 附件

## 结构

- `index.html`：1920×1080、15 秒合成，GSAP 可 seek 时间轴
- `assets/gsap.min.js`：本地依赖，保证渲染确定性
- `.github/workflows/render.yml`：CI 渲染 + 发布

## 本地命令

```bash
npm run dev     # 浏览器预览（Studio）
npm run check   # 合成校验
npm run render  # 渲染 MP4（需要 Chrome + FFmpeg）
```
