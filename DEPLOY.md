# 部署到 xs03.asia（更新版）

## 当前状态（2026-12-07 已核实）

| 项 | 状态 |
| --- | --- |
| 域名 | xs03.asia ✅ 实名通过、邮箱已验证、解析已指向 GitHub Pages |
| 展示页 | ✅ https://xs03.asia 正常（200） |
| 后台 | ✅ https://xs03.asia/admin.html 正常 |
| 内容文件 | ✅ https://xs03.asia/content.json 正常（88 条） |
| **附件目录 files/** | ❌ **没上传上去 → PDF 打不开、吃瓜群二维码 404** |
| 证书 | GitHub 默认的 `*.github.io`，未匹配 xs03.asia（浏览器可能提示不安全） |

## 为什么会这样

GitHub Pages 404 是因为**仓库根目录下缺 `files/` 文件夹**。我探测过线上每个路径：

| 路径 | 状态 |
| --- | --- |
| / | 200 ✅ |
| /admin.html | 200 ✅ |
| /content.json | 200 ✅ |
| /README.md、/DEPLOY.md、/vercel.json | 200 ✅ |
| **/files/group-qr.jpg** | **404 ❌** |
| **/files/*.pdf** | **404 ❌** |

也就是说：你上传了顶层文件，但 `files` 文件夹没跟着上去（网页端拖拽上传时，很容易只拖了文件没拖文件夹）。

## 立刻可用的办法（推荐先做这个）

我把附件改成从 CDN 绝对地址读取，**只要换 1 个文件就能全部恢复**：

**`upload-to-github.zip`** 里有 3 个文件 → 打开 GitHub 仓库 → **Add file → Upload files** → 把这 3 个文件拖进去 → 覆盖上传 → Commit changes

- `content.json` —— 附件地址已改成 CDN 绝对地址（**这个是关键**）
- `index.html` —— 加了附件缺失的友好提示（文件没了会提示，不会白屏）
- `admin.html` —— 同上

传完立刻生效，PDF 和吃瓜群二维码就都能用了。

## 长期方案：把 files/ 也传上去（推荐）

传上去之后，内容文件就能用相对路径，不依赖任何外部地址：

1. 把 `collection-clone.zip` 解压
2. 打开仓库 → **Add file → Upload files**
3. **把整个 `files` 文件夹拖进上传框**（一定要拖文件夹本身，别只拖里面的文件）
4. 等 7.6MB 传完 → Commit changes
5. 传完告诉我一声，我把 `content.json` 里的地址改回相对路径 `files/xxx.pdf`，彻底摆脱外部依赖

## 如果 GitHub 网页端传不动大文件

用命令行推（仓库里已有文件的话）：

```bash
# 解压后进入目录
cd collection-clone
git init
git add files/
git commit -m "add attachments"
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git push -u origin main
```

## 证书问题

GitHub Pages 给自定义域名签发证书需要一点时间（有时几分钟到一天）。如果浏览器提示"不安全"，说明证书还没签好，等一会儿刷新即可；急的话可以先加 `www` 走 `*.github.io` 的默认证书。

## 上线后怎么改内容

**A. 后台改（推荐）**：https://xs03.asia/admin.html → 加内容 → 右上角「导出 content.json」→ 把导出的文件上传覆盖到仓库 → 刷新页面

**B. 直接改**：在仓库里编辑 `content.json`

**C. 交给我**：内容发我，我改好帮你部署

## 目录里各文件干什么

| 文件 | 用途 |
| --- | --- |
| `index.html` | 展示页（入口） |
| `admin.html` | 内容管理后台 |
| `content.json` | 内容数据（88 条） |
| `files/` | 附件：3 个 PDF + 1 个 DOCX + 群二维码 |
| `vercel.json` | Vercel 配置：content.json 不缓存、附件缓存 1 天 |
| `CNAME` | GitHub Pages 绑定域名用（内容 xs03.asia） |
| `.nojekyll` | GitHub Pages 跳过 Jekyll 处理 |
| `DEPLOY.md` | 本文件 |
| `README.md` | 配置与接口说明 |

⚠️ `index.html`、`content.json`、`files/` **必须同目录**。
