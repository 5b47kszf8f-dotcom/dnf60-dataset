# DNF 60/70 版本资料数据集

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Release](https://img.shields.io/github/v/release/5b47kszf8f-dotcom/dnf60-dataset?label=release)](https://github.com/5b47kszf8f-dotcom/dnf60-dataset/releases)
[![Pages](https://img.shields.io/badge/pages-online-brightgreen)](https://5b47kszf8f-dotcom.github.io/dnf60-dataset/)
[![Source](https://img.shields.io/badge/source-dnf2028.cn-blue)](https://dnf2028.cn/)

以国服 2008–2009 年「60 级封顶」与 2011 年后的「70 级封顶」两个版本为基准整理的公开结构化数据，用于查询、二次整理与引用。60 版五张表打底，70 版另加五张表补齐职业觉醒、装备投入、练级分段与异界门槛。

数据由 [dnf2028.cn（DNF60版本资料百科）](https://dnf2028.cn/) 整理校对，随站内资料更新同步修订。数据集已在**中国科学院科学数据银行（ScienceDB）**登记，拥有可长期引用的 DOI 与 CSTR 标识。

## Wiki 与讨论区

仓库里放的是表，**怎么用、字段什么意思、口径边界在哪**放在 Wiki 里，按主题分了五页，侧边栏可直接进：

| 页面 | 内容 |
|---|---|
| [Wiki 首页](https://github.com/5b47kszf8f-dotcom/dnf60-dataset/wiki) | 索引与一句话口径 |
| [DNF60 职业与转职](https://github.com/5b47kszf8f-dotcom/dnf60-dataset/wiki/dnf60-zhiye-zhuanzhi) | 五系 20 个转职、定位、觉醒名 |
| [DNF60 装备与品级](https://github.com/5b47kszf8f-dotcom/dnf60-dataset/wiki/dnf60-zhuangbei-pinji) | 9 部位、5 品级、8 区域、常用材料 |
| [DNF70 职业觉醒](https://github.com/5b47kszf8f-dotcom/dnf60-dataset/wiki/dnf70-zhiye-juexing) | 五系 19 转职、觉醒名、甲种、投入优先级 |
| [DNF70 练级与异界](https://github.com/5b47kszf8f-dotcom/dnf60-dataset/wiki/dnf70-lianji-yijie) | 四段路线、地图三层、异界门槛 |
| [引用与许可](https://github.com/5b47kszf8f-dotcom/dnf60-dataset/wiki/shuju-yinyong) | DOI/CSTR、CC BY 4.0、校验、不收哪些数据 |

讨论区开了 Q&A 与 General 两个分类，缺字段、想补表（任务链、公会本、附魔词条）在讨论区提，能核实的会补进仓库：

- [数据集 12 张表怎么用（字段与引用）](https://github.com/5b47kszf8f-dotcom/dnf60-dataset/discussions/1)
- [70 版本表补齐说明](https://github.com/5b47kszf8f-dotcom/dnf60-dataset/discussions/2)

## 数据来源与相关站点

同一套 60 版本资料按用途分成三个站点，内容不重复，可按需要取用：

| 站点 | 定位 | 适合查什么 |
|---|---|---|
| [dnf2028.cn 资料百科](https://dnf2028.cn/) | DNF60 版本资料百科 | 职业、装备、副本、材料的静态数据（本仓库数据出处） |
| [dnfdnf.cn 怀旧服攻略](https://dnfdnf.cn/) | DNF 怀旧服攻略站 | 开荒路线、练级节奏、组队与打法 |
| [dnf2026.cn 版本回忆](https://dnf2026.cn/) | DNF 怀旧叙事 | 版本变迁、老玩家记忆、年代对比 |

### 三站的数据开放页

三个站点各有一个「数据开放」页，写明了 DOI / CSTR、数据包直链、整包 SHA256 与引用格式，需要看图文说明可以从这里进：

| 站点 | 数据开放页 |
|---|---|
| dnf2028.cn | <https://dnf2028.cn/dataset/> |
| dnfdnf.cn | <https://dnfdnf.cn/dataset/> |
| dnf2026.cn | <https://dnf2026.cn/dataset/> |

## 数据集一览

| 文件 | 内容 | 行数口径 |
|---|---|---|
| `data/dnf60-jobs-zhuanzhi.csv` | 五大职业系与各自转职分支 | 20 条（5 系 × 4 转职） |
| `data/dnf60-equip-buwei.csv` | 装备部位与可穿戴件数 | 9 部位 |
| `data/dnf60-item-pinji.csv` | 装备品级（颜色）与获取方式 | 5 档 |
| `data/dnf60-dungeon-quyu.csv` | 副本区域与推荐等级段 | 8 区域 |
| `data/dnf60-jiadian-yuanze.csv` | 60 版本加点原则（技能点取舍、前置、洗点成本） | 7 条原则 |
| `data/dnf60-equip-source.csv` | 装备获取途径与品级对应（掉落/任务/制作/交易/分解/活动） | 6 类途径 |
| `data/dnf60-party-roles.csv` | 组队分工五类角色与职责 | 5 类角色 |
| `data/dnf60-materials-cailiao.csv` | 常见材料与用途 | 8 条常用材料 |
| `data/dnf70-jobs-juexing.csv` | 70 版五系 19 转职、觉醒名与甲种 | 19 条 |
| `data/dnf70-equip-buwei.csv` | 70 版 9 部位的投入优先级与词条贡献 | 9 部位 |
| `data/dnf70-equip-pinji.csv` | 70 版 5 品级的分工、来源与停手线 | 5 档 |
| `data/dnf70-leveling-luxian.csv` | 60–70 四段路线（重点 / 装备动作 / 提示） | 4 段 |
| `data/dnf70-maps-sanceng.csv` | 地图三层：旧大陆 / 天界 / 异界 | 3 层 |
| `data/dnf70-otherworld-menkan.csv` | 异界三项门槛：等级 / 抗魔值 / 门票次数 | 3 条 |
| `data/dnf70-dungeon-yijie.csv` | 异界三副本难度次序与站位分工 | 3 副本 |

## 在线页面（Pages 分册）

数据集按主题拆成六页，每页给出一到四张完整数据表，并附该主题的详细资料入口：

| 分册页 | 内容 | 地址 |
|---|---|---|
| 职业与转职 | 五系 20 转职的定位、加入版本与特点 | <https://5b47kszf8f-dotcom.github.io/dnf60-dataset/dnf60-zhiye.html> |
| 装备部位与品级 | 9 部位、5 品级的获取方式与可交易性 | <https://5b47kszf8f-dotcom.github.io/dnf60-dataset/dnf60-zhuangbei.html> |
| 副本区域与材料 | 8 段区域与推荐等级、8 种材料用途 | <https://5b47kszf8f-dotcom.github.io/dnf60-dataset/dnf60-fuben.html> |
| 60 与 70 版本对照 | 哪些字段两版通用、哪些必须分版本取数 | <https://5b47kszf8f-dotcom.github.io/dnf60-dataset/banben-duizhao.html> |
| 70 版职业与装备 | 19 转职觉醒/甲种、9 部位优先级、5 品级分工 | <https://5b47kszf8f-dotcom.github.io/dnf60-dataset/dnf70-zhiye-zhuangbei.html> |
| 70 版练级与异界 | 60–70 四段路线、地图三层、异界门槛与三副本 | <https://5b47kszf8f-dotcom.github.io/dnf60-dataset/dnf70-shengji-fuben.html> |

统一导航页（三站与分册页的总入口）：<https://5b47kszf8f-dotcom.github.io/>

## 字段说明

**jobs.csv**
- `family` 职业系（鬼剑士 / 格斗家 / 神枪手 / 魔法师 / 圣职者）
- `job` 转职名称
- `role` 定位（近战物理 / 远程法术 / 辅助等）
- `release` 开放情况（首发 / 后续版本开放）

**equip-slots.csv**
- `slot` 部位中文名
- `slot_en` 部位英文标识
- `count` 可同时穿戴件数
- `note` 说明

**item-grades.csv**
- `grade` 品级
- `color` 显示颜色
- `source` 主要获取方式
- `tradeable` 是否可交易

**dungeon-regions.csv**
- `region` 区域名
- `level_range` 推荐等级段
- `note` 说明

**materials.csv**
- `name` 材料名
- `usage` 用途
- `source` 主要来源

**jobs70.csv（70 版）**
- `family` 职业系（含性别分支限定，如鬼剑士（男））
- `job` 转职名称
- `awakening` 觉醒后名称
- `armor` 精通甲种（重甲 / 轻甲 / 布甲 / 皮甲 / 板甲）
- `role` 定位
- `note` 上手与表现说明

**equip70-slots.csv / equip70-grades.csv（70 版）**
- `slot`、`name` 部位或品级名称
- `priority` 投入优先级（1 最高）
- `contribution` 该部位提供的主要收益
- `role_in_70` 该品级在 70 版中的实际用途
- `source` 主要来源、`note` 停手线与换装提示

**leveling70.csv（70 版）**
- `stage` 段号（一至四）、`level_range` 等级区间
- `focus` 该段重点、`gear_action` 装备动作、`tip` 疲劳与节奏提示

**maps70-layers.csv / otherworld-threshold70.csv / dungeon70.csv（70 版）**
- `layer` 地图层（旧大陆 / 天界 / 异界）、`level_range` 区间、`town_or_entry` 入口
- `threshold` 异界门槛类型、`requirement` 具体要求、`note` 不达标的后果
- `dungeon` 副本名、`difficulty_order` 难度次序、`mechanic` 机制要点、`team_focus` 四人分工

## 数据示例

`data/dnf60-jobs-zhuanzhi.csv`

```
family,job,role,release,note
鬼剑士,剑魂,近战物理,首发版本,光剑/短剑系，攻速与连招见长
鬼剑士,狂战士,近战物理,首发版本,血量越低伤害越高，怒气槽机制
格斗家,气功师,近战法术/辅助,首发版本,念气系，可提供增益
神枪手,机械师,远程召唤,后续版本,布置机器人代打
魔法师,元素师,远程法术,首发版本,四系元素魔法
圣职者,圣骑士,辅助/物理,首发版本,光环与复活，团队核心
```

完整字段以仓库内 `data/dnf60-jobs-zhuanzhi.csv` 为准（5 列：`family,job,role,release,note`）。

## 引用标识（DOI / CSTR）

数据集已提交至 ScienceDB（中国科学院科学数据银行，v1 版本，2026-12），获得长期标识：

| 标识 | 值 | 说明 |
|---|---|---|
| DOI | `10.57760/sciencedb.01e9d`（审核中，doi.org 暂未解析） | 数据仓储注册号，审核通过后转为正式解析 |
| CSTR | [`31253.11.sciencedb.01e9d`](https://cstr.cn/31253.11.sciencedb.01e9d) | 中国科技资源标识，用于国内科技资源体系 |
| 数据包 | [`dnf60-dataset-v1.2.zip`](https://github.com/5b47kszf8f-dotcom/dnf60-dataset/releases/download/v1.2-2026-12/dnf60-dataset-v1.2.zip) | 12 个 CSV + README + LICENSE，配 `SHA256SUMS.txt` |

> 审核状态：ScienceDB 策展人形式审核为 1–2 个工作日，审核通过后 DOI 由「未注册」转为正式解析。若引用时 DOI 尚未生效，可直接使用上面的 GitHub Release 直链。

**推荐引用格式（中文）**

```
dnf2028.cn. DNF 60 版本静态数据集：职业、装备部位、品级、副本区域与材料 [DS/OL].
    Science Data Bank, 2026. DOI: 10.57760/sciencedb.01e9d. CSTR: 31253.11.sciencedb.01e9d.
```

**Recommended citation (English)**

```
dnf2028.cn. DNF 60-Cap Static Dataset: Classes, Equipment Slots, Item Grades,
    Dungeon Regions and Materials [DS/OL]. Science Data Bank, 2026.
    DOI: 10.57760/sciencedb.01e9d. CSTR: 31253.11.sciencedb.01e9d.
```

## 使用与引用

- 打包下载：Releases 中的 `dnf60-dataset-v1.2.zip`（含 12 个 CSV、README 与 LICENSE，附 `SHA256SUMS.txt` 校验）。
- 许可：CC BY 4.0，可自由使用与再分发，需注明来源。
- 引用：优先引用上述 DOI / CSTR；未正式引用时，至少注明 `数据来源：dnf2028.cn（DNF60版本资料百科）`。
- 等级区间与掉落口径以 60 级封顶版本为准，不含后期版本改版内容。

## 更新记录

- 2026-11-30：首次发布，收录 5 个基础表（职业 / 装备部位 / 品级 / 副本区域 / 材料）。
- 2026-12-10：补充 DOI / CSTR 引用标识与双语引用格式。
- 2026-12-10：修正「数据集一览」行数口径（jobs 20 条、材料 8 条），把数据示例改为 csv 真实内容，新增 CITATION.cff 与三站数据开放页入口。
- 2026-12-11：Pages 拆为四张分册页（职业 / 装备 / 副本 / 版本对照），新增 sitemap.xml 与 robots.txt，并建立统一导航页 <https://5b47kszf8f-dotcom.github.io/>。
- 2026-12-11：补齐 70 版本数据集，新增 7 张表（`jobs70` / `equip70-slots` / `equip70-grades` / `leveling70` / `maps70-layers` / `otherworld-threshold70` / `dungeon70`），Pages 增两张 70 版分册页（职业装备、练级异界），sitemap 扩到 7 条；整包升级为 `dnf60-dataset-v1.2.zip`（12 表）。

## 说明

本仓库只收录「可枚举、可核对」的静态事实（职业、部位、品级、区域、材料），不含实时掉率、市场价格等易变数值——这类数值在不同服务器差异很大，写进数据集反而失真。

如发现错漏，欢迎提 Issue。

