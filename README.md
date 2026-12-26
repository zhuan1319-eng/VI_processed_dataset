# VI 虚拟网红帖子处理数据

本数据包包含微博虚拟网红账号的 **18,670 条预处理帖子和 34,610 张对应原图**。配套文件记录文本和图片清洗结果、图文融合训练数据、逐图模型预测和人工复核。查找一条帖子及其图片时，从 [`data/posts.csv`](data/posts.csv) 和 [`manifests/image_files.csv`](manifests/image_files.csv) 开始。

## 目录与文件

### [`images/`](images/) 原图

每个图片文件保存一张保留原尺寸和原始字节的微博配图。全部图片按 `images/<帖子 ID 末两位>/<完整帖子 ID>/<原文件名>` 存放。

- 第一层共有 100 个子文件夹，以帖子 ID 的末两位命名。
- 第二层以完整帖子 ID 命名，收录这条帖子保留的全部配图。
- 原文件名格式为 `<帖子 ID>_<图片 ID>.jpg`。图片所在路径、原文件名和 SHA-256 均可在 [`image_files.csv`](manifests/image_files.csv) 中查询。

图片覆盖帖子主表的全部 18,670 条帖子。按已有审计规则，打包时排除了 4,928 张无法关联到帖子主表的图片和 2 个跨账号文件夹的重复副本。各训练子集还应用了各自的投票和筛选规则。

### [`data/`](data/) 帖子、图像和文本数据表

| 文件 | 行数与单位 | 每行记录的内容 |
| --- | --- | --- |
| [`posts.csv`](data/posts.csv) | 18,670 帖 | 全量预处理主表。记录帖子 ID、作者账号、发布时间、正文、话题、互动数、原记录图片数与实际图片数，以及缺文、图数不符和能否入模等质检标记。准确连接图片使用 `itemid_right`。 |
| [`image_vote_labels.csv`](data/image_vote_labels.csv) | 34,390 张图 | 图片投票底表。记录对应的帖子、原路径、解码状态、图像尺寸，以及 ANP、T2E、RoBERTa 的分数、投票、票数一致度和最终弱标签 `y`。`label_status` 说明是否形成多数票或是否匹配到投票源帖子。无结果时 `y` 留空。 |
| [`image_training.csv`](data/image_training.csv) | 31,026 张图，来自 16,367 帖 | 通过筛选的图片情绪训练表。记录图片路径、所属帖子、尺寸、三模型投票、弱标签及该阶段的 `train`、`val`、`test` 划分。 |
| [`text_clean.csv`](data/text_clean.csv) | 27,561 帖 | 文本单模态训练表。记录清洗后的 `model_text`、文本哈希、情绪标签、投票置信度、平票情况、标签来源和文本实验划分。来源范围较广，部分帖子只有文本记录。 |
| [`text_image_aligned.csv`](data/text_image_aligned.csv) | 16,367 帖 | 与图片数据对齐的文本表。记录原文、清洗后文本、图数、内容分组及划分。保留原标签、人工复核结果、裁决后标签和标签是否改动。涉及 57 帖人工复核，其中 19 帖修改了标签。 |
| [`multimodal_posts.csv`](data/multimodal_posts.csv) | 16,367 帖 | 图文融合实验的帖子级输入清单。记录帖子原文、模型输入文本、实验使用的目标标签、标签来源行、同帖图数、内容分组及正式划分。 |
| [`multimodal_images.csv`](data/multimodal_images.csv) | 31,026 张图 | 图文融合实验的图片级输入清单。记录每张图对应的帖子、图片路径、SHA-256、内容分组、实验标签及正式划分。用 `post_id` 与 `multimodal_posts.csv` 关联，一帖可对应多张图。 |

### [`features/`](features/) OpenCV 图像特征

| 文件 | 行数与单位 | 每行记录的内容 |
| --- | --- | --- |
| [`image_opencv.csv`](features/image_opencv.csv) | 31,026 张图 | 单张图片的宽高、长宽比、RGB 和 HSV 通道统计、平均灰度、灰度熵、暖色比例、高饱和度比例、色彩丰富度和边缘密度。也记录图片哈希、帖子 ID、情绪弱标签、内容分组及划分。 |
| [`post_opencv.csv`](features/post_opencv.csv) | 16,367 帖 | 将同一帖的 OpenCV 图片特征汇总到帖子层级。特征后缀 `__mean`、`__std`、`__min`、`__max` 分别表示该帖多图的均值、标准差、最小值和最大值。还记录图数、帖子标签、内容分组及划分。 |

### [`single_image/`](single_image/) 单图帖子实验

