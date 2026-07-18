# Typora Theme Simple

一款面向中文技术文档、学习笔记和日常写作的 Typora 浅色主题。整体以白色、钴蓝和紫罗兰为基础，并使用少量橙色、青绿色与珊瑚红作为功能性强调色。

当前版本：**v1.1.6**

## 主题特色

- 清晰的正文排版与 900px 最大阅读宽度
- 白、蓝、紫为主的简约浅色设计
- Aurora Code Deck 特色代码框
- 代码语言标签、行号区和 CodeMirror 语法高亮
- 完整支持 `[!NOTE]`、`[!TIP]`、`[!IMPORTANT]`、`[!WARNING]`、`[!CAUTION]`
- Front Matter 独立高亮卡片
- 优化任务列表复选框与文字对齐
- 支持表格、脚注、目录、数学公式和 Mermaid
- 适配 Source Mode、Focus Mode、窄窗口和打印导出
- 仅使用本地字体，不依赖网络资源

![image-20260718165638073](https://files.seeusercontent.com/2026/07/18/3Esh/image-20260718165638073.png)

## 安装方法

1. 下载仓库中的 `typora-theme-simple.css`，或从 GitHub Releases 下载对应版本。
2. 打开 Typora。
3. 进入 **文件 → 偏好设置 → 外观**。
4. 点击 **打开主题文件夹**。
5. 将 `typora-theme-simple.css` 复制到该主题文件夹根目录。
6. 重启 Typora。
7. 在 Typora 的 **主题** 菜单中选择 `Typora Theme Simple`。

主题不依赖图片、网络字体或其他资源文件，因此安装时只复制 CSS 即可。

## 本地预览

仓库提供两种预览文件：

- `preview.md`：建议直接使用 Typora 打开，用于检查编辑状态下的主题效果。
- `preview.html`：可使用浏览器打开，用于快速查看主要静态样式。
- `markdown-theme-test.md`：覆盖常见 Markdown、Typora 扩展、数学公式、Mermaid 和原生 HTML 的完整测试文档。
- `preview-full.html`：完整测试文档的浏览器预览版；其中包含用于测试的远程图片和一张故意失效的图片。

浏览器预览与 Typora 编辑器的 DOM 结构存在差异，因此最终效果请以 Typora 为准。

## Markdown Alert

主题支持 Typora/GFM 风格提示框：

```markdown
> [!NOTE]
> 普通说明信息。

> [!TIP]
> 操作技巧或建议。

> [!IMPORTANT]
> 需要重点关注的信息。

> [!WARNING]
> 需要注意的警告。

> [!CAUTION]
> 可能带来风险的操作。
```

对应颜色：

| 类型 | 强调色 |
| --- | --- |
| NOTE | 蓝色 |
| TIP | 青绿色 |
| IMPORTANT | 紫色 |
| WARNING | 暖橙色 |
| CAUTION | 珊瑚红 |

## 字体配置

字体变量位于 `typora-theme-simple.css` 顶部的 `:root` 中：

```css
--simple-font-body: "Source Han Sans SC", "思源黑体 CN", "Microsoft YaHei UI", sans-serif;
--simple-font-display: "Avenir Next", "Segoe UI Variable Display", "Segoe UI", "PingFang SC", "Microsoft YaHei UI", sans-serif;
--simple-font-mono: "Cascadia Code", "JetBrains Mono", "Fira Code", Consolas, monospace;
```

- `--simple-font-body`：正文和大部分界面文字
- `--simple-font-display`：H1–H6 标题
- `--simple-font-mono`：行内代码、代码块、Front Matter 和源码模式

字体会从左到右依次尝试。未安装首选字体时，会自动使用后面的备用字体。

## 配色配置

主要颜色同样集中在 CSS 顶部：

```css
--simple-blue: #356dff;
--simple-violet: #7758e8;
--simple-text: #34415f;
--simple-canvas: #f5f7fd;
--simple-paper: #fff;
```

修改变量后，建议重新启动 Typora 或切换一次主题，以确保样式完全刷新。

## 文件结构

```text
typora-theme-simple/
├─ typora-theme-simple.css  # 可直接安装的主题文件
├─ preview.md               # Typora 预览文档
├─ preview.html             # 精简浏览器预览
├─ markdown-theme-test.md   # 完整 Markdown 样式测试
├─ preview-full.html        # 完整浏览器预览
├─ README.md                # 项目说明
├─ CHANGELOG.md             # 版本记录
├─ LICENSE                  # MIT License
└─ .gitignore
```

## 兼容性

建议使用较新的 Typora 版本。不同 Typora 版本在 Markdown Alert、CodeMirror、Mermaid 和高级代码块方面可能存在细微差异。

## 参与贡献

欢迎提交 Issue 或 Pull Request，包括：

- Typora 新版本兼容性问题
- 不同操作系统下的字体与排版问题
- Markdown 元素样式缺失
- 配色、可读性和打印效果改进

提交样式问题时，建议附上 Typora 版本、操作系统版本、示例 Markdown 和截图。

## License

本项目使用 [MIT License](LICENSE) 开源。
