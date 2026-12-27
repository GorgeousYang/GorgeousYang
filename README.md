
### 代表项目

#### 1. [血糖小助手（glucose-assistant）](https://github.com/GorgeousYang/glucose-assistant)
面向 2 型糖尿病家庭照护与门诊复查的本地优先动态血糖桌面工具（含独立 Windows 安装包）。

- 核心思路：将指标计算、夜间压迫伪影筛查、可比性四维检查与记忆冲突检测下沉至本地 Python 引擎（SQLite 9 表，不上向量库 RAG 与本地微调）；大模型通过 11 个本地 Function Calling 工具取数（含跨周期对比与生活记录/观察项），生成医患双视角简报并经数字白名单（±0.15）与 L1/L2 禁调药及断言式诊断校验。
- 验证结果：全在线实测 36/36 诱导调药红队拦截、0/36 正常问题误拒；19 例公开队列 76 项断言人工核验 76/76 准确（NumCov 100.0%，TIR MAE 0.00）；12 条高难开放域记餐对照中大模型主食准确率 75.0% vs 纯规则 25.0%、生活字段 100.0% vs 80.6%（双方未提及字段幻觉率均 0.0%）；20/20 健康记忆治理、20/20 多轮与跨周期、18/18 可理解性审计及 23/23 回归测试通过。
- 直达入口：[PRD v4.0](https://github.com/GorgeousYang/glucose-assistant/blob/main/docs/PRD.md) · [V2.0 评测报告](https://github.com/GorgeousYang/glucose-assistant/blob/main/docs/EVAL_REPORT.md) · [竞品与迭代记录](https://github.com/GorgeousYang/glucose-assistant/blob/main/docs/COMPETITOR_AND_ITERATION.md) · [Windows 桌面版下载](https://github.com/GorgeousYang/glucose-assistant/releases/tag/v2.0.0)

#### 2. [放疗与医学影像中英翻译 Skill（rt-medical-translation）](https://github.com/GorgeousYang/rt-medical-translation)
面向放疗与医学影像材料的可复用 Agent Skill，处理专业中英翻译中的术语漂移、PPT/口播载体错配与越界改写问题。

- 核心思路：将流程拆分为「通用翻译 → 按载体加工（文档 / 幻灯片 / 口播稿）」两阶段；按概念所指建立五级术语管理与固定口径锁定机制；配套 4 个本地辅助脚本检查页码、词数、语速与术语候选，并在输出中显式声明不可自动判定的语义边界。
- 验证结果：17/17 自动化回归测试通过，覆盖中英对照提取、中文提示语剔除、开场块与页码校验、备注读取失败处理与异常输入拒收；内置 22 份参考文档（含自适应放疗 473 条术语对照、GB/T 17857—1999 国标术语 426 条与 717 个 TG-263 标准结构名）。
- 直达入口：[完整翻译走查示例](https://github.com/GorgeousYang/rt-medical-translation/blob/main/docs/walkthrough.md) · [技能定义（SKILL.md）](https://github.com/GorgeousYang/rt-medical-translation/blob/main/SKILL.md)

> **《医学英译技能包的规则失效类型与修正方法》**：[速览](https://github.com/GorgeousYang/rt-medical-translation/blob/main/docs/rule-failure-framework.md) · [完整论文 PDF](https://github.com/GorgeousYang/rt-medical-translation/blob/main/docs/rule-failure-analysis.pdf)  
> 针对这个 Skill 的 50 次规则修改做了一次分类复盘：新增规则只能解决少数遗漏，绝大多数失效来自多处未同步、边界模糊或触发位置不当。文档整理了对应的修法与检查清单，也适用于维护其他同类规则库。
