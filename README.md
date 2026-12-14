# NPLMSHJTR.github.io

作品索引页：三件零依赖的小工具，加两篇讲实现坑的笔记。

**https://nplmshjtr.github.io/**

## 里面有什么

```
index.html                 索引（作品 3 条 + 笔记 2 条 + 关于）
notes/cron-or-and.html     「cron 里，日和星期是「或」」
notes/protect-first.html   「排版修复的第一步是「别动」」
assets/style.css           全部样式，一个文件
assets/works/*.png         三张真机截图（各 ≤ 140 KB）
```

被索引的三个仓库：

| 仓库 | 是什么 |
|---|---|
| [aether-lab](https://github.com/NPLMSHJTR/aether-lab) | 六套生成算法共用一块画布，纯 Canvas 2D |
| [cronlens](https://github.com/NPLMSHJTR/cronlens) | cron 表达式解析、双语解释、按时区推算、四种导出 |
| [paiban](https://github.com/NPLMSHJTR/paiban) | 中文排版体检与修复，不改动代码与链接 |

## 本地预览

这个站点没有 JavaScript、没有模块加载、没有字体请求，所以**直接双击 `index.html` 就能看**，
不需要起服务器。

## 约束

- 不加载任何外部资源（字体、图标、统计脚本都没有）。
- 页面里不写 JavaScript。交互只有链接和锚点。
- 截图是真实浏览器渲染的产物，不是设计稿。
