To convert your Python script into a Lovable Dev and Cursor AI project with GitHub synchronization, we can break down the process into several steps, focusing on each of your acceptance criteria.

**Overall Project Setup and Sync with GitHub:**

1. **Repository Initialization:** Create a new GitHub repository for your project. This will be the central hub for your code.
    
2. **Clone to Local Environments:** Clone this repository to both your Lovable Dev and Cursor AI development environments.
    
3. **Initial Code Commit:** Copy your existing `address.py` script into the cloned repository in both environments and commit these initial changes. This establishes your baseline.
    
4. **Feature Branching:** For each new feature (tabs), create a separate branch in Git (e.g., `feature/address-form`, `feature/checklist`, `feature/correspondence`). This allows for isolated development and easier merging.
    
5. **Regular Syncing:** Regularly commit your changes to your respective branches and push them to GitHub. Pull changes from GitHub frequently to keep your local environments synchronized.
    

**Step-by-Step Plan for Each Tab:**

**Tab 1: Transaction Address and Details User Input**

- **Technology Choice:** Given the requirement for a user interface, a web framework will be necessary. For Python, Flask or Django are good choices. Since this is an AI-focused project, Streamlit could also be a fast way to build interactive web apps with Python, or even a simple Tkinter GUI as the original script uses `tkinter` for `W` (though `W` is not directly used in the provided code, it implies Tkinter). For simplicity and rapid prototyping, let's consider **Streamlit**.
    
- **Form Design:**
    
    - Create input fields for:
        
        - Transaction Address (e.g., "4141 Via Marisol 309")
            
        - Full Address (e.g., "4141 Via Marisol 309, Monterey Hills, CA 90042")
            
        - Inverse Address (e.g., "Via Marisol 309 4141")
            
        - Commercial (Checkbox/Dropdown: Yes/No)
            
        - Lease (Checkbox/Dropdown: Yes/No)
            
        - Listing (Checkbox/Dropdown: Yes/No)
            
        - HOA (Checkbox/Dropdown: Yes/No)
            
    - Add a "Submit" button to process the input.
        
- **Data Handling:**
    
    - When the form is submitted, store these details. For a simple initial setup, you can use Python variables or a local file (e.g., JSON). For persistence across sessions or multiple users, a database (e.g., SQLite for local, PostgreSQL for cloud) would be more robust.
        
    - These inputs will replace the `sys.argv[1]` logic in your original script.
        
- **Integration with Existing Script:**
    
    - Modify your `address.py` script to accept these values as function arguments instead of command-line arguments.
        
    - Create a function (e.g., `run_address_script(address_data)`) that encapsulates the core logic of your `address.py` script, taking the form data as input.
        

**Tab 2: Document Checklist and PDF Management**

- **Technology Choice:** Continue with **Streamlit** for the front-end. For storing document checklists, the current Google Sheets integration is a good starting point.
    
- **Checklist Management (a): Create and Name Multiple Versions**
    
    - **User Interface:**
        
        - Provide an input field for "Checklist Name."
            
        - A button "Create New Checklist."
            
        - A dropdown to select an existing checklist.
            
        - A display area to show the documents in the currently selected checklist.
            
    - **Backend (Python/Google Sheets):**
        
        - Your `gspread` integration is key here. You'll need to adapt it to:
            
            - Create new worksheets in your "Transaction Docs" Google Sheet based on the "Checklist Name."
                
            - Retrieve and display documents from the selected worksheet.
                
            - Allow users to add/remove documents from a checklist through the UI, which then updates the Google Sheet.
                
            - Consider a structured way to define "document templates" (e.g., a master list of all possible documents) that users can pick from when building a new checklist.
                
