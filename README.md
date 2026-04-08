# P02：金融数据获取、管理与初步分析

## 股票列表

| 代码 | 名称 | 行业 | 选股理由 |
|------|------|------|----------|
| 601288 | 农业银行 | 银行 | 国有大行龙头，下沉市场信贷增长潜力大，业绩稳健。 |
| 600036 | 招商银行 | 银行 | 股份制银行标杆，零售业务领先，盈利能力与资产质量长期优于同业。 |
| 001979 | 招商蛇口 | 房地产 | 央企地产龙头，资产结构稳健，政策“止跌回稳”下有望率先受益。 |
| 600104 | 上汽集团 | 汽车 | 传统汽车龙头，新能源转型加速，受益于汽车消费刺激政策。 |
| 600519 | 贵州茅台 | 白酒 | A股标杆，护城河极深，提价权稳固，盈利确定性高。 |
| 000858 | 五粮液 | 白酒 | 高端白酒代表，品牌力仅次于茅台，受益于消费升级与行业集中度提升。 |
| 601857 | 中国石油 | 能源 | 能源巨头，油气价格高位支撑盈利，同时布局新能源转型。 |
| 600900 | 长江电力 | 能源 | 全球水电龙头，现金流稳定，典型的防御性配置。 |
| 600050 | 中国联通 | 通讯 | 三大运营商之一，受益于5G基建、算力网络建设及数据要素政策。 |
| 002468 | 申通快递 | 物流 | 快递行业龙头，受益于电商韧性与快递量稳健增长。 |

## 数据来源

- **股票行情**：AKShare (`ak.stock_zh_a_hist`)，后复权，日度，2020-01-01 至今。
- **市场指数**：
  - 沪深300（000300）：AKShare (`ak.stock_zh_index_daily`)，作为CAPM市场基准。
  - 中证500（000905）：AKShare，风格互补，反映中盘成长股表现。
- **宏观经济指标**：
  - CPI 同比增速：AKShare (`ak.macro_china_cpi`)，衡量通胀水平，与股市估值负相关。
  - M2 同比增速：AKShare (`ak.macro_china_money_supply`)，反映流动性松紧，影响股市资金面。
- **财务数据**：
  - 净资产收益率（ROE）：AKShare (`ak.stock_financial_abstract`)。
  - 营业收入增速：根据营业收入计算同比增速。
  - 数据整理为长格式（code, year, indicator, value）。

## 存储方式

- **基础方式**：CSV。所有原始数据、清洗后数据、合并后数据均以CSV格式存储。CSV格式优点：通用性强，无需额外软件，可读性好，易于版本控制。缺点：缺乏数据类型约束，不支持压缩，不适合大规模数据。
- **进阶方式**：SQLite。将清洗后的个股行情、宏观数据、股票信息存入 `data/combined/fin_data.db`，设计了三张表（`stock_price`, `macro_data`, `stock_info`），并演示了跨表JOIN查询及两条业务SQL。选择SQLite的理由：轻量级、零配置，适合单机数据分析，支持SQL查询，便于复杂的数据筛选和聚合，同时可作为数据管道的中转存储。

## 项目结构

```
dshw-p02/
├── README.md
├── report.html
├── requirements.txt
├── .gitignore
├── 01_download.ipynb
├── 02_clean.ipynb
├── 03_analysis.ipynb
├── data/
│   ├── stock/          # 个股原始CSV
│   ├── index/          # 指数原始CSV
│   ├── macro/          # 宏观原始CSV
│   ├── finance/        # 财务原始CSV（长格式）
│   ├── clean/          # 清洗后数据
│   └── combined/       # 合并后综合数据 + SQLite数据库
├── output/             # 图表PNG文件
└── download_log.txt    # 下载日志
```

## 如何运行

1. **克隆仓库**：
   ```bash
   git clone https://github.com/[你的用户名]/dshw-p02.git
   cd dshw-p02
   ```

2. **安装依赖**：
   ```bash
   pip install -r requirements.txt
   ```
   （`requirements.txt` 包含：akshare, pandas, numpy, matplotlib, seaborn, statsmodels, openpyxl）

3. **运行Notebook**（按顺序执行）：
   - `01_download.ipynb`：下载所有原始数据（股票、指数、宏观、财务），生成 `download_log.txt`。
   - `02_clean.ipynb`：清洗数据，合并多表，保存清洗后CSV，并创建SQLite数据库。
   - `03_analysis.ipynb`：描述性统计，绘制图表（图1-5），CAPM回归分析，生成分析报告（可导出HTML）。

4. **生成独立报告**：
   ```bash
   jupyter nbconvert --to html 03_analysis.ipynb --output report.html
   ```

5. **重建SQLite数据库**（如需要）：
   - 运行 `02_clean.ipynb` 中的SQLite相关代码，将从清洗后的CSV自动重建 `fin_data.db`。

## GitHub 仓库

[https://github.com/tomatowatotemooisiidesu/dshw-p02](https://github.com/tomatowatotemooisiidesu/dshw-p02)

## 注意事项

- 原始数据（`data/stock/`, `data/index/`, `data/macro/`, `data/finance/`）和数据库文件（`*.db`）已加入 `.gitignore`，请通过运行Notebook重新生成。
- 财务数据中部分股票2025年年报尚未披露（截至2026年4月），分析使用2020-2024年数据。
- 所有图表保存在 `output/` 文件夹，分辨率150 dpi。

## 选做说明

- 已实现SQLite进阶存储（方式C），并完成跨表JOIN及两条业务SQL查询。
- 第五部分选做5.2（宏观指标对股票收益率的影响）将在分析报告中补充。


### SQLite 数据库重建说明

本项目中 SQLite 数据库 `data/combined/fin_data.db` 不包含在 GitHub 仓库中（已加入 .gitignore）。如需重建数据库，请按以下步骤操作：

1. 确保已运行 `01_download.ipynb` 和 `02_clean.ipynb`，生成了清洗后的 CSV 文件。
2. 运行 `02_clean.ipynb` 末尾的 SQLite 相关代码（见 2.2 节）。
3. 数据库将自动创建在 `data/combined/fin_data.db`，包含三张表：
   - `stock_price`：个股日度行情（含收益率和极端值标记）
   - `macro_data`：宏观指标（CPI、M2 月度数据）
   - `stock_info`：股票基本信息（代码、名称、行业）

运行上述代码即可从 CSV 文件重建完整数据库。