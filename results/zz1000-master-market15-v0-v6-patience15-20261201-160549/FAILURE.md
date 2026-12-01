# 失败原因

The training completed V0 early stopping, but the summary configuration check rejected config.json because runtime metadata adds top-level market_preprocessing and market_coverage fields beyond the expected model/training/data dictionary. The batch exited with code 1 before continuing V1-V6. This is a configuration validation bug in the frozen source, not a database timeout. Partial results are preserved.

- 退出码 1

## 缺少的必需产物

- `run/trials/V1_MASTER/attempt_*/best.pt`
- `run/trials/V1_MASTER/attempt_*/config.json`
- `run/trials/V1_MASTER/attempt_*/metrics.json`
- `run/trials/V1_MASTER/attempt_*/history.json`
- `run/trials/V1_MASTER/attempt_*/epoch_metrics.csv`
- `run/trials/V1_MASTER/attempt_*/epoch_ic.png`
- `run/trials/V1_MASTER/attempt_*/full_cumulative_ic_rankic.png`
- `run/trials/V1_MASTER/attempt_*/train_daily_metrics.csv`
- `run/trials/V1_MASTER/attempt_*/valid_daily_metrics.csv`
- `run/trials/V1_MASTER/attempt_*/test_daily_metrics.csv`
- `run/trials/V2_MASTER/attempt_*/best.pt`
- `run/trials/V2_MASTER/attempt_*/config.json`
- `run/trials/V2_MASTER/attempt_*/metrics.json`
- `run/trials/V2_MASTER/attempt_*/history.json`
- `run/trials/V2_MASTER/attempt_*/epoch_metrics.csv`
- `run/trials/V2_MASTER/attempt_*/epoch_ic.png`
- `run/trials/V2_MASTER/attempt_*/full_cumulative_ic_rankic.png`
- `run/trials/V2_MASTER/attempt_*/train_daily_metrics.csv`
- `run/trials/V2_MASTER/attempt_*/valid_daily_metrics.csv`
- `run/trials/V2_MASTER/attempt_*/test_daily_metrics.csv`
- `run/trials/V3_MASTER/attempt_*/best.pt`
- `run/trials/V3_MASTER/attempt_*/config.json`
- `run/trials/V3_MASTER/attempt_*/metrics.json`
- `run/trials/V3_MASTER/attempt_*/history.json`
- `run/trials/V3_MASTER/attempt_*/epoch_metrics.csv`
- `run/trials/V3_MASTER/attempt_*/epoch_ic.png`
- `run/trials/V3_MASTER/attempt_*/full_cumulative_ic_rankic.png`
- `run/trials/V3_MASTER/attempt_*/train_daily_metrics.csv`
- `run/trials/V3_MASTER/attempt_*/valid_daily_metrics.csv`
- `run/trials/V3_MASTER/attempt_*/test_daily_metrics.csv`
- `run/trials/V4_MASTER/attempt_*/best.pt`
- `run/trials/V4_MASTER/attempt_*/config.json`
- `run/trials/V4_MASTER/attempt_*/metrics.json`
- `run/trials/V4_MASTER/attempt_*/history.json`
- `run/trials/V4_MASTER/attempt_*/epoch_metrics.csv`
- `run/trials/V4_MASTER/attempt_*/epoch_ic.png`
- `run/trials/V4_MASTER/attempt_*/full_cumulative_ic_rankic.png`
- `run/trials/V4_MASTER/attempt_*/train_daily_metrics.csv`
- `run/trials/V4_MASTER/attempt_*/valid_daily_metrics.csv`
- `run/trials/V4_MASTER/attempt_*/test_daily_metrics.csv`
- `run/trials/V5_MASTER/attempt_*/best.pt`
- `run/trials/V5_MASTER/attempt_*/config.json`
- `run/trials/V5_MASTER/attempt_*/metrics.json`
- `run/trials/V5_MASTER/attempt_*/history.json`
- `run/trials/V5_MASTER/attempt_*/epoch_metrics.csv`
- `run/trials/V5_MASTER/attempt_*/epoch_ic.png`
- `run/trials/V5_MASTER/attempt_*/full_cumulative_ic_rankic.png`
- `run/trials/V5_MASTER/attempt_*/train_daily_metrics.csv`
- `run/trials/V5_MASTER/attempt_*/valid_daily_metrics.csv`
- `run/trials/V5_MASTER/attempt_*/test_daily_metrics.csv`
- `run/trials/V6_MASTER/attempt_*/best.pt`
- `run/trials/V6_MASTER/attempt_*/config.json`
- `run/trials/V6_MASTER/attempt_*/metrics.json`
- `run/trials/V6_MASTER/attempt_*/history.json`
- `run/trials/V6_MASTER/attempt_*/epoch_metrics.csv`
- `run/trials/V6_MASTER/attempt_*/epoch_ic.png`
- `run/trials/V6_MASTER/attempt_*/full_cumulative_ic_rankic.png`
- `run/trials/V6_MASTER/attempt_*/train_daily_metrics.csv`
- `run/trials/V6_MASTER/attempt_*/valid_daily_metrics.csv`
- `run/trials/V6_MASTER/attempt_*/test_daily_metrics.csv`

[完整归档和诊断日志](https://github.com/ai-macro-quant/experiment-queue/releases/tag/result-zz1000-master-market15-v0-v6-patience15-20261201-160549)
