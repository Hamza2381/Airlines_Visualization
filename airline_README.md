# Airline Reviews Intelligence Dashboard

**Course:** Data Visualization Techniques (DSC327)  
**Student:** Jawad Ahmad — SP23-BDS-022  
**Class:** BDS 7 — COMSATS University Islamabad  
**Date:** June 19, 2026

---

## How to Run

No server. No installation. No dependencies.

1. Download `airline_dashboard.html`
2. Open it in any modern browser (Chrome, Firefox, Edge, Safari)

The entire pre-aggregated dataset is embedded inside the HTML file. It opens instantly from a local file system.

---

## What It Does

An interactive data visualization dashboard analyzing **11,708 passenger reviews** across **15 major global airlines** from **2015–2019**. Built entirely with D3.js v7 from scratch — no chart libraries used.

---

## Charts

### Box Plot — Score Distribution by Airline
Shows the full statistical distribution of review scores per airline: median, interquartile range (IQR box), whiskers (1.5×IQR rule), mean (white dot), and individual outlier points. Reveals score consistency vs. polarisation — airlines like Spirit Airlines (median 1.0) vs. Qatar Airways (median 9.0) tell completely different stories that a simple average bar chart would hide.

### Radar Chart — Service Profile
Multi-dimensional spider chart showing each airline's average score across 6 sub-metrics: Seat Comfort, Cabin Service, Food & Bev, Entertainment, Ground Service, and Value for Money. Toggle up to 15 airlines simultaneously using the colour-coded pill buttons. Minimum 1 airline must remain selected.

### Diverging Bar — Sentiment Balance
Horizontal bar chart diverging from a central zero baseline. Positive sentiment % extends right (green), negative % extends left (red). Airlines are sorted by net sentiment (positive minus negative). Correct for bipolar data — shows both direction and magnitude of sentiment balance per airline.

### Stacked Bar — Recommendation Rate by Cabin Class
Shows the % of passengers who would recommend the airline, stacked by cabin class (Economy, Business, Premium Economy, First Class) per airline. Reveals the consistent cabin class gradient: Business Class passengers recommend at 68.4%, while Economy passengers recommend at only 42.1%.

### Area Chart — Review Volume Over Time
Monthly review count from 2015–2019 as a filled area chart with a gradient fill. Toggle to Average Score mode to see the monthly score trend overlaid. Area encoding communicates temporal accumulation more intuitively than a line chart alone.

---

## Interactions

| Interaction | How |
|---|---|
| **Global Filters** | Airline, Cabin, and Traveller Type dropdowns in the sticky header update KPI cards |
| **Hover Tooltips** | Every data mark on every chart shows contextual detail on hover |
| **Radar Toggle** | Pill buttons add/remove airlines from the radar overlay, colour-coded per airline |
| **Area Metric Switch** | Toggle between Review Volume and Average Score on the area chart |
| **Responsive Resize** | All charts re-render to fit window width on resize |

---

## KPI Cards

Five cards update based on the active filters:

- **Avg Review Score** — mean of all filtered review scores (out of 10)
- **Recommendation Rate** — % of filtered reviews marked as recommended
- **Positive Sentiment** — % of filtered reviews labelled positive
- **Negative Sentiment** — % of filtered reviews labelled negative
- **Top Rated Airline** — highest median score among filtered airlines

---

## Dataset

| Field | Value |
|---|---|
| Source file | `Airline_Cleaned_data_File_Data_Analytics.csv` |
| Total records | 20,722 |
| Records used | 11,708 (top 15 airlines by review count) |
| Airlines | American, United, British Airways, China Southern, Emirates, Qatar, Turkish, Etihad, Delta, Qantas, Cathay Pacific, Singapore, Air Canada, Spirit, Lufthansa |
| Date range | 2013–2019 (active: 2015–2019) |
| Score range | 1.0 – 10.0 (avg: 5.16) |
| Sub-metrics | Seat Comfort, Cabin Service, Food & Bev, Entertainment, Ground Service, Value for Money (all 1–5) |

---

## Technical Approach

### Why pre-aggregation?
Embedding all 11,708 raw records as JSON would produce a ~2.5 MB HTML file. Instead, all chart data was pre-aggregated in Python to five compact structures before embedding, reducing the file to **41 KB** — a 98% reduction. All charts remain fully functional with the pre-computed data.

### Pre-computed structures
- **Box stats** per airline: min, Q1, median, Q3, max, whiskers, mean, outlier list (capped at 20)
- **Radar averages** per airline: mean of each of 6 sub-metrics
- **Stacked rates** per airline per cabin: recommendation % and review count
- **Area monthly** data: review count and avg score per YYYY-MM
- **Diverging sentiment** per airline: positive %, neutral %, negative %

### Outlier calculation
Standard 1.5×IQR rule. Outliers rendered with horizontal jitter (±25% of band width) to prevent stacking.

---

## Technology Stack

- **D3.js v7** — all chart rendering, scales, axes, data joins
- **HTML5 / CSS3** — layout, glassmorphism styling, sticky header
- **Vanilla JavaScript** — interaction logic, filtering, tooltip positioning
- **Google Fonts** — Space Grotesk (headings) + Inter (body)
- **Python 3** — data preprocessing and aggregation (pre-build step only)

No npm. No build step. No framework. No external chart library.

---

## File Structure

```
airline_dashboard.html        ← Main application (open this)
airline_README.md             ← This file
airline_design_report.docx    ← Full design documentation report
Airline_Cleaned_data_File_Data_Analytics.csv  ← Original dataset (reference only)
```

---

## Browser Compatibility

| Browser | Supported |
|---|---|
| Chrome 90+ | ✅ |
| Firefox 88+ | ✅ |
| Edge 90+ | ✅ |
| Safari 14+ | ✅ |

---

## Evaluation Criteria Coverage

| Criterion | Coverage |
|---|---|
| **Functionality (40%)** | 5 chart types, 5 interaction techniques, KPI cards, responsive resize — all D3.js |
| **Design Quality (30%)** | Correct chart types for each analytical question, marks/channels principles, consistent colour palette, graphical integrity throughout |
| **Documentation (20%)** | This README + full 7-section design report in `airline_design_report.docx` |
| **Code Quality (10%)** | Separate render functions (renderBox, renderRadar, renderDiv, renderStacked, renderArea), shared tooltip utilities, named constants |
