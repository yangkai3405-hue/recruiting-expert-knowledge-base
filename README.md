# Recruiting Expert Knowledge Base

> 面向招聘、HR、猎头和用人经理的开源知识库。  
> 目标是把“懂一点招聘”变成“能看懂流程、能设计面试、能谈薪、能协作”。

## 这是什么

这是一个招聘与 HR 工作知识库，重点覆盖：

1. **HR 三支柱**：HRBP、COE、SSC 的分工、协作和落地
2. **候选人面试体系**：技术面试、业务面试、HR面试的设计与评估
3. **候选人薪酬谈判**：谈判框架、场景策略、总薪酬包和话术
4. **结构化招聘实践**：岗位拆解、人才 mapping、简历评估、面试校准
5. **合规与公平性**：偏见控制、薪资透明、AI 风险和候选人体验

## 快速开始

### 1. 如果你是 HR / 招聘初学者
推荐按 3 天路径学习：

1. **Day 1**：读 `knowledge-base/hr-three-pillars/01-what-is-hr-three-pillars.md`
2. **Day 2**：读 `knowledge-base/interviewing/01-interview-types-and-boundaries.md`
3. **Day 3**：下载 `docs/pdfs/候选人薪酬谈判实战手册.pdf`，结合实际岗位练习

### 2. 如果你要马上设计一场面试
1. 打开 `knowledge-base/interviewing/templates/interview-loop-plan.md`
2. 填写能力矩阵、轮次安排和面试官分工
3. 使用 `templates/interview-scorecard.md` 做统一评分
4. 用 `templates/interviewer-training.md` 给面试官做前置说明

### 3. 如果你要解决候选人谈薪问题
1. 打开 `docs/pdfs/候选人薪酬谈判实战手册.pdf`
2. 先读“谈判前的三张地图”
3. 再按候选人类型查找对应策略
4. 使用“总薪酬包”设计 Base / Bonus / Sign-on / Equity / Title 的组合方案

### 4. 如果你要理解 HR 三支柱
1. 先读 `01-what-is-hr-three-pillars.md`
2. 再读 `02-hrbp-role.md`、`03-coe-role.md`、`04-ssc-role.md`
3. 最后看 `05-collaboration-workflows.md` 和 `templates/three-pillar-raci.md`

## 仓库结构

```text
.
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── docs/
│   ├── README.md
│   └── pdfs/
│       ├── HR三支柱招聘视角入门教材.pdf
│       ├── HR三支柱知识卡片.pdf
│       ├── HR三支柱详细讲解版.pdf
│       └── 候选人薪酬谈判实战手册.pdf
└── knowledge-base/
    ├── hr-three-pillars/
    │   ├── 01-what-is-hr-three-pillars.md
    │   ├── 02-hrbp-role.md
    │   ├── 03-coe-role.md
    │   ├── 04-ssc-role.md
    ├── 05-collaboration-workflows.md
    │   ├── 06-beginner-learning-path.md
    │   ├── 07-failure-modes.md
    │   ├── governance/
    │   └── templates/
    └── interviewing/
        ├── 01-interview-types-and-boundaries.md
        ├── 02-interview-methods.md
        ├── 03-hr-role-and-assessment.md
        ├── 04-interview-process-design.md
        ├── 05-post-interview-decision.md
        ├── governance/
        └── templates/
```

## 内容清单

### 1. HR 三支柱
- `01-what-is-hr-three-pillars.md`：三支柱是什么、和六大模块的区别
- `02-hrbp-role.md`：HRBP 的职责、日常工作和能力要求
- `03-coe-role.md`：COE 的专业设计职责
- `04-ssc-role.md`：SSC 的事务交付和分层服务
- `05-collaboration-workflows.md`：三支柱如何协作、RACI、场景分工
- `06-beginner-learning-path.md`：小白 90 天学习路径
- `07-failure-modes.md`：常见失败模式和反模式
- `templates/three-pillar-raci.md`：三支柱责任分工表
- `templates/role-cards.md`：角色卡
- `templates/scenario-cards.md`：场景演练卡
- `templates/90-day-learning-plan.md`：90 天学习计划

### 2. 面试体系
- `01-interview-types-and-boundaries.md`：技术 / 业务 / HR 面试的区别
- `02-interview-methods.md`：结构化面试、行为面试、情景面试、Case、Panel
- `03-hr-role-and-assessment.md`：HR 在面试中的职责和评估点
- `04-interview-process-design.md`：轮次设计、岗位族流程、面试官手册
- `05-post-interview-decision.md`：评分、校准和录用决策
- `templates/interview-loop-plan.md`：面试流程设计表
- `templates/interview-scorecard.md`：结构化评分表
- `templates/hr-interview-guide.md`：HR 面试提纲
- `templates/interviewer-training.md`：面试官培训清单

### 3. 可打印 PDF
- `HR三支柱招聘视角入门教材.pdf`：给非 HR 背景的人 2-3 天看懂三支柱
- `HR三支柱知识卡片.pdf`：快速复习卡片
- `HR三支柱详细讲解版.pdf`：带案例、解析和自测的教材型版本
- `候选人薪酬谈判实战手册.pdf`：薪酬谈判完整手册

## 常见使用场景

| 场景 | 推荐文件 |
|---|---|
| 我要理解 HR 三支柱 | `01-what-is-hr-three-pillars.md` |
| 我要设计面试流程 | `interview-loop-plan.md` |
| 我要统一面试评分 | `interview-scorecard.md` |
| 我要培训面试官 | `interviewer-training.md` |
| 我要做 HR 面试 | `hr-interview-guide.md` |
| 我要谈候选人薪酬 | `候选人薪酬谈判实战手册.pdf` |
| 我要理解 HRBP / COE / SSC 边界 | `02-hrbp-role.md` / `03-coe-role.md` / `04-ssc-role.md` |
| 我要复盘招聘失败 | `07-failure-modes.md` |

## 贡献

欢迎提交 Pull Request。  
可以补充：

- 更多岗位族面试题库
- 实战案例
- 人才 mapping 模板
- 薪酬谈判话术
- 偏见控制和合规检查清单

请先阅读 `CONTRIBUTING.md` 和 `CODE_OF_CONDUCT.md`。

## License

MIT License. See [LICENSE](LICENSE).

## Notes

- 本仓库是通用知识库，不包含候选人简历、内部 JD、客户数据或公司内部资料
- 不是法律意见
- 涉及具体公司、地区或案件时，请咨询专业顾问
