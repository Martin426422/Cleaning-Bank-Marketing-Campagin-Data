
# Czyszczenie danych kampanii bankowej — CSV pod PostgreSQL (Python / Pandas)

## Cel projektu
Projekt czyści surowy zbiór **bank_marketing.csv** i generuje **trzy pliki CSV** zgodne z wymaganym schematem bazy PostgreSQL: `client.csv`, `campaign.csv`, `economics.csv`. Ujednolicamy wartości i typy, aby dane z tej kampanii można było bezpiecznie załadować do bazy oraz łatwo dokładać kolejne kampanie.

## Wejście
- **Plik:** `bank_marketing.csv`
- **Wykorzystywane kolumny (przykładowo):**
  - Klient: `client_id`, `age`, `job`, `marital`, `education`, `credit_default`, `mortgage`
  - Kampania: `client_id`, `number_contacts`, `contact_duration`, `previous_campaign_contacts`, `previous_outcome`, `campaign_outcome`, `day`, `month`
  - Ekonomia: `client_id`, `cons_price_idx`, `euribor_three_months`

## Pliki wyjściowe i zasady czyszczenia
### `client.csv`
- `client_id` *(integer)* — ID klienta
- `age` *(integer)* — wiek w latach
- `job` *(text)* — zamień `.` → `_`
- `marital` *(text)* — bez zmian
- `education` *(text)* — zamień `.` → `_`; `unknown` → `NULL`
- `credit_default` *(boolean)* — **1 jeśli** `yes`, **w przeciwnym razie 0`
- `mortgage` *(boolean)* — **1 jeśli** `yes`, **w przeciwnym razie 0`

### `campaign.csv`
- `client_id` *(integer)*
- `number_contacts` *(integer)* — liczba kontaktów w tej kampanii
- `contact_duration` *(integer)* — czas ostatniego kontaktu (sekundy)
- `previous_campaign_contacts` *(integer)* — kontakty w poprzedniej kampanii
- `previous_outcome` *(boolean)* — **1 jeśli** `success`, **w przeciwnym razie 0`
- `campaign_outcome` *(boolean)* — **1 jeśli** `yes`, **w przeciwnym razie 0`
- `last_contact_date` *(date)* — złożona z `day`, `month` i **roku = 2022**; format `YYYY-MM-DD`

### `economics.csv`
- `client_id` *(integer)*
- `cons_price_idx` *(float)*
- `euribor_three_months` *(float)*

> **Uwaga o booleanach:** w CSV zapisujemy `0/1` — w PostgreSQL łatwo zamienisz na `BOOLEAN` podczas importu.

## Szybki start
```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install pandas numpy jupyter
jupyter notebook
```

### Szkielet czyszczenia (przykład)
```python
import pandas as pd, numpy as np

df = pd.read_csv('bank_marketing.csv')

client_df = df[['client_id','age','job','marital','education','credit_default','mortgage']].copy()
client_df['job'] = client_df['job'].astype('string').str.replace('.', '_', regex=False)
client_df['education'] = (client_df['education'].astype('string')
                          .str.replace('.', '_', regex=False)
                          .replace({'unknown': np.nan}))
client_df['credit_default'] = (client_df['credit_default'].str.lower() == 'yes').astype(int)
client_df['mortgage']       = (client_df['mortgage'].str.lower() == 'yes').astype(int)
client_df.to_csv('client.csv', index=False)

campaign_df = df[['client_id','number_contacts','contact_duration',
                  'previous_campaign_contacts','previous_outcome','campaign_outcome',
                  'day','month']].copy()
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

## Przykładowe DDL dla PostgreSQL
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

## Licencja
MIT License © 2025 Martin Karwacki
