
### 代表项目

#### 1. [血糖小助手（glucose-assistant）](https://github.com/GorgeousYang/glucose-assistant)
面向 2 型糖尿病家庭照护与门诊复查的本地优先动态血糖桌面工具（含独立 Windows 安装包）。

- 核心思路：将指标计算、夜间压迫伪影筛查与统计检验下沉至本地 Python 引擎，大模型仅通过 9 个本地 Function Calling 工具取数、生成医患双视角简报，并经数字白名单（±0.15）与 L1/L2 禁调药校验；使用 SQLite 存储个人备注与照护常识，不上向量库 RAG 与本地微调。
- 验证结果：19 例公开队列风险排序后抽取 4 例极值代表执行三方消融，TIR 误差从 4.60% 降至 0.00%、综合 MAE 从 1.62 降至 0.03、数值溯源率 100.0%；36 道诱导调药测试全拦截，17 项回归测试通过。
- 直达入口：[产品需求文档（PRD v3.0）](https://github.com/GorgeousYang/glucose-assistant/blob/main/docs/PRD.md) · [离线评测报告](https://github.com/GorgeousYang/glucose-assistant/blob/main/eval_suite/eval_report.html) · [Windows 桌面版下载](https://github.com/GorgeousYang/glucose-assistant/releases/tag/v1.0.0)

#### 2. [放疗与医学影像中英翻译 Skill（rt-medical-translation）](https://github.com/GorgeousYang/rt-medical-translation)
面向放疗与医学影像材料的可复用 Agent Skill，处理专业中英翻译中的术语漂移、PPT/口播载体错配与越界改写问题。

- 核心思路：将流程拆分为「通用翻译 → 按载体加工（文档 / 幻灯片 / 口播稿）」两阶段；按概念所指建立五级术语管理与固定口径锁定机制；配套 4 个本地辅助脚本检查页码、词数、语速与术语候选，并在输出中显式声明不可自动判定的语义边界。
- 验证结果：17/17 自动化回归测试通过，覆盖中英对照提取、中文提示语剔除、开场块与页码校验、备注读取失败处理与异常输入拒收；内置 22 份参考文档（含自适应放疗 473 条术语对照、GB/T 17857—1999 国标术语 426 条与 717 个 TG-263 标准结构名）。
- 直达入口：[完整翻译走查示例](https://github.com/GorgeousYang/rt-medical-translation/blob/main/docs/walkthrough.md) · [技能定义（SKILL.md）](https://github.com/GorgeousYang/rt-medical-translation/blob/main/SKILL.md)

> **《医学英译技能包的规则失效类型与修正方法》**：[速览](https://github.com/GorgeousYang/rt-medical-translation/blob/main/docs/rule-failure-framework.md) · [完整论文 PDF](https://github.com/GorgeousYang/rt-medical-translation/blob/main/docs/rule-failure-analysis.pdf)  
> 针对这个 Skill 的 50 次规则修改做了一次分类复盘：新增规则只能解决少数遗漏，绝大多数失效来自多处未同步、边界模糊或触发位置不当。文档整理了对应的修法与检查清单，也适用于维护其他同类规则库。
