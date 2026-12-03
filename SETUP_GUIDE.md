# Supabase 配置详细教程 📚

## 第一步：注册 Supabase 账号

### 1. 访问官网
打开浏览器，访问：https://supabase.com

### 2. 注册账号
- 点击右上角 **Start your project** 或 **Sign Up**
- 可以选择以下方式注册：
  - ✅ **GitHub 账号**（推荐，最快）
  - 📧 **邮箱注册**
  - 🔑 **Google 账号**

### 3. 验证邮箱
- 如果使用邮箱注册，需要验证邮箱
- 打开邮箱，点击验证链接
- 返回 Supabase 完成注册

---

## 第二步：创建项目

### 1. 进入控制台
注册完成后会自动跳转到 Dashboard（控制台）

### 2. 创建新项目
1. 点击 **New Project** 按钮
2. 选择或创建一个 Organization（组织）
   - 如果是第一次使用，会要求创建组织
   - 组织名称随意（如：my-projects）

### 3. 填写项目信息
```
Project Name（项目名称）: content-manager
Database Password（数据库密码）: 设置一个强密码（记住它！）
Region（地区）: Singapore (ap-southeast-1) 【推荐新加坡，速度快】
Pricing Plan（价格计划）: Free（免费）
```

### 4. 点击创建
- 点击 **Create new project** 按钮
- 等待 1-2 分钟，项目会自动创建

---

## 第三步：创建数据表

### 1. 进入 SQL 编辑器
- 在左侧菜单找到 **SQL Editor**（SQL 编辑器）
- 点击进入

### 2. 新建查询
- 点击 **New query** 按钮
- 会打开一个空白的 SQL 编辑器

### 3. 粘贴建表 SQL
复制以下完整代码到编辑器：

```sql
-- 创建内容表
CREATE TABLE contents (
  id BIGSERIAL PRIMARY KEY,
  type VARCHAR(50) NOT NULL,
  title TEXT NOT NULL,
  description TEXT,
  image_url TEXT,
  date VARCHAR(50),
  created_at TIMESTAMP DEFAULT NOW()
);

-- 创建索引，提升查询速度
CREATE INDEX idx_contents_type ON contents(type);
CREATE INDEX idx_contents_created_at ON contents(created_at DESC);

-- 开启行级安全（RLS）
ALTER TABLE contents ENABLE ROW LEVEL SECURITY;

-- 创建策略：允许所有人读取
CREATE POLICY "允许公开读取" ON contents
FOR SELECT
USING (true);

-- 创建策略：允许所有人插入（测试用，生产环境应该限制）
CREATE POLICY "允许插入" ON contents
FOR INSERT
WITH CHECK (true);

-- 创建策略：允许所有人更新
CREATE POLICY "允许更新" ON contents
FOR UPDATE
USING (true);

-- 创建策略：允许所有人删除
CREATE POLICY "允许删除" ON contents
FOR DELETE
USING (true);

-- 插入测试数据
INSERT INTO contents (type, title, description, image_url, date) VALUES
('article', '欢迎使用内容管理系统', '这是你的第一篇文章，可以在管理后台删除它', '📰', '2026-12-02'),
('video', '系统配置成功', '恭喜！你已经成功配置了云端数据库', '🎬', '2026-12-02');
```

### 4. 运行 SQL
- 点击右下角的 **Run** 按钮（或按 Ctrl+Enter）
- 等待执行完成
- 看到 **Success. No rows returned** 表示成功

### 5. 验证表是否创建
- 点击左侧菜单 **Table Editor**（表编辑器）
- 应该能看到 **contents** 表
- 点击查看，会看到刚才插入的 2 条测试数据

---

## 第四步：获取 API 密钥

### 1. 进入设置页面
- 点击左侧菜单最下方的 **Settings**（设置）
- 点击 **API** 选项

### 2. 找到 Project URL
在页面上方找到：
```
Project URL
https://xxxxxxxxxxxxx.supabase.co
```
**📋 复制这个 URL，待会要用**

### 3. 找到 API Key
往下滚动，找到 **Project API keys** 部分

有两个密钥：
- **anon public** ✅（用这个！）
- service_role（不要用，权限太高）

**📋 复制 anon public 的密钥**（很长的一串，以 eyJ 开头）

