# 恋爱饭搭子人格测试

这是可直接部署到 GitHub Pages 的静态网站包。

## 部署方法

1. 在 GitHub 新建仓库。
2. 将本目录中的全部文件和文件夹上传到仓库根目录。
3. 打开仓库的 **Settings → Pages**。
4. 在 **Build and deployment** 中选择 **Deploy from a branch**。
5. 选择发布分支（通常为 `main`）和根目录 `/ (root)`，然后保存。
6. 等待 GitHub Pages 生成访问链接。

网站入口是 `index.html`。此修正版已统一使用英文文件名，上传时必须保留现有目录结构。

## 目录说明

- `index.html`：首页入口。
- `quiz1.html`–`quiz6.html`：选择题页面。
- `result1.html`–`result6.html`：结果页面。
- `share1.html`–`share6.html`：分享页面。
- `css/`：独立 CSS 文件。
- `js/`：音乐、答题记录和结果计算逻辑。
- `assets/images/`：PNG 图片素材。
- `assets/svg/`：SVG 页面及插画素材。
- `docs/`：补充部署文档。

## 功能说明

- 六道题会累计记录 A、B、C、D 的选择次数。
- 结果由每题内容权重与整体选项占比共同计算。
- 第六题完成后自动进入匹配的结果页。
- 每个结果页可进入对应编号的分享页。
- 页面中的首页按钮会返回 `index.html`。
