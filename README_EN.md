
# Bank Marketing Data Cleaning — PostgreSQL-Ready CSVs (Python / Pandas)

## Overview
This project cleans a raw **bank marketing** dataset and produces **three PostgreSQL‑ready CSV files** (`client.csv`, `campaign.csv`, `economics.csv`) that conform to a specified schema. The goal is to standardize values and data types so that this campaign’s data can be loaded into a relational database and future campaigns can be appended seamlessly.

## Input
- **File:** `bank_marketing.csv`
- **Example columns used:**
  - Client: `client_id`, `age`, `job`, `marital`, `education`, `credit_default`, `mortgage`
  - Campaign: `client_id`, `number_contacts`, `contact_duration`, `previous_campaign_contacts`, `previous_outcome`, `campaign_outcome`, `day`, `month`
  - Economics: `client_id`, `cons_price_idx`, `euribor_three_months`

## Output Files & Cleaning Rules
### `client.csv`
- **Columns:**
  - `client_id` *(integer)* — Client ID
  - `age` *(integer)* — Client age in years
  - `job` *(text)* — Replace `.` with `_`
  - `marital` *(text)* — As is
  - `education` *(text)* — Replace `.` with `_`; convert `unknown` → `NULL`
  - `credit_default` *(boolean)* — **1 if** `yes`, **else 0`
  - `mortgage` *(boolean)* — **1 if** `yes`, **else 0`

### `campaign.csv`
- **Columns:**
  - `client_id` *(integer)*
  - `number_contacts` *(integer)* — Contacts in current campaign
  - `contact_duration` *(integer)* — Last contact duration (seconds)
  - `previous_campaign_contacts` *(integer)*
  - `previous_outcome` *(boolean)* — **1 if** `success`, **else 0`
  - `campaign_outcome` *(boolean)* — **1 if** `yes`, **else 0`
  - `last_contact_date` *(date)* — Built from `day`, `month`, and **fixed** `year=2022` → format `YYYY-MM-DD`

### `economics.csv`
- **Columns:**
  - `client_id` *(integer)*
  - `cons_price_idx` *(float)*
  - `euribor_three_months` *(float)*

> **Note on booleans:** CSVs store booleans as `0/1` for portability; in PostgreSQL you can cast to `BOOLEAN` at load time.

## Quick Start
```bash
# (optional) venv
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

pip install pandas numpy jupyter
jupyter notebook  # or run your .py script
```

### Minimal Cleaning Skeleton (illustrative)
```python
import pandas as pd, numpy as np

df = pd.read_csv('bank_marketing.csv')

client_df = df[[
    'client_id','age','job','marital','education','credit_default','mortgage'
]].copy()
client_df['job'] = client_df['job'].astype('string').str.replace('.', '_', regex=False)
client_df['education'] = (client_df['education'].astype('string')
                          .str.replace('.', '_', regex=False)
                          .replace({'unknown': np.nan}))
client_df['credit_default'] = (client_df['credit_default'].str.lower() == 'yes').astype(int)
client_df['mortgage']       = (client_df['mortgage'].str.lower() == 'yes').astype(int)
client_df.to_csv('client.csv', index=False)

campaign_df = df[[
    'client_id','number_contacts','contact_duration',
    'previous_campaign_contacts','previous_outcome','campaign_outcome',
    'day','month'
]].copy()
campaign_df['previous_outcome'] = (campaign_df['previous_outcome'].str.lower() == 'success').astype(int)
campaign_df['campaign_outcome'] = (campaign_df['campaign_outcome'].str.lower() == 'yes').astype(int)
campaign_df['year'] = 2022
campaign_df['last_contact_date'] = pd.to_datetime(
    dict(year=campaign_df['year'], month=campaign_df['month'], day=campaign_df['day']), errors='coerce'
).dt.strftime('%Y-%m-%d')
campaign_df = campaign_df[['client_id','number_contacts','contact_duration',
                           'previous_campaign_contacts','previous_outcome',
                           'campaign_outcome','last_contact_date']]
campaign_df.to_csv('campaign.csv', index=False)

economics_df = df[['client_id','cons_price_idx','euribor_three_months']].copy()
economics_df.to_csv('economics.csv', index=False)
```

## Example PostgreSQL DDL
```sql
CREATE TABLE client (
  client_id BIGINT PRIMARY KEY,
  age INTEGER,
  job TEXT,
  marital TEXT,
  education TEXT,
  credit_default BOOLEAN,
  mortgage BOOLEAN
);

CREATE TABLE campaign (
  client_id BIGINT REFERENCES client(client_id),
  number_contacts INTEGER,
  contact_duration INTEGER,
  previous_campaign_contacts INTEGER,
  previous_outcome BOOLEAN,
  campaign_outcome BOOLEAN,
  last_contact_date DATE
);

CREATE TABLE economics (
  client_id BIGINT REFERENCES client(client_id),
  cons_price_idx DOUBLE PRECISION,
  euribor_three_months DOUBLE PRECISION
);
```

## License
MIT License © 2025 Martin Karwacki