例如：
```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6InR4...
```

---

## 第五步：配置管理后台

### 1. 打开管理后台
- 用浏览器打开文件管理器
- 找到 `/sdcard/Download/DSH-Go/admin.html`
- 点击用浏览器打开

### 2. 登录系统
```
用户名: admin
密码: 123456
```

### 3. 进入数据库配置
- 点击顶部的 **数据库配置** 标签
- 看到配置表单

### 4. 填写配置
1. **Supabase URL**：粘贴刚才复制的 Project URL
   ```
   https://xxxxxxxxxxxxx.supabase.co
   ```

2. **Supabase API Key**：粘贴刚才复制的 anon public 密钥
   ```
   eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
   ```

### 5. 保存并测试
1. 点击 **保存并连接** 按钮
2. 点击 **测试连接** 按钮
3. 如果显示 **"数据库连接成功！"**，恭喜配置完成！✅

---

## 第六步：测试上传内容

### 1. 进入上传页面
- 点击顶部的 **上传内容** 标签

### 2. 创建测试内容
```
内容类型: 文章
标题: 我的第一篇文章
描述: 这是通过管理后台上传的第一篇内容
图片URL: 留空（会显示默认图标）
```

### 3. 点击发布
- 点击 **发布内容** 按钮
- 看到 **"内容已发布并同步到云端！"** 提示
- 右上角显示 **"已同步"** 状态

### 4. 查看管理列表
- 点击 **管理内容** 标签
- 应该能看到刚才上传的内容
- 以及之前的 2 条测试数据

---

## 第七步：在主站查看

### 1. 打开主站
- 找到 `/sdcard/Download/DSH-Go/index.html`
- 用浏览器打开

### 2. 查看内容
- 页面会自动从云端加载内容
- 应该能看到所有上传的内容
- 包括刚才测试的 3 条数据

### 3. 测试功能
- 点击 **视频** 标签筛选视频
- 点击 **文章** 标签筛选文章
- 点击 **换一批** 刷新内容
- 在搜索框搜索内容

---

## 🎉 配置完成！

现在你的系统已经完全配置好了！

### ✅ 可以做的事情：

1. **在管理后台上传内容**
   - 任何时候打开 admin.html
   - 上传新文章或视频
   - 自动同步到云端

2. **在主站查看内容**
   - 打开 index.html
   - 自动加载云端最新内容
   - 实时更新

3. **多设备同步**
   - 在手机上传内容
   - 在电脑上查看
   - 数据自动同步

---

## 🔧 验证配置是否正确

### 检查清单：

✅ Supabase 项目创建成功  
✅ contents 表存在且有测试数据  
✅ 管理后台测试连接成功  
✅ 管理后台能看到统计数字（3条内容）  
✅ 主站能自动加载内容  

如果以上都打钩，说明配置完全正确！

---

## 📸 重要信息备份

请保存以下信息（写在纸上或备忘录）：

```
Supabase 项目名称: content-manager
Supabase URL: https://_______.supabase.co
Supabase API Key: eyJ_______...
数据库密码: ________
管理后台账号: admin
管理后台密码: 123456
```

---

## ❓ 常见问题

### Q1: 测试连接失败怎么办？
**A:** 检查：
1. URL 和 API Key 是否完整复制（不要有空格）
2. 网络是否正常
3. Supabase 项目是否处于活跃状态

### Q2: 主站不显示内容？
**A:** 检查：
1. 打开浏览器控制台（F12）看错误
2. 确认管理后台已经配置并保存
3. 刷新页面（Ctrl+F5）

### Q3: 上传失败？
**A:** 检查：
1. 标题是否填写
2. RLS 策略是否正确创建
3. API Key 是否是 anon public（不是 service_role）

### Q4: 忘记数据库密码？
**A:** 
- 数据库密码只在直接连接数据库时用
- API 访问不需要密码
- 如果需要，可以在 Settings → Database 重置

---

## 🆘 需要帮助？

如果遇到问题：

1. 打开浏览器按 F12 查看控制台错误
2. 检查 Supabase 项目是否正常运行
3. 参考 Supabase 文档：https://supabase.com/docs

---

**配置成功后，尽情使用你的云端内容管理系统吧！🚀**
