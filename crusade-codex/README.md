# 十字军 · 东征图鉴

纯静态、响应式战棋图鉴。无需 Node.js、数据库、构建流程或第三方 CDN。

## GitHub Pages 部署

1. 创建一个 GitHub 仓库，例如 `crusade-codex`（公开仓库即可使用 GitHub Pages）。
2. 解压 ZIP，把其中的 `index.html`、`style.css`、`data.js`、`app.js`、`assets/`、`references/`、`.nojekyll`、`README.md` 上传到仓库根目录，提交到 `main` 分支。
3. 打开仓库 Settings → Pages，在 Build and deployment 中选择 Deploy from a branch，分支选择 `main`，目录选择 `/ (root)`，保存。
4. 部署成功后，Pages 页面会显示访问地址，通常形如 `https://<用户名>.github.io/crusade-codex/`。

所有素材路径均为相对路径，适合项目型 GitHub Pages。无须配置自定义路由。

## 本地使用

解压后用浏览器打开 index.html，或者在项目目录执行 `python -m http.server 8000`，在浏览器访问 `http://localhost:8000`。配装保存依赖浏览器 localStorage，建议通过 HTTP(S) 使用。

## 修改内容

- `data.js`：棋子、圣物、移动装备、地形、推荐配装的名称、数值、描述和图片 ID。
- `app.js`：页面、交互棋盘、移动规则 reachable()、穿阵技能 chargeTargets() 与专项试炼结算。
- `style.css`：暗色石质、金边、红色中世纪视觉风格与响应式布局。
- `assets/`：从用户原始素材裁切的透明 WebP，及从六张生成概念图裁切的带底色参考素材。新增图鉴条目时使用唯一 ID，并添加对应 `assets/ID.webp`。
- `references/`：六张完整 UI 概念图，作为后续美术制作参考。概念图中的文字、数值不一定一致，网站文字与规则以 `data.js` 为准。

## 功能与边界

8 棋子、8 攻击圣物、8 移动装备（另有默认移动）、12 地形素材。支持全站搜索、分类、条目详情、7×7 移动棋盘、编辑障碍与地形、配装槽、浏览器本地保存、推荐配装和穿阵连杀专项试炼。

图鉴是设计原型，并非完整可对战游戏。移动棋盘不消耗实际 AP，专项试炼只模拟穿阵、敌人血量、AP、契约和时间沙漏，不模拟其他圣物与全套战斗系统。数值未经过正式平衡测试。部分新棋子和物品为概念图裁切，并非最终游戏透明素材。

## 测试

使用 Chromium 将单文件预览加载到测试页面，验证马走日 8 个落点、车走直线 12 个落点、阻挡、跳过相邻棋子、三连杀、提高敌人血量后的 AP 耗尽、搜索及 320/390/768/1440 像素宽度布局。测试环境阻止本地文件和 localhost 直接导航，因此未实际访问部署地址，真实浏览器的持久化保存也需要部署后复验。
