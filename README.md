# Targeted Talent Hunting

定向挖猎技能 — 围绕目标公司、项目、论文、团队或模糊人才画像，通过多阶段公开情报研究，构建高精度候选人地图。

## 输出产物

单个 HTML 文件，双视图一键切换：

| 视图 | 说明 |
|------|------|
| 🧠 思维导图 | 零依赖可折叠树，颜色编码优先级，搜索即高亮 |
| 📋 详细报告 | 候选人卡片（含邮箱/个人页/GitHub）、组织架构图、时间线、项目入口 |

![输出示例](https://img.shields.io/badge/output-HTML-3fb950)

## 研究方法

```
种子解读 → 范围界定 → 目标画像 → 组织/市场地图
    → 候选人扩展（论文作者、GitHub贡献者、媒体线索）
    → 架构映射 → 交叉验证 → P0/P1/P2 排序
    → HTML 交付物
```

## 信息来源

- **GitHub API** — 仓库列表、贡献者统计、commit 数据
- **arXiv / OpenReview** — 论文作者完整列表，提取中层研究员
- **Google Scholar / Semantic Scholar** — 引用量、合著网络
- **晚点 LatePost / 36氪 / 量子位 / 机器之心** — 中国科技公司组织变动
- **个人主页 / GitHub Profile** — 简历、邮箱、项目入口

## 优先级体系

| 级别 | 含义 |
|------|------|
| P0 | 强匹配，角色深度明确，可触达（有邮箱或个人页） |
| P1 | 强或接近强匹配，可触达或可接近 |
| P2 | 地图节点，未来跟踪，需验证后触达 |

## 安装

将本仓库克隆到 `~/.claude/skills/targeted-talent-hunting/`：

```bash
git clone https://github.com/kinoxuan0518/targeted-talent-hunting-skill.git \
  ~/.claude/skills/targeted-talent-hunting/
```

## 触发关键词

"定向挖猎"、"目标人才地图"、"定向mapping"、"挖猎"、"精准挖人"、"做人才地图"、"目标公司找人"、"项目级mapping"、"竞品挖人"、"论文作者追踪"、"开源项目贡献者挖掘"、"talent map"、"candidate mapping"

## 适用场景

适用于针对特定公司/项目/团队做**深度定向人才地图**，而非日常批量寻源。与 `talent-sourcing`（广度优先策略寻源）互补。
