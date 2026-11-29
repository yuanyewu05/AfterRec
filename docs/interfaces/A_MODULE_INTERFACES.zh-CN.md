# A 模块与 B、C 及平台接口约定

**接口状态：** 拟议，待双方确认。本文补充 A 的调用和转换规则；现有类型、训练与加载沿用[共享协议](https://github.com/zhang-haichao/AfterRec/blob/main/docs/contracts/INTERFACES.md)，不表示新增接口已经实现。

## 1. 对接场景

主流程：**C 先生成初始行为 → A 转换、检查、固定切分 → 训练并保存 SASRec → 选择 sequence_id 查历史 → A 返回 Top-K → C 展示或进行后续购物模拟。** C 初始模拟可用固定商品列表或已有基线，不依赖本次尚未训练的 SASRec。后续轨迹只有明确选择并创建新数据版本后才进入训练。

遗忘流程：**A 的 Original 与原 Train → B 冻结 Forget / Retain → A 用 Retain 重建样本、从头训练 → B 登记 Retrain → 静态评测比较模型。**

对照 [B 的 PR #11](https://github.com/zhang-haichao/AfterRec/pull/11)，保留其 `train/load/unlearn` 调用。对照 [C 的 PR #10](https://github.com/zhang-haichao/AfterRec/pull/10)，保留 C 的商品环境与轨迹职责；其当前用户 ID 取榜与本稿序列入口尚不一致，需要共同修改，不能视为已对接。

## 2. 调用方式与输入输出

以下是拟议 Python 服务；页面通过平台 HTTP 层调用。平台负责上传与路由，A 接收文件引用并处理业务。服务调用显式指定模型，不能依赖全局“最后加载的模型”。

- `dataset_ref`：`dataset_id + version`；数据版本不可被后续导入覆盖。
- `sequence_ref`：`dataset_id + version + sequence_id + history_ref`。页面可只选序列编号，但 A 必须解析并返回本次实际使用的不可变 `history_ref`；评测必须显式指定它。
- `model_name`：算法，如 SASRec；`model_id`：一次训练的具体模型；`run_id`：任务编号。外部字符串 ID 与 RecBole 内部整数 ID 分开，映射随产物保存。

**与 C：轨迹转数据、按序列推荐、榜单转商品**

| 功能 / 接口或产物 | 输入参数 | 输出结果 | 提供方 / 调用方 |
| --- | --- | --- | --- |
| 原始轨迹 `exportTrace()`（C 已有原型） | 当前购物会话 | `afterrec.objects.v1` JSON，含商品快照和有序操作 | C 提供；平台保存，A 经明确导入后使用 |
| 轨迹转换 `import_agent_trace(file_ref, extraction_spec)` | 轨迹引用；动作映射、会话边界、时间规则 | 标准化数据版本、序列清单、提取/排除报告和原轨迹引用 | A 提供，平台调用；新增拟议 |
| 预览/导入 `preview_dataset(file_ref)`、`import_dataset(file_ref, mapping, cleaning)` | CSV/TSV/.inter 文件；字段映射与清洗规则 | 前 10 条、问题；`dataset_ref`、统计与质量报告 | A 提供，C/平台调用 |
| 序列查询 `list_sequences(dataset_ref, query, cursor, limit)`、`get_sequence(sequence_ref)` | 数据版本、搜索/分页；或序列引用 | 列表；有序商品、来源点击 ID、历史引用与用户元信息 | A 提供，C/平台/评测调用 |
| 推荐 `recommend_sequence(model_id, sequence_ref, top_k, options)` | 具体模型、序列、K、候选/过滤设置 | `ranking_id`、模型/序列/历史引用、商品 ID、名次、分数、实际条数 | A 提供，C/平台调用 |
| 商品资料 `get_items(dataset_ref, item_ids)` | 数据版本与商品列表 | 已有名称、图片、类别、价格及缺失字段 | A 数据服务提供，平台/C 调用；资料由 C 或数据源提供 |
| 榜单适配 `build_agent_products(ranking_id)` | 已保存的榜单编号 | 保持顺序的 `products[]`，或明确的缺失字段报告 | A 适配层提供，平台调用 |
| 启动购物 `beginAgent({products})`（C 已有原型） | 适配后的商品数组 | 新会话首个观察；后续由 C 的 `observe/act` 执行动作 | C 提供，平台调用；A 不实现购物环境 |

**轨迹提取规则。** 默认一场会话一个 `sequence_id`，同一用户的不同会话不拼接。拟仅提取成功点击/打开商品的事件；滚动、返回、评价和失败动作不自动作为训练点击，实际动作名称由 `extraction_spec` 按 C 的格式映射。保留轨迹版本、来源与 `synthetic` 标记。

C 如无事件 ID，A 按固定的“来源文件标识＋会话标识＋原事件序号”生成稳定 `interaction_id`，并保存回查关系；重复导入同一事件不能再次计数。真实时间统一成 UTC Unix 秒，相同时间用 `event_order` 排序。没有时间或会话标识时返回待补字段；不将伪造时间当作真实时间。仅有顺序的合成实验需显式约定时间策略并标注来源。

C 的原始 JSON 无需被强行改成 CSV；A 保存原文件并输出标准化事件。例如：

```csv
interaction_id,sequence_id,user_id,item_id,timestamp,event_order
x001,s001,u001,I1,1704067200,1
x002,s001,u001,I2,1704067260,2
x003,s001,u001,I3,1704067320,3
```

**推荐请求与返回示例（字段为拟议，分数不是实测）：**

```json
{"model_id":"sasrec-original-01","sequence_ref":{"dataset_id":"agent-clicks","version":"v1","sequence_id":"s001","history_ref":"hist-s001-03"},"top_k":2,"options":{"filter_seen":true}}
```

```json
{"ranking_id":"rank-01","model_id":"sasrec-original-01","dataset_ref":{"dataset_id":"agent-clicks","version":"v1"},"sequence_id":"s001","history_ref":"hist-s001-03","requested_k":2,"returned_k":2,"items":[{"item_id":"I8","rank":1,"base_score":2.31},{"item_id":"I6","rank":2,"base_score":1.87}]}
```

**与 C 的字段衔接：** `item_id → id`、商品资料 `title/name → name`、`price → price`；价格必须为非负数。`rank/base_score` 保存在原榜单，不能被 Agent 星级评价覆盖。`build_agent_products("rank-01")` 补齐资料后交给 C 的调用形式如下；示例商品资料同样为虚构值。

```json
{"products":[{"id":"I8","name":"摄影包","price":99},{"id":"I6","name":"存储卡","price":59}]}
```

必需的名称或价格缺失时不自动跳过商品、不填虚假值，返回缺失报告，补齐后再启动。平台关联 `simulation_run_id、ranking_id、model_id、sequence_ref`，一场会话冻结原始榜单；新历史或新会话才能重新取榜。

**与 C 现有调用的兼容：** `recommend(user_id, top_k, state)` 继续属于现有共享协议。首轮拟由平台改为调用序列服务，再从响应中取 `items`；如保留旧入口，只能在明确指定数据版本、序列及历史后适配，不能因一个用户有多个会话而随意选一条。此调整及“C 先交初始数据”须 C 确认，本文不宣称 C 已实现。

**与 B：保持已有训练协议，明确 Retain 与新模型交付**

| 功能 / 接口 | 输入参数 | 输出结果 | 调用方 |
| --- | --- | --- | --- |
| 训练来源 `get_training_bundle(model_id)` | 原模型编号 | 原 `DatasetRef/SplitRef`、Train 清单、完整配置、检查点、映射及校验引用 | B 调用 A |
| 点击查询 `get_interactions(split_id, subset, cursor, limit)` | 原切分、Train/Valid/Test、分页 | 原始点击及 `interaction_id/sequence_id`、下一页游标 | B/评测调用 A |
| 重训 `Recommender.train(dataset, split, config)`（沿用） | 原数据引用、Retain 派生切分、从头训练配置 | 新 `ModelArtifact`；其训练任务关联实际输入及样本审计文件 | B 调用 A |
| 加载 `Recommender.load(artifact)`（沿用） | 指定 `ModelArtifact` | 在该推荐器实例完成加载，返回 `None` | B/评测调用 A |
| 新模型登记 `register_model_artifact(artifact, provenance)` | B 返回的模型、训练任务、原模型/请求关系 | 校验/重载报告和可用 `model_id` | B/平台调用 A；不同于登记模型算法代码 |
| 遗忘编排 `UnlearningMethod.unlearn(original, request, config)`（沿用） | Original、冻结的 `ForgetRequest`、方法配置 | 可重载、可追溯的新 `ModelArtifact` | 运行器调用 B，A 不实现该算法 |

`ForgetRequest` 引用原 `split_id`，包含 `request_id、forget_manifest_uri、retain_manifest_uri、seed`。B 校验 Forget 与 Retain 互斥且合起来等于原 Train。派生 `SplitRef` 使用新编号，Train 指向 `retain_manifest_uri`，Valid/Test 沿用原目标清单，保存原切分来源。

A 沿用原序列边界、窗口、排序和 ID 映射，重建 Retain 历史与下一商品标签，用新权重和新优化器训练。例：`I1→I2→I3→I4` 删除 I2 的那次点击后，`[I1]→I2` 消失，`[I1,I2,I3]→I4` 改为 `[I1,I3]→I4`；按点击 ID 删除，不是删除商品全部出现。无足够历史的样本报告排除原因，不重新编码 ID。

返回模型沿用 B 的 `ModelArtifact` 字段：`model_id、dataset_id、split_id、model_name、checkpoint_uri、id_mapping_uri、config、parent_model_id、forget_request_id`。完整模型配置、实际数据版本和 `run_id` 随登记记录保留。确认产物可重载、映射一致、Original 文件未变后才标为可用；相同 `model_id` 重复登记只可指向相同产物，不得覆盖。

B 的 `POST /api/v1/unlearning-runs` 和 `GET /api/v1/unlearning-runs/{run_id}` 由平台/B 按其 PR 维护；A 提供底层训练服务，不再另建一套遗忘接口。

**与 HTML 对应的数据、模型和训练服务**

| 功能 / 接口 | 输入参数 | 输出结果 | 调用方 |
| --- | --- | --- | --- |
| 样板下载 `get_template(kind, model_name)` | 数据/模型样板类型；可选算法名 | ZIP/CSV 文件引用、字段和说明 | A 页面 |
| 数据管理 `list_datasets(query, cursor, limit)`、`get_dataset(dataset_ref)`、`get_quality_report(dataset_ref)` | 搜索/分页或数据版本 | 列表、用户/商品/序列/交互数、前 10 条、来源或质量报告 | 平台/A/B/C |
| 删除数据 `delete_dataset(dataset_ref)` | 数据版本 | 引用删除结果；有任务/模型依赖则拒绝 | A 页面 |
| 固定切分 `create_split(dataset_ref, split_spec)`、`get_split(split_id)` | 数据版本、时间顺序比例/留出规则、seed；或切分编号 | 固定切分、目标/历史清单、数量及短序列处理报告 | 平台/训练/B/评测 |
| 模型库 `list_models(query)`、`get_model_spec(model_name)` | 搜索词或算法名 | 原理、来源、输入要求、就绪状态、参数及可用指标说明 | A 页面 |
| 模型登记 `register_model(file_ref, model_spec)`、`validate_model(model_name)` | .py/ZIP 引用、类名/配置/依赖 | 待适配记录；训练/保存/加载/打分验证报告 | A 页面/维护者；外部代码执行后续开发 |
| 删除模型登记 `delete_model(model_name)` | 算法登记名 | 删除/停用结果，不删除 RecBole 源码；有依赖则阻止删除 | A 页面 |
| 训练前检查 `validate_training(spec)` | 数据版本、切分、算法、参数、指标、主验证指标 | 是否允许启动及具体问题 | A 页面/运行器 |
| 提交训练 `create_training_run(spec)` | 校验通过的完整配置 | 已提交的 `run_id/status`，后台执行训练 | A 页面/运行器 |
| 任务列表/详情 `list_runs(query, cursor, limit)`、`get_run(run_id)` | 搜索/分页或任务编号 | 状态、进度、每轮损失/验证指标、耗时、最佳轮次、日志和产物引用 | A 页面/平台 |
| 控制/保存 `control_run(run_id, action)`、`save_checkpoint(run_id)` | cancel/pause/resume；或保存请求 | 控制请求状态；检查点引用，未完成时返回待处理状态 | A 页面 |
| 模型产物 `list_model_artifacts(query)`、`get_model(model_id)`、`load_model(model_id)`、`release_model(model_id)` | 搜索词或具体模型编号 | 已训练产物列表、来源及最佳/最新/手动检查点；加载/释放状态 | 平台/B/C |
| 榜单导出 `export_ranking(ranking_id)` | 已保存榜单编号 | 保留模型、历史、排名、分数及协议的 JSON 文件引用 | A 页面/平台/C |
| 测试衔接 `submit_evaluation(model_id, split_id, protocol)`、`get_evaluation_result(evaluation_run_id)` | 模型、固定切分、指标/K/候选/历史/过滤协议；或评测任务编号 | 评测任务引用；真实测试指标、协议和结果文件引用 | 平台提供，A 页面调用；计算由静态评测模块负责 |
| 评测输入 `get_evaluation_bundle(split_id, subset)` | 切分编号、Valid/Test | 样本 ID、目标、固定历史及候选协议 | 静态评测调用 A |
| 固定历史评分 `score_sequence_items(model_id, sequence_ref, item_ids)` | 具体模型、固定历史、候选列表 | 模型/历史引用、按候选顺序对齐的原始分数 | 静态评测/B 调用 A 服务层 |

**配置与任务约定。** `spec` 包含数据版本、`split_id、model_name、config、metrics、primary_metric、seed`。参数说明返回预设值、默认值、类型、范围和约束；自定义输入与预设值统一校验。SASRec 包括向量维度、注意力层数/头数、学习率、轮次和历史长度，维度须能被头数整除。页面演示范围不是 RecBole 的通用限制。

指标候选对应 HTML 的 Recall、Precision、Hit、NDCG、MRR、MAP，最终以模型和评测模块确认的支持列表为准，至少选择一项；主验证指标必须在所选指标中，明确最大化或最小化。若改变 K，指标名称与协议同步改变。测试页只展示当前模型；Original/Retrain 对照交给评测模块。

提交训练后先返回 `pending`，主流程为 `pending → running → succeeded/failed/cancelled`。暂停在轮次边界完成检查点后才进入 `paused`，恢复还原权重、优化器、随机状态和轮次；未验证前由能力说明标为不可用。取消/保存先返回请求已接收，实际结果由任务查询确认。失败附 `error_message`；重跑生成新 `run_id`，禁止覆盖成功产物。

HTTP 层沿用规划中的 `POST /api/v1/training-runs`，提交后拟返回 `202` 和任务编号，查询拟用 `GET /api/v1/training-runs/{run_id}`。其余路由与评测任务统一由平台确认，表中的 Python 服务不是已实现的 HTTP 端点。

**切分、历史与评测约定。** 为对应 HTML，首轮拟支持按序列时间顺序进行预设或自定义比例切分，比例必须为正且合计 100%；末次 Test、倒数第二次 Valid 的留出法也可选，方法随 `split_spec` 冻结。比例取整后必须有至少一条有效训练样本及非空验证/测试目标，无法满足则报告短序列，不照搬 HTML 的宽松检查。不同集合的目标不重叠，历史不含目标或未来事件。

正常在线推荐可解析已发生历史；本次实验优先使用固定 Train 历史。Valid/Test 使用已冻结的评测历史，明确 Test 是否允许包含较早 Valid 事件。Original/Retrain 评分共用同一显式历史、候选、过滤规则和 K，不根据各模型训练数据分别临时组装。冻结候选目录，排除 padding，同分按商品 ID 稳定排序；重复目标的历史过滤规则必须明确。评分只报告未知候选/历史，不静默删改；候选少于 K 可返回实际条数和原因。

**文件保存与关联**

| 保存位置 | 内容及关联 |
| --- | --- |
| `datasets/{dataset_id}/{version}/` | 原轨迹/原数据、标准化 `.inter`、有序点击、商品资料、来源与提取/质量报告 |
| `splits/{split_id}/` | 固定目标/历史清单、样本来源、规则、seed、ID 映射及校验值；关联数据版本 |
| `requests/{request_id}/` | B 保存 Forget/Retain 清单及校验；关联原切分 |
| `runs/{run_id}/` | 完整配置、实际输入、状态、日志、每轮指标、最佳轮次和输出模型引用 |
| `models/{model_id}/` | 最佳/最新/手动权重、恢复状态、完整配置和映射；关联训练任务，重训模型另关联 Original 与遗忘请求 |
| `rankings/{ranking_id}/` | 模型、数据版本、序列、实际历史、候选/过滤协议及冻结榜单；C 的轨迹归档引用此榜单 |

例如 `sasrec-retrain-01 → run-retrain-01 → split-01-retain → agent-clicks/v1`，同时关联原模型及遗忘请求。B 接收权重、配置、映射和训练来源；C 通常接收 JSON 编号、商品资料和榜单。评测结果及会话轨迹由对应模块归档，并引用相同来源。

**异常与待确认范围。** 错误至少返回 `code、message` 及可定位的行号/字段；空历史、未知 ID、版本/映射不匹配、缺失商品资料、非法参数和被引用对象删除均明确报告，不编造结果。榜单导出与后续导入保留模拟/实测标记。C 的动作字段与初始数据交付、序列新入口、B/C 共用的历史协议，以及平台路由均须共同确认；`train/load` 之外的新增服务先按本稿讨论，再同步共享类型及调用方。
