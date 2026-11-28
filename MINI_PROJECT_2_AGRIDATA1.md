# Mini Project 2: AgriData Explorer

##Reshape and validate the crop data

```python
from pathlib import Path
import re

import pandas as pd


SOURCE = Path("data/icrisat_district.csv")
OUTPUT = Path("clean/crop_production.csv")
ID_COLUMNS = ["DIST CODE", "YEAR", "STATE CODE", "STATE NAME", "DIST NAME"]
MEASURE_PATTERN = re.compile(
    r"^(?P<crop>.+?)\s+(?P<measure>AREA|PRODUCTION|YIELD)(?:\s*\([^)]*\))?$",
    re.IGNORECASE,
)


def prepare_data(source=SOURCE, output=OUTPUT):
    wide = pd.read_csv(source)
    wide.columns = wide.columns.str.strip().str.upper()
    wide = wide.dropna(axis="columns", how="all")
    missing = [column for column in ID_COLUMNS if column not in wide]
    if missing:
        raise ValueError(f"Dataset is missing identifier columns: {missing}")

    measure_columns = []
    for column in wide.columns:
        if MEASURE_PATTERN.match(column):
            measure_columns.append(column)
    if not measure_columns:
        raise ValueError("No crop AREA/PRODUCTION/YIELD columns were recognized.")

    long = wide.melt(
        id_vars=ID_COLUMNS,
        value_vars=measure_columns,
        var_name="source_measure",
        value_name="value",
    )
    parsed = long["source_measure"].str.extract(MEASURE_PATTERN)
    long["crop"] = parsed["crop"].str.strip().str.title()
    long["measure"] = parsed["measure"].str.lower()
    long["value"] = pd.to_numeric(long["value"], errors="coerce")
    tidy = long.pivot_table(
        index=ID_COLUMNS + ["crop"],
        columns="measure",
        values="value",
        aggfunc="first",
    ).reset_index()
    tidy.columns.name = None
    tidy.columns = [str(column).strip().lower() for column in tidy.columns]
    tidy = tidy.rename(
        columns={
            "dist code": "district_code",
            "year": "year",
            "state code": "state_code",
            "state name": "state_name",
            "dist name": "district_name",
            "area": "area_1000_ha",
            "production": "production_1000_tons",
            "yield": "yield_kg_ha",
        }
    )
    tidy["year"] = pd.to_numeric(tidy["year"], errors="coerce")
    key = ["district_code", "year", "crop"]
    if tidy.duplicated(key).any():
        raise ValueError("Duplicate district/year/crop rows found; inspect source before aggregating.")

    missing_yield = tidy["yield_kg_ha"].isna() & (tidy["area_1000_ha"] > 0)
    tidy.loc[missing_yield, "yield_kg_ha"] = (
        tidy.loc[missing_yield, "production_1000_tons"]
        / tidy.loc[missing_yield, "area_1000_ha"] * 1000
    )
    tidy = tidy.dropna(subset=["state_name", "district_name", "year", "crop"])
    output.parent.mkdir(parents=True, exist_ok=True)
    tidy.to_csv(output, index=False)
    print(f"Saved {len(tidy):,} rows and {tidy['crop'].nunique()} crops to {output}")
    return tidy


if __name__ == "__main__":
    prepare_data()
```
##Create an analytical SQL table

Create `schema.sql`:

```sql
CREATE TABLE IF NOT EXISTS crop_production (
    district_code TEXT NOT NULL,
    year INTEGER NOT NULL,
    state_code TEXT,
    state_name TEXT NOT NULL,
    district_name TEXT NOT NULL,
    crop TEXT NOT NULL,
    area_1000_ha REAL,
    production_1000_tons REAL,
    yield_kg_ha REAL,
    PRIMARY KEY (district_code, year, crop)
);

CREATE INDEX IF NOT EXISTS idx_crop_year ON crop_production(crop, year);
CREATE INDEX IF NOT EXISTS idx_state_crop ON crop_production(state_name, crop);
```

Load CSV to SQLite:

```python
import sqlite3
import pandas as pd

data = pd.read_csv("clean/crop_production.csv")
with open("schema.sql", encoding="utf-8") as file:
    schema = file.read()
with sqlite3.connect("agridata.db") as connection:
    connection.executescript(schema)
    data.to_sql("crop_production", connection, if_exists="replace", index=False)
```

##Answer SQL questions

