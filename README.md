# Sihua Zhang · 个人主页

南方科技大学 2024 级本科生的个人主页，支持中英文切换。研究方向为知识蒸馏与推理能力迁移（包括 OPD 和学习动力学，2026.11 起），以及实时语音与全双工交互。自 2026.09 起与平安科技合作，研究企业级全双工交互模型与系统，参与技术路线的制定、数据管线和 harness 的设计与研发。

2026.04 - 2026.07，研究低资源场景下的 LLM 高效推理，探索 KV Cache 的管理与压缩。

🔗 **Live**: [dove667.github.io](https://dove667.github.io)

## 特性

- 简约学术 CV 风格，暖灰白配色
- 中 / 英双语切换（偏好自动保存）
- 响应式布局，适配桌面与移动端
- 纯静态，零构建依赖

## 代表成果

- [Muon-nanoGPT](https://github.com/dove667/muon-nanogpt)：优化器预训练对照实验。

## 简历维护

[SihuaZhang_CV.html](SihuaZhang_CV.html) 是可编辑的双语简历源文件，采用白底与浅蓝章节标题，中文在前、英文在后，各占一页。
修改后用浏览器打开，打印时选择 A4、关闭页眉页脚，将 PDF 保存为
`SihuaZhang_CV.pdf`，与主页下载链接保持一致。交付前核对页数、链接和排版。
研究方向与项目状态同步维护在主页和简历中。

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
