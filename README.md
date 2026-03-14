# WorkingPaper Butler Marketplace

> 工作论文管家插件市场

## 简介

这是 WorkingPaper Butler（工作论文管家）插件的官方市场仓库。

## 包含插件

### workingpaper-butler

工作论文管家 - 每日论文推荐、学术研究助手

**功能特性**：
- 每日论文推荐（基于 NBER、arXiv、CrossRef）
- 论文分析与解读
- 论文翻译（中英互译）
- 学术搜索

## 安装方法

### 1. 添加市场

```bash
/plugin marketplace add KNOB-bot/workingpaper-butler-marketplace
```

### 2. 安装插件

```bash
/plugin install workingpaper-butler
```

### 3. 验证安装

```bash
/plugin list
```

## 使用方法

安装完成后，可以使用以下命令：

```bash
/workingpaper-butler:daily-report           # 生成今日论文推荐
/workingpaper-butler:daily-report 15       # 指定推荐数量
/workingpaper-butler:paper-search 关键词    # 搜索论文
```

## 相关链接

- [插件仓库](https://github.com/KNOB-bot/workingpaper-butler)
- [问题反馈](https://github.com/KNOB-bot/workingpaper-butler/issues)

## 许可证

MIT License
