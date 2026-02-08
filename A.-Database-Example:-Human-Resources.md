Se ha usado el entorno Python para preparar a sqlite3, en una llamada funcional que importa los datos del entorno GitHub, después de haberlos pasado a un formato csv que permite una carga rápida y eficiente.

Las tablas han recibido nombres para el entorno SQL, e internamente se han guardado como bases de datos (dataframes) de NumPy. Esto solo afecta a que podemos usar la función display para enseñar el Head+Tail de los datos obtenidos por la Query. La ventaja es que tablas largas se colapsan automáticamente.

````py
import pandas as pd
import sqlite3

base_url = "https://raw.githubusercontent.com/JulTob/Data/main/PD/HR/"

table_files = {
    "COUNTRIES":   "HR_countries.csv",
    "DEPARTMENTS": "HR_departments.csv",
    "EMPLOYEES":   "HR_employees.csv",
    "JOB_HISTORY": "HR_job_history.csv",
    "JOBS":        "HR_jobs.csv",
    "LOCATIONS": "HR_locations.csv",
    "REGIONS": "HR_regions.csv",
    }

dfs = {}
for table_name, filename in table_files.items():
    url = base_url + filename
    dfs[table_name] = pd.read_csv(url)

# Create a SQLite in-memory database (or specify a file path like 'HR.sqlite')
conn = sqlite3.connect(":memory:") # Using ':memory:' for an in-memory database

for table_name, df in dfs.items():
    df.to_sql(table_name, conn, if_exists="replace", index=False)

print("SQLite database created with tables:")
# Query to check table names
query_tables = "SELECT name FROM sqlite_master WHERE type='table';"
display(pd.read_sql_query(query_tables, conn))

# The connection 'conn' is now open and contains your data, ready for queries
# We will keep the connection open for subsequent queries.
````

SQLite database created with tables:

| name |
| -- |
COUNTRIES
DEPARTMENTS
EMPLOYEES
JOB_HISTORY
JOBS
LOCATIONS
REGIONS


Realizamos una función que aisla el procedimiento interno, permitiendo centrarnos en las solicitudes de SQL. Además, aporta invariablemente el tamaño de los datos solicitados, con un print del número de entradas, los datos por entrada, y el total de datos recogidos.

```py

sql_query = """
Select *
From COUNTRIES;
"""

def SQL(sql_query):
    df_result = pd.read_sql_query(sql_query, conn)
    display(df_result)
    rows, cols = df_result.shape
    print(f"{rows}x{cols}: {rows * cols} data elements")

SQL(sql_query)

```


country_id | country_name | region_id
-- | -- | --
AR | Argentina | 2
AU | Australia | 3
BE | Belgium | 1
BR | Brazil | 2
CA | Canada | 2
CH | Switzerland | 1
CN | China | 3
DE | Germany | 1
DK | Denmark | 1
EG | Egypt | 4
FR | France | 1
HK | HongKong | 3
IL | Israel | 4
IN | India | 3
IT | Italy | 1
JP | Japan | 3
KW | Kuwait | 4
MX | Mexico | 2
NG | Nigeria | 4
NL | Netherlands | 1
SG | Singapore | 3
UK | United Kingdom | 1
US | United States of America | 2
ZM | Zambia | 4
ZW | Zimbabwe | 4

> 25x3: 75 data elements 


```py
SQL("""
Select *
From DEPARTMENTS;
""")
```


department_id | department_name | manager_id | location_id
-- | -- | -- | --
10 | Administration | 200.0 | 1700
20 | Marketing | 201.0 | 1800
30 | Purchasing | 114.0 | 1700
40 | Human Resources | 203.0 | 2400
50 | Shipping | 121.0 | 1500
60 | IT | 103.0 | 1400
70 | Public Relations | 204.0 | 2700
80 | Sales | 145.0 | 2500
90 | Executive | 100.0 | 1700
100 | Finance | 108.0 | 1700
110 | Accounting | 205.0 | 1700
120 | Treasury | NaN | 1700
130 | Corporate Tax | NaN | 1700
140 | Control And Credit | NaN | 1700
150 | Shareholder Services | NaN | 1700
160 | Benefits | NaN | 1700
170 | Manufacturing | NaN | 1700
180 | Construction | NaN | 1700
190 | Contracting | NaN | 1700
200 | Operations | NaN | 1700
210 | IT Support | NaN | 1700
220 | NOC | NaN | 1700
230 | IT Helpdesk | NaN | 1700
240 | Government Sales | NaN | 1700
250 | Retail Sales | NaN | 1700
260 | Recruiting | NaN | 1700
270 | Payroll | NaN | 1700

