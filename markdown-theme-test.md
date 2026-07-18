---
title: Markdown 主题完整样式测试
author: Theme Tester
date: 2026-07-18
tags:
  - Markdown
  - Typora
  - Theme
categories: [测试, 排版]
description: 用于检查 Markdown/Typora 主题中常见元素的显示效果。
---

# Markdown 主题完整样式测试

> 本文档是一份面向 **Typora / GitHub Flavored Markdown（GFM）** 的主题测试页，同时包含部分 Typora 扩展、数学公式、Mermaid 图表及原生 HTML。不同 Markdown 渲染器支持范围不同；未渲染的扩展语法也可以帮助你发现兼容性差异。

[TOC]

---

## 1. 标题 Heading

下面依次展示六级 ATX 标题。建议检查字号、字重、行高、上下间距、颜色以及锚点图标。

# 一级标题 H1

## 二级标题 H2

### 三级标题 H3

#### 四级标题 H4

##### 五级标题 H5

###### 六级标题 H6

一级标题（Setext 写法）
======================

二级标题（Setext 写法）
----------------------

---

## 2. 段落、换行与分隔线

这是一个普通段落。Markdown 会将连续文本组合为一个段落。主题需要为正文设置合适的字体、字号、行高、字间距、段落间距、前景色与背景色。为了观察较长文本的排版效果，这里补充一些内容：春江潮水连海平，海上明月共潮生。滟滟随波千万里，何处春江无月明。

这是第二个段落。段落之间由一个空行分隔。中文、English、数字 1234567890 和标点符号，。！？；：“”‘’（）【】《》可以混合显示。

这一行末尾有两个空格，用于产生硬换行。  
这是硬换行后的内容。

这一行使用 HTML 换行标签。<br>
这是 `<br>` 后的内容。

下面是三种水平分隔线：

---

***

___

---

## 3. 行内文本样式

### 3.1 强调、删除、高亮

- *斜体文本（星号）*
- _斜体文本（下划线）_
- **粗体文本（星号）**
- __粗体文本（下划线）__
- ***粗斜体文本***
- ___粗斜体文本___
- ~~删除线文本~~
- ==高亮文本（Typora 扩展）==
- **粗体中包含 *斜体* 与 ~~删除线~~**
- 普通文字、**粗体**、*斜体*、***粗斜体***、~~删除线~~、==高亮==混排。

### 3.2 行内代码、键盘按键与变量

行内代码：`const answer = 42;`、`npm run build`、`<section class="card">`。

包含反引号的行内代码：``使用 `code` 标记代码``。

键盘按键：<kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd>，以及 <kbd>⌘</kbd> + <kbd>K</kbd>。

变量示例：<var>x</var> + <var>y</var> = <var>z</var>。

### 3.3 上标、下标、下划线与注音

- 上标（Typora 扩展）：X^2^、10^n^
- 下标（Typora 扩展）：H~2~O、CO~2~
- HTML 上标：E = mc<sup>2</sup>
- HTML 下标：H<sub>2</sub>SO<sub>4</sub>
- HTML 下划线：<u>下划线文本</u>
- 插入文本：<ins>新增内容</ins>
- 小号文本：<small>这是一段 small 文本</small>
- 注音：<ruby>汉<rt>hàn</rt>字<rt>zì</rt></ruby>

### 3.4 转义字符与实体

转义后的 Markdown 符号：\*不是斜体\*、\# 不是标题、\[不是链接\]、\`不是代码\`、\\ 反斜杠。

HTML 实体：&copy; &reg; &trade; &nbsp; &lt;tag&gt; &amp; &quot;text&quot; &mdash; &hellip;

---

## 4. 引用 Blockquote

