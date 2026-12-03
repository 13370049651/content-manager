# 云端内容管理系统 - 配置指南

## 📌 系统概述

这是一个完整的内容管理系统，支持云端同步。包含：
- **主站** (index.html) - 展示内容的前端页面
- **管理后台** (admin.html) - 上传和管理内容
- **云端数据库** - Supabase 免费数据库

---

## 🚀 快速开始

### 1. 注册 Supabase（免费）

1. 访问 https://supabase.com
2. 点击 "Start your project" 注册账号
3. 创建新项目（New Project）
   - 输入项目名称（如：content-manager）
   - 设置数据库密码（记住这个密码）
   - 选择地区（推荐：Singapore 新加坡）
   - 点击创建

### 2. 创建数据表

项目创建完成后：

1. 点击左侧菜单 **SQL Editor**
2. 点击 **New query**
3. 粘贴以下 SQL 代码：

```sql
CREATE TABLE contents (
  id BIGSERIAL PRIMARY KEY,
  type VARCHAR(50),
  title TEXT,
  description TEXT,
  image_url TEXT,
  date VARCHAR(50),
  created_at TIMESTAMP DEFAULT NOW()
);

-- 开启行级安全（可选，测试阶段可以关闭）
ALTER TABLE contents ENABLE ROW LEVEL SECURITY;

-- 创建允许所有操作的策略（测试用）
CREATE POLICY "允许所有操作" ON contents
FOR ALL
USING (true)
WITH CHECK (true);
```

4. 点击 **Run** 执行

### 3. 获取 API 密钥

1. 点击左侧菜单的 **Settings** → **API**
2. 找到以下两个信息：
   - **Project URL**: `https://xxxxx.supabase.co`
   - **anon public key**: `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...`（很长的一串）
3. 复制保存这两个信息

### 4. 配置管理后台

1. 用浏览器打开 `admin.html`
2. 使用默认账号登录：
   - 用户名：`admin`
   - 密码：`123456`
3. 点击 **数据库配置** 标签
4. 粘贴刚才复制的：
   - Supabase URL
   - Supabase API Key
5. 点击 **保存并连接**
6. 点击 **测试连接** 确认配置成功

---

## 📱 使用说明

### 管理后台功能

#### 1. 上传内容
- 点击上传区域选择图片/视频
- 或直接输入图片 URL
- 选择内容类型（文章/视频）
- 填写标题和描述
- 点击 **发布内容**

#### 2. 管理内容
- 查看所有已发布内容
- 点击 **编辑** 修改标题
- 点击 **删除** 移除内容
- 自动统计内容数量

#### 3. 查看统计
- 总内容数
- 视频数量
- 文章数量

### 主站功能

用户访问 `index.html` 可以：
- 自动从云端加载最新内容
- 按分类筛选（推荐/视频/文章）
- 搜索内容
- 点击换一批刷新

---

## 🔧 高级配置

### 修改默认账号密码

编辑 `admin.html`，找到登录函数：

```javascript
function login() {
    const username = document.getElementById('username').value;
    const password = document.getElementById('password').value;

    // 修改这里的用户名和密码
    if (username === 'admin' && password === '123456') {
        // ...
    }
}
```

### 添加图片上传功能

Supabase 提供存储桶（Storage）功能：

1. 在 Supabase 控制台点击 **Storage**
2. 创建新的 Bucket（如：images）
3. 在管理后台添加文件上传代码
4. 上传后获取公开 URL

### 多管理员支持

可以在 Supabase 创建 `users` 表存储多个管理员：

```sql
CREATE TABLE admin_users (
  id SERIAL PRIMARY KEY,
  username VARCHAR(50) UNIQUE,
  password_hash TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);
```

---

## 📂 文件说明

```
DSH-Go/
├── index.html          # 主站前端（用户访问）
├── admin.html          # 管理后台（管理员使用）
└── README.md           # 本说明文档
```

---

## 💡 注意事项

### 安全建议

1. **修改默认密码**：登录后立即修改管理后台密码
2. **API Key 保护**：不要将 API Key 分享给他人
3. **行级安全**：生产环境建议配置 Supabase RLS（Row Level Security）

### 数据备份

Supabase 免费版包含：
- 500MB 数据库
- 1GB 文件存储
- 自动备份（7天）

建议定期导出数据：
1. Supabase 控制台 → Database → Export
2. 或使用管理后台导出功能

### 访问限制

如需限制访问，可以：
- 添加用户登录系统
- 配置 Supabase 访问策略
- 使用 Cloudflare Workers 添加访问控制

---

## 🆘 常见问题

### Q: 连接失败怎么办？
A: 检查：
1. URL 和 API Key 是否正确
2. 网络连接是否正常
3. Supabase 项目是否正常运行

### Q: 内容上传后不显示？
A: 确认：
1. 数据表是否正确创建
2. RLS 策略是否配置
3. 浏览器控制台是否有错误

### Q: 如何分享给其他人？
A: 
1. 将 `index.html` 部署到服务器
2. 或使用 GitHub Pages、Vercel 等免费托管
3. 分享链接即可

---

## 📞 技术支持

如有问题，可以：
1. 查看浏览器控制台（F12）的错误信息
2. 检查 Supabase 日志
3. 参考 Supabase 官方文档：https://supabase.com/docs

---

## 🎉 完成！

现在你已经拥有一个完整的云端内容管理系统！

- ✅ 管理员可以在任何设备上传内容
- ✅ 内容自动同步到云端
- ✅ 用户可以实时看到最新内容
- ✅ 完全免费（Supabase 免费额度足够使用）

祝使用愉快！ 🚀
