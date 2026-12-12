# UniYearbook v2.0

**高校年鉴结构化证据检索数据集与评价基准**  
A Structured Evidence Retrieval Benchmark for University Yearbooks

[下载 v2.0 正式公开版（ZIP）](https://raw.githubusercontent.com/1fengxiao/UniYearbook/main/UniYearbook_Public_Benchmark_v2.0.zip) · [项目仓库](https://github.com/1fengxiao/UniYearbook)

UniYearbook 面向连续年度高校年鉴中的证据检索。年鉴卷年与事实发生年份可能不同，表行的含义常取决于表题、表头和计量单位，跨校或跨年查证还需要多份证据。数据集将这些条件纳入查询与评价，支持比较文本表示、学校与年份筛选对检索相关性、必要分支覆盖和来源独立性的影响。

正式公开版提供 **46,874 个脱敏检索候选单元、80 条查询**、分级相关性判断、必要分支映射、论文固定排名和 **1,008 项主实验统计检验明细**。随包代码支持从公开语料构建 BM25 索引、生成新排名和复算评价指标。

## 数据与文件

语料来自 3 所高校的 11 卷年鉴。下表中的路径均相对于解压目录。

| 资源 | 文件与内容 |
| --- | --- |
| 结构化语料 | `data/corpus.jsonl` 含 A 级 20,577 个、B 级 26,297 个单元，共 41,475 个检索同源组（Family）。`text` 为脱敏正文，`retrieval_text` 为结构化检索文本 |
| 上下文 | `data/context_records.jsonl` 单列 18 个不参与检索的 C 级单元。`data/` 下的 `tables.jsonl`、`section_tree.jsonl`、`volumes.jsonl` 和 `source_pages.jsonl` 提供表格、章节、卷册及匿名页关联 |
| 查询与划分 | `data/queries.jsonl` 定义 6 类任务和 112 个必要分支。`data/split.csv` 区分 56 条开发查询和 24 条保留查询 |
| 相关性判断 | `data/qrels_core.csv` 含 5,084 对核心判断，`data/qrels_extended.csv` 含全部核心判断及 150 对补充判断，共 5,234 对 |
| 分支与来源 | `data/` 下的 `branch_judgments_121.csv`、`branch_mapping_817.csv`、`source_independence_constraints.csv` 和 `source_overlaps.csv` 提供专项判断、支持集合、固定排名的独立性约束和匿名来源重叠对 |
| 论文固定排名 | `data/main_top10.csv` 含主实验 13 种配置的 10,400 个排名位置，`data/ablation_top10.csv` 含受控实验 4 组的 3,200 个排名位置 |
| 实验与统计 | `results/main_pairwise_tests.csv` 收录全部主实验对照。`results/` 同时提供逐查询结果、Bootstrap 区间、受控实验及证据检验、质量评价汇总和 `statistics_protocol.txt` |
| 公开语料排名 | `rankings/public_bm25_top10.csv` 含 6 种配置的 4,800 个位置。`results/public_bm25_results.csv` 与 `results/public_bm25_judgments.csv` 分别记录排名对比和逐位置判断状态 |

文件采用 UTF-8 编码，CSV 可用 `utf-8-sig` 读取。通过 `query_id` 与 `chunk_id` 关联查询、候选、标注和排名。表行可通过 `table_query_context.full_text_chunk_ids` 关联父表。匿名页标识仅表示关联，不对应原刊页码。

## 快速使用

以下命令适用于 Python 3.13.5，检索依赖 NumPy 2.1.3。建议使用独立虚拟环境。下载 ZIP 后，在文件所在目录解压并校验。校验和论文固定排名复算仅使用 Python 标准库。

```sh
python -m zipfile -e UniYearbook_Public_Benchmark_v2.0.zip UniYearbook_v2
cd UniYearbook_v2
python code/verify_package.py
python code/evaluate_rankings.py
```

在解压目录安装依赖。按研究需要选用以下三条检索命令之一，分别对应脱敏正文、结构化文本和全部配置。

```sh
python -m pip install -r requirements.txt
python code/retrieve_bm25.py --mode raw --output runs/raw.csv
python code/retrieve_bm25.py --mode structured --output runs/structured.csv
python code/retrieve_bm25.py --mode all --output runs/all.csv
```

评价全部配置时使用 `runs/all.csv`。若只运行一种文本表示，可将输入改为对应的 `runs/raw.csv` 或 `runs/structured.csv`。直接评价随包公开排名时，输入使用 `rankings/public_bm25_top10.csv`。

```sh
python code/evaluate_public.py --rankings runs/all.csv --output runs/summary.csv --positions runs/judgments.csv
```

程序自动创建输出目录。重复运行时，同名输出文件会被覆盖。

## 检索与评价协议

BM25 对连续中文取一至三元字符片段，将连续英文字母和数字组成的串作为词项，保留查询词频。两种文本表示分别在全库计算文档频率和平均长度，参数为 `k1=1.5`、`b=0.75`。

- 正文组 `raw_U` 不限学校与年份，`raw_T` 同时限定两者。结构化组 `structured_A`、`structured_B`、`structured_C`、`structured_D` 依次为不限定、仅限学校、仅限年份、同时限定。
- 按学校、年份角色和目标年合并相同范围，再应用筛选条件。按卷年筛选须卷年相符，按事实年筛选保留事实年匹配或未知的单元。按得分降序选取，同分按 `chunk_id` 升序排列，每个 Family 最多取一项。单范围取 10 项，双范围交替各取 5 项，互不补足。
- 主实验使用核心池，受控实验使用扩展池。0、1、2 级分别表示不相关、背景相关和直接证据。P@10、池内 R@10 和 MRR@10 将 1、2 级视为相关。nDCG@10 使用增益 `2^r − 1`，理想排序来自相应判断池。直接证据精确率只计 2 级。

一名标注人员独立判断了 121 项分支关系。程序结合这些判断与既有依据，整理出 817 条查询与单元的映射。分支序号从 0 起，对应 `required_branches` 的顺序。`known_support` 与 `possible_support` 分别记录确定和可能支持的分支。67 条映射涉及 74 项未定关系，评价保留上下界。

分支覆盖率按每条查询覆盖的必要分支比例取平均。要求独立来源的双分支查询还须找到分别支持两个分支的独立证据。两份证据的 `source_group`、`unit_id`、`text_equivalence_id` 须分别不同，且原始来源区间无重叠。检索去重使用的 Family 与证据来源组含义不同。

## 论文排名与公开语料排名

**复算论文指标**时，`evaluate_rankings.py` 使用固定排名和原有判断，核对 1,360 个配置与查询组合。主实验按 12 组对照、21 个评价组和 4 项排序指标统一进行全局 Holm 校正。统计检验结果随包提供。可重建的检索方法为 BM25，稠密与混合检索提供固定排名及评价结果。

**使用公开语料重新检索**时，脱敏会改变文本长度、词频和排序。三所高校分别以“学校A”“学校B”“学校C”标识，`〔P〕` 为统一替换标记，`□` 表示遮蔽片段。去除标记后，28,433 个单元的正文仍含中文、英文字母或数字。其余 18,441 个单元以名录为主，保留候选身份和结构化上下文。M074 的两条原 2 级证据正文已遮蔽，使用原判断时需复核上下文能否支持相关结论。

随包公开排名中，主实验四种 BM25 配置的 3,200 个位置有 974 个位于核心判断池外。池外候选保留为 `UNJUDGED`，不计作 0 级。覆盖率表示按原编号能关联历史判断的位置比例。

在原判断适用的前提下，`P@10_lower` 和 `P@10_upper` 给出判断不完整时的取值范围。`paired_new_*` 与 `paired_frozen_*` 只比较同一批完整覆盖的查询。各配置的完整覆盖子集可能不同，子集结果不能直接与论文 80 条查询的总体指标比较。

## 使用与引用

公开数据与代码的使用条件见压缩包内的 `DATA_USE_TERMS.md`。原刊 PDF、未脱敏全文、身份对照表和内部审核材料不随包提供。

引用时请列明《高校年鉴结构化证据检索数据集构建与评价》、UniYearbook v2.0、排名来源及所用版本的提交号或校验值。补充材料申请、数据纠错及隐私问题请联系通讯作者 [sqt@imnu.edu.cn](mailto:sqt@imnu.edu.cn)。
