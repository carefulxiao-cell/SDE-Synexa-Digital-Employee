# Synexa 数字员工体系资料仓

> 品牌：Synexa | 当前版本：V.1.2 | 建构阶段：Step 2（单一试点宪法制定）

本仓库是 Synexa 生态数字员工体系的**唯一权威资料来源（Single Source of Truth）**，所有数字员工的宪法文件、试点启动卡、工具规范均在此统一管理与版本控制。

---

## 目录结构

```
Synexa/
├── 00-governance/          # 治理层：整体宪法、基本法、建构方法论（母法）
├── 01-layer1-foundation/   # Layer 1 岗位子法：公司基础服务层各岗位宪法
├── 02-layer2-platform/     # Layer 2 岗位子法：业务平台层各岗位宪法
├── 03-pilot-cards/         # 试点启动卡：各岗位的试点启动卡（Step 2 产物）
├── 04-tools/               # 工具系统规范：各工具系统的设计说明与接口规范
├── 05-assets/              # 资产文件：图表、流程图、视觉资产
└── docs/                   # 历史版本归档（只读，不作为权威来源）
```

---

## 核心文件索引

| 文件 | 路径 | 说明 |
| :--- | :--- | :--- |
| 总蓝图 V.1.2 | `00-governance/Synexa_DigitalEmployee_MasterBlueprint_V1.2.md` | 双层架构、岗责体系、工具规划 |
| 基本法及附件集 V.1.2 | `00-governance/Synexa_DigitalEmployee_Attachments_V1.2.md` | 基本法、映射总表、模板编号清单 |
| 建构方法论 V.1.2 | `00-governance/Synexa_DigitalEmployee_BuildMethodology_V1.2.md` | 六步建构方法论 |
| 数字战略推演官试点卡 V.1.2 | `03-pilot-cards/Synexa_PilotCard_StrategicSimulator_V1.2.md` | 第一个试点岗位的专属子法 |

---

## 版本管理规范

- **主版本（V.x.0）**：整体宪法的重大结构性变更，需经 Step 5 正式流程。
- **次版本（V.x.x）**：岗位子法补丁或附件更新，经复盘后提交。
- **提交规范**：`[层级][岗位] 动作 - 说明`，例如 `[L1][战略推演官] Update - 补丁：增加RVM强制校验规则`

---

## 当前建构进度

- [x] Step 1：整体宪法制定（V.1.2 完成）
- [ ] Step 2：单一试点宪法制定（数字战略推演官，进行中）
- [ ] Step 3：单一试点实战测试
- [ ] Step 4：单一试点宪法补丁完善
- [ ] Step 5：整体宪法补丁完善
- [ ] Step 6：逐步单点搭建
