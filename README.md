# ClaimGuard data remote

Public DVC remote of [ClaimGuard](https://github.com/Dobriy15/claimguard-fraud-mlops).
It holds only the DVC cache of the raw training data, in DVC's remote layout
(`files/md5/<first two characters>/<rest of the MD5>`), so anyone can restore the data
without credentials:

```bash
uv run --locked dvc pull
```

| File | MD5 | Size |
| --- | --- | --- |
| `data/01_raw/fraud_oracle.csv` | `b8e601d515792e8fa1b8780b932ce433` | 3,618,564 bytes |

Data: Vehicle Insurance Claim Fraud Detection (Oracle), released under CC0 1.0. Source and
SHA-256 are recorded in the project's `data/README.md`.
