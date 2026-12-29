# DailyRecord

个人工作记录库：日报、周报与个人笔记。

## 目录结构

```
DailyRecord/
├── daily/          # 日报，按 年/月 分层，一天一篇
├── weekly/         # 周报，按 年 分层，一周一篇
├── notes/          # 个人记录/工作笔记，按主题组织
│   ├── projects/   # 项目复盘、会议纪要
│   ├── learning/   # 学习笔记
│   └── ideas/      # 想法、随感
├── templates/      # 日报/周报模板
└── assets/         # 图片等附件，按年份存放
```

## 写作约定

- **日报**：路径 `daily/YYYY/MM/YYYY-MM-DD.md`，从 `templates/daily.md` 复制。
- **周报**：路径 `weekly/YYYY/YYYY-Www.md`（ISO 周号，如 `2026-W53`），每周从本周日报汇总，模板见 `templates/weekly.md`。
- **笔记**：存放于 `notes/` 对应主题目录，文件名用主题命名（如 `notes/projects/xxx复盘.md`），文首注明日期。
- **附件**：图片等放 `assets/YYYY/`，文中用相对路径引用。

## 日常流程

1. 每天：复制日报模板，填写「今日完成 / 问题与风险 / 明日计划」。
2. 每周末：汇总本周日报，填写周报。
3. 提交：`git add -A && git commit -m "daily: 2026-12-29" && git push`