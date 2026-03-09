# Excel文件处理脚本

本文档提供Excel(.xlsx/.xls)文件的读取和解析脚本，用于提取数据字典、字段定义等信息。

## 使用场景

- 读取数据字典表
- 解析字段定义表
- 提取接口清单
- 读取插件规则配置表

## Python脚本

### 基础读取

```python
#!/usr/bin/env python
# -*- coding: utf-8 -*-
"""
Excel文件读取脚本
"""

import sys
import json

try:
    import openpyxl
except ImportError:
    print("需要安装 openpyxl: pip install openpyxl")
    sys.exit(1)

def read_excel(excel_path, sheet_name=None):
    """读取Excel文件"""

    wb = openpyxl.load_workbook(excel_path, read_only=True, data_only=True)

    result = {
        'sheets': {},
        'sheet_names': wb.sheetnames
    }

    # 读取指定sheet或全部sheet
    sheets_to_read = [sheet_name] if sheet_name else wb.sheetnames

    for sheet in sheets_to_read:
        if sheet not in wb.sheetnames:
            continue

        ws = wb[sheet]
        data = []

        for row in ws.iter_rows(values_only=True):
            # 处理None值
            row_data = [str(cell) if cell is not None else '' for cell in row]
            data.append(row_data)

        result['sheets'][sheet] = data

    wb.close()
    return result


def get_headers(sheet_data):
    """获取表格表头"""
    if sheet_data and len(sheet_data) > 0:
        return sheet_data[0]
    return []


def to_dict_list(sheet_data):
    """将表格转换为字典列表（第一行作为key）"""
    if len(sheet_data) < 2:
        return []

    headers = sheet_data[0]
    result = []

    for row in sheet_data[1:]:
        if any(row):  # 跳过空行
            item = {}
            for i, header in enumerate(headers):
                if i < len(row):
                    item[header] = row[i]
            result.append(item)

    return result


if __name__ == '__main__':
    if len(sys.argv) < 2:
        print("用法: python read_excel.py <excel文件路径> [sheet名称]")
        sys.exit(1)

    excel_path = sys.argv[1]
    sheet_name = sys.argv[2] if len(sys.argv) > 2 else None

    result = read_excel(excel_path, sheet_name)

    print(f"=== Sheet列表 ===")
    print(result['sheet_names'])

    for sheet_name, data in result['sheets'].items():
        print(f"\n=== {sheet_name} ===")
        print(f"行数: {len(data)}")
        print(f"表头: {get_headers(data)}")

        # 显示前5行数据
        for row in data[:5]:
            print(row)
```

### 快速读取命令

**读取Excel结构：**
```bash
python -X utf8 << 'EOF'
import openpyxl

excel_path = r'<文件路径>'
wb = openpyxl.load_workbook(excel_path, read_only=True)

print('=== Sheet列表 ===')
for name in wb.sheetnames:
    ws = wb[name]
    print(f'{name}: {ws.max_row}行 x {ws.max_column}列')

wb.close()
EOF
```

**读取指定Sheet数据：**
```bash
python -X utf8 << 'EOF'
import openpyxl

excel_path = r'<文件路径>'
sheet_name = r'<Sheet名称>'

wb = openpyxl.load_workbook(excel_path, read_only=True, data_only=True)
ws = wb[sheet_name]

for i, row in enumerate(ws.iter_rows(values_only=True)):
    if i >= 20:  # 最多显示20行
        break
    row_data = [str(cell) if cell is not None else '' for cell in row]
    print(row_data)

wb.close()
EOF
```

**转换为JSON：**
```bash
python -X utf8 << 'EOF'
import openpyxl
import json

excel_path = r'<文件路径>'
sheet_name = r'<Sheet名称>'

wb = openpyxl.load_workbook(excel_path, read_only=True, data_only=True)
ws = wb[sheet_name]

# 获取表头
headers = [str(cell) if cell else '' for cell in next(ws.iter_rows(values_only=True))]

# 转换为字典列表
result = []
for row in ws.iter_rows(values_only=True):
    item = {}
    for i, header in enumerate(headers):
        if i < len(row) and header:
            item[header] = str(row[i]) if row[i] is not None else ''
    if any(item.values()):
        result.append(item)

print(json.dumps(result[:10], ensure_ascii=False, indent=2))
print(f"\n共 {len(result)} 条记录")

wb.close()
EOF
```

## 常见表格格式

### 数据字典格式

| 字段名 | 字段类型 | 长度 | 必填 | 说明 |
|--------|----------|------|------|------|
| id | bigint | 20 | 是 | 主键ID |
| name | varchar | 100 | 是 | 名称 |
| status | int | 1 | 是 | 状态 |

### 接口清单格式

| 接口名称 | 请求方式 | 路径 | 说明 |
|----------|----------|------|------|
| 用户列表 | GET | /api/v1/users | 获取用户列表 |
| 用户详情 | GET | /api/v1/users/{id} | 获取用户详情 |

### 插件规则格式

| 规则项 | 规则值 | 说明 |
|--------|--------|------|
| 命名规范 | xxx-plugin | 插件命名格式 |
| 粒度规则 | 单一职责 | 每个插件只负责一个功能 |

## 处理建议

1. **多Sheet文件**：先列出所有Sheet，根据名称判断用途
2. **大数据量**：使用 `read_only=True` 模式，避免内存溢出
3. **公式处理**：使用 `data_only=True` 获取计算结果
4. **空值处理**：检查单元格是否为None，避免报错

## 与skill集成

当用户提供Excel文件时：

1. 列出所有Sheet名称
2. 根据名称识别表格类型（数据字典、接口清单等）
3. 读取关键Sheet数据
4. 提取结构化信息用于后续分析