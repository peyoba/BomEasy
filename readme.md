# BomEasy
> BomEasy，让BOM整理变容易

![Version](https://img.shields.io/badge/version-v1.0.0-blue.svg)
![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-green.svg)
![License](https://img.shields.io/badge/license-Commercial-red.svg)

## 📖 项目简介
BomEasy是面向硬件从业者的轻量化桌面工具，自动化完成硬件BOM（物料清单）的去重、信息补全、标准化整理，将原本数小时的手工工作压缩到10分钟内完成，帮你节省时间聚焦核心硬件设计。

## ✨ 核心功能
✅ 支持XLSX/XLS/CSV多格式BOM导入，支持批量文件处理、拖拽导入
✅ 自定义去重、补全、输出规则，支持保存规则模板一键复用
✅ 自动化批量处理，进度可视化，失败任务自动记录错误日志
✅ 本地存储历史任务，支持一键复用规则、重新导出结果
✅ 轻量化绿色应用，无需安装额外环境，双击即可使用

## 🛠️ 技术栈
- 核心逻辑：Python 3.10
- 前端界面：Vue 3 + Element Plus
- 桌面打包：PyWebView
- 本地存储：SQLite
- 激活验证：飞书多维表格开放接口

## 🚀 快速开始
1. **环境要求**：仅需要Windows 10/11系统，无需安装任何额外依赖
2. **安装使用**：
   - 下载最新版安装包，双击运行按提示完成安装
   - 或下载绿色免安装版，解压后直接打开 `BomEasy.exe` 即可
3. **首次激活**：输入购买的激活码完成验证，即可开始使用
4. **功能测试**：工具内置测试BOM文件，可导入验证功能可用性

## 📚 详细文档
完整使用教程、二次开发指南见 [docs/README.md](./docs/README.md)

## 📦 部署打包
二次开发打包流程可参考 [docs/deployment.md](./docs/deployment.md)

## 📄 许可证
本软件为商业授权产品，未经授权不得复制、二次分发或修改。
