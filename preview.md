---
title: Typora Theme Simple
description: 白 · 蓝 · 紫的简约技术写作主题
---

# Typora Theme Simple

> 一款为中文技术文档与日常笔记设计的浅色主题。白色保持呼吸感，钴蓝建立秩序，紫罗兰负责强调。

## 清晰，是设计的第一原则

正文采用适合长时间阅读的行高与 900px 最大宽度。这里包含 **粗体内容**、*斜体内容*、~~删除内容~~、`inline code`、[链接](https://typora.io/) 和 <kbd>Ctrl</kbd> + <kbd>P</kbd>。

- [x] 清楚的标题层级
- [x] 克制的白蓝紫配色
- [x] 有辨识度的代码框
- [ ] 在你的 Typora 中完成最终检查

### Aurora Code Deck

代码区不是一块沉重的深色矩形，而是一张轻盈的“代码卡片”。渐变顶轨和语言标签建立识别，低饱和底色减少长时间阅读的视觉压力。

```javascript
const theme = {
  name: 'Typora Theme Simple',
  palette: ['#356dff', '#7758e8'],
  codeDeck: true,
};

function preview(document) {
  return document.render(theme);
}
```

```python
from dataclasses import dataclass

@dataclass
class Theme:
    name: str
    primary: str = "#356dff"
    accent: str = "#7758e8"

print(Theme("Simple"))
```

## 信息保持有序

| 元素 | 设计方式 | 状态 |
| :--- | :--- | :---: |
| 标题 | 蓝紫层级标记与充足留白 | 完成 |
| 引用 | 浅色渐变背景与蓝色边轨 | 完成 |
| 表格 | 轻边框、渐变表头、悬停反馈 | 完成 |
| 代码 | Aurora Code Deck | 完成 |

> **设计提示：** 简约不等于没有细节，而是让每一个细节都承担明确的作用。

### 列表与脚注

1. 使用系统字体，离线可用。
2. 适配 Typora 编辑态、源码模式和打印导出。
3. 响应式布局可在窄窗口中保持可读性。[^note]

[^note]: 这是脚注样式示例，使用浅紫色编号胶囊。

---

<p style="text-align:center"><small>Write clearly · Think deeply · Keep it simple</small></p>