- **PDF Upload and Renaming (b):**
    
    - **User Interface:**
        
        - Add a file uploader component (Streamlit has `st.file_uploader`).
            
        - Once a PDF is uploaded, display its original name.
            
        - A button "Rename and Process" or similar.
            
    - **Backend (Python):**
        
        - When a PDF is uploaded, you'll receive its content. Save it temporarily.
            
        - **Renaming Logic:**
            
            - Use your `renamer` function. The challenge is matching the uploaded PDF to the correct document name from the checklist.
                
            - You'll likely need a mapping or a smart way to infer the document's purpose from its original filename or its content (if using OCR/AI for content analysis, but that's a more advanced step).
                
            - For initial implementation, perhaps the user selects the corresponding checklist document name from a dropdown _after_ uploading the PDF, and then your script renames it using the `Code` and `Document` from your Google Sheet data.
                
            - The renamed files should be saved to the appropriate `source` directory as per your current script.
                
- **Download Selection of PDFs (c):**
    
    - **User Interface:**
        
        - Display a list of available PDFs (e.g., from `source` or `fully_executed` directories).
            
        - Allow multi-selection of PDFs (checkboxes next to each filename).
            
        - A "Download Selected" button.
            
    - **Backend (Python):**
        
        - When the "Download Selected" button is clicked, gather the paths of the chosen PDFs.
            
        - Compress them into a ZIP archive if multiple files are selected.
            
        - Use Streamlit's `st.download_button` to offer the ZIP file or individual PDFs for download.
            

**Tab 3: Correspondence (Templated Emails)**

- **Technology Choice:** Continue with **Streamlit** for the UI. For email sending, Python has built-in `smtplib` or you can use a library like `yagmail`. For templating, Python's `string.Template` or `Jinja2` are suitable.
    
- **Templated Emails (a): Create Different Versions**
    
    - **User Interface:**
        
        - A text area for "Email Subject Template."
            
        - A large text area for "Email Body Template."
            
        - Input fields for placeholders within the templates (e.g., `{{address_full}}`, `{{missing_docs_list}}`).
            
        - A "Save Template" button.
            
        - A dropdown to select an existing email template.
            
    - **Backend (Python):**
        
        - Store email templates (subject and body) in a structured format (e.g., JSON file or a simple database).
            
        - When a template is selected, load it into the text areas.
            
- **Generate Emails for Lists (b):**
    
    - **User Interface:**
        
        - Buttons or options to generate emails for:
            
            - "Missing Documents" (based on your `_NX` files).
                
            - "Partially Signed Documents" (based on `_SX` and `_BX` files).
                
            - "Fully Executed Documents" (based on `_FX` files).
                
        - A preview area to show the generated email content.
            
        - An "Send Email" button.
            
    - **Backend (Python):**
        
        - **Document Status Identification:** Your current `finder` and `renamer` functions are already categorizing documents into `nx`, `sx`, `bx`, `fx` directories. You'll use this existing logic to identify the relevant files.
            
        - **List Generation:**
            
            - For "Missing Documents": Iterate through `nx` and `nx_temp` folders to get document names.
                
            - For "Partially Signed": Iterate through `nx_sx` and `nx_bx`.
                
            - For "Fully Executed": Iterate through `fully_executed` and `fully_executed_disclosures`.
                
            - Format these lists for inclusion in the email body (e.g., bullet points).
                
        - **Template Population:** Use the selected email template and populate the placeholders with:
            
            - The transaction address details from Tab 1.
                
            - The dynamically generated document lists.
                
        - **Email Sending:**
            
            - Integrate `smtplib` or `yagmail` to send the email.
                
            - You'll need configuration for an email server (e.g., Gmail SMTP, requiring user authentication).
                

**Leveraging Cursor AI and Lovable Dev:**

- **Cursor AI:** Use Cursor AI for intelligent code completion, refactoring, and debugging as you implement these features. Its understanding of your existing Python script will be beneficial.
    
- **Lovable Dev:** Use Lovable Dev for managing your development workflow, including running tests, deploying changes (if you choose to deploy your Streamlit app), and collaborating with others if this becomes a team project.
    

This step-by-step plan provides a roadmap for transforming your existing script into a more interactive and functional application with the desired features. Remember to test each component thoroughly as you build it.