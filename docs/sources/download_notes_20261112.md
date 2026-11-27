> 当前文件状态（2026-11-12）：项目数据已统一转换为 `../../data/` 中的 CSV，校验通过后已删除原压缩文件或 Parquet 文件。下方下载说明及清单保留历史下载状态，文件名、大小和校验值描述的是转换前原件。当前读取路径请使用项目 `data/` 下的 `.csv` 文件。

# KuaiSAR 完整版数据

已下载完整版 5 张表，位于 `full/`，合计约 812 MB。覆盖 2023-05-22 14:30 至 2023-06-10 09:30，包含全部 19,664,885 条搜索和推荐交互，未做抽样。

| 文件 | 实际行数 | 内容 |
| --- | ---: | --- |
| `rec_inter.parquet` | 14,605,716 | 推荐行为及多种反馈 |
| `src_inter.parquet` | 5,059,169 | 搜索会话、关键词和搜索行为 |
| `user_features.parquet` | 25,877 | 用户特征 |
| `item_features.parquet` | 6,949,990 | 视频及作者、分类等特征 |
| `social_network.parquet` | 612 | 用户关注关系 |

这里的行数来自本地 Parquet 元数据。特征表的行数与去重后的视频数、社交关系中的去重用户数不是同一指标。

## 来源、格式与校验

- 官方主页：https://kuaisar.github.io/
- 官方字段说明：https://kuaisar.github.io/detailed_statistics.html
- 官方发布页：https://zenodo.org/records/8181109
- 本次实际下载的第三方完整镜像：https://huggingface.co/datasets/valeriol29/KuaiSAR
- 本次交付为镜像的 `full_*` 五张表，不是官方 `KuaiSAR_v2.zip` 原始压缩包，也不是 KuaiSAR-small。
- 镜像将原始 CSV 转为 Parquet，说明中声明保留全部原始行和 CSV 文本字段，同时增加排序前行号 `source_row`、关联键、时间戳、来源与版本等辅助列。没有将这些辅助列冒充原始数据字段。
- 搜索与推荐交互行数均与官方完整版公布的统计一致。
- 每个文件的字节数和 SHA-256 均与镜像 Git LFS 元数据一致，具体下载地址、版本和校验值见 `download_manifest.json`。
- `verification_report.json` 记录本地再次校验结果、实际字段及行数；`SOURCE_README.md` 为镜像原始说明。
- 许可：CC BY-NC-SA 4.0，使用时需署名，限非商业用途，改编需以相同方式共享。

## 读取示例

Parquet 是表格存储格式，可使用 Pandas 加 PyArrow 或 DuckDB 读取。

```python
import pandas as pd

users = pd.read_parquet('KuaiSAR/full/user_features.parquet')
rec = pd.read_parquet(
    'KuaiSAR/full/rec_inter.parquet',
    columns=['user_id', 'item_id', 'timestamp', 'playing_time', 'like'],
)
```

读取交互数据时建议只选择需要的列，或按批处理。

## 命令行重新下载

在上一级目录运行 `bash download_datasets.command`，可下载并校验本次交付的全部 11 份文件。需要官方原始 CSV ZIP 时，运行 `bash download_datasets.command --official`，脚本会校验官方公布的 KuaiSAR MD5 并解压到 `KuaiSAR/official/`。官方服务器在本次连接中速度较慢。
