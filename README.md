# Sihua Zhang · 个人主页

南方科技大学人工智能学院 2024 级本科生的个人主页，支持中英文切换，重点展示原生全双工多模态大模型、turn-taking prediction 模块系统，以及支持全双工交互、数据合成与标注、模型与 Harness 协同进化的基础设施。

🔗 **Live**: [dove667.github.io](https://dove667.github.io)

## 特性

- 简约学术 CV 风格，暖灰白配色
- 中 / 英双语切换（偏好自动保存）
- 响应式布局，适配桌面与移动端
- 纯静态，零构建依赖

## 代表成果

- [duplex-harness](https://github.com/dove667/duplex-harness)：于 2026 年 10 月 7 日公开，目前持续开发中的全双工研究框架，共享离线回放与在线交互的决策链路。
- [Jev-Duplex](https://github.com/dove667/Jev-Duplex)：已完成，于 2026 年 10 月 7 日发布的 EasyTurn 文本话轮判断实验，含 notebook、预测结果和报告。
- [Muon-nanoGPT](https://github.com/dove667/muon-nanogpt)：优化器预训练对照实验。

## 简历维护

[SihuaZhang_CV.html](SihuaZhang_CV.html) 是可编辑的英文简历源文件。
修改后用浏览器打开，打印时选择 A4、关闭页眉页脚，将 PDF 保存为
`SihuaZhang_CV.pdf`，与主页下载链接保持一致。交付前核对页数、链接和排版。
项目状态与实验指标同步维护在主页和简历中。

## 文件结构

```
├── index.html      # 页面结构（含双语 data 属性）
├── styles.css      # 样式
├── script.js       # 交互（语言切换、滚动动效等）
├── SihuaZhang_CV.html  # 可编辑简历与打印样式
├── SihuaZhang_CV.pdf   # 下载版简历
├── avatar.jpg      # 头像
└── README.md
```

## 本地预览

```bash
python -m http.server 8000
# 访问 http://localhost:8000
```

## 技术栈

HTML5 · CSS3 · Vanilla JS · [Inter](https://fonts.google.com/specimen/Inter) · [Font Awesome](https://fontawesome.com/)

## 联系

- **Email**: 12410106@mail.sustech.edu.cn
- **GitHub**: [dove667](https://github.com/dove667)

---

© 2026 Sihua Zhang
