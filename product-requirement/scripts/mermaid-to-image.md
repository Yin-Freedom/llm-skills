# Mermaid ER图转图片指南

本文档介绍如何将Mermaid语法的ER图转换为图片格式。

## 方法一：在线渲染工具

### Mermaid Live Editor（推荐）

**网址：** https://mermaid.live/

**步骤：**
1. 打开Mermaid Live Editor网站
2. 将Mermaid代码粘贴到左侧编辑区
3. 右侧自动渲染预览
4. 点击右上角"Download"按钮下载PNG/SVG图片

**优点：**
- 实时预览
- 支持PNG/SVG导出
- 可调整主题和样式
- 无需安装

### 其他在线工具

| 工具 | 网址 | 特点 |
|------|------|------|
| Mermaid Ink | https://mermaid.ink/ | 直接URL生成图片 |
| Kroki | https://kroki.io/ | 支持多种图表格式 |

## 方法二：Mermaid Ink（URL方式）

**格式：**
```
https://mermaid.ink/img/{base64编码的mermaid代码}
```

**步骤：**
1. 将Mermaid代码进行Base64编码（使用pako压缩）
2. 拼接到URL中
3. 直接在浏览器打开或嵌入Markdown

**示例：**
```markdown
![ER图](https://mermaid.ink/img/pako:eNqNkstqwzAQRX9laB2F...)
```

**编码脚本：**
```javascript
// 在浏览器控制台执行
const mermaidCode = `erDiagram
    USER ||--o{ ORDER : places
    USER {
        bigint id PK
        string username
    }
    ORDER {
        bigint id PK
        decimal total
    }`;

const compressed = pako.deflate(mermaidCode, { level: 9, to: 'string' });
const base64 = btoa(compressed);
console.log(`https://mermaid.ink/img/pako:${base64}`);
```

## 方法三：VS Code插件

### Mermaid Plugin

**安装：**
1. VS Code扩展商店搜索"Mermaid"
2. 安装"Mermaid Markdown Syntax Highlighting"或"Markdown Preview Mermaid Support"

**使用：**
1. 创建.md文件
2. 写入Mermaid代码块
3. 预览窗口自动渲染
4. 右键预览图 → 保存图片

### Mermaid Editor

1. 安装"Mermaid Editor"插件
2. 创建.mmd文件
3. 编写Mermaid代码
4. 点击预览并导出

## 方法四：命令行工具

### mermaid-cli (mmdc)

**安装：**
```bash
npm install -g @mermaid-js/mermaid-cli
```

**使用：**
```bash
# 单文件转换
mmdc -i input.mmd -o output.png

# 指定主题
mmdc -i input.mmd -o output.png -t dark

# 指定背景色
mmdc -i input.mmd -o output.png -b transparent

# 指定宽高
mmdc -i input.mmd -o output.png -w 2048 -H 1024

# 批量转换
mmdc -i ./diagrams/ -o ./images/
```

**配置文件 (mermaid.config.json)：**
```json
{
  "theme": "default",
  "er": {
    "diagramPadding": 20,
    "layoutDirection": "TB",
    "minEntityWidth": 100,
    "minEntityHeight": 75
  }
}
```

## 方法五：Python工具

### mermaid-py

**安装：**
```bash
pip install mermaid-py
```

**使用：**
```python
from mermaid import Mermaid
from mermaid.graph import Graph

graph = Graph('ER-Diagram', """
erDiagram
    USER ||--o{ ORDER : places
    USER {
        bigint id PK
        string username
    }
""")

Mermaid(graph).to_svg('er-diagram.svg')
```

### playwright + mermaid.js

```python
from playwright.sync_api import sync_playwright

def render_mermaid(mermaid_code, output_path):
    html = f'''
    <!DOCTYPE html>
    <html>
    <head>
        <script src="https://cdn.jsdelivr.net/npm/mermaid/dist/mermaid.min.js"></script>
    </head>
    <body>
        <div class="mermaid">{mermaid_code}</div>
        <script>mermaid.initialize({{startOnLoad:true}});</script>
    </body>
    </html>
    '''

    with sync_playwright() as p:
        browser = p.chromium.launch()
        page = browser.new_page()
        page.set_content(html)
        page.wait_for_selector('.mermaid svg')
        page.screenshot(path=output_path, full_page=True)
        browser.close()

render_mermaid('erDiagram USER ||--o{ ORDER : places', 'er.png')
```

## 方法六：Markdown嵌入

### GitHub/GitLab

GitHub和GitLab原生支持Mermaid渲染：

```markdown
```mermaid
erDiagram
    USER ||--o{ ORDER : places
    USER {
        bigint id PK
        string username
    }
```
```

### Notion

1. 创建代码块
2. 选择"Mermaid"语言
3. 自动渲染

### Typora

1. 设置 → Markdown → 开启Mermaid支持
2. 代码块选择mermaid语言
3. 实时预览

## 样式定制

### 主题选项

| 主题 | 说明 |
|------|------|
| default | 默认主题（蓝色系） |
| dark | 暗黑主题 |
| forest | 森林主题（绿色系） |
| neutral | 中性主题（灰色系） |

### 自定义样式

在Mermaid代码中添加样式指令：

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#ff6b6b'}}}%%

erDiagram
    USER ||--o{ ORDER : places
```

### 实体样式

```mermaid
erDiagram
    USER ||--o{ ORDER : places

    %% 设置实体样式
    style USER fill:#f9f,stroke:#333,stroke-width:4px
    style ORDER fill:#bbf,stroke:#333,stroke-width:2px
```

## 输出格式对比

| 格式 | 优点 | 缺点 | 适用场景 |
|------|------|------|----------|
| PNG | 通用性强、文件小 | 放大失真 | 文档嵌入、PPT |
| SVG | 矢量无损、可编辑 | 部分工具不支持 | 打印、高清展示 |
| PDF | 高质量、适合打印 | 编辑困难 | 报告、论文 |

## 最佳实践

1. **推荐流程：**
   - 开发阶段：使用Mermaid Live Editor实时编辑
   - 文档阶段：嵌入Mermaid代码（支持渲染的平台）
   - 最终交付：导出PNG/SVG图片

2. **版本控制：**
   - 保留Mermaid源码文件(.mmd)
   - 将渲染图片放在单独目录
   - 使用脚本批量更新图片

3. **命名规范：**
   - 源文件：`er-diagram.mmd`
   - 图片：`er-diagram.png` / `er-diagram.svg`