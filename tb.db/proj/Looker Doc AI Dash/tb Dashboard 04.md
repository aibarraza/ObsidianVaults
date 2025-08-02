
---

## 🧠 1. **Monthly GPT Insight Summary Generator Prompt**

### ✅ Purpose:

To let you **paste in raw data** (usually for the current or last 2 months), and get back:

- Key insights (e.g., which documents saw the biggest increase)
    
- Trends (like overall rise/fall in feedback)
    
- Leadership-ready summaries
    
- Suggested actions (like retraining recommendations)
    

### 🛠 How It Works:

1. Each month, **filter your data** in Google Sheets to show just recent rows — e.g., May and June.
    
2. Copy those rows (including column headers).
    
3. Paste them into ChatGPT along with the provided prompt:
    
    ```
    Here is the document feedback data for this month. Please analyze and summarize key insights...
    ```
    
4. GPT will scan:
    
    - Repeated document titles
        
    - High/low feedback counts
        
    - Notes or state variations
        
5. It will generate a **plain-English summary**, often broken into:
    
    - Trends (e.g., "California saw a 40% increase in feedback")
        
    - Highlights (e.g., "Doc A received 8 feedback notes, the highest this month")
        
    - Action items (e.g., "Consider retraining Doc A and Doc C")
        

### 🧾 When to Use It:

- Right before monthly leadership meetings
    
- To turn spreadsheets into presentation-ready insights
    
- When you're prepping email updates or dashboards
    

---

## 💬 2. **Template Query Prompt for GPT**

### ✅ Purpose:

To help you **ask smarter, faster questions** about your monthly data without having to rewrite your intent every time.

Instead of rephrasing each month, you use a **standardized prompt template** to quickly get insights like:

- What changed?
    
- What’s surprising?
    
- What should leadership know?
    

### 🛠 How It Works:

This is a **ready-made prompt** you reuse each month. Here's how:

1. **Export or copy** your filtered dataset (e.g., just May and June rows) from Google Sheets.
    
2. Open ChatGPT.
    
3. Paste this **template prompt** along with your data:
    
    ```markdown
    I’m reviewing monthly document feedback data from our system. Here’s a snapshot of the last two months.
    Can you tell me what trends, outliers, or action items stand out?
    Format your response for a leadership presentation.
    ```
    
4. Optionally add:
    
    - “Flag anything that appears concerning.”
        
    - “Give me a slide summary.”
        
    - “Recommend next steps for the team.”
        

### 🧠 What GPT Will Do:

It scans your rows and provides:

- Document trends (e.g., which ones went up/down)
    
- Category/state insights (e.g., “Category X shows declining activity”)
    
- Notes patterns (e.g., “multiple users flagged ‘inaccurate terms’ on Doc Y”)
    
- Concise summaries you can copy into a report or deck
    

### 📌 When to Use:

- When you don’t have time to think of what to ask GPT
    
- When you want **leadership-facing summaries**
    
- When prepping for internal reviews, retros, or all-hands slides
    

---

## ⚙️ 3. **Apps Script to Flag Feedback Spikes**

### ✅ Purpose:

To **automatically detect** when a document's feedback count has increased by **30% or more** from one month to the next.  
This helps you spot:

- Emerging issues
    
- Sudden interest or confusion with a document
    
- Training or content gaps before they escalate
    

---

### 🛠 How It Works:

This is a **Google Apps Script** (a small bit of code that runs inside your Google Sheet) that:

1. Reads your `MonthlyData` sheet.
    
2. Groups data by:
    
    - `DocumentTitle`
        
    - `Month` (based on the `Date` column)
        
3. Totals `FeedbackCount` for each document in each month.
    
4. Compares current month vs previous month for each document.
    
5. Flags those with a **30% or more increase**.
    
6. Outputs the flagged results to a **new sheet** called `FlaggedSpikes`.
    

---

### 📋 Example Output:

|Month|DocumentTitle|Previous Feedback|Current Feedback|Change %|
|---|---|---|---|---|
|2025-06|Doc A|10|14|40.0%|
|2025-06|Doc C|5|7|40.0%|

---

### ▶️ How to Install and Use:

1. Open your **Google Sheet**.
    
2. Go to **Extensions > Apps Script**.
    
3. Paste in the script (I’ll help you do that if needed).
    
4. Save and run the `flagFeedbackSpikes()` function.
    
5. You’ll see a new sheet `FlaggedSpikes` with your alert data.
    

---

### 🤖 Bonus: Make It Auto-Run

You can schedule it to run **monthly**:

- Go to Apps Script > Triggers (clock icon)
    
- Set it to run `flagFeedbackSpikes` every 1st of the month
    

---
