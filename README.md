# 当阅读遇到 MBTI · 解锁你的阅读类型

基于「阅读倾向四元模型（Reader Tetrad）」的 24 题趣味测试，探索你和文本相遇的方式，并匹配对应阅读偏好。

> 本项目为趣味阅读偏好工具，不属于专业心理或人格测评，与 MBTI 官方量表无关联。

## 在线访问

- 主页（GitHub Pages）：https://wintermoon123.github.io/readmbti/
- 原文件路径：https://wintermoon123.github.io/readmbti/reading-test.html

## 文件说明

| 文件 | 用途 |
| --- | --- |
| `index.html` | GitHub Pages 入口页，内容与 `reading-test.html` 一致 |
| `reading-test.html` | 单文件自包含测试页（CSS / JS 全部内联，无外部资源依赖） |
| `book-open.png` | 站点 favicon（24×24 PNG），通过 `<link rel="icon">` 相对路径引用 |
| `.nojekyll` | 声明为纯静态站点，跳过 Jekyll 构建 |
| `.gitignore` | 排除 macOS 系统文件与本地工作数据 |

仓库地址：https://github.com/wintermoon123/readmbti

## 部署方式

GitHub Pages，来源为默认分支（`main`）的根目录 `/`。推送后 GitHub 自动构建，通常 1–2 分钟内生效。

## 后续修改

- 题目：编辑文件内 `QUESTIONS` 数组（每题含 `dim`、`a`、`b` 两个选项）。
- 结果文案：编辑文件内 `TYPES` 对象，键为四维度编码组合（能量 I/O · 感知 A/D · 评判 L/E · 节奏 C/F）。
- 书单跳转链接：结果页「前往推荐书单」按钮的 `href`，当前指向 `https://wintermoon123.github.io/collection/推荐书单/index.html#recommend`，按需替换。
- 配色与明暗主题：文件顶部 `:root` / `[data-theme="dark"]` 变量。
- 答题导航：答题页 `#prevBtn` / `#nextBtn`；答案按题索引存于 `state.answers[state.idx]`，回退后重选会覆盖原答案且不重复计分。选择选项后仍自动进入下一题，导航按钮用于回看与前后跳转。
- 修改测试页后，需同步更新 `index.html`（两份内容保持一致），否则 Pages 主页仍是旧版。

## 维度编码对照

| 维度 | A 极 | B 极 |
| --- | --- | --- |
| 能量 energy | O 向外联结 | I 向内深耕 |
| 感知 perception | D 意义发散 | A 实证锚定 |
| 评判 judgment | L 逻辑审视 | E 体验共情 |
| 节奏 rhythm | F 流动探索 | C 闭环建构 |
