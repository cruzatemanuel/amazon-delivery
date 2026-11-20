# BAT 401 Final Project Guidelines

**Course:** BAT 401 – Fundamentals of Business Analytics (1st Semester AY 2026-2027)
**Sector:** Logistics and Delivery
**Dataset:** Amazon Delivery Dataset by Sujal Suthar (Kaggle)
**Cleaning platform:** VS Code with a Jupyter notebook (`cleaning.ipynb`)
**Dashboard tool:** Tableau or Looker Studio (to be decided)

---

## 1. What the project requires

| # | Requirement | Details |
|---|---|---|
| 1 | Find a dataset | Business-related, 1,000+ rows |
| 2 | Clean and prepare the data | Clean it before loading into the visualization tool |
| 3 | Choose a visualization tool | Tableau or Looker Studio |
| 4 | Create visualizations | Charts must help decision making (trends, comparisons, totals, patterns) |
| 5 | Build an interactive dashboard | One dashboard, with filters or interactive elements, clear, readable, professional |
| 6 | Documentation (PDF) | See section 6 |
| 7 | Video presentation | 5 minutes maximum, presented as a report to a company head office |
| 8 | Submission | See section 8 |

Each student or group must have a different sector.

---

## 2. Grading rubric (100 points)

| Criteria | Points | Top-score requirement |
|---|---|---|
| Dataset selection | 10 | Business dataset, 1,000+ rows, appropriate and relevant |
| Data cleaning and preparation | 15 | Missing values fixed, formats corrected, duplicates removed, clean dataset |
| Visualizations (charts) | 25 | Multiple charts, correct types, informative, clearly designed |
| Interactive dashboard | 20 | Complete, interactive, well organized, professional |
| Documentation (PDF) | 20 | Complete, clear, well written, right file format |
| Video presentation | 10 | Clear explanation, confident delivery, charts and insights fully presented |

Watch-outs:
- Going over 5 minutes in the video caps the score at 7/10.
- A wrong file format or one incomplete section drops documentation to 15/20.
- Charts that lack clarity or insight cap visualizations at 18/25.
- A dashboard missing interactive elements caps at 15/20.

---

## 3. Dataset

| Field | Value |
|---|---|
| Title | Amazon Delivery Dataset |
| Author | Sujal Suthar |
| Organization | Kaggle (individual contributor), unless the page states otherwise |
| Release year | **Check on the Kaggle page.** Must be within 5 years (2021 or later). |
| Country / location | Check the page. The coordinates appear to fall in India. |
| URL | https://www.kaggle.com/datasets/sujalsuthar/amazon-delivery-dataset |

Facts from the file itself:
- 43,739 rows and 16 columns
- Orders from 2022-02-11 to 2022-04-06 (44 days)
- No duplicate rows and no duplicate Order_IDs

Columns: Order_ID, Agent_Age, Agent_Rating, Store_Latitude, Store_Longitude, Drop_Latitude, Drop_Longitude, Order_Date, Order_Time, Pickup_Time, Weather, Traffic, Vehicle, Area, Delivery_Time, Category.

---

## 4. Data understanding and cleaning

### 4.1 Setup (VS Code)

1. Python 3.12 or 3.13, with the Python and Jupyter extensions installed.
2. Project folder `amazon-delivery` in Downloads (internal drive, not an external drive).
3. Folder layout:
   ```
   amazon-delivery/
   ├── data/
   │   ├── raw/      (original CSV, never edit)
   │   └── clean/    (cleaned CSV)
   ├── cleaning.ipynb
   └── .gitignore    (venv/, .ipynb_checkpoints/, .DS_Store)
   ```
4. Create a venv, then `pip install pandas numpy ipykernel`, and select that venv as the notebook kernel.
5. Commit and push to GitHub. Save the notebook after running cells so the outputs render on GitHub.

### 4.2 Notebook structure

Use a Markdown heading for each section: Load, Understanding, Cleaning (one sub-heading per problem), Feature engineering, Export.

For every problem use three cells: **show the problem**, **fix it**, **show it fixed**. Screenshot these as evidence.

### 4.3 Understanding commands

```python
df.shape
df.head()
df.info()
df.describe()
df.isnull().sum()
df.duplicated().sum()
df["Order_ID"].duplicated().sum()
df["Weather"].value_counts(dropna=False)   # repeat for Traffic, Vehicle, Area
```

### 4.4 Problems found in the dataset

Verify each one against your own output before logging it.

| Column | Problem | Count |
|---|---|---|
| Agent_Rating | Missing values | 54 |
| Weather | Missing values | 91 |
| Traffic | Text "NaN " stored as a string | 91 |
| Order_Time | Text "NaN" in the same 91 rows, so it can't be parsed | 91 |
| Traffic, Vehicle, Area | Trailing spaces | All rows |
| Area | Misspelling "Metropolitian" | 32,698 |
| Order_Date, Order_Time, Pickup_Time | Stored as text | All rows |
| Agent_Rating | Values above 5 (all 6.0) | 53 |
| Agent_Rating | Values below 2.5 | 38 |
| Agent_Age | Age 15 (under working age) | 38 |
| Store_Latitude / Longitude | Both equal 0 (invalid location) | 3,505 |
| Store_Latitude | Negative values (sign errors) | 188 |
| Store_Longitude | Negative values (sign errors) | 27 |
| Pickup_Time | Pickup is after midnight, giving a negative time difference | 828 |
| Delivery_Time | IQR outliers | 79 |
| Vehicle | Only 15 bicycle rows | 15 |

