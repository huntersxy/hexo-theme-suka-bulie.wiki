# 08-PJAX与性能

对应主题 `_config.yml` 的 `pjax` 段。这是本 Fork 的核心特性：**站内点击不整页刷新**，通过 AJAX 获取页面并局部替换 `#pjax-container` 内容，地址栏 URL 同步变化、前进/后退可用。

```yaml
pjax:
  enable: true
  container: '#pjax-container'
  exclude:
    # - '.post-comment a'
  timeout: 10000
  cache: 20
  transition: 160
  prefetch:
    enable: true
    delay: 150
    idle: true
```

## 各项说明

| 键 | 默认 | 说明 |
| --- | --- | --- |
| `pjax.enable` | `true` | 总开关；`false` 时退回普通整页跳转（同时关闭动画与预加载） |
| `pjax.container` | `#pjax-container` | 局部刷新的容器选择器，与 `layout/layout.ejs` 中的容器对应，一般无需修改 |
| `pjax.exclude` | 空 | 命中这些 CSS 选择器的链接不做 PJAX，走普通跳转（如 `.post-comment a`） |
| `pjax.timeout` | `10000` | 请求超时（毫秒），超时自动回退为整页跳转 |
| `pjax.cache` | `20` | 会话内页面缓存上限（0 = 不缓存），配合预加载实现秒开 |
| `pjax.transition` | `160` | 页面切换过渡动画时长（毫秒）；`0` 关闭；系统开启"减少动态效果"时自动关闭 |

### `pjax.prefetch` — 链接预加载

| 键 | 默认 | 说明 |
| --- | --- | --- |
| `prefetch.enable` | `true` | 是否预取 |
| `prefetch.delay` | `150` | 鼠标悬停去抖时间（毫秒），移出链接即取消 |
| `prefetch.idle` | `true` | 是否自动预取首屏可见的文章链接 |

触发方式：桌面悬停（去抖 `delay`）、移动端触摸、键盘 Tab 聚焦；配合 `pjax.cache` 缓存，点击时内容已在本地，秒开。

## 高级用法

### 跳过 PJAX

- 链接加 `data-pjax-ignore` 属性 → 该链接整页跳转
- 位于 `[data-pjax-ignore]` 区域内的链接同样跳过
- 脚本加 `data-pjax-skip` 属性 → PJAX 重放脚本时跳过该脚本

### 事件

页面切换时在 `document` 上派发事件，可自行监听：

```js
document.addEventListener('pjax:start', e => { /* 开始加载, e.detail.url */ });
document.addEventListener('pjax:end', e => { /* 完成渲染 */ });
document.addEventListener('pjax:error', e => { /* 失败, 将整页跳转 */ });
```

也可通过 `window.SukaPjax` 编程控制：

```js
SukaPjax.load('/some/page/');  // 手动触发 PJAX 跳转
SukaPjax.on('pjax:end', fn);   // 监听事件
SukaPjax.clearCache();         // 清空页面缓存
SukaPjax.enabled();            // 是否启用
```

### 已适配的组件

畅言/评论、本地搜索表单、Prism、vanilla-lazyload、统计插件（busuanzi 等均监听 `pjax:end`）、右侧浮动工具栏（PJAX 后自动隐藏）、TOC 平滑滚动与锚点历史。

### 资源版本号

`style.min.css`、`pjax.min.js`、`local-search.min.js` 的引用带 `?v=<verison>` 参数。**每次修改主题记得 bump `_config.yml` 的 `verison`**，否则浏览器会用旧缓存（见 [[12-高级设置]]）。

## 相关页面

- [[05-文章与目录]]（TOC 平滑滚动）
- [[09-首页文章卡片]]
- [[10-站内搜索]]
