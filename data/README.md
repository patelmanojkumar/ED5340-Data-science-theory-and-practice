# Data

Place course datasets in this directory only when they may be redistributed. The notebooks currently reference several external or course-provided files.

Use repository-relative paths so notebooks work across operating systems:

```python
from pathlib import Path

data_dir = Path("../..") / "data"
df = pd.read_csv(data_dir / "mobile_data.csv")
```

Common datasets referenced by the labs:

| Dataset | Used in |
| --- | --- |
| `mobile_data.csv` or `mobile_data (1).csv` | Linear regression labs |
| `Logistic_regression_ls.csv` | Logistic regression lab |
| `Train_dataset.csv` | Polynomial and regularization exercises |
| `Test_dataset.csv` | Polynomial and regularization exercises |

Paths beginning in `C:\Users\...` in the original notebooks should be replaced with paths under this directory.
