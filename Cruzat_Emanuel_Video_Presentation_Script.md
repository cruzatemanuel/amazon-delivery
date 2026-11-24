# BAT 401 Final Project – Video Presentation Script

**Presenter:** Emanuel Cruzat  
**Audience Persona:** Company Head Office Leadership (Operations & Logistics)  
**Target Duration:** ~4 minutes 20 seconds (safely under the strict **5:00 maximum** to avoid the 7/10 rubric cap)  
**Speaking Pace:** ~135 words per minute (natural, confident executive pace)

---

## Pre-Recording Checklist

1. Open your Looker Studio dashboard in **View** mode (full screen, `Tab 1: Overview` selected).
2. Keep [cleaning.ipynb](file:///Users/emanuelcruzat/Downloads/amazon-delivery/cleaning.ipynb) open in a second tab in case you want to flash it briefly during the intro.
3. Use a timer while recording — aim to finish by **4:30** so you never risk going over **5:00**.

---

## Part 1: Problem, Dataset & Data Cleaning (`0:00 – 0:35`)

**[ON SCREEN]:** Start on **Tab 1: Overview** of your Looker Studio dashboard (or briefly flash `cleaning.ipynb` for 5 seconds, then switch to `Tab 1: Overview`).

**SPOKEN SCRIPT:**

> "Good day to our Head Office leadership team. I’m Emanuel Cruzat, and today I’m presenting our last-mile delivery performance report.
>
> The core business problem we are solving is that our delivery operation lacks clear visibility into which temporal, traffic, weather, and regional conditions lengthen delivery times—making it difficult to plan shift staffing, fleet mix, and dispatch schedules.
>
> To solve this, I analyzed the Amazon Delivery Dataset from Kaggle, covering **43,739 raw orders** across India from **February 11 to April 6, 2022**. Using Python and pandas in VS Code, I cleaned trailing spaces, fixed the `'Metropolitan'` spelling typo, standardized text casing, imputed out-of-range agent ratings and underage entries with median values, fixed negative coordinate sign errors, and removed **3,586 unrecoverable zero-coordinate and missing-time rows**—leaving **40,153 clean, validated deliveries**."

---

## Part 2: Interactive Dashboard Walkthrough (`0:35 – 3:30`)

### Tab 1: Overview (`0:35 – 1:20`)

**[ON SCREEN]:** Stay on **Tab 1: Overview**. Point your cursor at the **4 top KPI scorecards**, then trace along the **Daily Delivery Time Area Chart**, the **Vehicle Donut Chart**, and the **Google Bubble Map**. Briefly click the **Select date range** control at the top right to show interactivity.

**SPOKEN SCRIPT:**

> "Starting on our **Overview** tab, the top KPI scorecards summarize our baseline across all **40,153 orders**: our average delivery time is **125.08 minutes**. Using our 125-minute median as the Service Level benchmark, our **On-Time rate is 52.88%**, meaning **47.12%** of orders are delayed. However, our average **Agent Rating is strong at 4.63 out of 5**, showing that systemic dispatch and road conditions—not poor courier attitude—drive most delays.
>
> Below that, our daily trend chart shows delivery averages oscillating in a recurring cycle between **111 and 145 minutes**, and also flags two data-logging gaps in late February and on March 22.
>
> In the bottom left Donut chart, **Motorcycles handle 58.7%** of all volume, **Scooters handle 33.4%**, and **Vans handle 8%**. Yet Motorcycles average **131.11 minutes** per order, whereas Scooters and Vans average **116 minutes**—nearly **15 minutes faster**. Finally, our interactive Google Bubble Map maps our active store clusters across major Indian metro corridors, scaling from **27 to 175 orders per location**."

---

### Tab 2: Time & Peak Hours (`1:20 – 2:05`)

**[ON SCREEN]:** Click the **2nd icon** on the left orange navigation sidebar to open **Tab 2: Time & Peak Hours**. Hover over the **top Pivot Heatmap** and scroll it horizontally to the right (`Hours 17–23`) to show the dark-orange evening cells (`Wednesday` at Hour `20` = `121,512` and `Friday` at Hour `19` = `104,454`), then point to the **bottom-left Combo Chart** (`17:00–21:00` spike) and the **bottom-right Day of Week Column Chart** (`Wednesday = 131.84`).

**SPOKEN SCRIPT:**

> "Clicking our left navigation rail to **Time & Peak Hours**, we examine _when_ delays happen.
>
> The top Pivot Table Heatmap cross-tabulates Day of Week by Order Hour. In the morning hours from **8:00 to 11:00 AM**, cumulative delivery load builds on Tuesdays and Thursdays up to **30,785 to 44,907 minutes**, then drops during the **12:00 to 4:00 PM** afternoon lull. When we scroll the heatmap right to **Hours 17 through 23**, the entire matrix turns dark orange: **Wednesday evening is our #1 bottleneck**, peaking at **121,512 cumulative delivery minutes at 8:00 PM** and **115,307 minutes at 9:00 PM**, followed by **Friday evening at 104,454 minutes at 7:00 PM**.
>
> That aligns directly with the bottom-left Combo Chart comparing hourly order volume in bars against average delivery time on the red line. From **8:00 to 10:00 AM**, average delivery time is at its fastest—around **93 minutes**. Between **12:00 and 2:00 PM**, even though order volume drops below **825 orders per hour**, delivery time jumps to **131 minutes** due to midday courier lunch breaks. Then at **5:00 PM**, order demand quadruples to over **4,000 orders per hour**, pushing average delivery times to **147 to 148.7 minutes between 7:00 and 9:00 PM**.
>
> On the bottom right, comparing days of the week confirms **Wednesday is our slowest day at 131.84 minutes**, followed by **Friday at 126.98 minutes**, while **Thursday is fastest at 120.4 minutes**."

---

### Tab 3: Conditions (`2:05 – 2:50`)

**[ON SCREEN]:** Click the **3rd icon (location pin)** on the left sidebar to open **Tab 3: Conditions**. Point to the **Jam + Cloudy/Fog bars (`174.4`)** on the top chart, then the **Distance vs. Delivery Time Scatter plot** on the bottom left, and the **Area Horizontal Bar Chart** on the bottom right.

**SPOKEN SCRIPT:**

> "Moving to the **Conditions** tab, the top grouped column chart measures how traffic and weather compound. When **Jam traffic** combines with low-visibility **Fog or Cloudy weather**, average delivery time hits **174.4 minutes**—nearly three hours. By contrast, **Jam traffic on a Sunny day drops to 109.3 minutes**, and **Medium traffic in Sunny weather averages just 95.93 minutes**. In **Low traffic**, every weather condition stays well under our 125-minute target, between **96.88 and 106.96 minutes**.
>
> On the bottom-left scatter plot of **Distance versus Delivery Time**, even at distances of **20 to 21 kilometers**, delivery durations spread vertically from **20 minutes all the way to 270 minutes**—proving that traffic and time of day matter much more than straight-line distance alone.
>
> On the bottom-right Area chart, **Semi-Urban routes average 238.72 minutes** across a small sample of 138 outlying orders, while **Metropolitan zones average 129.84 minutes** across **30,063 orders**—making Metropolitan congestion our largest volume driver of delays compared to **Urban at 109.66 minutes**."

---

### Tab 4: Categories & Agent (`2:50 – 3:30`)

**[ON SCREEN]:** Click the **4th icon (boxes)** on the left sidebar to open **Tab 4: Categories & Agent**. Point to the **top-left Category Bar Chart**, the **top-right Agent Rating Line Chart** (highlighting the drop at `4.5`), and the **bottom Category Performance Table with Data Bars**.

**SPOKEN SCRIPT:**

> "Finally, on the **Categories & Agent** tab, the top-left bar chart and bottom table compare all **16 product categories**. General merchandise categories—led by **Cosmetics at 133.05 minutes**, **Sports at 132.51**, and **Skincare at 132.46**—all cluster around **130 to 133 minutes** with On-Time rates near **48 to 50%**. Meanwhile, the **'Others' group averages 116.06 minutes** because **Grocery orders average just 26.49 minutes with a 100% On-Time rate** thanks to hyper-local express staging.
>
> Most importantly, look at the top-right **Agent Rating** chart: couriers rated between **2.5 and 4.4 average 164 to 184 minutes**, but right at **Agent Rating 4.5**, delivery time drops by over **50 minutes down to 112–120 minutes**."

---

## Part 3: Operational Recommendations (`3:30 – 4:10`)

**[ON SCREEN]:** Switch back to **Tab 1: Overview** (or keep **Tab 4** visible while summarizing).

**SPOKEN SCRIPT:**

> "Based on these insights, I recommend four immediate actions for Head Office:
>
> 1. **First, restructure shift rosters around peak waves:** Stagger courier lunch breaks between **11:30 AM and 2:30 PM** to stop the midday slowdown, add **15 to 20% surge courier capacity** during the **6:30 to 9:30 PM** evening rush, and shift courier rest days from **Wednesdays and Fridays** to **Tuesdays and Thursdays**.
> 2. **Second, optimize fleet and zone dispatch:** Shift **10 to 15% of urban parcel volume from Motorcycles to faster Scooters**, cap Metropolitan delivery zones to tighter neighborhood radii, and batch outlying **Semi-Urban** orders into scheduled van waves.
> 3. **Third, deploy weather-and-traffic-aware dynamic ETAs:** Automatically pad customer delivery estimates during **Jam + Fog or Cloudy** conditions and replicate our fast **Grocery staging workflow** for high-turn categories like Cosmetics and Snacks.
> 4. **Fourth, use Agent Rating 4.5 as a dispatch gate:** Priority-assign **4.5-and-above couriers** to evening peak routes while placing sub-4.5 agents into route-navigation coaching."

---

## Part 4: Conclusion (`4:10 – 4:30`)

**[ON SCREEN]:** **Tab 1: Overview** full view.

**SPOKEN SCRIPT:**

> "In conclusion, our delays are not random—they are concentrated in **evening rush hours (7–9 PM)**, **Wednesday and Friday peaks**, **Jam traffic combined with Fog or Cloudy weather**, **Metropolitan congestion**, and **sub-4.5 rated courier dispatches**. Implementing these four targeted changes will lift our On-Time rate well above **52.88%** and cut average delivery times across the network. Thank you, and I welcome your questions."
