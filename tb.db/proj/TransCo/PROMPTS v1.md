Now that we have a clear understanding of your project's scope, technology stack, and desired features across all three tabs, we can break down the development into a series of actionable prompts for Lovable Dev and highlight any specific tasks for Cursor AI.

The goal is to provide a structured approach that Lovable can execute, assuming it has the context of our previous discussions and the existing `app.py` code.

---

**General Instructions for Lovable Dev (Applies to all prompts):**

- **Version Control:** Assume continuous integration with GitHub. After each significant task or prompt, commit changes to a dedicated feature branch (e.g., `feature/tab1-basics`, `feature/tab2-checklist-upload`, `feature/tab3-templates`) and push to the remote. Regularly pull changes to stay synchronized.
    
- **Modularity:** Prioritize creating well-defined functions for each distinct piece of logic (e.g., `load_checklists`, `save_checklist`, `process_uploaded_pdf`, `load_email_templates`, `save_email_template`, `get_pdfs_by_status_types`).
    
- **Error Handling:** Implement `try-except` blocks for file operations, Supabase interactions, and data parsing to ensure robustness.
    
- **User Feedback:** Use `st.success()`, `st.error()`, `st.warning()`, and `st.info()` to provide clear feedback to the user at each step.
    
- **Session State:** Utilize `st.session_state` to persist data across Streamlit reruns and between tabs where necessary (e.g., `transaction_data`, `current_checklist_docs`, `selected_document_url`).
    
- **Environment Variables:** Always use `os.environ.get()` for sensitive information like Supabase keys, loading them via `python-dotenv`.
    

---

**Prompts for Lovable Dev & Cursor AI Tasks**

We'll categorize the prompts by the tabs, starting with foundational setup.

### **Phase 1: Foundational Setup & Tab 1 (Transaction Details)**

**Prompt 1.1: Project Initialization and Basic Streamlit Structure**

- **Lovable Dev Task:**
    
    - Initialize a new Python project in the current directory.
        
    - Create a `requirements.txt` file and add `streamlit`, `pandas`, `jinja2`, `supabase`, `python-dotenv`.
        
    - Create an `app.py` file with the basic `main()` function and the initial `st.tabs` structure for "Address Details", "Document Checklist", "Correspondence", and "Document Viewer".
        
    - Implement the `tab1_address_details()` function. This function should contain a `st.form` for:
        
        - `Transaction Address` (text input)
            
        - `Full Address` (text input)
            
        - `Inverse Address` (text input)
            
        - `Commercial Property?` (checkbox)
            
        - `Lease Transaction?` (checkbox)
            
        - `Listing Side?` (checkbox)
            
        - `HOA Involved?` (checkbox)
            
    - On form submission, store all input values in `st.session_state['transaction_data']`.
        
    - Add a simple `st.success()` message upon saving.
        
    - Ensure the directory structure for `checklists` and `processed_documents` is created (`os.makedirs`).
        
    - Add placeholder `st.write()` messages for Tab 2, Tab 3, and Tab 4.
        
    - Include necessary imports: `streamlit`, `os`, `json`, `shutil`, `pathlib`, `re`, `pandas`, `jinja2`, `datetime`, `load_dotenv`.
        
    - Add the `load_dotenv()` call at the very top of `app.py`.
        
    - Add the Supabase client initialization block (commented out by default, with `os.environ.get()` for URL/Key) to `app.py`.
        
- **Cursor AI Task (Implicit):** Review the generated `app.py` for correct Streamlit syntax, proper session state usage, and any immediate Python syntax errors.
    

**Prompt 1.2: Environment Setup Instructions**

- **Lovable Dev Task:**
    
    - Generate a clear `README.md` file in the project root.
        
    - Include a section "Setup" with step-by-step instructions for:
        
        - Cloning the GitHub repository.
            
        - Creating a Python virtual environment (`python -m venv venv`).
            
        - Activating the virtual environment.
            
        - Installing dependencies (`pip install -r requirements.txt`).
            
        - Creating a `.env` file and adding `SUPABASE_URL` and `SUPABASE_KEY` placeholders.
            
        - Instructions on how to obtain Supabase Project URL and Anon Key.
            
        - Running the Streamlit application (`streamlit run app.py`).
            
    - Include a section "Supabase Database Setup" with the SQL script to create the `email_templates` table.
        
    - Explain the purpose of each tab.
        
- **Cursor AI Task (Implicit):** Verify the `README.md` is comprehensive and easy to understand for someone setting up the project for the first time.
    

### **Phase 2: Tab 2 (Document Checklist & Upload)**

**Prompt 2.1: Checklist Management Core Logic (Local JSON)**

