# Amazon Delivery Performance Dashboard

BAT 401 – Fundamentals of Business Analytics, final project (Logistics and Delivery sector).

**Live dashboard (Looker Studio):** https://datastudio.google.com/reporting/de3b7467-7946-4242-9aca-232ae70a3ce4

## Problem

The delivery operation can't see which conditions lengthen delivery time, so it can't plan staffing, vehicle allocation or dispatch well. This project cleans the order data and builds a four-page dashboard that shows where, when and why deliveries run late.

## Dataset

| Field | Value |
|---|---|
| Title | Amazon Delivery Dataset |
| Author | Sujal Suthar (Kaggle) |
| URL | https://www.kaggle.com/datasets/sujalsuthar/amazon-delivery-dataset |
| Location | India |
| Period | 2022-02-11 to 2022-04-06 |
| Raw size | 43,739 rows × 16 columns |
| Clean size | 40,153 rows × 16 columns |

## Project structure

```
amazon-delivery/
├── data/
│   ├── raw/amazon_delivery.csv          original file, never edited
│   ├── clean/amazon_delivery_clean.csv  cleaned output used by Looker Studio
│   ├── charts/                          individual chart screenshots
│   └── pdf dashboard_pages-to-jpg-*.jpg full dashboard pages
├── cleaning.ipynb                       data understanding and cleaning
├── Cruzat_Emanuel_FinalProjectDocu.md   project documentation
└── Cruzat_Emanuel_Video_Presentation_Script.md
```

## Data cleaning

All cleaning is in [cleaning.ipynb](cleaning.ipynb) (Python, pandas). The raw file is loaded, copied, and every fix is applied to the copy.

1. Checked for duplicates: none in full rows or `Order_ID`.
2. Stripped trailing spaces from text columns (`Traffic`, `Vehicle`, `Area`).
3. Converted the text `"NaN"` in `Traffic` and `Order_Time` (91 rows) to real nulls.
4. Fixed the `Metropolitian` typo to `Metropolitan` and set `Vehicle` and `Category` to title case.
5. Replaced invalid `Agent_Rating` values (above 5) and underage `Agent_Age` values (15) with the median.
6. Flipped negative store coordinates with `abs()` and removed zero coordinates.
7. Converted `Order_Date`, `Order_Time` and `Pickup_Time` to date and time types.
8. Filled missing ratings and ages with the median, and dropped the 3,586 rows with no usable coordinates or order time.
9. Verified there are no nulls or duplicates, then exported to `data/clean/`.

### Run it

```bash
python3 -m venv venv
source venv/bin/activate
pip install pandas numpy ipykernel
```

Open `cleaning.ipynb`, select the `venv` kernel, and run all cells.

## Calculated fields (in Looker Studio)

| Field | Formula |
|---|---|
| `Order_Hour` | `CAST(LEFT_TEXT(Order_Time, 2) AS NUMBER)` |
| `Day_of_Week` | `FORMAT_DATETIME("%A", PARSE_DATE("%Y-%m-%d", Order_Date))` |
| `On Time %` | `SUM(CASE WHEN Delivery_Time <= 125 THEN 1 ELSE 0 END) / COUNT(Order_ID)` |
| `Distance_km` | Haversine distance between store and drop coordinates |

On time means a delivery of 125 minutes or less, which is the median `Delivery_Time`.

## Dashboard

### Page 1: Overview

KPI scorecards, daily delivery time trend, order share by vehicle, and store locations.

![Overview](data/pdf%20dashboard_pages-to-jpg-0001.jpg)

### Page 2: Time & Peak Hours

Day-by-hour peak matrix, hourly order volume against delivery time, and average delivery time by weekday.

![Time & Peak Hours](data/pdf%20dashboard_pages-to-jpg-0002.jpg)

### Page 3: Conditions

Traffic and weather impact, distance against delivery time, and average delivery time by area.

![Conditions](data/pdf%20dashboard_pages-to-jpg-0003.jpg)

### Page 4: Categories & Agent

Average delivery time by product category, agent rating against delivery time, and a category performance table.

![Categories & Agent](data/pdf%20dashboard_pages-to-jpg-0004.jpg)

Individual chart screenshots are in [data/charts](data/charts).

## Key findings

| Metric | Value |
|---|---|
| Total orders | 40,153 |
| Average delivery time | 125.08 min |
| On-time rate | 52.88% |
| Average agent rating | 4.63 |

- Deliveries are slowest from 7 to 9 PM (up to 148.67 min on average), when order volume passes 4,000 per hour.
- Wednesday is the slowest day (131.84 min) and Thursday the fastest (120.40 min).
- Jam traffic with fog or cloudy weather averages about 174 min, compared with under 107 min in low traffic.
- Motorcycles carry 58.7% of orders but average 131.11 min, about 15 min slower than scooters and vans.
- Metropolitan areas hold 75% of orders and average 129.84 min.
- Agents rated 4.5 or higher deliver about 50 min faster than agents rated below 4.5.

## Recommendations

1. Stagger midday breaks and add evening staff on Wednesday and Friday.
2. Move some urban orders from motorcycles to scooters, and tighten metropolitan delivery zones.
3. Extend customer delivery estimates during jam traffic in fog or cloudy weather.
4. Give peak evening shifts to agents rated 4.5 or higher, and coach agents below that.

## Reference

Suthar, S. (2024). *Amazon delivery dataset* [Data set]. Kaggle. https://www.kaggle.com/datasets/sujalsuthar/amazon-delivery-dataset
