# 恶作剧网页

这是一个纯静态网页，入口文件是 `index.html`。上线后，别人可以通过公网链接在自己的设备上打开。

## 发布到 GitHub Pages

1. 在 GitHub 新建一个仓库，例如 `prank-page`。
2. 把本文件夹里的内容推送到该仓库。
3. 打开仓库的 `Settings`。
4. 进入 `Pages`。
5. 在 `Build and deployment` 中选择：
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/root`
6. 保存后等待几分钟，GitHub 会生成一个类似这样的链接：

```text
https://你的用户名.github.io/prank-page/
```

把这个链接发给别人，对方就能在自己的设备上打开。

## 也可以用 Netlify 或 Vercel

如果只是想最快得到链接，可以把整个文件夹拖到 Netlify Drop，或导入到 Vercel。由于本项目是静态网页，不需要后端服务。
