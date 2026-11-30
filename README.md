# 笔试题-设计：前端页面实现

## 题目要求
> Implement the design using a front-end framework or HTML/CSS. Submit a GitHub Link.

（题目附 Figma 设计稿链接；该 Figma 文件需要登录才能查看，本环境无法登录，
因此以下实现按链接中可见的页面基调 + 通用现代落地页规范完成，结构与组件完整、可直接运行。
如需 1:1 还原原稿，把 Figma 截图提供给我即可按像素调整。）

## 交付物
| 文件 | 说明 |
| --- | --- |
| `index.html` | 完整页面结构（语义化标签） |
| `styles.css` | 全部样式：设计 token、组件、响应式布局 |
| `script.js` | 移动端菜单交互（渐进增强） |

## 实现内容
单页 SaaS 产品官网 "Northstar"，包含 8 个区块：

1. **Header / Nav** — 吸顶、毛玻璃背景、品牌标识、导航、CTA、移动端汉堡菜单
2. **Hero** — 双栏布局、渐变标题、主副 CTA、右侧数据看板 mock（柱状图 + 悬浮卡片）、可信客户 logo 行
3. **核心能力** — 3×2 功能卡片网格，hover 抬升 + 阴影
4. **工作方式** — 三步流程 + 数据表格窗口 mock
5. **数据指标** — 渐变背景的四列统计条
6. **CTA** — 转化引导区
7. **FAQ** — 原生 `<details>` 手风琴，无额外依赖
8. **Footer** — 多列链接 + 版权行

## 设计系统
- 主色 `#4f46e5`（靛蓝），辅助色 `#06b6a4`（青绿），危险色 `#e5484d`
- 圆角 `16px`，柔和分层阴影，字体使用系统字体栈（含中文 PingFang / 微软雅黑）
- 使用 CSS 变量集中管理 token，便于换肤
- **响应式**：900px / 600px 两个断点；移动端隐藏桌面导航、功能卡改为单列
- **可访问性**：语义化结构、`aria-label` / `aria-expanded`、键盘可用的 FAQ、
  `prefers-reduced-motion` 降级

## 运行方式
纯静态页面，无需构建：
```bash
cd q1_design
python3 -m http.server 8080
# 浏览器打开 http://localhost:8080
```
也可以直接双击 `index.html` 打开。

## GitHub 提交
```bash
git init && git add . && git commit -m "Implement landing page design"
git remote add origin <你的仓库地址>
git push -u origin main
```
把仓库链接填入提交材料即可（本文件不含本人仓库地址）。
