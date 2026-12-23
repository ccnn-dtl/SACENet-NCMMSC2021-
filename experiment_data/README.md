# 时序模型调参实验数据

本目录包含 `SACENet对比调参.ipynb` 使用的音频、特征和实验结果。

## 目录结构

- `NCMMSC2021模型对比_SACENet/数据/`：123 个预处理后的 WAV 音频（HC/MCI/AD）及 `processed_index.csv`
- `NCMMSC2021模型对比_SACENet/特征/mfcc/`：123 个 39 维 MFCC 特征（`.npy`）
- `NCMMSC2021模型对比_SACENet/特征/temporal/`：每个样本的时序统计特征（`.json`）
- `NCMMSC2021模型对比_SACENet/特征/sacent_features_index_seed42.csv`：特征索引
- `NCMMSC2021模型对比_SACENet/数据划分/seed_42/dataset_split.csv`：数据集划分
- `NCMMSC2021模型对比_序列模型调参/`：实验配置、派生数据，以及 5 个模型 × 8 组配置的调参和最终结果

## 注意

- notebook 和索引 CSV 中保留了原实验机的绝对路径（`D:\...`），复现时需要调整为本机路径。
- 本数据来自包含 HC、MCI、AD 被试的语音实验，请遵守原数据集的授权、隐私和伦理要求。