```sql
-- 1. Rice production by year; top three states each year
WITH state_year AS (
  SELECT year, state_name, SUM(production_1000_tons) AS production,
         ROW_NUMBER() OVER (PARTITION BY year ORDER BY SUM(production_1000_tons) DESC) AS rank
  FROM crop_production WHERE upper(crop) = 'RICE'
  GROUP BY year, state_name
)
SELECT year, state_name, production FROM state_year WHERE rank <= 3 ORDER BY year, rank;

-- 2. Wheat yield increase by district over the latest five-year interval
WITH bounds AS (SELECT MAX(year) AS latest_year FROM crop_production),
yield_by_year AS (
  SELECT district_code, district_name, state_name, year,
         1000.0 * SUM(production_1000_tons) / NULLIF(SUM(area_1000_ha), 0) AS yield_kg_ha
  FROM crop_production WHERE upper(crop) = 'WHEAT'
  GROUP BY district_code, district_name, state_name, year
)
SELECT recent.state_name, recent.district_name,
       recent.yield_kg_ha - past.yield_kg_ha AS yield_change_kg_ha
FROM yield_by_year recent
JOIN yield_by_year past ON recent.district_code = past.district_code
 AND recent.year = past.year + 5
WHERE recent.year = (SELECT latest_year FROM bounds)
ORDER BY yield_change_kg_ha DESC LIMIT 5;

-- 3. Five-year oilseed production growth by state
WITH yearly AS (
  SELECT state_name, year, SUM(production_1000_tons) AS production
  FROM crop_production WHERE upper(crop) = 'OILSEEDS'
  GROUP BY state_name, year
), latest AS (SELECT MAX(year) AS y FROM yearly)
SELECT now.state_name, now.production AS latest_production, old.production AS prior_production,
       100.0 * (now.production - old.production) / NULLIF(old.production, 0) AS growth_pct
FROM yearly now JOIN yearly old ON now.state_name = old.state_name AND old.year = now.year - 5
WHERE now.year = (SELECT y FROM latest)
ORDER BY growth_pct DESC;

-- 5. Cotton production trend by state
SELECT year, state_name, SUM(production_1000_tons) AS production_1000_tons
FROM crop_production WHERE upper(crop) = 'COTTON'
GROUP BY year, state_name ORDER BY state_name, year;

-- 6. Districts with the highest groundnut production in 2017
SELECT state_name, district_name, SUM(production_1000_tons) AS production
FROM crop_production WHERE upper(crop) = 'GROUNDNUT' AND year = 2017
GROUP BY state_name, district_name ORDER BY production DESC LIMIT 10;

-- 7. Annual weighted average maize yield
SELECT year, 1000.0 * SUM(production_1000_tons) / NULLIF(SUM(area_1000_ha), 0) AS yield_kg_ha
FROM crop_production WHERE upper(crop) = 'MAIZE' GROUP BY year ORDER BY year;

-- 8. Total oilseed area by state
SELECT state_name, SUM(area_1000_ha) AS area_1000_ha
FROM crop_production WHERE upper(crop) = 'OILSEEDS'
GROUP BY state_name ORDER BY area_1000_ha DESC;

-- 9. Districts with the highest weighted rice yield
SELECT state_name, district_name,
       1000.0 * SUM(production_1000_tons) / NULLIF(SUM(area_1000_ha), 0) AS yield_kg_ha
FROM crop_production WHERE upper(crop) = 'RICE'
GROUP BY state_name, district_name ORDER BY yield_kg_ha DESC LIMIT 10;

-- 10. Rice vs wheat production in the top five states over the latest ten years
WITH state_totals AS (
  SELECT state_name, SUM(production_1000_tons) AS total
  FROM crop_production WHERE upper(crop) IN ('RICE', 'WHEAT')
  GROUP BY state_name ORDER BY total DESC LIMIT 5
), bounds AS (SELECT MAX(year) AS last_year FROM crop_production)
SELECT year, state_name, upper(crop) AS crop, SUM(production_1000_tons) AS production
FROM crop_production
WHERE upper(crop) IN ('RICE', 'WHEAT')
  AND state_name IN (SELECT state_name FROM state_totals)
  AND year > (SELECT last_year - 10 FROM bounds)
GROUP BY year, state_name, crop ORDER BY year, state_name, crop;
```

For question 4:

```python
import pandas as pd

data = pd.read_csv("clean/crop_production.csv")
major = data[data["crop"].str.upper().isin(["RICE", "WHEAT", "MAIZE"])]
correlation = major.groupby(["state_name", "district_name", "crop"]).apply(
    lambda group: group["area_1000_ha"].corr(group["production_1000_tons"]),
    include_groups=False,
)
print(correlation.dropna().sort_values(ascending=False).head(20))
```

The brief also lists some named-crop EDA items (millets, sorghum, sunflower, soybean, sugarcane). Use the same `crop` field and group-by patterns above; verify the exact crop labels in the cleaned file before filtering.

##Build the Power BI report

```DAX
Total Production (000 tons) = SUM(crop_production[production_1000_tons])
Total Area (000 ha) = SUM(crop_production[area_1000_ha])
Weighted Yield (kg/ha) =
    DIVIDE(
        SUM(crop_production[production_1000_tons]) * 1000,
        SUM(crop_production[area_1000_ha])
    )
```