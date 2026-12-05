# 求职作战计划 · Job Search Battle Plan

面向应届生与毕业 1-3 年求职者的求职陪跑技能：先给岗位/渠道/节奏全景，由用户自选方向，再收窄为可执行的 90 天作战计划，覆盖自我认知盘点、投递无回音诊断、面试陪练与谈薪决策。

## 安装

把 `job-search-battle-plan.skill` 拖入 TeleAgent 技能区，或解压后放到 `skills/job-search-battle-plan/`。

## 内容

- `SKILL.md` — 定位、三条硬规则、八阶段工作流
- `references/panorama.md` — 岗位族、渠道、节奏与风险全景
- `references/self-audit.md` — 经历切片题库与能力标签映射
- `references/salary-offer.md` — 薪资锚定、可接受线与谈薪话术
- `references/diagnosis.md` — 回音率分层与投递诊断树
- `scripts/plan_builder.py` — 生成带日期的 90 天作战计划

## 用法

直接说人话即可触发：

- 「帮我做一份求职计划」
- 「我投了 20 份，一个回复都没有」
- 「明天面试，帮我准备一下」
- 「拿到两个 offer，不知道选哪个」

## 生成计划前会先问你五件事

技能不会一上来就套模板。以下五项缺一项，它会先问，问不清不生成：

1. 届别 / 毕业时间 | 2. 目标城市 | 3. 有无实习 | 4. 主作品 | 5. 每周能投几份

## 输出格式

默认在对话里给周计划表格，不生成文件。需要 `.docx` / `.pdf` 时直接说「给我 Word」「要打印」，技能会先生成 Markdown 再转换。

## 脚本

```bash
python scripts/plan_builder.py --input plan.json
python scripts/plan_builder.py --input plan.json --out 作战计划.md
```

`plan.json` 必填：`start_date`、`target_roles`、`cohort`、`city`、`internship`；可选：`weekly_applications`、`channels`、`daily_minutes`。

缺 `cohort` / `city` / `internship` 时脚本会直接报错，不会用默认值蒙混。

## 边界

不代写虚构经历、不承诺录用率、不推荐付费内推与培训贷、不代用户投递或发送对外消息。