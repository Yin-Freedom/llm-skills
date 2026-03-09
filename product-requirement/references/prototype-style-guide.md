# 高保真原型设计风格指南

本文档定义HTML原型设计的风格规范，确保生成高质量、美观、可交互的原型。

## 设计原则

### 1. 避免通用AI风格

**避免使用：**
- 默认字体：Arial, Inter, Roboto, 系统字体
- 典型AI配色：紫色渐变白底、蓝白配色
- 千篇一律的卡片式布局
- 过于对称和规整的设计

**推荐使用：**
- 独特的字体组合
- 有个性的配色方案
- 不对称布局
- 有记忆点的设计元素

### 2. 高保真标准

原型应接近最终产品效果：
- 真实的数据展示（使用模拟数据）
- 完整的交互状态
- 合理的间距和排版
- 专业的视觉层次

### 3. 可交互性

包含基本交互：
- 表单输入和验证
- 按钮点击反馈
- 弹窗/抽屉
- 导航切换
- 列表筛选/排序

---

## 技术栈

### 必需
- **HTML5** - 语义化结构
- **Tailwind CSS** - 通过CDN引入
- **原生JavaScript** - 交互逻辑

### CDN引入

```html
<!-- Tailwind CSS -->
<script src="https://cdn.tailwindcss.com"></script>

<!-- 可选：图标库 -->
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

<!-- 可选：动画库 -->
<link href="https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css" rel="stylesheet">
```

---

## 配色方案

### 配色原则
- 主色调 + 辅助色 + 中性色
- 主色调用于品牌和关键操作
- 避免使用超过5种颜色

### 推荐配色组合

#### 专业商务风
```css
--primary: #1a365d;      /* 深蓝 */
--secondary: #2d3748;    /* 深灰 */
--accent: #ed8936;       /* 橙色强调 */
--background: #f7fafc;   /* 浅灰背景 */
--text: #2d3748;         /* 主文字 */
```

#### 现代科技风
```css
--primary: #0f172a;      /* 暗黑 */
--secondary: #1e293b;    /* 次暗 */
--accent: #22d3ee;       /* 青色强调 */
--background: #0f172a;   /* 深色背景 */
--text: #f8fafc;         /* 亮色文字 */
```

#### 清新活力风
```css
--primary: #059669;      /* 翠绿 */
--secondary: #0d9488;    /* 青绿 */
--accent: #f59e0b;       /* 琥珀强调 */
--background: #ecfdf5;   /* 浅绿背景 */
--text: #1f2937;         /* 深灰文字 */
```

#### 优雅简约风
```css
--primary: #18181b;      /* 纯黑 */
--secondary: #71717a;    /* 中灰 */
--accent: #f97316;       /* 活力橙 */
--background: #fafafa;   /* 浅白背景 */
--text: #18181b;         /* 黑色文字 */
```

---

## 字体选择

### 推荐字体组合

#### 1. 现代简约
```html
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
```
- 标题：Inter 600/700
- 正文：Inter 400/500
- 代码：JetBrains Mono

#### 2. 专业商务
```html
<link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700&family=Source+Serif+4:wght@400;600&display=swap" rel="stylesheet">
```
- 标题：Plus Jakarta Sans 700
- 正文：Plus Jakarta Sans 400/500
- 引用：Source Serif 4

#### 3. 科技感
```html
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=Space+Mono:wght@400;700&display=swap" rel="stylesheet">
```
- 标题：Space Grotesk 700
- 正文：Space Grotesk 400/500
- 数据：Space Mono

#### 4. 优雅文艺
```html
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;500;600;700&family=Source+Sans+3:wght@400;500;600&display=swap" rel="stylesheet">
```
- 标题：Playfair Display 600/700
- 正文：Source Sans 3 400/500

---

## 布局模式

### 1. 管理后台布局

