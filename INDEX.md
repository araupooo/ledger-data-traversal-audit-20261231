# Index
| Case | Claim | Log |
|---|---|---|
| ledger_hash_index | hash/index | logs/run.log:2 |
| limit_marker | limit/marker | logs/run.log:3 |
| binary_flag | binary | logs/run.log:4 |
| state_objects | state | logs/run.log:5 |
| queue_flag | queue | logs/run.log:6 |
| diff_flag | diff | logs/run.log:7 |
ALL_CHECKS_PASSED logs/run.log:8 Rerun python3 check_ledger_data.py; sha256sum -c MANIFEST.sha256
