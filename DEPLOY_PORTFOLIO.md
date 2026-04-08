# Personal Homepage Deployment

这个项目已经把个人主页入口整理为：

- `public/index.html`

这意味着无论是本地运行，还是部署到静态托管平台，访问根路径 `/` 时都会直接打开你的个人主页。

## Local Preview

在项目目录运行：

```bash
npm run dev
```

然后打开：

```text
http://127.0.0.1:3000
```

## Recommended Deployment Options

### Option 1: GitHub Pages

适合长期免费托管个人主页。

做法：

1. 把这个项目推到 GitHub 仓库。
2. 确保主页文件是 `public/index.html`。
3. 最简单的方法是单独建一个仓库，只保留主页相关文件，然后把 `index.html` 放到仓库根目录。
4. 在 GitHub 仓库设置里开启 Pages。
5. 发布后会得到一个网址，例如：

```text
https://你的用户名.github.io/仓库名/
```

如果你希望，我可以继续帮你把当前项目整理成适合 GitHub Pages 的最简目录结构。

### Option 2: Netlify

适合直接拖拽上传，最快上线。

做法：

1. 打开 Netlify。
2. 选择部署静态站点。
3. 把 `public/index.html` 所在内容作为站点入口上传。
4. 发布后会得到一个 Netlify 链接。

### Option 3: Vercel

适合后续想继续扩展页面、接入自定义域名。

做法：

1. 导入 GitHub 仓库到 Vercel。
2. 选择静态站点部署。
3. 把输出目录设置为 `public`。
4. 部署完成后会得到一个 Vercel 链接。

## Custom Domain

如果你已经有自己的域名，例如：

```text
www.zhangqi.me
```

可以绑定到 GitHub Pages、Netlify 或 Vercel，这样别人就能直接通过你的专属网址访问主页。

## Current Files

- Main editable source: `zhang_qi_portfolio.html`
- Deploy entry: `public/index.html`

如果你下一步想直接上线，我建议优先走：

- GitHub Pages：免费、稳定、适合简历主页
- Netlify：最快
- Vercel：后续扩展最方便
