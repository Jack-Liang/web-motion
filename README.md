# Web Motion

网页动效收集仓库：收录单文件、可直接打开交互的网页动效实验，后续会持续加入新页面。

## 预览

打开 [index.html](index.html) 查看目录，或直接打开任意演示。也可以用本地静态服务预览：

```bash
python3 -m http.server 8000
# 访问 http://localhost:8000/
```

## 动效列表

| # | 名称 | 路径 | 技术要点 |
| - | ---- | ---- | -------- |
| 01 | 明暗主题圆形揭示 | [demos/theme-reveal/index.html](demos/theme-reveal/index.html) | `document.startViewTransition` + `clip-path: circle()` 圆形揭示；按钮与图标命名视图元素做丝滑形变；不支持时降级为 WAAPI 黑色波纹 |

## 新增一个动效

1. 在 `demos/<name>/` 下放一个自包含的 `index.html`（CSS / JS 内联，无外部依赖）。
2. 在根目录 `index.html` 的目录网格中加一张卡片。
3. 在本 README 的「动效列表」中补一行。

## GitHub Pages

仓库启用 Pages 后，目录页与演示均可直接访问：`https://jack-liang.github.io/web-motion/`。