该目录围绕同一批 11,447 条单图帖子，收录样本清单和整图情绪模型结果。另有 600 张整图盲审候选，全部人工输入字段均为空，原项目保留待填表供后续复核。

| 文件 | 行数与单位 | 记录的内容 |
| --- | --- | --- |
| [`single_image_manifest.csv`](single_image/single_image_manifest.csv) | 11,447 张图，每帖一张 | 单图研究的正式样本清单。每行记录帖子和图片 ID、路径、图像哈希、尺寸、历史情绪标签、内容分组、正式划分，以及 YOLO 输出的 `vi_validity`、概率和来源。数字人是否出现的独立字段 `vi_presence` 在这个版本中留空。 |
| [`emotion_dual_model.csv`](single_image/emotion_dual_model.csv) | 11,447 张图 | 每张图的 EmotionCLIP-V2 和 PerceptCLIP 预测，包括首选与次选类别、逐类分数、首选与次选的分差、两模型是否一致、正负极性分歧和人工复核优先级。V2 保留含中性的九类结果和用于对比的八类结果。 |
| [`emotion_three_method_comparison.csv`](single_image/emotion_three_method_comparison.csv) | 11,447 张图 | 在双模型结果的基础上增加 EmotionCLIP-V2 的 FI 八类线性头迁移结果。记录迁移类别、逐类分数、分数差距，以及它与另外两种方法是否一致。 |
| [`dual_model_summary.json`](single_image/dual_model_summary.json) | 1 份汇总 | 双模型处理成功数、类别分布、八类预测一致率、V2 原判中性的数量、正负极性冲突、低置信度及复核风险计数，并附模型间的八类列联表。 |
| [`linear_transfer_summary.json`](single_image/linear_transfer_summary.json) | 1 份汇总 | FI 八类线性头迁移的运行状态、预测分布、与双模型的一致率、V2 原判中性图片的重新分配情况、FI 与目标图像的相同哈希检查，以及历史弱标签对照统计。`historical_FI_test` 单独记录线性头在 FI 留出测试集上的历史评测结果。 |

三方法对比表包含双模型预测表的全部原有记录和字段。联合分析可直接使用三方法表，双模型表对应第一次实验的独立输出。

### [`vi_validity/`](vi_validity/) 数字人情绪可识别性

`vi_validity` 表示画面中的数字人情绪能否辨认。`1` 表示数字人存在且情绪可辨认。`0` 包括画面无数字人，以及人物太小、模糊、遮挡或以背影出现等无法辨认情绪的情况。

| 文件 | 行数与单位 | 每行记录的内容 |
| --- | --- | --- |
| [`batch_predictions.csv`](vi_validity/batch_predictions.csv) | 32,127 张图 | YOLO 第二阶段模型对该轮待推理图片的批量预测。记录图片和帖子标识、预测类别、两类概率、阈值、置信度、推理状态、模型版本和复核建议。其中 974 张被标为建议复核。 |
| [`single_image_predictions.csv`](vi_validity/single_image_predictions.csv) | 11,011 个不同图片内容 | 单图实验的可识别性特征。按图片 SHA-256 存一条预测，记录两类概率、标签、来源和模型哈希。其中 10,025 条复用历史预测，986 条为补充推理。按哈希回连后覆盖正式清单的 11,447 张图。 |
| [`strict_gold.csv`](vi_validity/strict_gold.csv) | 596 张图 | 严格人工金标清单。记录图片标识、人工标签、裁决来源和训练、验证、测试划分。 |
| [`train_stage2_human.csv`](vi_validity/train_stage2_human.csv) | 746 张图 | YOLO 第二阶段的人工标注数据清单。包括 596 条严格人工金标和另 150 条列入训练划分的人工复核。记录标签来源、复核批次、`strict_gold` 标志及数据划分。 |

### [`annotations/`](annotations/) 人工标注、复核与试标

