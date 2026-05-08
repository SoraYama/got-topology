# got-topology — 权力的游戏人物关系拓扑图

基于 D3.js 力导向图的《权力的游戏》交互式人物关系可视化，覆盖 39 个角色和 84 条关系连线。

## 技术栈

- 单文件 HTML + D3.js v7 (CDN)
- 力导向布局 (force-directed graph)
- 人物头像来自 Thrones API 和 IMDb 公开资源
- 纯前端，无构建步骤

## 数据来源

所有人物关系均依据以下资料核实：
- **A Wiki of Ice and Fire** (westeros.org) — 小说正典
- **Game of Thrones Fandom Wiki** — HBO 剧集资料
- **jeffreylancaster/game-of-thrones** GitHub 数据集 — 角色元数据与头像
- **Thrones API** (thronesapi.com) — 角色肖像图片

关系数据不凭感觉编写，每条关系均有上述来源可查证。新增关系或角色时遵循同样标准。

## 文件结构

```
got-topology/
├── index.html    # 主文件：完整的 D3.js 可视化
└── CLAUDE.md     # 本文件
```

## 开发注意事项

- 角色数据和关系数据均为 `index.html` 内嵌 JavaScript 常量
- 修改角色/关系时直接编辑 `characters` 和 `links` 数组
- 头像加载使用 `Image()` 预加载 + fallback 机制（加载失败显示阵营色+姓名首字）
- 阵营颜色定义在 `colorMap` 对象中
- 关系连线颜色规则：粉=情感/婚姻、蓝=血缘、红=敌对/杀害、绿=盟友/效忠