```html
<div class="min-h-screen bg-gray-50">
  <!-- 顶部导航 -->
  <header class="bg-white border-b border-gray-200">
    <div class="flex items-center justify-between px-6 py-4">
      <div class="flex items-center gap-4">
        <h1 class="text-xl font-semibold">Logo</h1>
      </div>
      <div class="flex items-center gap-4">
        <!-- 用户信息 -->
      </div>
    </div>
  </header>

  <div class="flex">
    <!-- 侧边栏 -->
    <aside class="w-64 min-h-[calc(100vh-64px)] bg-white border-r border-gray-200">
      <nav class="p-4">
        <!-- 导航菜单 -->
      </nav>
    </aside>

    <!-- 主内容区 -->
    <main class="flex-1 p-6">
      <!-- 内容 -->
    </main>
  </div>
</div>
```

### 2. 移动端优先布局

```html
<div class="min-h-screen bg-white">
  <!-- 移动端导航 -->
  <nav class="fixed bottom-0 left-0 right-0 bg-white border-t">
    <div class="flex justify-around py-2">
      <!-- 底部导航项 -->
    </div>
  </nav>

  <!-- 内容区 -->
  <main class="pb-16">
    <!-- 内容 -->
  </main>
</div>
```

### 3. 落地页布局

```html
<div class="min-h-screen">
  <!-- Hero区域 -->
  <section class="relative h-[80vh] flex items-center">
    <div class="container mx-auto px-6">
      <h1 class="text-5xl font-bold leading-tight">主标题</h1>
      <p class="mt-4 text-xl text-gray-600">副标题描述</p>
      <button class="mt-8 px-8 py-3 bg-primary text-white rounded-lg">
        行动按钮
      </button>
    </div>
  </section>

  <!-- 功能展示 -->
  <section class="py-20">
    <!-- 功能卡片 -->
  </section>
</div>
```

---

## 组件规范

### 按钮

```html
<!-- 主要按钮 -->
<button class="px-6 py-2.5 bg-primary text-white font-medium rounded-lg hover:bg-primary/90 transition-colors">
  主要操作
</button>

<!-- 次要按钮 -->
<button class="px-6 py-2.5 bg-white text-gray-700 font-medium rounded-lg border border-gray-300 hover:bg-gray-50 transition-colors">
  次要操作
</button>

<!-- 危险按钮 -->
<button class="px-6 py-2.5 bg-red-500 text-white font-medium rounded-lg hover:bg-red-600 transition-colors">
  删除
</button>
```

### 表单输入

```html
<div class="space-y-1">
  <label class="block text-sm font-medium text-gray-700">标签名称</label>
  <input type="text"
         class="w-full px-4 py-2.5 border border-gray-300 rounded-lg focus:ring-2 focus:ring-primary/20 focus:border-primary outline-none transition-all"
         placeholder="请输入...">
  <p class="text-sm text-gray-500">帮助文本</p>
</div>
```

### 表格

```html
<div class="overflow-x-auto rounded-lg border border-gray-200">
  <table class="w-full">
    <thead class="bg-gray-50 border-b border-gray-200">
      <tr>
        <th class="px-4 py-3 text-left text-sm font-semibold text-gray-600">列标题</th>
      </tr>
    </thead>
    <tbody class="divide-y divide-gray-100">
      <tr class="hover:bg-gray-50 transition-colors">
        <td class="px-4 py-3 text-sm text-gray-900">数据</td>
      </tr>
    </tbody>
  </table>
</div>
```

### 卡片

```html
<div class="bg-white rounded-xl border border-gray-200 p-6 shadow-sm hover:shadow-md transition-shadow">
  <h3 class="text-lg font-semibold text-gray-900">卡片标题</h3>
  <p class="mt-2 text-gray-600">卡片内容描述</p>
</div>
```

### 弹窗

