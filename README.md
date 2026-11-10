# 数据分析助手

上传 CSV / Excel 表格，用中文提问，返回结论、图表、计算依据与查询 SQL。计算只走只读 DuckDB，不执行任意 Python。

## 快速开始

环境：Windows，Python 3.13。

```bash
pip install -r requirements.txt

# 配置模型密钥（只从环境变量读取，不写入文件）
export DASHSCOPE_API_KEY=你的密钥        # git-bash
$env:DASHSCOPE_API_KEY="你的密钥"        # PowerShell

python zhixing.py --jiancha              # 可选：启动自检
python zhixing.py                        # 启动界面
```

打开 <http://127.0.0.1:7860>，上传表格，选择工作表，点击“解析建档”后提问。

表格要求：首行为表头，支持 `.csv` / `.xlsx` / `.xls`；单文件不超过 50MB、50 万行、100 列。

## 工作流程

```text
上传表格 → biaoge_jiexi 建档
        → 问题含糊时 tishi_youhua 追问
        → shuju_chaxun 只读 SQL 查询
        → tubiao_shengcheng 同源重跑出图
        → jisuan_yiju 生成八项依据并复算核对
```

## 六个工具

| 工具 | 用途 |
| --- | --- |
| `biaoge_jiexi` | 解析表格，推断字段类型，登记数据字典 |
| `shuju_qingxi` | 类型转换、空值填充、日期规范、去重、去空格，产出清洗副本 |
| `tishi_youhua` | 把口语问题整理成指标、维度、筛选、时间、排序、图表建议 |
| `shuju_chaxun` | 执行单条只读 SELECT，返回结果、命中行数与耗时 |
| `tubiao_shengcheng` | 柱状图、折线图、饼图、散点图，数据与查询同源 |
| `jisuan_yiju` | 输出数据来源、字段口径、筛选、聚合、行数、空值、单位、核对结果 |

工具统一经 `gongju/zhuce.py` 注册，`peizhi.py` 的白名单决定启用哪些工具；新增工具只需加一个文件并登记白名单，不改 Agent 装配代码。

## 目录

```text
zhixing.py          启动入口与自检
daili.py            Agent 装配
peizhi.py           模型、路径、工具白名单与运行边界
tishici.py          全部提示词（唯一真源）
gongju/             六个工具、注册表、统一契约与只读查询
yanshi/             Gradio 界面
biaoge/             原始表格、清洗副本、mulu.json 数据字典
shuchu/             图表 PNG
rizhi/              工具调用日志
```

## 安全与口径

- 原表只读，清洗只写 `biaoge/*_qingxi.csv`；上传文件只能落在 `biaoge/`。
- 查询只允许单条 `SELECT`，只能引用当前表格视图 `biao_<biao_id>`；写操作、文件函数、路径越界一律拒绝。
- 每次查询限时 30 秒，结果默认最多返回 5000 行。
- 工具统一返回 `status / data / evidence / error / tool / elapsed_ms`，异常不抛给模型，而是转成可读错误提示。
- 分组合计与总计可复算时给出“一致 / 不一致”；占比、窗口、`HAVING`、`LIMIT`、`UNION` 等无法相加的查询，标注“未校验”及原因，不伪造一致结论。

## 模型配置

- 模型：`qwen-plus`，通过阿里云百炼 DashScope 调用，需支持 Function Calling。
- 密钥：仅读环境变量 `DASHSCOPE_API_KEY`。
- `dashscope` 锁定 `1.27.8`：`2.0.4` 与 `use_raw_api=True` 组合会挂起。
- 主 Agent 与提示词优化共用 `peizhi.LLM_PEIZHI`，优化时只压低温度。

## 已知限制

- 单表分析，不支持多表关联。
- 图表为静态 PNG，不支持交互缩放。
- SQL 由模型生成，报错后会按提示自纠，最多两次。
- 不启用 `code_interpreter`，计算口径以 SQL 为准。