| 文件 | 行数与单位 | 每行记录的内容 |
| --- | --- | --- |
| [`post_emotion_400.csv`](annotations/post_emotion_400.csv) | 400 帖 | 同帖图片作为一组的情绪标注。记录两位标注者各自的判断、最终标签、标签来源、裁决信息及该帖所有图片路径。238 帖标注一致，162 帖经分歧裁决。 |
| [`image_emotion_batch1_1000.csv`](annotations/image_emotion_batch1_1000.csv) | 1,000 张图 | 第一批逐图预标注与校准。记录原始 AI 预标注、整理后的数字人状态与情绪标签、置信度、标签来源和人工复核说明。其中 120 条标记为已人工复核。 |
| [`whole_image_emotion_review_100.csv`](annotations/whole_image_emotion_review_100.csv) | 100 张图 | 整图情绪人工对照审核。记录历史弱标签、整图模型和人脸表情模型的预测、人工整图情绪和人脸表情判断、数字人是否出现，以及各项复核状态。 |
| [`vi_validity_pilot_with_prior_labels.csv`](annotations/vi_validity_pilot_with_prior_labels.csv) | 1,596 张图 | 数字人情绪可识别性试标合并表。收录 1,000 条 Codex 视觉试标和 596 条已有人工金标，记录二分类标签、来源、置信度及复核标记。 |
| [`vi_validity_human_review_150.csv`](annotations/vi_validity_human_review_150.csv) | 150 张图 | 从试标结果抽出的人工复核。记录抽样分层、试标标签与置信度、人工二分类标签、复核原因，以及人工与试标是否一致。150 条均有人工判断，其中 1 条标为需进一步复核。 |
| [`vi_validity_batch_human_review.csv`](annotations/vi_validity_batch_human_review.csv) | 200 张图 | 从 YOLO 批量预测的两个预测类别各抽 100 张图做人工复核。记录抽样分层、YOLO 预测及置信度、人工判断、复核备注和人工与模型是否一致。200 条均已完成。 |

### [`manifests/`](manifests/) 文件索引、来源和核验记录

| 文件 | 范围 | 记录的内容 |
| --- | --- | --- |
| [`image_files.csv`](manifests/image_files.csv) | 34,610 行，每图一行 | 用 `post_id` 关联帖子，`image_filename` 保留原文件名。`image_relative_path`、`bundle_image_path`、`source_image_relative_path` 分别以 `images/`、本数据包和原始图片目录为根。`size_bytes` 和 `sha256` 用于核验。 |
| [`image_summary.json`](manifests/image_summary.json) | 1 份汇总 | 帖子及图片覆盖数、图片总字节数、最大图片大小、按原因排除的图片数，以及历史投票、训练和单图清单在本包的路径匹配情况。 |
| [`source_files.csv`](manifests/source_files.csv) | 24 行，每个交付数据文件一行 | 记录交付路径、原项目相对路径、内容说明、CSV 行数、图片链接完整的行数，以及源文件和交付文件的 SHA-256。图片数量与校验值另见 `image_files.csv`。 |

图片路径、帖子 ID 和部分哈希也出现在实验表中，供样本关联。`image_files.csv` 给出全量 34,610 张图片的统一索引，实验表各自覆盖所用子集。`image_summary.json` 汇总上述索引，并补充排除原因和历史清单的匹配统计。`source_files.csv` 的核验单位是整份数据文件，记录原文件和交付副本的来源及哈希。

## 人工复核时间与处理流程

下表中的时刻统一换算为北京时间（UTC+8），保留到秒。逐条时间以源字段为准。表中分别标明人工判定、批处理和最后更新时间，以及缺少逐条时间的批次。

