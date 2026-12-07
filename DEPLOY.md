# 部署到 xs03.asia（域名已就绪）

## 域名当前状态（2026-12-06 已核实）

| 项 | 状态 |
| --- | --- |
| 域名 | xs03.asia |
| 状态 | **正常**（clientHold / serverHold 已解除） |
| 实名认证 | ✅ 成功（身份证认证） |
| 联系人邮箱 | ✅ 已验证 |
| 注册商 / DNS | 阿里云 HiChina / dns19、dns20.hichina.com |
| 到期 | 2027-12-06（建议加长，.asia 续费不便宜） |
| 当前解析 | **无任何解析记录** —— 下面配完就有了 |

## 最省事路线：Vercel（拖文件夹，5 分钟，不用备案）

### 1. 解压

把 `collection-clone.zip` 解压，得到一个 `collection-clone` 文件夹。

### 2. 传到 Vercel

1. 打开 https://vercel.com 注册/登录（免费账号即可）
2. 首页点 **Add New → Project**，然后选 **Deploy via Dashboard**（拖拽上传）
3. 把解压出来的 **整个文件夹** 拖进上传框
4. Framework Preset 选 **Other**，Deploy

> 注意：要拖**文件夹**（里面直接是 index.html），不要拖文件夹本身，否则会多一层目录。

### 3. 绑定域名

1. 进项目 → **Settings → Domains**
2. 输入 `xs03.asia` → Add
3. Vercel 会显示要配的 DNS 记录，**把它显示的值抄下来**（下面表格里的 A 记录一般就是它）

### 4. 在阿里云配解析

阿里云控制台 → 域名 → xs03.asia → **解析设置** → 添加记录：

| 记录类型 | 主机记录 | 记录值 | TTL |
| --- | --- | --- | --- |
| A | @ | `76.76.21.21`（以 Vercel 后台显示的为准） | 10 分钟 |
| CNAME | www | Vercel 后台给你的 `xxx.vercel-dns-xxx.com` | 10 分钟 |

### 5. 等证书

解析生效后 HTTPS 证书一般几分钟到半小时自动签发。验证：

```bash
dig xs03.asia          # 看解析是否生效
curl -I https://xs03.asia
```

## 备选路线

### GitHub Pages

1. 新建仓库 → Settings → Pages → Source 选 main 分支 / root
2. 把文件夹里的所有文件上传到仓库根目录（`CNAME` 文件已写好域名，会自动生效）
3. 阿里云解析设置加：

| 记录类型 | 主机记录 | 记录值 |
| --- | --- | --- |
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | `<你的用户名>.github.io` |

### 阿里云 OSS / 腾讯云 COS（国内速度最快）

需要 **ICP 备案**，1–4 周；你的域名已完成实名认证（身份证），个人备案可行，但**这类内容能不能过个人备案要自己先确认**。备案通过后把文件传到 OSS/COS 开静态网站托管，再配解析即可。

## 部署包里各文件干什么

| 文件 | 用途 |
| --- | --- |
| `index.html` | 展示页（入口） |
| `admin.html` | 内容管理后台 |
| `content.json` | 内容数据（88 条） |
| `files/` | 附件：3 个 PDF + 1 个 DOCX + 群二维码 |
| `vercel.json` | Vercel 配置：content.json 不缓存（改内容刷新即生效）、附件缓存 1 天 |
| `CNAME` | GitHub Pages 绑定域名用，内容是 xs03.asia |
| `.nojekyll` | GitHub Pages 忽略 Jekyll 处理 |
| `DEPLOY.md` | 本文件 |
| `README.md` | 配置与接口说明 |

⚠️ `index.html`、`content.json`、`files/` **必须同目录**，否则附件和二维码会 404。

## 上线后怎么改内容

**A. 后台改（推荐）**：打开 `https://xs03.asia/admin.html` → 加内容 → 右上角「导出 content.json」→ 把导出的文件上传覆盖到托管平台 → 刷新页面。

**B. 直接改**：在托管平台编辑 `content.json`。

**C. 交给我**：内容发我，我改好帮你部署。

## 备注

- 现在这个 MCode 托管（`*.space.mcode.cn`）**不支持绑定自定义域名**——实测过用 `Host: xs03.asia` 请求它返回 503，只认自己的子域名。所以要用 xs03.asia，必须用上面这些支持自定义域名的托管。
- `vercel.json` 里给 content.json 设了不缓存，替换文件后刷新就能看到新内容，不用等缓存过期。
- 域名续费记得提前做，到期前 30 天提醒。