Notes:
- The 91 rows missing Weather, Traffic and Order_Time are the same rows.
- Flipping the negative store coordinates with `abs()` gives normal distances.
- The 3,505 zero-coordinate rows can't go on a map but still have usable distance offsets. Exclude them from map charts only.
- With only 44 days of data, use daily or weekly trends, not monthly.
- Small categories (bicycle, Semi-Urban) are too small to compare reliably. Group or label them.

### 4.5 Order of cleaning

1. Text problems (spaces, misspelling, "NaN" strings to real nulls)
2. Missing values (decide drop vs. fill and write down why)
3. Invalid values (ages, ratings, coordinates)
4. Data types (dates and times)
5. Outliers (decide keep, flag or remove, and justify)

Check `df.shape` after every step. The final row count should land roughly between 43,557 and 43,648.

### 4.6 Cleaning log (required table)

| No. | Column Name / Row No. | Problem Identified | Method | Evidence |
|---|---|---|---|---|
| 1 | | | Understanding / Preparation | code or screenshot |

Aim for at least 8 to 10 entries, covering missing values, data types, text inconsistencies, invalid values and outliers.

### 4.7 Feature engineering

- Order hour and day of week
- Pickup delay in minutes (handle the midnight rollover)
- Distance in km between store and drop (haversine), expected range about 1 to 21 km
- Delivery status label (On time or Delayed). The file has no official definition, so state and defend your threshold (for example the median Delivery_Time).

### 4.8 Export

```python
df.to_csv("data/clean/clean_deliveries.csv", index=False)
```

Reload the saved file and check `df.shape` and `df.isnull().sum()` to confirm.

---

## 5. Visualizations and dashboard

### 5.1 Business problem and objectives

**Problem (adapt in your own words):** The delivery operation has no clear view of which conditions lengthen delivery time, so it cannot plan staffing and dispatch well.

**Objectives:**
1. Measure overall delivery performance.
2. Identify areas, hours and days with the longest delivery times.
3. Compare performance across vehicle types and product categories.
4. Measure how traffic and weather affect delivery time.
5. Check whether agent rating and age relate to speed.
6. Recommend operational changes.

### 5.2 Chart plan (6 to 8 charts)

| Chart | Question | Type |
|---|---|---|
| KPI cards | Total orders, avg delivery time, on-time % | Scorecard |
| Time trend | Is delivery time changing? | Line (daily or weekly) |
| Delivery time by area | Which areas are slowest? | Bar |
| Delivery time by vehicle | Which vehicle performs best? | Bar |
| Traffic and weather impact | How much do conditions slow deliveries? | Stacked or grouped bar |
| Peak periods | When do delays happen? | Heatmap (hour by weekday) |
| Distance vs. time | Is distance the main driver? | Scatter |
| Product category | Do some categories take longer? | Bar |
| Agent rating vs. time (optional) | Do better-rated agents deliver faster? | Scatter or bar |

Rules: one question per chart, clear titles and axis labels, sorted bars, no 3D, no pie charts with many slices.

### 5.3 Dashboard layout

- KPI cards across the top
- 4 to 6 charts in a clean grid
- Filters: date, area, vehicle, traffic, weather, category
- Click-to-filter between charts
- Consistent color palette and readable fonts
- Test every filter and confirm all charts respond
- Sketch the layout on paper first

---

## 6. Documentation (PDF)

File name: `Lastname_Firstname_FinalProjectDocu.pdf` (the instruction sheet spells it "Lastname_Firstame_FinalProjectDocu", so confirm the exact format with your instructor).

Sections, in order:
1. Background and statement of the problem
2. Objectives
3. Dataset description (title, authors, organization, release year, country, URL)
4. Data understanding and cleaning steps (the cleaning log table)
5. Charts: screenshot, why it is important, insight, recommended solution (for every chart)
6. Screenshots of the final dashboard
7. References in APA format

Example chart entry:
- **Insight:** Deliveries in heavy traffic take noticeably longer than in low traffic.
- **Recommendation:** Adjust dispatch schedules to avoid peak congestion and assign faster vehicles to high-traffic zones.

APA reference template:

> Suthar, S. (Year). *Amazon delivery dataset* [Data set]. Kaggle. https://www.kaggle.com/datasets/sujalsuthar/amazon-delivery-dataset

---

## 7. Video presentation (5 minutes maximum)

Present as if reporting to a company head office.

| Time | Content |
|---|---|
| 0:00 to 0:30 | Problem and dataset |
| 0:30 to 3:30 | Dashboard walkthrough, with insights per chart |
| 3:30 to 4:30 | Recommendations |
| 4:30 to 5:00 | Conclusion |

Rehearse once with a timer. Make the link viewable by anyone with the link.

---

## 8. Submission checklist

Upload to the designated submission spreadsheet:

- [ ] Tableau or Looker Studio file or link
- [ ] Dataset (cleaned, and ideally the original)
- [ ] PDF documentation
- [ ] Video presentation link (5 minutes maximum)

Before submitting, open each link in an incognito window to confirm it works without logging in. If you share the GitHub repo, make sure it is public or that your instructor has access.

---

## 9. Suggested working order

1. Verify the dataset details on Kaggle (release year, country)
2. Run the understanding commands and screenshot the results
3. Clean one problem at a time and fill in the cleaning log as you go
4. Create the engineered columns and export the clean CSV
5. Build charts, writing each insight and recommendation right after
6. Assemble and test the dashboard
7. Write the PDF
8. Record the video
9. Submit
