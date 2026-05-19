# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

股票推荐系统，提供热门题材挖掘、个股推荐、市场扫描、风险预警、组合管理等功能。

## Project Structure

```
stock/
├── agents/          # Agent 定义（分析、推荐、风控等角色）
├── commands/        # CLI 命令入口
├── docs/            # 文档与设计稿
├── hooks/           # Git hooks 配置
├── rules/           # 编码规范
│   ├── common/      # 通用规范
│   ├── stock/       # 股票业务规范
│   └── data/        # 数据处理规范
├── scripts/         # 脚本工具
├── skills/          # 技能模块
│   ├── hot-topic/       # 热门题材
│   ├── stock-recommend/ # 股票推荐
│   ├── market-scan/     # 市场扫描
│   ├── risk-alert/      # 风险预警
│   └── portfolio-manage/# 组合管理
└── .claude-plugin/  # 插件市场配置
```

## Key Conventions

- 数据源接口统一在 `rules/data/` 中定义规范
- 股票相关业务逻辑遵循 `rules/stock/` 中的规范
- 新增 skill 需包含 `SKILL.md` 描述文件
- 遵循 ~/CLAUDE.md 中的行为准则
