# 盈界 AI研习社 · 官网版本库（Yingjie AI Lab）

由主理人 **Andy**（微信号：`15818598561`）打造的「盈界 AI研习社」企业 AI 落地与轻交付官网项目。

本仓库通过 **Git 提交记录 + 版本标签（Tags）** 保存每一版完整设计及对应素材，方便随时对比、局部试改或一键回退到任意历史版本。

## 已存档版本一览

| 版本标签（Tag） | 风格与核心亮点 | 配套视觉素材 |
| :--- | :--- | :--- |
| `v1-warm-editorial` | 暖白编辑风 + 深森林绿，最初的个人顾问名片与 2×2 轻交付卡片 | 纯 CSS 轻量版 |
| `v2-yingjie-bento` | 升级品牌为「盈界 AI研习社」，12 列非对称 Bento 网格 + 交互工作台 + 岗位提示词试看 | 纯 CSS + 定制 SVG |
| `v3-dark-studio` | 参考 Clay / Anthropic / Every，全屏深黑墨绿香槟金工作室风 + 30 秒诊断器 + 可筛选画册 | `assets/`（4 张定制雕塑与画册图） |
| `v4-proseeds-flow` | 融合 `pro-seeds.com` 深藏青 `#152754` / 活力暖黄 `#FAD134` 色彩与交互（收缩导航、Mega-Menu、六节点轨道图、45° 菱形画廊） | `flow_assets/`（Google Flow 5 张静图 + 1 段 Veo 3.1 视频） |
| `v5-flow-unique-media` | 全面替换重复公共素材：首屏升级为 **3 段 Veo 3.1 动态视频 + 1 张独立主图**，服务 / 痛点 / 案例三大板块各自拥有 100% 独立定制图（全站共 12 张静图 + 3 段动态视频） | `flow_assets/`（全部由 Google Flow MCP 定制生成，零重复） |
| `v6-real-business-content`（当前最新） | 全面接入 `/Users/jinggdi/ai项目/ai研习社` 7 份真实业务规划与主理人简历：补齐深圳定位、L1/L2/L3 三级产品漏斗与定价保障、6 大交付资产包、四大深圳行业专场、AI 共创官三路径招募、外部讲师联名框架、合规脱敏卖点与高频异议 FAQ | 沿用 `flow_assets/` 全套 12 静图 + 3 Veo 视频 |

## 常用版本切换 / 回退说明

只需直接在对话里告诉我，例如：
- **保存新版本**：“把当前修改存成 v5 并推送到 GitHub”
- **临时预览旧版**：“切到 `v3-dark-studio` 让我看看效果”
- **改坏了想退回**：“回退到 `v4-proseeds-flow`（或上一版）”

命令行参考：

```bash
# 查看所有已保存的版本标签
git tag -n

# 临时切换到某个历史版本预览（如 v3）
git checkout v3-dark-studio

# 回到最新版本（main）
git checkout main

# 放弃当前未提交的局部修改，立刻恢复到最近一次提交
git checkout -- index.html
```
