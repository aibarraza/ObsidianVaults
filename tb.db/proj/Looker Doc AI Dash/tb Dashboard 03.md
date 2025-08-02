
#### Monthly GPT Insight Summary Generator Prompt
```python
# Create the templates for all three components in a structured dictionary

insight_templates = {
    "Monthly GPT Insight Summary Generator Prompt": """\
Copy and paste this into ChatGPT after exporting your latest month's data from the 'MonthlyData' sheet.

---
**Prompt:**

Here is the document feedback data for this month. Please analyze and summarize key insights, trends, and any recommendations for leadership presentation. Focus on areas such as:

- Documents with the most significant increase or decrease in feedback.
- States with the highest and lowest engagement.
- Any repeated notes across documents that indicate retraining needs.
- Potential emerging themes or anomalies.
- Suggest action points.
```

---

```java
---
You can also add: "Summarize it in 3 bullet points for an exec slide."
""",

    "Template Query Prompt for GPT": """\
**Prompt for GPT each month:**

“I’m reviewing monthly document feedback data from our system. Here’s a snapshot of the last two months. Can you tell me what trends, outliers, or action items stand out? Format your response for a leadership presentation.”

Optionally append:
- “Flag anything that appears concerning.”
- “Give me a slide summary.”
- “Recommend next steps for the team.”
""",

    "Apps Script to Flag Feedback Spikes": """\
// Google Apps Script for flagging documents whose feedback count has increased by 30% or more MoM.
// Assumes your 'MonthlyData' sheet includes 'Date', 'DocumentTitle', and 'FeedbackCount'.

function flagFeedbackSpikes() {
  var sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName("MonthlyData");
  var data = sheet.getDataRange().getValues();

  var header = data[0];
  var dateCol = header.indexOf("Date");
  var docCol = header.indexOf("DocumentTitle");
  var countCol = header.indexOf("FeedbackCount");

  var grouped = {};

  // Group data by document and month
  for (var i = 1; i < data.length; i++) {
    var row = data[i];
    var date = new Date(row[dateCol]);
    var key = row[docCol];
    var month = date.getFullYear() + "-" + (date.getMonth() + 1);
    
    if (!grouped[key]) grouped[key] = {};
    if (!grouped[key][month]) grouped[key][month] = 0;

    grouped[key][month] += Number(row[countCol]);
  }

  var flagged = [];

  for (var doc in grouped) {
    var months = Object.keys(grouped[doc]).sort();
    for (var j = 1; j < months.length; j++) {
      var prev = grouped[doc][months[j - 1]];
      var curr = grouped[doc][months[j]];
      if (prev > 0 && (curr - prev) / prev >= 0.3) {
        flagged.push([months[j], doc, prev, curr, ((curr - prev) / prev * 100).toFixed(1) + "%"]);
      }
    }
  }

  // Output to new sheet
  var outSheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName("FlaggedSpikes") || 
                 SpreadsheetApp.getActiveSpreadsheet().insertSheet("FlaggedSpikes");
  outSheet.clear();
  outSheet.appendRow(["Month", "DocumentTitle", "Previous Feedback", "Current Feedback", "Change %"]);
  outSheet.getRange(2, 1, flagged.length, flagged[0].length).setValues(flagged);
}
"""
}

import pandas as pd
import ace_tools as tools

# Convert the dictionary into a dataframe for display
insight_df = pd.DataFrame.from_dict(insight_templates, orient='index', columns=['Content'])
tools.display_dataframe_to_user(name="Insight and Automation Setup Guide", dataframe=insight_df)

insight_templates.keys()

```
---


Here are the three components you requested, now set up and displayed for easy reference:

1. **Monthly GPT Insight Summary Generator Prompt**
    
2. **Template Query Prompt for GPT**
    
3. **Apps Script to Flag Feedback Spikes**
    

Let me know if you'd like these bundled into a downloadable file (e.g. a Google Doc or Markdown file), or help with installing the Apps Script into your sheet.