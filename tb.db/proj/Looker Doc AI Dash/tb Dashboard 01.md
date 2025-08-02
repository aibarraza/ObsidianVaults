

# 📊 Automated Data Dashboard Setup Guide

## Overview

This guide walks you through:

- **Google Sheets Template**: Structure to store and organize monthly data.
    
- **Google Apps Script**: Automates CSV imports from Google Drive into your Google Sheet.
    
- **Looker Studio Dashboard**: Visualizes your data with interactive charts and summaries.
    

---

## 📝 Step 1: Google Sheets Template

**Purpose**: Central repository for your monthly data.([markdownguide.org](https://www.markdownguide.org/basic-syntax/?utm_source=chatgpt.com "Basic Syntax - Markdown Guide"))

**Setup**:

1. Create a new Google Sheet.
    
2. Rename the first sheet to `MonthlyData`.
    
3. Enter the following column headers in row 1:
    
    - `Date` (e.g., 2025-06-01)
        
    - `DocumentTitle`
        
    - `FeedbackCount`
        
    - `State`
        
    - `Category`
        
    - `Notes`([help.obsidian.md](https://help.obsidian.md/syntax?utm_source=chatgpt.com "Basic formatting syntax - Obsidian Help"), [markdownguide.org](https://www.markdownguide.org/getting-started/?utm_source=chatgpt.com "Getting Started - Markdown Guide"))
        

**Sample Data**:

|Date|DocumentTitle|FeedbackCount|State|Category|Notes|
|---|---|---|---|---|---|
|2025-06-01|Doc A|5|CA|Type 1|Needs review|
|2025-06-01|Doc B|3|NY|Type 2|Positive feedback|
|2025-06-01|Doc C|7|TX|Type 1|Requires retraining|

---

## 🔄 Step 2: Automate CSV Import with Google Apps Script

**Purpose**: Automatically import CSV files from a specific Google Drive folder into your `MonthlyData` sheet.

**Instructions**:

1. In your Google Sheet, click on `Extensions` > `Apps Script`.
    
2. Delete any existing code in the script editor and paste the following script:
    
    ```javascript
    function importCSVFromDrive() {
      var folderId = 'YOUR_FOLDER_ID'; // Replace with your folder ID
      var sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName('MonthlyData');
      var folder = DriveApp.getFolderById(folderId);
      var files = folder.getFilesByType(MimeType.CSV);
    
      while (files.hasNext()) {
        var file = files.next();
        var csvData = Utilities.parseCsv(file.getBlob().getDataAsString());
        // Skip header row if necessary
        csvData.shift();
        sheet.getRange(sheet.getLastRow() + 1, 1, csvData.length, csvData[0].length).setValues(csvData);
      }
    }
    ```
    
3. Replace `'YOUR_FOLDER_ID'` with the ID of the Google Drive folder containing your CSV files.
    
4. Save the script with a name like `CSVImporter`.
    
5. Run the function `importCSVFromDrive` to import data.
    

**Automation**:

- To automate the import process, set up a trigger:
    
    1. In the Apps Script editor, click on the clock icon (Triggers).
        
    2. Click on `+ Add Trigger`.
        
    3. Choose `importCSVFromDrive` as the function to run.
        
    4. Select the desired frequency (e.g., monthly) and save.
        

---

## 📈 Step 3: Create Looker Studio Dashboard

**Purpose**: Visualize your data with interactive charts and summaries.

**Instructions**:

1. Go to [Looker Studio](https://lookerstudio.google.com/).
    
2. Click on `+ Create` > `Report`.
    
3. In the Add Data panel, select `Google Sheets`.
    
4. Choose your spreadsheet and select the `MonthlyData` sheet.
    
5. Click `Add` and then `Add to Report`.
    

**Visualization Ideas**:

- Line chart showing `FeedbackCount` over time.
    
- Bar chart comparing `FeedbackCount` by `State`.
    
- Pie chart displaying distribution by `Category`.
    
- Table listing `DocumentTitle` with corresponding `FeedbackCount` and `Notes`.
    

**Customization**:

- Use filters to display data for specific months or categories.
    
- Apply date range controls for dynamic time-based analysis.
    
- Customize the report layout and design to align with your organization's branding.
    

---

## 🔗 Integration Workflow

1. Place your monthly CSV files into the designated Google Drive folder.
    
2. The Apps Script automatically imports the data into your Google Sheet.
    
3. Looker Studio dashboards update in real-time, reflecting the latest data.
    
4. Share the Looker Studio report with leadership for insights and decision-making.
    

---

Feel free to copy and paste this markdown-formatted guide into your documentation or any markdown-supported platform. Let me know if you need further assistance or customization!