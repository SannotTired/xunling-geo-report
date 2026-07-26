# 讯灵 GEO 数据大屏

基于讯灵AI GEO数据报表平台的静态复刻版本。深色主题仪表盘，蓝色主色调，纯前端实现，无后端依赖。

## 功能特性

- **数据概览卡片** — 训练词总量、推荐词总量、累计收录总量、电话曝光量、线索事件量，带数字递增动画
- **Top 关键词排行** — 训练词榜单 / 推荐词榜单标签切换
- **累计收录量折线图** — Canvas 绘制，支持近7天/30天/90天切换，鼠标悬停显示具体数值
- **各平台问题占比** — 环形饼图，鼠标悬停高亮扇区并显示占比
- **报表明细表格** — 支持排序、分页（10/20/50条/页）、按类型筛选（全部/搜索/问答/意图/品牌）、按平台标签筛选、品牌关键词搜索
- **详情弹窗** — 点击「查看」弹出报表详情 Modal
- **响应式布局** — 适配桌面端和移动端，移动端含侧边栏折叠
- **信息提示** — 统计卡片信息图标 hover 显示 tooltip

## 技术栈

- 纯 HTML + CSS + JavaScript，单文件，零依赖
- Canvas 2D 绘制折线图和饼图（无需 Chart.js 等第三方库）
- CSS 自定义属性（Custom Properties）统一管理配色
- 纯静态资源，可直接部署到 GitHub Pages

## 文件结构

```
xunling-geo-report/
├── index.html    ← 主页面（内嵌 CSS/JS，约 46KB）
└── README.md     ← 说明文档
```

## 部署

### GitHub Pages

1. 创建 GitHub 仓库并推送代码
2. 在仓库 Settings → Pages → Source 选择 `Deploy from a branch`，Branch 选择 `main`，目录 `/ (root)`
3. 访问 `https://<username>.github.io/<repo-name>/`

### 本地预览

```bash
# 直接打开
open index.html

# 或使用 Python 本地服务器
python3 -m http.server 8080
# 访问 http://localhost:8080
```

## 配色方案

主色调为蓝色（`#4d7cfe`），替代原站紫色。所有颜色通过 CSS 变量统一管理，修改 `:root` 中的变量即可全局换肤。

## License

MIT
