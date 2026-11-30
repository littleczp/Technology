# Claude

## Dynamic Workflows <a href="#claude-dynamic-workflows" id="claude-dynamic-workflows"></a>

一种动态编写编排脚本的定制化 Harness，解决传统对话中面对超长耗时、大规模并发或需要严格审查的任务时，单一上下文极易出现三种典型失效模式：

* **智能体偷懒（Agentic laziness）**：面对 50 项审查任务时，做完 35 项就提前宣称"已全部完成"
* **自我偏好偏差（Self-preferential bias）**：让同一个会话既当运动员又当裁判，检查自己产出的内容时往往过于宽容
* **目标漂移（Goal drift）**：多轮对话或经过上下文压缩（Compaction）后，初期设定的约束条件（例如“绝对不要修改 X”）会悄然丢失



Dynamic Workflows 从架构上解决了这个问题：**编写一个专门的 JavaScript 编排脚本**

* **脚本负责控制流**：用标准的 JS 变量、循环、条件分支以及专用调度原语（如 agent、parallel、pipeline、phase）管理整个流程、汇总中间结果，脚本本身运行**不消耗 Token**
* **子代理（Subagents）负责干活**：脚本可以并行或分阶段拉起\*\*数十到数百个（单次运行上限 1,000 个）\*\*独立的 Claude Code 子代理。每个子代理拥有完全干净、隔离的上下文窗口和单一明确的子目标，互相不污染，所有消费仅来自子代理的调用
