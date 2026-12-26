# 变更记录

## 1.2.0 (2026-12-26)

### 协议变更
- 开源协议由标准 MIT 变更为 **MIT + NO CLAUDE License (MITNC-1.0)**（见 `LICENSE`），限制将本规范及其实质性部分用于 Anthropic Claude 模型或服务（仅对本版本及后续提交生效）

### Schema
- 规范版本号与 `$id` 升级至 `1.2`（`https://qodes.cn/schema/survey/v1.2`）
- 新增顶层 `validationRuleSpec`：用于自然语言描述提交时的内容质量与语义校验规则（如防敷衍、答非所问），有值即在提交时执行，与 `ruleExecutable`、`ruleResultRequired` 解耦
- 补充 `literalRuleSpec`、`ruleExecutable`、`ruleResultRequired` 的边界说明：明确执行评估规则保存数据时不触发 `validationRuleSpec`，且评估保存流程与校验规则相互独立

## 1.1.0 (2026-11-25)

### Schema
- 规范版本号升级至 `1.1`
- 新增顶层 `settings` 运行配置集合：支持开放时间窗口（`startAt` / `endAt`）、未开始/截止自定义提示与行为（`beforeStartMessage` / `afterEndAction` / `afterEndMessage`）、访问口令与匿名控制（`accessPassword` / `passwordHint` / `disallowAnonymous`）、提交限额与重入策略（`maxRecordsPerUser` / `totalSubmitLimit` / `reenterAction`）及自定义提交成功提示（`submitSuccessMessage`）
- 新增下拉选择问题类型 `select`（目前共支持 15 种问题类型）
- 问题字段新增 `shortTitle`（移动端/表头短标题）、`unique`（全表唯一性校验）、`readOnly`（只读展示控制）及 `roles`（`list` / `query` / `identity` 数据列表与检索角色标记）
- 为选择题 `options` 增加 `uniqueItems: true` 选项去重校验
- 完善 `literalRuleSpec` 规则说明：明确指定存放 AI 评估结果的目标字段默认具备只读属性（`readOnly=true`）

## 1.0.0 (2026-10-28)

首个公开版本。

### Schema
- 定义问卷标题、描述、问题列表的顶层结构
- 支持问题类型：text / textarea / integer / decimal / select / radio / checkbox / email / phone / date / datetime / yesno / row / column / matrix / grid
- 支持容器嵌套（row / column / grid / matrix）
- 支持 AI 评估规则配置（literalRuleSpec / ruleExecutable / ruleResultRequired）
- 支持渐进式填写和随机排序

### 脚本参考
- 支持 ASSERT / DISABLES / HIDEROWS / HIDES / JUMPS / RANGE / REPEAT 命令
- 支持算术、字符串、日期时间、其他四类函数
- 支持算术、逻辑、关系三类操作符