> 这是一级引用。可以检查左侧边框、背景色、内边距与文字颜色。
>
> 引用中可以有第二个段落，也可以包含 **粗体**、*斜体*、`行内代码` 和 [链接](https://typora.io/)。

> 一级引用
>
> > 二级嵌套引用
> >
> > > 三级嵌套引用

> ### 引用中的标题
>
> - 引用中的列表项一
> - 引用中的列表项二
>
> ```js
> console.log('引用中的代码块');
> ```

---

## 5. 列表 List

### 5.1 无序列表

- 使用减号的项目
- 第二个项目
  - 二级项目
    - 三级项目
      - 四级项目
- 最后一个项目

* 使用星号的项目
* 第二个项目

+ 使用加号的项目
+ 第二个项目

### 5.2 有序列表

1. 第一项
2. 第二项
3. 第三项
   1. 二级有序项
   2. 第二个二级项
      1. 三级有序项
4. 第四项

从指定数字开始：

5. 第五项
6. 第六项
7. 第七项

### 5.3 混合列表与多段内容

1. **安装依赖**

   在列表项中放置一个独立段落，用于检查缩进与段落间距。

   ```bash
   npm install
   ```

2. **运行项目**
   - 开发环境：`npm run dev`
   - 生产构建：`npm run build`
3. **完成检查**

### 5.4 任务列表

- [x] 已完成任务
- [x] 另一个已完成任务
- [ ] 未完成任务
- [ ] 包含子任务
  - [x] 已完成子任务
  - [ ] 未完成子任务
  - [ ] 禁用或只读状态需由应用决定

---

## 6. 链接 Link

- 行内链接：[Typora 官网](https://typora.io/)
- 带标题链接：[Markdown Guide](https://www.markdownguide.org/ "Markdown Guide")
- 自动 URL：<https://example.com/path?query=markdown&lang=zh>
- 自动邮箱：<test@example.com>
- GFM 自动识别链接：https://github.com/
- 页内锚点：[跳转到“表格”](#8-表格-table)
- 相对链接：[当前文档](./markdown-theme-test.md)
- 脚注链接示例见后文。[^link-note]

这是一个[引用式链接][typora-link]，这是另一个[简写引用链接][]。

[typora-link]: https://typora.io/ "Typora"
[简写引用链接]: https://commonmark.org/

---

## 7. 图片 Image

> 以下网络图片需要联网加载；`alt` 文本可用于观察图片加载失败时的样式。

普通 Markdown 图片：

![640 × 240 示例图片](https://placehold.co/640x240/2b6cb0/ffffff?text=Markdown+Theme+Preview "示例图片标题")

带链接的图片：

[![可点击的示例图片](https://placehold.co/320x160/805ad5/ffffff?text=Click+Me)](https://typora.io/)

引用式图片：

![引用式图片][sample-image]

[sample-image]: https://placehold.co/480x180/2f855a/ffffff?text=Reference+Image

加载失败图片（用于测试 alt 文本、边框和占位状态）：

![这张图片故意加载失败](./assets/not-found-image.png)

HTML 图片尺寸与说明文字：

<figure style="text-align:center;">
  <img src="https://placehold.co/420x180/c05621/ffffff?text=HTML+Image" alt="HTML 示例图片" width="420">
  <figcaption>图 1：使用 figure 与 figcaption 的图片说明</figcaption>
</figure>

---

## 8. 表格 Table

### 8.1 对齐方式

| 左对齐 | 居中对齐 | 右对齐 |
| :--- | :---: | ---: |
| 文本 | 文本 | 123.45 |
| **粗体** | *斜体* | `code` |
| [链接](https://example.com) | ~~删除~~ | ¥9,999.00 |
| 中文内容 | English | 42% |

### 8.2 内容较长的表格

| 功能 | 语法示例 | 用途说明 | 支持情况 |
| --- | --- | --- | --- |
| 标题 | `## Heading` | 构建文档层级结构，并可生成目录与锚点 | CommonMark |
| 任务列表 | `- [x] Done` | 表示待办、进行中或已完成事项 | GFM |
| 数学公式 | `$E=mc^2$` | 展示行内或块级数学内容 | Typora / LaTeX |
| 图表 | <code>```mermaid</code> | 使用文本描述流程图、时序图等 | Typora 扩展 |
| 脚注 | `[^1]` | 添加补充说明与参考资料 | 多数编辑器扩展 |

### 8.3 特殊字符

| 内容 | 显示结果 |
| --- | --- |
| 转义竖线 | A \| B |
| HTML 换行 | 第一行<br>第二行 |
| 行内样式 | **粗体**、*斜体*、`代码` |

---

## 9. 代码 Code

### 9.1 行内代码

使用 `git status` 查看状态，使用 `git add .` 暂存文件。CSS 变量示例：`--primary-color: #3b82f6;`。

### 9.2 缩进代码块

    这是使用四个空格缩进的代码块。
    function indentedCode() {
      return true;
    }

### 9.3 无语言代码块

```
纯文本代码块
第二行：!@#$%^&*()_+-=[]{}|;:',.<>/?
第三行包含很长的内容，用来测试代码块横向滚动而不是破坏页面宽度：ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789
```

### 9.4 JavaScript

```javascript
const theme = {
  name: 'My Markdown Theme',
  darkMode: true,
  colors: ['#3b82f6', '#8b5cf6', '#10b981'],
};

function greet(name = 'Markdown') {
  console.log(`Hello, ${name}!`);
  return { success: true, timestamp: Date.now() };
}

greet();
```

### 9.5 TypeScript

```typescript
interface ThemeOptions {
  name: string;
  darkMode?: boolean;
  fontSize: number;
}

const options: ThemeOptions = {
  name: 'Oceanic',
  darkMode: true,
  fontSize: 16,
};
```

### 9.6 HTML

```html
<article class="markdown-body">
  <h1>标题</h1>
  <p>一段包含 <strong>强调内容</strong> 的文字。</p>
  <button type="button" aria-label="测试按钮">Click me</button>
</article>
```

### 9.7 CSS

```css
:root {
  --primary-color: #2563eb;
  --text-color: #1f2937;
  --surface-color: #ffffff;
}

.markdown-body {
  color: var(--text-color);
  background: var(--surface-color);
  font: 16px/1.75 system-ui, sans-serif;
}

@media (prefers-color-scheme: dark) {
  :root { --text-color: #e5e7eb; --surface-color: #111827; }
}
```

### 9.8 JSON

```json
{
  "name": "markdown-theme-test",
  "version": "1.0.0",
  "enabled": true,
  "keywords": ["markdown", "typora", "theme"],
  "settings": null
}
```

### 9.9 Python

```python
from dataclasses import dataclass

@dataclass
class Theme:
    name: str
    foreground: str = "#1f2937"
    background: str = "#ffffff"

    def describe(self) -> str:
        return f"{self.name}: {self.foreground} on {self.background}"

print(Theme("Demo").describe())
```

### 9.10 Shell / PowerShell / SQL / Diff

```bash
#!/usr/bin/env bash
set -euo pipefail
echo "Build theme"
npm run build
```

```powershell
$ThemeName = 'Demo'
Get-ChildItem -Filter '*.css' | ForEach-Object {
    Write-Host "Found: $($_.Name)"
}
```

```sql
SELECT id, name, created_at
FROM themes
WHERE enabled = TRUE
ORDER BY created_at DESC
LIMIT 10;
```

```diff
- --primary-color: #2563eb;
+ --primary-color: #7c3aed;
  --text-color: #1f2937;
```

---

## 10. 数学公式 Math

> 需要在 Typora 设置中启用数学公式。请检查公式颜色、大小、背景、横向滚动和编号位置。

### 10.1 行内公式

质能方程 $E = mc^2$，勾股定理 $a^2+b^2=c^2$，欧拉恒等式 $e^{i\pi}+1=0$，行列式 $\det(A)$。

### 10.2 块级公式

$$
\frac{-b \pm \sqrt{b^2-4ac}}{2a}
$$

$$
\int_{-\infty}^{+\infty} e^{-x^2}\,dx = \sqrt{\pi}
$$

$$
\mathbf{A} =
\begin{bmatrix}
1 & 2 & 3 \\
4 & 5 & 6 \\
7 & 8 & 9
\end{bmatrix}
$$

$$
\begin{aligned}
f(x) &= (x+a)(x+b) \\
     &= x^2 + (a+b)x + ab
\end{aligned}
$$

$$
P(A \mid B) = \frac{P(B \mid A)P(A)}{P(B)}
$$

---

## 11. 脚注 Footnote

这是一条普通脚注。[^1]

同一个脚注可以被正文引用，用于补充解释、给出资料来源或添加旁注。[^long-note]

还可以使用命名脚注。[^named]

[^1]: 这是第一条脚注的内容。

[^long-note]: 这是一条较长的脚注。

    脚注可以包含多个段落。后续段落需要保持正确缩进。
    
    - 脚注中的列表项
    - 第二个列表项

[^named]: 命名脚注的标识不会直接影响最终显示的编号。

[^link-note]: 链接章节所使用的脚注，可以检查返回正文的反向链接样式。

---

## 12. 定义列表 Definition List（扩展语法）

Markdown
: 一种轻量级标记语言，强调易读、易写。

Typora
: 一款所见即所得的 Markdown 编辑器。
: 支持数学公式、流程图、脚注等扩展能力。

主题 Theme
: 控制文档的字体、颜色、间距、边框以及各类元素的视觉效果。

---

## 13. Emoji 与特殊符号

Emoji 短代码（取决于渲染器）：:smile: :heart: :rocket: :warning: :white_check_mark: :x:

原生 Emoji：😀 😎 🎉 🚀 ✅ ❌ ⚠️ 💡 📌 🧪 🎨 🌙 ☀️

常用符号：← → ↑ ↓ ↔ ⇒ ⇔ ✓ ✗ ★ ☆ ♥ ♠ ♣ ♦ ∞ ≈ ≠ ≤ ≥ ± × ÷ ℃ ㎡

---

## 14. Mermaid 图表

> 需要启用 Mermaid。较旧的 Mermaid 版本可能不支持本节中的某些图表类型。

### 14.1 流程图

```mermaid
flowchart LR
    A([开始]) --> B{主题是否加载?}
    B -- 是 --> C[检查排版]
    B -- 否 --> D[检查 CSS 文件名与路径]
    C --> E[调整颜色和间距]
    D --> C
    E --> F([完成])
```

### 14.2 时序图

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant T as Typora
    participant C as Theme CSS
    U->>T: 打开 Markdown 文档
    T->>C: 加载主题样式
    C-->>T: 返回排版规则
    T-->>U: 渲染预览
```

### 14.3 类图

```mermaid
classDiagram
    class Theme {
      +String name
      +Boolean darkMode
      +load()
      +preview()
    }
    class Typography {
      +String fontFamily
      +Number fontSize
    }
    Theme *-- Typography
```

### 14.4 状态图

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Preview: 打开预览
    Preview --> Editing: 发现问题
    Editing --> Preview: 保存 CSS
    Preview --> Published: 验证通过
    Published --> [*]
```

### 14.5 实体关系图

```mermaid
erDiagram
    THEME ||--o{ COMPONENT : contains
    THEME {
      string name
      boolean dark_mode
    }
    COMPONENT {
      string selector
      string style
    }
```

### 14.6 饼图

```mermaid
pie showData
    title 主题样式检查占比
    "排版" : 35
    "颜色" : 25
    "间距" : 20
    "组件" : 20
```

### 14.7 甘特图

```mermaid
gantt
    title Markdown 主题制作计划
    dateFormat YYYY-MM-DD
    section 设计
    确定色板     :done, a1, 2026-07-18, 1d
    设计排版     :active, a2, after a1, 2d
    section 开发
    编写 CSS     :a3, after a2, 3d
    验证与修复   :a4, after a3, 2d
```

---

## 15. 其他图表扩展

### 15.1 Flowchart.js（部分 Typora 版本支持）

```flow
st=>start: 开始
op=>operation: 编写主题
test=>condition: 验证通过？
e=>end: 完成
st->op->test
test(yes)->e
test(no)->op
```

### 15.2 Sequence（部分 Typora 版本支持）

```sequence
用户->Typora: 打开文档
Typora->主题: 加载 CSS
主题-->Typora: 返回样式
Typora-->用户: 展示结果
```

---

## 16. 原生 HTML 元素

> Markdown 中是否允许原生 HTML 取决于编辑器设置。以下内容用于检查主题对 HTML 元素的兼容性。

### 16.1 折叠区域

<details>
  <summary><strong>点击展开详细内容</strong></summary>

  这里是折叠区域中的内容。

  - 列表项
  - `行内代码`
  - **强调文本**
</details>

### 16.2 标记、状态与进度

<p>
  <mark>mark 高亮</mark>、
  <del>del 删除</del>、
  <ins>ins 插入</ins>、
  <s>s 不再准确</s>、
  <abbr title="HyperText Markup Language">HTML</abbr>
</p>

<label for="theme-progress">主题完成度：</label>
<progress id="theme-progress" max="100" value="72">72%</progress>

<p>仪表：<meter min="0" max="100" low="40" high="80" optimum="90" value="86">86</meter></p>

### 16.3 按钮、输入框与选择框（通常不可交互或受编辑器限制）

<p>
  <button type="button">普通按钮</button>
  <input type="text" value="文本输入框" aria-label="文本输入框">
  <select aria-label="主题模式">
    <option>浅色模式</option>
    <option>深色模式</option>
  </select>
</p>

### 16.4 对齐与颜色

<p style="text-align:left;">左对齐文本</p>
<p style="text-align:center;">居中对齐文本</p>
<p style="text-align:right;">右对齐文本</p>

<div style="display:flex; gap:12px; flex-wrap:wrap; margin:1em 0;">
  <span style="display:inline-block; padding:8px 14px; color:#fff; background:#2563eb; border-radius:6px;">Primary</span>
  <span style="display:inline-block; padding:8px 14px; color:#fff; background:#16a34a; border-radius:6px;">Success</span>
  <span style="display:inline-block; padding:8px 14px; color:#111827; background:#facc15; border-radius:6px;">Warning</span>
  <span style="display:inline-block; padding:8px 14px; color:#fff; background:#dc2626; border-radius:6px;">Danger</span>
</div>

### 16.5 自包含 SVG

<svg viewBox="0 0 640 180" role="img" aria-label="主题色板示例" style="width:100%; max-width:640px; border-radius:10px;">
  <rect width="640" height="180" rx="12" fill="#0f172a"/>
  <circle cx="90" cy="90" r="48" fill="#38bdf8"/>
  <circle cx="200" cy="90" r="48" fill="#818cf8"/>
  <circle cx="310" cy="90" r="48" fill="#c084fc"/>
  <circle cx="420" cy="90" r="48" fill="#f472b6"/>
  <circle cx="530" cy="90" r="48" fill="#fb7185"/>
  <text x="320" y="165" fill="#e2e8f0" text-anchor="middle" font-size="15">Inline SVG Color Palette</text>
</svg>

---

## 17. HTML 注释

下面有一条 HTML 注释，它在正常预览中不应显示，但在源码模式中可见。

<!-- 这是一条 HTML 注释：用于记录主题开发备注。 -->

上方注释结束。

---

## 18. 长文本与边界情况

### 18.1 超长英文单词和 URL

超长单词用于检查自动换行与溢出：Lopadotemachoselachogaleokranioleipsanodrimhypotrimmatosilphioparaomelitokatakechymenokichlepikossyphophattoperisteralektryonoptekephalliokigklopeleiolagoiosiraiobaphetraganopterygon。

超长 URL：<https://example.com/markdown/theme/preview/a/very/long/path/that/should/wrap/or/overflow/gracefully?parameter=abcdefghijklmnopqrstuvwxyz0123456789&another_parameter=theme-testing>

### 18.2 中英文与数字混排

Typography 不只是选择 font-family，还包括 font-size、font-weight、line-height、letter-spacing 和 paragraph spacing。版本号 v1.2.3，日期 2026-07-18，金额 ¥1,234.56，比例 99.9%。

### 18.3 标点挤压观察

“引号中的文本”，“连续逗号”，（圆括号），【方头括号】，《书名号》；省略号……破折号——连接号—短横线–连字符-。

### 18.4 连续样式组合

**粗体开头 *内部斜体* 回到粗体**，~~删除线内含 `code`~~，***[粗斜体链接](https://example.com)***，==高亮中有 **粗体**==。

### 18.5 空元素与短元素

短段落。

`x`

> 引

- 项

---

## 19. 可选扩展语法兼容性

> 下列语法常见于 Pandoc、Markdown Extra、Kramdown、Obsidian 或特定静态站点生成器，Typora 不一定渲染。保留这些样例可用于观察“未支持语法”的源码显示效果。

### 19.1 缩写 Abbreviation

*[HTML]: HyperText Markup Language
*[CSS]: Cascading Style Sheets

HTML 与 CSS 是网页主题的基础。

### 19.2 Pandoc 引用

主题与可读性的关系可参考示例文献 [@theme2026, pp. 10-12]。

### 19.3 属性列表 Attribute List

这段文本尝试附加属性。{#custom-id .custom-class}

### 19.4 提示框 / Admonition

> [!NOTE]
> 这是 Note 提示框语法，常见于 GitHub、Obsidian 和部分文档工具。

> [!TIP]
> 使用开发者工具检查元素，可以快速定位主题选择器。

> [!WARNING]
> 不同渲染器对扩展语法的支持并不一致。

> [!CAUTION]
> 修改主题前建议保留备份。

### 19.5 Wiki 链接与标签

Wiki 链接：[[另一个文档]]  嵌入：![[示例图片.png]]  标签：#MarkdownTheme

---

## 20. 打印与分页测试

下面的 HTML 元素可在导出 PDF 或打印时强制分页，具体行为取决于主题的打印样式。

<div style="page-break-after: always;"></div>

### 分页后的标题

如果导出或打印样式支持 `page-break-after`，这段内容应从新的一页开始。请检查页边距、页眉页脚、链接颜色、代码块分页、表格断行和图片缩放。

---

## 21. 综合排版示例

### 为何要制作 Markdown 主题？

一个优秀的 Markdown 主题不仅要“好看”，还应当在**长时间阅读**、*快速扫描*、代码审阅和打印导出时保持清晰。设计时可以重点关注以下方面：

1. **建立层级**：六级标题应当清晰可辨，但不应只依靠字号差异。
2. **控制行宽**：正文行宽通常在 60–90 个字符之间更利于阅读。
3. **保持节奏**：标题、段落、列表、引用和代码块之间需要一致的垂直间距。
4. **保证对比度**：正文、次要文字、链接和边框都应符合可访问性要求。
5. **覆盖边界情况**：长 URL、宽表格、嵌套列表和大公式不能破坏布局。

> **设计提示：** 不要只在一篇短文中测试主题。包含多种元素、长短内容和嵌套结构的测试文档更容易暴露问题。

下面给出一个简单的主题变量示例：

```css
:root {
  --bg: #ffffff;
  --fg: #1f2937;
  --muted: #64748b;
  --accent: #2563eb;
  --border: #e2e8f0;
  --code-bg: #f8fafc;
  --radius: 8px;
}
```

| 检查项目 | 状态 | 备注 |
| :--- | :---: | --- |
| 标题层级 | ✅ | 检查 H1–H6 |
| 正文可读性 | ✅ | 检查中英文混排 |
| 代码高亮 | ⬜ | 切换多个语言 |
| 深色模式 | ⬜ | 检查对比度 |
| 打印/PDF | ⬜ | 检查分页效果 |

---

## 22. 结束检查清单

- [ ] YAML Front Matter 显示正常
- [ ] 目录层级与跳转正常
- [ ] H1–H6 标题层级清晰
- [ ] 正文、粗体、斜体、删除线、高亮显示正常
- [ ] 链接、悬停、访问后状态清晰
- [ ] 图片、图注与加载失败状态合理
- [ ] 有序、无序、嵌套与任务列表对齐正确
- [ ] 引用块与嵌套引用层级清晰
- [ ] 表格在窄窗口下不会破坏布局
- [ ] 行内代码和多语言代码块显示正常
- [ ] 数学公式不会溢出页面
- [ ] 脚注与返回链接样式正常
- [ ] Mermaid 和其他图表显示正常
- [ ] 原生 HTML 元素与 SVG 显示合理
- [ ] 长单词、长 URL 和长代码可正确换行或滚动
- [ ] 浅色模式与深色模式均有足够对比度
- [ ] 打印或导出 PDF 的分页与颜色正常

---

<p style="text-align:center;"><strong>Markdown 主题测试完成</strong><br><small>End of document · 2026-07-18</small></p>

