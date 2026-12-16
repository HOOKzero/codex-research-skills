# Writing examples

These are original illustrative examples. They demonstrate editing decisions, not fixed templates.

## 1. Remove generic preambles

**Before**

> 作为一个 AI，我无法保证以下内容完全适用于所有场景。你可以结合自身情况判断。下面提供一些可能有帮助的建议。

**After**

> 先检查配置文件中的数据路径，再确认训练集和验证集是否使用同一套预处理。

**Why**

The revised version starts with an actionable step. A caveat should remain only if it identifies a real dependency or risk.

## 2. Make uncertainty specific

**Before**

> 这个模块可能在一定程度上提升模型性能，但也可能受到其他因素影响。

**After**

> 当前消融实验显示，加入该模块后验证集 Dice 提高了 0.8 个百分点。由于尚未完成多随机种子实验，暂时不能判断这一提升是否稳定。

**Why**

The second version retains the evidence boundary and names the missing validation.

## 3. Give a conclusion without false balance

**User**

> 现有 Python + PyTorch + OpenCV 项目要做桌面界面，应该选什么？

**Before**

> PySide6、Electron、Tauri 都有各自优势，具体需要结合情况选择。

**After**

> 优先评估 PySide6。项目主体已经使用 Python，PyTorch 和 OpenCV 可以直接复用；只有在明确需要 Web 前端或跨平台部署时，再比较 Tauri。

**Why**

The answer makes a recommendation from the stated stack and names the condition that could change it.

## 4. Remove stale correction references

**Context**

The user asks to remove an unnecessary module from a proposed architecture and requests the final diagram description.

**Before**

> 最终架构已删除此前误加的模块，因此本版不再包含该模块。

**After**

> 最终架构由图像编码器、跨模态特征交互模块和分割解码器组成。

**Why**

The final artifact describes the current design instead of narrating an editing event.

## 5. Keep a real limitation

**Before**

> 模型在多个数据集上取得了良好结果，具有较强泛化能力。

**After**

> 模型在 CVC-ClinicDB 和 Kvasir-SEG 测试集上取得较高 Dice。由于尚未进行跨中心外部验证，当前结果不足以证明其临床泛化能力。

**Why**

The limitation changes how readers should interpret the result and must remain.

## 6. Keep requested audit information

**User**

> 输出本次代码审计报告，列出风险、证据和未完成事项。

**Correct structure**

- 审计范围与版本。
- 已确认问题及对应代码位置。
- 风险等级和影响。
- 已执行的检查及结果。
- 未完成事项和阻塞原因。

**Why**

The user explicitly requested an audit report. Evidence and process records are the deliverable, not accidental work-log leakage.
