---
pretty_name: KuaiSAR
license: cc-by-nc-sa-4.0
language:
- zh
size_categories:
- 10M<n<100M
tags:
- tabular
- recommendation
- arxiv:2306.07705
configs:
- config_name: full_rec_inter
  data_files:
  - split: train
    path: full_rec_inter/train/*.parquet
- config_name: full_src_inter
  data_files:
  - split: train
    path: full_src_inter/train/*.parquet
- config_name: full_item_features
  data_files:
  - split: train
    path: full_item_features/train/*.parquet
- config_name: full_user_features
  data_files:
  - split: train
    path: full_user_features/train/*.parquet
- config_name: full_social_network
  data_files:
  - split: train
    path: full_social_network/train/*.parquet
- config_name: small_rec_inter
  data_files:
  - split: train
    path: small_rec_inter/train/*.parquet
- config_name: small_src_inter
  data_files:
  - split: train
    path: small_src_inter/train/*.parquet
- config_name: small_item_features
  data_files:
  - split: train
    path: small_item_features/train/*.parquet
- config_name: small_user_features
  data_files:
  - split: train
    path: small_user_features/train/*.parquet
- config_name: small_social_network
  data_files:
  - split: train
    path: small_social_network/train/*.parquet
---

# KuaiSAR

Parquet republication of [KuaiSAR](https://kuaisar.github.io/) for the Lizard benchmark.
This is not the official repository. `full_*` configs are the KuaiSAR release (2023-05-22 14:30 through 2023-06-10 09:30). `small_*` configs are KuaiSAR-small (through 2023-05-31 14:50). They are not a random split of one table. Each config has one split, `train`, containing every row of that released file.

## Original sources

- Homepage: https://kuaisar.github.io/
- Field descriptions: https://kuaisar.github.io/detailed_statistics.html
- GitHub: https://github.com/KuaiSAR/KuaiSAR.github.io
- Zenodo: https://zenodo.org/records/8181109
- DOI: https://doi.org/10.5281/zenodo.8181109
- Paper: https://arxiv.org/abs/2306.07705
- Paper DOI: https://doi.org/10.1145/3583780.3615123

CSV text is preserved as `VARCHAR`. Typed ids and timestamps, `source_row`, `dataset_source`, `dataset_variant`, and `synthetic` are added. `source_row` is the 1-based source line number, assigned before sorting.

## License

[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), as stated on the official homepage. Attribution is required, commercial use is not allowed, and adaptations must use the same license.

## Citation

```bibtex
@inproceedings{sun2023kuaisar,
  title = {KuaiSAR: A Unified Search And Recommendation Dataset},
  author = {Sun, Zhongxiang and Si, Zihua and Zang, Xiaoxue and Leng, Dewei and Niu, Yanan and Song, Yang and Zhang, Xiao and Xu, Jun},
  booktitle = {Proceedings of the 32nd ACM International Conference on Information and Knowledge Management},
  year = {2023},
  doi = {10.1145/3583780.3615123},
  url = {https://doi.org/10.1145/3583780.3615123}
}
```
