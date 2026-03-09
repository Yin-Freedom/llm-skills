# Word文档处理脚本

本文档提供Word(.docx)文件的读取和解析脚本，用于提取文本、表格和图片信息。

## 使用场景

当用户提供Word格式的需求文档或插件规则文件时，使用此脚本读取内容。

## Python脚本

### 完整读取脚本

```python
#!/usr/bin/env python
# -*- coding: utf-8 -*-
"""
Word文档读取脚本
用于提取.docx文件中的文本、表格和图片信息
"""

import zipfile
import xml.etree.ElementTree as ET
import base64
import io
import sys
import json

def read_docx(docx_path):
    """读取Word文档，返回文本、表格和图片信息"""

    result = {
        'text': '',
        'tables': [],
        'images': [],
        'structure': {
            'paragraphs': 0,
            'tables_count': 0,
            'images_count': 0
        }
    }

    # Word文档是zip格式
    with zipfile.ZipFile(docx_path, 'r') as z:
        # 解析document.xml
        with z.open('word/document.xml') as f:
            tree = ET.parse(f)
            root = tree.getroot()

            # 定义命名空间
            ns = {'w': 'http://schemas.openxmlformats.org/wordprocessingml/2006/main'}

            # 提取文本
            texts = []
            for elem in root.iter():
                if elem.tag.endswith('}t'):
                    if elem.text:
                        texts.append(elem.text)
            result['text'] = ''.join(texts)
            result['structure']['paragraphs'] = len(texts)

            # 提取表格
            tables = root.findall('.//{http://schemas.openxmlformats.org/wordprocessingml/2006/main}tbl')
            for table in tables:
                table_data = []
                rows = table.findall('.//{http://schemas.openxmlformats.org/wordprocessingml/2006/main}tr')
                for row in rows:
                    row_data = []
                    cells = row.findall('.//{http://schemas.openxmlformats.org/wordprocessingml/2006/main}tc')
                    for cell in cells:
                        cell_texts = []
                        for t in cell.findall('.//{http://schemas.openxmlformats.org/wordprocessingml/2006/main}t'):
                            if t.text:
                                cell_texts.append(t.text)
                        row_data.append(''.join(cell_texts))
                    table_data.append(row_data)
                result['tables'].append(table_data)

            result['structure']['tables_count'] = len(tables)

        # 提取图片列表
        for name in z.namelist():
            if 'media' in name:
                result['images'].append(name)
        result['structure']['images_count'] = len(result['images'])

    return result


def extract_images(docx_path, output_dir):
    """提取Word文档中的所有图片"""

    import os
    os.makedirs(output_dir, exist_ok=True)

    extracted = []
    with zipfile.ZipFile(docx_path, 'r') as z:
        for name in z.namelist():
            if 'media' in name:
                # 提取图片
                image_data = z.read(name)
                image_name = os.path.basename(name)
                output_path = os.path.join(output_dir, image_name)

                with open(output_path, 'wb') as f:
                    f.write(image_data)

                extracted.append(output_path)

    return extracted


def print_summary(result):
    """打印文档摘要"""
    print("=== 文档结构 ===")
    print(f"段落数: {result['structure']['paragraphs']}")
    print(f"表格数: {result['structure']['tables_count']}")
    print(f"图片数: {result['structure']['images_count']}")

    print("\n=== 文档文本 (前2000字符) ===")
    print(result['text'][:2000])

    print("\n=== 表格列表 ===")
    for i, table in enumerate(result['tables'][:5]):  # 显示前5个表格
        print(f"\n表格 {i+1}:")
        for row in table[:3]:  # 显示前3行
            print(f"  {row}")


if __name__ == '__main__':
    if len(sys.argv) < 2:
        print("用法: python read_docx.py <docx文件路径>")
        sys.exit(1)

    docx_path = sys.argv[1]
    result = read_docx(docx_path)
    print_summary(result)
```

### 快速读取命令

在Claude Code中，可直接使用以下命令读取Word文档：

**读取文本内容：**
```bash
python -X utf8 << 'EOF'
import zipfile
import xml.etree.ElementTree as ET

doc_path = r'<文档路径>'
with zipfile.ZipFile(doc_path, 'r') as z:
    with z.open('word/document.xml') as f:
        tree = ET.parse(f)
        texts = [elem.text for elem in tree.iter() if elem.tag.endswith('}t') and elem.text]
        print(''.join(texts))
EOF
```

**读取表格：**
```bash
python -X utf8 << 'EOF'
import zipfile
import xml.etree.ElementTree as ET

doc_path = r'<文档路径>'
with zipfile.ZipFile(doc_path, 'r') as z:
    with z.open('word/document.xml') as f:
        tree = ET.parse(f)
        root = tree.getroot()

        tables = root.findall('.//{http://schemas.openxmlformats.org/wordprocessingml/2006/main}tbl')
        for i, table in enumerate(tables[:5]):
            print(f'\n=== 表格 {i+1} ===')
            rows = table.findall('.//{http://schemas.openxmlformats.org/wordprocessingml/2006/main}tr')
            for row in rows[:5]:
                cells = []
                for tc in row.findall('.//{http://schemas.openxmlformats.org/wordprocessingml/2006/main}tc'):
                    text = ''.join(t.text for t in tc.findall('.//{http://schemas.openxmlformats.org/wordprocessingml/2006/main}t') if t.text)
                    cells.append(text)
                print(cells)
EOF
```

**提取图片：**
```bash
python -X utf8 << 'EOF'
import zipfile
import os

doc_path = r'<文档路径>'
output_dir = r'<输出目录>'

os.makedirs(output_dir, exist_ok=True)
with zipfile.ZipFile(doc_path, 'r') as z:
    for name in z.namelist():
        if 'media' in name:
            data = z.read(name)
            filename = os.path.basename(name)
            with open(os.path.join(output_dir, filename), 'wb') as f:
                f.write(data)
            print(f'已提取: {filename}')
EOF
```

## 表格类型识别

Word文档中的表格通常有以下类型：

| 表格类型 | 特征 | 用途 |
|----------|------|------|
| 文档信息表 | 2列，含"作者"、"日期"等 | 文档元数据 |
| 字段定义表 | 含"字段名"、"类型"、"说明"等列 | 数据字典 |
| 功能模块表 | 含"序号"、"功能模块"、"说明"等列 | 功能清单 |
| 输入输出表 | 含"输入/输出"、"数据类型"、"必填"等列 | 接口定义 |
| 流程表 | 含"步骤"、"操作"、"结果"等列 | 业务流程 |

## 图片类型识别

Word文档中的图片通常有：

| 图片类型 | 文件特征 | 用途 |
|----------|----------|------|
| UI截图 | 通常较大，PNG/JPG格式 | 原型参考 |
| 流程图 | 中等大小，可能有箭头元素 | 业务流程 |
| 架构图 | 结构图，含模块框图 | 系统架构 |
| Logo/图标 | 较小文件 | 装饰性元素 |

## 处理建议

1. **大型文档**：分批读取，先获取结构概览，再按需读取详细内容
2. **表格密集文档**：优先解析表格，提取数据字典和字段定义
3. **图片较多文档**：提取图片到临时目录，使用视觉模型分析
4. **编码问题**：使用 `python -X utf8` 确保中文正确显示

## 与skill集成

当用户提供Word文件时：

1. 首先使用上述脚本读取文档结构
2. 提取关键信息（模块、实体、字段等）
3. 向用户确认理解是否正确
4. 进入相应阶段进行处理