- **Lovable Dev Task:**
    
    - Implement `load_checklists()` and `save_checklist()` functions to manage checklists as JSON files within the `checklists/` directory.
        
    - The `save_checklist` function should save data in the format: `{"checklist_name": "...", "documents": [...]}`.
        
    - Each document in the `documents` list should have keys: `code`, `display_name`, `required_status` (`"Required"` or `"If Applicable"`), `default_status_tag` (e.g., `"DX"`, `"NX"`), `original_name_regex` (optional), and `uploaded_file_path_or_url` (initially `None`).
        
    - Modify `tab2_document_checklist()`:
        
        - Add a `st.selectbox` to select an existing checklist.
            
        - Display the selected checklist's documents in a `st.dataframe`.
            
        - Add a "Create New Checklist" section with a `st.form` for manual entry:
            
            - `New Checklist Name` (text input).
                
            - `Number of Documents to Add` (number input).
                
            - Dynamic `st.text_input` and `st.selectbox` fields for each document's `Code`, `Display Name`, `Required Status`, `Default Status Tag` (options: `""`, `"DX"`, `"NG"`, `"NX"`, `"BX"`, `"SX"`, `"FX"`), and `Original Name Regex`.
                
            - A "Create Manual Checklist" button to save the new checklist.
                
- **Cursor AI Task:** Review the JSON structure for consistency. Suggest improvements for data validation on checklist creation (e.g., ensuring unique document codes within a checklist).
    

**Prompt 2.2: CSV Upload for Checklists**

- **Lovable Dev Task:**
    
    - In `tab2_document_checklist()`, add an "Option 1: Upload Checklist from CSV" section.
        
    - Include a `st.file_uploader` for CSV files (`type=["csv"]`).
        
    - When a CSV is uploaded:
        
        - Use `pandas.read_csv()` to parse the file.
            
        - Validate that the CSV contains the required columns: `Code`, `Display Name`, `Required Status`, `Default Status Tag`, `Original Name Regex`. If not, show `st.error()`.
            
        - Add a `st.text_input` for `Name for this CSV-based Checklist`.
            
        - Add a "Create Checklist from CSV" button.
            
        - On button click, transform the DataFrame rows into the document dictionary format and use `save_checklist()`.
            
        - Implement `try-except` blocks for CSV parsing errors.
            
- **Cursor AI Task:** Analyze the CSV parsing logic, especially how `pd.notna()` is used, and ensure robust error handling for malformed CSVs.
    

**Prompt 2.3: PDF Upload and Renaming Logic**

- **Lovable Dev Task:**
    
    - Implement `process_uploaded_pdf(uploaded_file, selected_document_slot, transaction_data)`:
        
        - This function should handle saving the uploaded file. Initially, save to `PROCESSED_DOCS_DIR` locally.
            
        - Derive the `final_status_tag` for the filename: prioritize the status inferred from the `uploaded_file.name` (using `get_document_status_from_filename()`) over the `default_status_tag` from the checklist document slot.
            
        - Construct the new filename using `code`, `display_name`, sanitized `transaction_address`, and `final_status_tag` (e.g., `0101 - Residential Purchase Agreement - 4141_Via_Marisol_309 - NX.pdf`).
            
        - Save the file with the new name.
            
        - Store the path of the _renamed_ file in the `uploaded_file_path_or_url` field of the corresponding document in `st.session_state['current_checklist_docs']` and call `save_checklist()` to persist this.
            
    - In `tab2_document_checklist()`, for each document in the selected checklist, add a `st.file_uploader` allowing users to upload a PDF for that specific document slot.
        
    - Ensure the `transaction_data` from Tab 1 is accessible (via `st.session_state`) for naming.
        
- **Cursor AI Task:** Review the filename construction logic for edge cases (e.g., very long names, special characters). Suggest alternative ways to infer status tags if filename inference is insufficient.
    

**Prompt 2.4: PDF Download Functionality**

- **Lovable Dev Task:**
    
    - In `tab2_document_checklist()`, add a "Download Documents" section.
        
    - Implement a `st.multiselect` to list all PDFs currently in `PROCESSED_DOCS_DIR`.
        
    - Add a "Download Selected PDFs" button.
        
    - If multiple PDFs are selected, create a ZIP archive in memory (using `zipfile` module) containing the selected PDFs and offer it for download using `st.download_button`.
        
    - If a single PDF is selected, offer it for direct download using `st.download_button`.
        
- **Cursor AI Task:** Verify the `zipfile` usage and ensure temporary files are properly cleaned up.
    

### **Phase 3: Tab 4 (Document Viewer)**

**Prompt 3.1: Document Viewer Implementation**