> 27x4: 108 data elements

En este diagrama Podemos consultar la estructura ER simplificada. El tenerla en texto me permite consultar nombres y copiarlo de manera sencilla para las queries.

```txt
Legend:
⬜️ = Primary Key (Color matches table)
⚪️ = Foreign Key (Color matches related table)

Table Color Codes:
🟥 = REGIONS
🟧 = COUNTRIES
🟨 = LOCATIONS
🟩 = DEPARTMENTS
🟦 = EMPLOYEES
🟪 = JOBS
🟫 = JOB_HISTORY


┌───────────────────┐
│ 🟥     REGIONS    │
├───────────────────┤
│ 🟥 REGION_ID      │
│    REGION_NAME    │
└───────────────────┘

┌──────────────────────┐
│ 🟧     COUNTRIES     │
├──────────────────────┤
│ 🟧 COUNTRY_ID        │
│    COUNTRY_NAME      │
│ 🔴 REGION_ID         │ ⟵ | (1:M) has | ⟵  🟥 REGIONS
└──────────────────────┘

┌─────────────────────┐
│ 🟨     LOCATIONS    │
├─────────────────────┤
│ 🟨 LOCATION_ID       │
│    STREET_ADDRESS    │
│    POSTAL_CODE       │
│    CITY              │
│    STATE_PROVINCE    │
│ 🟠 COUNTRY_ID        │ ⟵ | (1:M) has | ⟵ 🟧 COUNTRIES
└──────────────────────┘

┌───────────────────────┐
│ 🟩     DEPARTMENTS    │
├───────────────────────┤
│ 🟩 DEPARTMENT_ID      │
│    DEPARTMENT_NAME    │
│ 🔵 MANAGER_ID         │ ⟵ | (1:M) manages | ⟵ 🟦EMPLOYEES
│ 🟡 LOCATION_ID        │ ⟵ | (1:M) hosts | ⟵ 🟨LOCATIONS
└───────────────────────┘

┌────────────────────┐
│ 🟦     EMPLOYEES    │
├─────────────────────┤
│ 🟦 EMPLOYEE_ID      │
│    FIRST_NAME       │
│    LAST_NAME        │
│    EMAIL            │
│    PHONE_NUMBER     │
│    HIRE_DATE        │
│ 🟣 JOB_ID           │ ⟵ | (1:M) assigned to | ⟵ 🟪JOBS
│    SALARY           │
│    COMMISSION_PCT   │
│ 🔵 MANAGER_ID       │ ⟵ | (1:M) supervises | ⟵ 🟦EMPLOYEES
│ 🟢 DEPARTMENT_ID    │ ⟵ | (1:M) belongs to | ⟵ 🟩DEPARTMENTS
└─────────────────────┘

┌─────────────────────┐
│ 🟫   JOB_HISTORY    │
├─────────────────────┤
│ 🟫🔵 EMPLOYEE_ID     │ ⟵ | (1:M) has history | ⟵ 🟦EMPLOYEES
│ 🟫 START_DATE       │
│    END_DATE         │
│ 🟣 JOB_ID           │ ⟵ | (1:M) recorded in | ⟵ 🟪JOBS
│ 🟢 DEPARTMENT_ID    │ ⟵ | (1:M) includes | ⟵ 🟩DEPARTMENTS
└─────────────────────┘

┌──────────────────┐
│ 🟪     JOBS      │
├──────────────────┤
│ 🟪 JOB_ID        │
│    JOB_TITLE     │
│    MIN_SALARY    │
│    MAX_SALARY    │
└──────────────────┘

```