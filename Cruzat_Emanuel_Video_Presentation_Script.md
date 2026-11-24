# BAT 401 Final Project – Video Presentation Script (Concise Edition)

**Presenter:** Emanuel Cruzat  
**Audience:** Company Head Office Leadership  
**Target Duration:** ~3 minutes (375 words — very easy to deliver well under the strict **5:00 limit**)  

---

## 1. Problem, Dataset & Cleaning (`0:00 – 0:30`)

**[ON SCREEN]:** Start on **Tab 1: Overview** of your Looker Studio dashboard.

> "Good day to our Head Office leadership team. I’m Emanuel Cruzat.
>
> Our business problem is that our delivery operation lacks clear visibility into which timing, traffic, weather, and regional conditions lengthen delivery times—making it hard to plan staffing and dispatch.
>
> To solve this, I analyzed Kaggle’s Amazon Delivery Dataset covering **43,739 raw orders** across India from **February 11 to April 6, 2022**. In VS Code using Python and pandas, I stripped whitespace, fixed the `'Metropolitan'` typo, converted `'NaN'` text strings, imputed invalid agent ratings and ages with the median, fixed negative coordinates, and dropped **3,586 unrecoverable zero-coordinate and missing-time rows**—leaving **40,153 clean orders**."

---

## 2. Dashboard Walkthrough (`0:30 – 2:30`)

### Tab 1: Overview (`0:30 – 1:00`)

**[ON SCREEN]:** Point to the **4 KPI Scorecards**, then the **Area Chart**, **Donut Chart**, and **Bubble Map**.

> "On our **Overview** tab, across **40,153 orders**, our average delivery time is **125.08 minutes**. Using our 125-minute median as the benchmark, our **On-Time rate is 52.88%**, while our average **Agent Rating is strong at 4.63**.
>
> The daily trend chart shows delivery times cycling between **111 and 145 minutes**, with two logging gaps in late February and March 22.
>
> In the Donut chart, **Motorcycles handle 58.7%** of orders at **131 minutes** average, whereas **Scooters (33.4%)** and **Vans (8%)** finish in **116 minutes**—about **15 minutes faster**. The Bubble Map on the right shows our active store clusters across major Indian cities, from **27 to 175 orders per location**."

---

### Tab 2: Time & Peak Hours (`1:00 – 1:30`)

**[ON SCREEN]:** Click **Tab 2: Time & Peak Hours**. Scroll the **top Pivot Heatmap** to the right (`Hours 17–23`), then point to the **bottom-left Combo Chart** and **bottom-right Day of Week Chart**.

> "On **Time & Peak Hours**, the top Pivot Heatmap shows morning load building from **8 to 11 AM** up to **44,907 minutes on Thursdays**, then dipping in the afternoon. Scrolling right to **Hours 17 to 23**, the heatmap turns dark orange: **Wednesday at 8 PM is our #1 bottleneck at 121,512 cumulative minutes**, followed by **Friday at 7 PM with 104,454 minutes**.
>
> The bottom-left Combo Chart shows why: morning deliveries average a fast **93 minutes**, midday lunch breaks slow orders to **131 minutes**, and the **5 to 9 PM** evening surge of **4,000+ orders per hour** pushes delivery times to **148.7 minutes**. On the bottom right, **Wednesday is our slowest day at 131.84 minutes**, while **Thursday is fastest at 120.4 minutes**."

---

### Tab 3: Conditions (`1:30 – 2:00`)

**[ON SCREEN]:** Click **Tab 3: Conditions**. Point to the **Traffic × Weather Chart**, the **Distance Scatter Plot**, and the **Area Bar Chart**.

> "On the **Conditions** tab, **Jam traffic combined with Fog or Cloudy weather** pushes delivery times to **174.4 minutes**—compared to **109.3 minutes in Jam + Sunny** and under **107 minutes across all Low-traffic conditions**.
>
> The bottom-left scatter plot shows that even at **20 to 21 kilometers**, delivery times range from **20 to 270 minutes**, proving traffic and rush hours matter more than distance alone.
>
> On the bottom right, **Semi-Urban routes average 238.72 minutes** across a small 138-order sample, while **Metropolitan zones average 129.84 minutes across 30,063 orders**—our biggest volume driver of delays."

---

### Tab 4: Categories & Agent (`2:00 – 2:30`)

**[ON SCREEN]:** Click **Tab 4: Categories & Agent**. Point to the **Category Bar Chart**, the **Agent Rating Line Chart**, and the **bottom Table**.

> "On **Categories & Agent**, general retail categories like **Cosmetics (133.05 minutes)** and **Sports (132.51)** cluster around **130 to 133 minutes** with **~49% On-Time rates**. Meanwhile, **'Others' drops to 116.06 minutes** because express **Grocery deliveries average just 26.49 minutes with 100% On-Time**.
>
> On the top right, couriers rated **2.5 to 4.4 average 164 to 184 minutes**, but at **Agent Rating 4.5 and above**, delivery time drops by over **50 minutes down to 112–120 minutes**."

---

## 3. Recommendations & Conclusion (`2:30 – 3:10`)

**[ON SCREEN]:** Switch back to **Tab 1: Overview**.

> "To fix these bottlenecks, I recommend four actions for Head Office:
> 1. **Stagger midday lunch breaks** and add **20% surge staffing on Wednesday and Friday evenings (7–9 PM)**.
> 2. **Shift 10–15% of urban orders from Motorcycles to faster Scooters**, tighten Metropolitan delivery radii, and batch Semi-Urban routes.
> 3. **Pad customer ETAs during Jam + Fog/Cloudy weather** and apply our fast **Grocery staging workflow** to top retail categories.
> 4. **Use Agent Rating 4.5 as a dispatch gate**, assigning 4.5+ couriers to peak evening shifts and coaching sub-4.5 agents.
>
> Together, these targeted steps will cut peak delays and lift our On-Time rate well above **52.88%**. Thank you."