| 批次与结果位置 | 时间及依据 | 样本选择、判断和结果用途 |
| --- | --- | --- |
| 400 帖图像情绪双人标注与裁决，见 [`post_emotion_400.csv`](annotations/post_emotion_400.csv) | 2026-08-18 | 两人独立看同一帖的整组配图，选负向、中性或正向。一致的 238 帖采用共同标签，分歧的 162 帖经再次判断后写入 `final_label`，同时保留双方原标签。 |
| 57 帖文本标签冲突复核，见 [`text_image_aligned.csv`](data/text_image_aligned.csv) | 2026-08-23 | 从规范化后同文异标的冲突组中，取有图文对齐记录的 57 帖，共 8 组。复核针对正文情绪，原投票默认隐藏。人工结果回填到对齐文本表，19 帖修改了原标签。 |
| 第一批 1,000 张图片预标注与人工校准，见 [`image_emotion_batch1_1000.csv`](annotations/image_emotion_batch1_1000.csv) | 最终汇总和 120 条复检结果未记录逐图复核时间。 | AI 先逐图标注数字人状态和情绪。人工分批抽检 120 张，最终表保留原 AI 字段、最终结果、复核说明和 `human_reviewed`。其余 880 张保留 AI 或按校准规则处理后的 AI 标签。 |
| 数字人可识别性严格人工金标 596 张，见 [`strict_gold.csv`](vi_validity/strict_gold.csv) | 2026-09-30 | 汇集两个历史人工批次和本轮优先复核、再次裁决结果。整理后以图片 SHA-256 追踪，纳入固定训练、验证和测试划分。这 596 条人工标签也被试标合并表引用。 |
| Codex 试标及 150 张人工复核，见 [`vi_validity_pilot_with_prior_labels.csv`](annotations/vi_validity_pilot_with_prior_labels.csv) 和 [`vi_validity_human_review_150.csv`](annotations/vi_validity_human_review_150.csv) | 1,000 条 Codex 试标的批处理时间 `processed_at` 为 2026-09-30 <br />150 条人工判断的 `reviewed_at` 为 2026-10-11 | 按原图片索引顺序去重，排除已有金标后取前 1,000 张供 Codex 试标。人工样本按模型判定 0/1 和是否建议复核分成四层，两个常规层各抽 50 张，两个建议复核层各抽 25 张。判定前隐藏模型结果。150 张中有 1 张继续标记为需复核。 |
| YOLO 第二阶段训练清单，见 [`train_stage2_human.csv`](vi_validity/train_stage2_human.csv) | 沿用上述 596 条金标和 150 条人工复核的时间来源。该表记录训练清单和划分。 | 同一张图按 SHA-256 对齐。严格人工金标优先于单轮人工复核，人工标签优先于 AI 标签。第二阶段训练集含 417 条金标和 150 条人工复核，验证集 89 张、测试集 90 张均来自严格金标。 |
| YOLO 批量预测后的 200 张盲审，见 [`vi_validity_batch_human_review.csv`](annotations/vi_validity_batch_human_review.csv) | `reviewed_at` 为 2026-10-16 | 从该轮 32,127 张预测中，按预测类别各随机抽 100 张并打乱顺序。判定前隐藏模型结果，提交后对照人机判断。200 张均已复核，结果用于检查模型输出。 |
| 100 张整图情绪人工审核，见 [`whole_image_emotion_review_100.csv`](annotations/whole_image_emotion_review_100.csv) | `updated_at` 为 2026-11-01 | 按历史弱标签分层抽取 34 张负向、33 张中性、33 张正向，共 100 个不同帖子。人工分别记录整图情绪、人脸表情及数字人是否出现，再与旧投票标签、整图模型和人脸模型对照。 |

### 标签合并与去重

1. **先按任务确认判定对象。** 帖子图组情绪、文本情绪、整张图情绪、人脸表情、数字人是否出现和数字人情绪可识别性各有独立字段。整图情绪以画面整体为准。可识别性衡量画面中的数字人是否有足够信息供情绪判断。
2. **保留原判断和复核来源。** 有分歧的双人标注看最终裁决。模型试标留在原字段，人工判断、理由和时间见人工字段。按 `label_source`、`human_reviewed` 和复核状态识别证据来源。需进一步复核的记录保留相应标记。
3. **用任务和样本键识别复用。** 帖子级复核用 `post_id` 或 `itemid_right`。逐图复核优先用 `image_sha256`。已核对，试标合并表的 596 条 `human_gold` 与严格金标清单是同一批图，150 张人工复核来自 1,000 条 Codex 试标。第二阶段清单正好合并这 596 张金标和 150 张复核图。统计独立人工样本时，每个任务中的同一张图按来源和阶段追溯后计一次。
4. **按抽样口径解读结果。** 150 张和 200 张复核均按预测相关字段分层，100 张整图审核按旧标签分层。表内一致数描述对应的复核样本。需要估计原预测总体的指标时，使用相应的分层总体数量或抽样权重，并明确估计范围。

## 关联与读取

1. **帖子到图片。** 用 `data/posts.csv` 的 `itemid_right` 匹配 `manifests/image_files.csv` 的 `post_id`。CSV 中的 ID 按字符串读取，避免长数字被电子表格取整。
2. **从记录打开图片。** `bundle_image_path` 相对于本数据包根目录。400 帖人工标注表的 `bundle_image_paths` 以 `|` 分隔同帖多张图。原路径字段用于追溯来源。`bundle_path_match` 记录使用历史路径、SHA-256 或唯一文件名匹配的方式。
3. **区分标签来源。** `data/image_vote_labels.csv` 中的 `y` 由 ANP、T2E、RoBERTa 多数投票产生，同一帖子下的图片继承该帖标签。该弱标签的编码为 `0` 负向、`1` 中性、`2` 正向。人工裁决见 `annotations/`，数字人可识别性的二分类含义见 [`vi_validity/`](vi_validity/) 说明。
4. **按实验使用划分。** `data/image_training.csv` 保留早期图像实验划分。复现图文融合实验时，以 `data/multimodal_posts.csv` 与 `data/multimodal_images.csv` 中按内容分组后的划分为准。单图融合研究使用 `single_image/single_image_manifest.csv` 的正式分组划分。
