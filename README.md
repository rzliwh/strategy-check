# 企业战略自助诊断（在线版）

面向中小企业老板的在线战略自测工具，纯前端单页应用，部署在 GitHub Pages 上。用户在线完成 10 道题，查看四象限诊断、雷达图和方向建议。

## 功能

- 10 道题，约 3 分钟完成
- 基于 GE-麦肯锡矩阵简化版的四象限诊断
- 雷达图（8 个维度）与 3 个战略方向建议
- 移动端优先，适配手机屏幕
- 无需注册，不收集账号信息

## 技术栈

- HTML5 + CSS3 + 原生 JavaScript（ES5）
- Tailwind CSS CDN
- Chart.js CDN（雷达图）
- Canvas API（四象限图）
- 零构建工具

## 部署

### GitHub Pages

1. 将本目录所有文件推送到 GitHub 仓库
2. 在仓库 Settings → Pages 中选择分支和根目录 `/`
3. 等待几分钟即可访问

### 本地预览

```
python -m http.server 8080
```

然后访问 `http://localhost:8080`。

## 文件结构

```
strategy-check/
├── index.html          # 主页面，包含所有 section
├── css/
│   └── style.css       # 自定义样式（移动端优先）
├── js/
│   ├── data.js         # 题目数据、报告文案模板
│   ├── calculator.js   # 评分算法、象限判断
│   ├── app.js          # 页面状态机、用户交互
│   └── report.js       # 报告渲染（四象限图、雷达图、文本）
└── README.md
```

## 页面流程

```
welcome → step1 → step2 → step3 → step4 → loading → report
```

## 说明

本工具为标准化在线自测工具，结果用于企业经营方向的自我梳理与参考，不含人工报告解读、经营咨询或定制方案。

## 许可

仅供个人使用。