```html
<!-- 遮罩层 -->
<div id="modal-overlay" class="fixed inset-0 bg-black/50 z-40 hidden" onclick="closeModal()"></div>

<!-- 弹窗内容 -->
<div id="modal" class="fixed top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 bg-white rounded-xl shadow-xl z-50 w-full max-w-md p-6 hidden">
  <h3 class="text-lg font-semibold">弹窗标题</h3>
  <div class="mt-4">
    <!-- 弹窗内容 -->
  </div>
  <div class="mt-6 flex justify-end gap-3">
    <button class="px-4 py-2 text-gray-600 hover:bg-gray-100 rounded-lg" onclick="closeModal()">取消</button>
    <button class="px-4 py-2 bg-primary text-white rounded-lg hover:bg-primary/90">确认</button>
  </div>
</div>

<script>
function openModal() {
  document.getElementById('modal-overlay').classList.remove('hidden');
  document.getElementById('modal').classList.remove('hidden');
}

function closeModal() {
  document.getElementById('modal-overlay').classList.add('hidden');
  document.getElementById('modal').classList.add('hidden');
}
</script>
```

---

## 交互动效

### 过渡动画

```css
/* 基础过渡 */
.transition-all {
  transition: all 0.2s ease-in-out;
}

/* 悬停效果 */
.hover\:scale-105:hover {
  transform: scale(1.05);
}

/* 渐入动画 */
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
.animate-fadeIn {
  animation: fadeIn 0.3s ease-out forwards;
}
```

### 状态反馈

```html
<!-- 加载状态 -->
<button class="relative" disabled>
  <span class="opacity-0">提交</span>
  <svg class="absolute inset-0 m-auto w-5 h-5 animate-spin" viewBox="0 0 24 24">
    <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4" fill="none"/>
    <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4z"/>
  </svg>
</button>

<!-- 成功提示 -->
<div class="fixed top-4 right-4 bg-green-500 text-white px-4 py-3 rounded-lg shadow-lg animate-slideIn">
  操作成功
</div>
```

---

## 响应式设计

### 断点定义

```html
<!-- 移动端优先 -->
<div class="p-4 md:p-6 lg:p-8">
  <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
    <!-- 响应式网格 -->
  </div>
</div>

<!-- 隐藏/显示 -->
<div class="hidden md:block">桌面端显示</div>
<div class="md:hidden">移动端显示</div>
```

---

## 页面模板示例

### 登录页面

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>登录</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Plus Jakarta Sans', 'sans-serif'],
          },
          colors: {
            primary: '#1a365d',
          }
        }
      }
    }
  </script>
</head>
<body class="font-sans bg-gray-50 min-h-screen flex items-center justify-center">
  <div class="w-full max-w-md px-6">
    <div class="bg-white rounded-2xl shadow-sm border border-gray-100 p-8">
      <h1 class="text-2xl font-bold text-gray-900">欢迎回来</h1>
      <p class="mt-2 text-gray-500">请登录您的账户</p>

      <form class="mt-8 space-y-5">
        <div>
          <label class="block text-sm font-medium text-gray-700">邮箱</label>
          <input type="email" class="mt-1 w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-primary/20 focus:border-primary outline-none transition-all" placeholder="your@email.com">
        </div>

        <div>
          <label class="block text-sm font-medium text-gray-700">密码</label>
          <input type="password" class="mt-1 w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-primary/20 focus:border-primary outline-none transition-all" placeholder="••••••••">
        </div>

        <button type="submit" class="w-full py-3 bg-primary text-white font-medium rounded-lg hover:bg-primary/90 transition-colors">
          登录
        </button>
      </form>
    </div>
  </div>
</body>
</html>
```

---

## 最佳实践清单

- [ ] 使用独特的字体组合，避免默认字体
- [ ] 选择有个性的配色方案
- [ ] 包含真实的模拟数据
- [ ] 实现完整的交互状态
- [ ] 添加悬停和点击反馈
- [ ] 确保响应式适配
- [ ] 使用语义化HTML标签
- [ ] 保持一致的间距系统
- [ ] 添加适当的过渡动画
- [ ] 处理边界情况和错误状态