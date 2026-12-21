# 离线学习网站 / 闭卷复习台制作规范

本规范记录环境微生物学 185 题闭卷复习台的制作要求。后续改版须保留原有题库、功能和学习记录；视觉调整须满足原有兼容性与性能要求。120 Hz 为设计目标，实际帧率需在目标设备上测量。

## 1. 架构与兼容性
- 纯离线单文件 HTML（`<meta charset="utf-8">`），零外部 CDN、字体、图片依赖。
- 配置 `viewport-fit=cover`，固定顶栏/底栏/提示条适配 `env(safe-area-inset-top/bottom/left/right)`。
- 兼容国产浏览器内核，禁用：`Object.hasOwn`、`<dialog>.showModal()`、正则 `\p{Script=Han}`、CSS 逻辑属性（`margin-inline` / `padding-inline` / `inset`）、`scrollIntoView({behavior:'instant'})`。
- 改版严禁删减或篡改既有题库与数据，修改后必须校验 JS 语法、题量与重复 ID。

## 2. 数据与基础交互
- 路由返回栈：使用 `history.pushState` / `popstate` / `hashchange` 接入浏览器/手机原生返回键。
- 存档与备份：`localStorage` 持久化并兼容旧版迁移，支持 JSON 导入/导出及复制粘贴备份。
- 状态与无障碍：`visibilitychange` 切后台暂停计时、`navigator.vibrate` 可降级触控震动，适配 `prefers-reduced-motion` / `prefers-reduced-transparency` / `prefers-contrast`。

## 3. 视觉风格（苹果生态 Liquid Glass）
- 中性灰克制配色：浅色 `#F2F2F7`、深色 `#000000`，默认跟随系统并支持手动切换。
- 控制层（顶栏按钮、底部 Dock、弹窗、提示条）使用实时 `backdrop-filter: blur(...) saturate(...)` 与高光描边；内容卡片保持高不透明度保证阅读清晰。
- 极简浮动导航：顶部浮动圆形玻璃按钮（返回 `<` / 外观与设置 `◐`），底部浮动胶囊 Tab Dock。

## 4. 原生级手势反馈
- 底部 Dock 支持点击切换与左右拖动滑动（scrubbing）预览，指示器纯 GPU `translate3d` 位移。
- 支持左边缘右滑返回上一页、Sheet 顶部 grabber 下拉关闭、触底橡皮筋回弹、总览页下拉刷新。
- 拖动结束后屏蔽合成 `click` 防误触；输入控件与横向滚动区排除边缘返回手势。

## 5. 120Hz 高帧率性能红线
- 严禁双重整页克隆：转场最多保留一份轻量旧页面快照（仅清理重复 `id`），新页面直接由真实容器 `#app-motion` 上 GPU 位移。
- 动画仅用 `transform: translate3d(...)` 与 `opacity`，禁用满屏移动的 `box-shadow` 与重复 `radial-gradient` 层，覆盖页边缘用 `1px` 细线（`border-left`）。
- 转场期间在移动层临时关闭 `backdrop-filter` 和重阴影，结束自动恢复液态玻璃；顶栏和底栏位于移动层外，保持实时模糊不断档。
- 背景光影/噪点层提前用 `transform: translate3d(0,0,0)` + `will-change: transform` 固定在独立 GPU 合成层。
- 转场用 `requestAnimationFrame` 统一起跑首帧，`animationend` + 超时兜底收尾；焦点恢复延后到动画结束后执行；`touchStart` 缓存 `maxScroll()`，禁止在 `touchMove` 每帧读取 `scrollHeight`。
- 动画曲线 `cubic-bezier(.22,1,.36,1)`，`push/pop` 约 260ms，Tab 切换约 220ms。