- **Lovable Dev Task:**
    
    - Implement the `document_viewer_tab()` function.
        
    - This tab should display the PDF specified by `st.session_state['selected_document_url']`.
        
    - Use `st.markdown` with an HTML `<iframe>` tag to embed the PDF.
        
    - Handle `file://` URLs for local files (use `base64` encoding as a workaround for display, and note limitations) and standard HTTP/HTTPS URLs (for future Supabase integration).
        
    - In `tab2_document_checklist()`, for each displayed document, add a "View" button that, when clicked, sets `st.session_state['selected_document_url']` and `st.session_state['document_viewer_tab_active'] = True`.
        
    - Modify the `main()` function to dynamically set the `initial_tab_index` to the "Document Viewer" tab if `document_viewer_tab_active` is true.
        
- **Cursor AI Task:** Evaluate the `<iframe>` and `base64` embedding for potential security warnings or performance issues, especially with large PDFs. Suggest alternatives if needed (e.g., Streamlit components for PDF viewing if they become available).
    

### **Phase 4: Tab 3 (Correspondence)**

**Prompt 4.1: Email Template Management (Supabase Integration)**

- **Lovable Dev Task:**
    
    - Implement `load_email_templates_from_supabase()`: This function should query the `email_templates` table in Supabase and return templates as a dictionary.
        
    - Implement `save_email_template_to_supabase(template_name, subject_template, body_template, format_type)`: This function should use Supabase's `upsert` method to create or update templates in the `email_templates` table.
        
    - In `correspondence_tab()`:
        
        - Add a "Manage Templates" section with a radio button for "Create New Template" or "Edit Existing Template".
            
        - If "Edit Existing Template", add a `st.selectbox` to choose from loaded templates.
            
        - Add a `st.form` for template details: `Template Name` (text input), `Subject Template` (text area), `Body Template` (text area), and `Output Format` (radio: "rich_text", "markdown"). Pre-fill fields if editing.
            
        - Include the "Available Placeholders" `st.code` block.
            
        - Add a "Save Template" button that calls `save_email_template_to_supabase()`.
            
- **Cursor AI Task:** Review the Supabase `upsert` logic, specifically `on_conflict="template_name"`, to ensure it correctly handles updates versus new inserts.
    

**Prompt 4.2: Dynamic Document List Generation for Templates**

- **Lovable Dev Task:**
    
    - Implement `get_transaction_documents_for_email_list(transaction_address_folder, doc_status_type)`:
        
        - This function should retrieve document names from `PROCESSED_DOCS_DIR` (or commented-out Supabase Storage calls) filtering by `doc_status_type` (`"missing"`, `"partially_signed"`, `"fully_executed"`). Ensure it matches filenames based on your established conventions (e.g., " - NOT EXECUTED").
            
    - Implement `format_doc_list_for_email(doc_list, format_type)`: This function formats a list of document names into either an HTML `<ul><li>` string for "rich_text" or a Markdown bulleted list for "markdown".
        
- **Cursor AI Task:** Verify the string matching logic within `get_transaction_documents_for_email_list` is robust and handles variations in filenames or cases. Suggest more advanced parsing if needed.
    

**Prompt 4.3: Generate & Copy Correspondence with PDF Type Selection**

- **Lovable Dev Task:**
    
    - In `correspondence_tab()`, add a "Generate Correspondence" section.
        
    - Include a `st.selectbox` to choose a template to generate.
        
    - Add a `st.radio` for `Generate for:` ("Missing Documents", "Partially Signed Documents", "Fully Executed Documents").
        
    - Add a `st.multiselect` for `Include PDFs marked:` with options: `"DX"`, `"NG"`, `"NX"`, `"BX"`, `"SX"`, `"FX"`.
        
    - Implement `get_pdfs_by_status_types(transaction_address_folder, selected_types)`: This new function will filter documents by the selected status tags from `PROCESSED_DOCS_DIR` (or Supabase Storage).
        
    - Add a "Generate Email Content" button.
        
    - On button click:
        
        - Gather all necessary context data (address, date, various document lists, including the `included_pdfs_list`).
            
        - Use `jinja2.Template.render()` to generate the `subject` and `body`.
            
        - Display the `Generated Subject` in a `st.text_area`.
            
        - Display the `Generated Body`: if `format_type` is "rich_text", use `st.markdown(..., unsafe_allow_html=True)`; otherwise, use `st.markdown(...)`.
            
        - Provide `st.text_area` widgets for the user to copy both the subject and body to the clipboard, with a clear `st.info` message guiding them (`Ctrl+C/Cmd+C`).
            
- **Cursor AI Task:** Review the Jinja2 templating for common errors (e.g., missing variables). Ensure the filtering logic in `get_pdfs_by_status_types` correctly handles all specified status types.
    

---

This comprehensive set of prompts covers all the requested features and sets up the project for a phased development in Lovable Dev, leveraging Cursor AI for intelligent assistance throughout the process.