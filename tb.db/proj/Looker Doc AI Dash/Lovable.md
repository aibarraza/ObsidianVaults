
# 📊 GPT + Lovable + Looker Studio Insight System

This guide walks you through an integrated setup where **Lovable.dev** processes your CSV feedback data, **ChatGPT generates insights**, and **Looker Studio visualizes it dynamically** using Google Sheets as the shared data layer.

---

## ✅ 1. Google Sheet Layout for Looker Studio

Create a Google Sheet named: **`Feedback Insights Data`**

### Sheet: `MonthlyData`

| Date       | DocumentTitle | FeedbackCount | State | Category | Notes             |
|------------|----------------|---------------|--------|----------|-------------------|
| 2025-05-01 | Doc A          | 12            | CA     | Legal     | Confusing format  |
| 2025-05-01 | Doc B          | 7             | TX     | Policy    | Clear             |
| 2025-06-01 | Doc A          | 20            | CA     | Legal     | Needs retraining  |
| 2025-06-01 | Doc C          | 3             | NY     | Onboarding| No feedback       |

- Format the `Date` column as "Date"
- This sheet will act as the **data source for Looker Studio**

---

## 📈 2. Recommended Visualizations (Looker Studio)

Once your Sheet is set up, connect it to Looker Studio.

### Suggested Charts:

#### 🟦 Bar Chart
**Title**: Feedback Volume by Document  
- Dimension: `DocumentTitle`  
- Metric: `SUM(FeedbackCount)`  
- Filter: Optional `Month = latest`

#### 📈 Line Chart
**Title**: Month-over-Month Feedback Trend  
- Dimension: `Date`  
- Metric: `SUM(FeedbackCount)`  
- Breakdown by: `DocumentTitle` or `State`

#### 🧭 Pie Chart
**Title**: Feedback Distribution by Category  
- Dimension: `Category`  
- Metric: `SUM(FeedbackCount)`

#### 🧾 Table
**Title**: Full Feedback Log  
- Columns: `Date`, `DocumentTitle`, `FeedbackCount`, `State`, `Notes`

#### 🟨 Scorecards
- Highest Feedback Document This Month  
- Total Feedback Count  
- MoM Change %

---

## 🤖 3. Lovable.dev Insight Workflow

Use Lovable to automatically summarize and clean CSV data before it hits Looker.

### Workflow Steps:

1. **Trigger**: New CSV uploaded (manual or from Google Drive)
2. **Parse CSV**: Extract key fields (`Date`, `DocumentTitle`, `FeedbackCount`, etc.)
3. **Transform**: Group by Document + Month, calculate deltas (optional)
4. **AI Analysis (GPT)**:
   - Prompt: “Analyze this feedback dataset. Identify trends, anomalies, and make retraining suggestions.”
5. **Output**:
   - Send summary to Slack or Email
   - Export cleaned table to **Google Sheet → MonthlyData**

🧠 Use this prompt inside Lovable’s GPT block:

```markdown
You are a document insights assistant. Based on this CSV data, summarize the following:
- Which documents had the most significant feedback increases?
- Are there any patterns across states or categories?
- Which documents might need retraining?
- Give 3 leadership-level action points.
```

---

## 🔁 Monthly Workflow (End to End)

| Step | Tool         | Action                                                |
|------|--------------|--------------------------------------------------------|
| 1    | CSV Export   | Export monthly feedback from source app               |
| 2    | Lovable.dev  | Upload CSV → GPT generates insight + updates sheet    |
| 3    | Google Sheet | Table auto-refreshes with cleaned monthly data        |
| 4    | Looker Studio| Dashboards update with trends & summaries             |
| 5    | GPT (optional)| Get written summaries, slide content, or decisions   |

---

Let me know if you'd like this in a downloadable Google Doc or want help setting up any specific parts!
