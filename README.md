# tsuneyo@localhost:~

A minimalist, terminal-style personal webpage decorated with ASCII characters.
One self-contained HTML file: no build step, no dependencies, no trackers.

一个极简终端风格个人网页，用 ASCII 字符装饰。
单自包含 HTML 文件：无需构建步骤、依赖项，无 trackers。

```
+-------------------+
|   T S U N E Y O   |
+-------------------+
```

## Features / 特性

- Single file (`tsuneyo@localhost_~.html`) with plain HTML, CSS and vanilla JavaScript
- Monospace layout
- Light and dark themes that follow the system setting, with a manual `[ theme ]` toggle
- Responsive
- Small animations: typed `whoami` prompt that cycles through commands, staggered section reveal, logo decode effect, filling skill bars, line-by-line project tree, faint ASCII rain and a live clock
- Respects `prefers-reduced-motion`: animations are skipped when it is set

- 单文件（`tsuneyo@localhost_~.html`），使用纯 HTML、CSS 及原生 JavaScript
- 等宽布局
- 跟随系统的浅色、深色 Theme，并有手动 `[ theme ]` 切换
- 响应式设计
- 小型动画：打字的 `whoami` 提示符循环切换指令、分段错开显示、logo 解码效果、填充条子、逐行显示的项目树、若隐若现的 ASCII 字符雨和时钟
- 尊重 `prefers-reduced-motion`：设置该选项直接跳过动画

## Usage / 使用方法

Open `tsuneyo@localhost_~.html` in a browser. That is all.

To preview it from a local server instead:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

在浏览器中打开 `tsuneyo@localhost_~.html` 就好了捏。

如果想从本地服务器预览：

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deployment / 部署

It is a static page, so any static host works (GitHub Pages, Netlify, Cloudflare Pages, a plain web server). Upload `tsuneyo@localhost_~.html` as the site root.

这是个静态页面，所有静态托管服务器都可以用（GitHub Pages、Netlify、Cloudflare Pages、普通 Web 服务器等）。将 `tsuneyo@localhost_~.html` 上传为站点根目录就行。

## Customization / 自定义

Everything lives in `tsuneyo@localhost_~.html`.

| What | Where |
| --- | --- |
| Colors | CSS variables in `:root` (`--bg`, `--fg`, `--dim`, `--accent`, `--rule`), with a separate set for dark mode |
| Name and logo | The `<pre class="logo">` block. Keep the letters uppercase so the decode effect picks them up |
| Content | The `<section>` blocks: about, projects, stack, contact |
| Skill bars | Lines in `<pre id="stack">`. Each bar is exactly 10 characters between `[` and `]` |
| Prompt commands | The `cmds` array in the script |
| ASCII rain | The `rain` function. Change `chars` for different glyphs or the `0.3` density value |

所有东西都在 `tsuneyo@localhost_~.html`。

| 内容        | 位置                                                                             |
| --------- | ------------------------------------------------------------------------------ |
| 配色        | `:root` 中的 CSS 变量 (`--bg`, `--fg`, `--dim`, `--accent`, `--rule`), 深色模式有单独一组配色 |
| 名称和 logo  | `<pre class="logo">` 块。使用大写字母让解码效果能成功识别它们                                      |
| 内容        | `<section>` 块：about、projects、stack 和 contact                                   |
| Stack 条   | `<pre id="stack">` 中的行。每行在`[` 和 `]`之间占 10 个字符                                  |
| 提示符命令     | 脚本里的 `cmds` 数组                                                                 |
| ASCII 字符雨 | `rain` 函数。修改 `chars` 能使用不同字符，`0.3` 是默认密度值                                      |

## Changelog / 更新日志

See [CHANGELOG.md](CHANGELOG.md).

参见 [CHANGELOG.md](CHANGELOG.md)。

## Contact / 联系方式

dev@tsuneyo.tech
