To enable uploading a CSV file for checklist items, you'll need to add a file uploader component to your Streamlit application and parse the CSV content to create the checklist structure.

Here's how to modify your `app.py` for Tab 2 to include this functionality:

1. Install Pandas:

First, ensure you have the pandas library installed, as it's excellent for reading and processing CSV files:

Bash

```
pip install pandas
```

2. Update app.py:

Modify the tab2_document_checklist function in your app.py as follows:

Python

```
import streamlit as st
import os
import json
import shutil
from pathlib import Path
import re
import pandas as pd # Import pandas for easier CSV handling

# --- Configuration (can be moved to a config file later) ---
CHECKLISTS_DIR = "checklists"
UPLOAD_TEMP_DIR = "uploaded_temp_files"
PROCESSED_DOCS_DIR = "processed_documents" # This replaces your 'source' directory

# Ensure directories exist
os.makedirs(CHECKLISTS_DIR, exist_ok=True)
os.makedirs(UPLOAD_TEMP_DIR, exist_ok=True)
os.makedirs(PROCESSED_DOCS_DIR, exist_ok=True)

# --- Helper Functions (Modernized from your script's logic) ---

def load_checklists():
    """Loads all checklist definitions from the CHECKLISTS_DIR."""
    checklists = {}
    for filename in os.listdir(CHECKLISTS_DIR):
        if filename.endswith(".json"):
            filepath = os.path.join(CHECKLISTS_DIR, filename)
            with open(filepath, "r") as f:
                checklist_data = json.load(f)
                checklists[checklist_data["checklist_name"]] = checklist_data
    return checklists

def save_checklist(checklist_name, documents):
    """Saves a new or updated checklist to a JSON file."""
    filepath = os.path.join(CHECKLISTS_DIR, f"{checklist_name}.json")
    checklist_data = {"checklist_name": checklist_name, "documents": documents}
    with open(filepath, "w") as f:
        json.dump(checklist_data, f, indent=4)
    st.success(f"Checklist '{checklist_name}' saved!")

def get_document_status_from_filename(filename):
    """
    Infers document status (NX, DX, FX, etc.) from the filename.
    This replaces parts of your original renamer logic.
    """
    filename_upper = filename.upper()
    if "_FX" in filename_upper:
        return "FX"
    elif "_DX_NX" in filename_upper or "_NX" in filename_upper:
        return "NX"
    elif "_DX_SX" in filename_upper or "_SX" in filename_upper:
        return "SX"
    elif "_DX_BX" in filename_upper or "_BX" in filename_upper:
        return "BX"
    elif "_NG" in filename_upper:
        return "NG"
    elif "_DOC" in filename_upper:
        return "DOC"
    elif "_REPORT" in filename_upper:
        return "REPORT"
    return "" # Default or unknown status

def process_uploaded_pdf(uploaded_file, selected_document_slot, transaction_address):
    """
    Processes an uploaded PDF: saves it, renames it, and updates the checklist state.
    selected_document_slot is the dictionary for the document from the checklist.
    """
    if uploaded_file is not None and selected_document_slot:
        original_filename = uploaded_file.name
        file_extension = Path(original_filename).suffix

        # Infer status from the original filename (if present)
        status_code = get_document_status_from_filename(original_filename)

        # Construct the new filename based on your existing conventions
        # Example: "CODE - Document Display Name - ADDRESS_STATUS.PDF"
        if transaction_address:
            address_part = transaction_address.replace(" ", "_") # Simple way to make it file-friendly
        else:
            address_part = "UNKNOWN_ADDRESS"

        new_filename_parts = [selected_document_slot["code"], selected_document_slot["display_name"]]
        if address_part != "UNKNOWN_ADDRESS":
            new_filename_parts.append(address_part)
        if status_code:
            new_filename_parts.append(status_code)

        new_filename = " - ".join(new_filename_parts) + file_extension
        # Replace problematic characters if any
        new_filename = re.sub(r'[\\/:*?"<>|]', '', new_filename)
        
        # Define the target path
        target_path = os.path.join(PROCESSED_DOCS_DIR, new_filename)

        # Save the uploaded file
        with open(target_path, "wb") as f:
            f.write(uploaded_file.getbuffer())

        st.success(f"Uploaded '{original_filename}' and renamed to '{new_filename}'")
        return new_filename
    return None

def tab2_document_checklist():
    st.header("Document Checklist & Upload")

    all_checklists = load_checklists()
    checklist_names = list(all_checklists.keys())
    selected_checklist_name = st.selectbox("Select Checklist", [""] + checklist_names)

    # Display / Edit Selected Checklist
    current_documents = []
    if selected_checklist_name:
        current_documents = all_checklists[selected_checklist_name]["documents"]
        st.subheader(f"Documents for '{selected_checklist_name}'")

        # Display current documents and allow marking Required/If Applicable (read-only for now)
        doc_data = []
        for doc in current_documents:
            doc_data.append({
                "Code": doc.get("code", ""),
                "Document Name": doc["display_name"],
                "Required Status": doc["required_status"],
                "Uploaded File": doc.get("uploaded_filename", "N/A")
            })
        st.dataframe(doc_data, use_container_width=True)

        # Allow upload for each document slot
        st.subheader("Upload Documents to Slots")
        transaction_address = st.session_state.get('transaction_data', {}).get('address', None)

        if not transaction_address:
            st.warning("Please enter transaction details in the 'Address Details' tab first.")
        else:
            for i, doc in enumerate(current_documents):
                st.write(f"**{doc.get('code', '')} - {doc['display_name']}** ({doc['required_status']})")
                uploaded_file_slot = st.file_uploader(f"Upload PDF for '{doc['display_name']}'",
                                                 type=["pdf"], key=f"uploader_{selected_checklist_name}_{i}")
                if uploaded_file_slot:
                    new_filename = process_uploaded_pdf(uploaded_file_slot, doc, transaction_address)
                    if new_filename:
                        # Update the checklist in session_state and save it
                        # Need to find the correct document in the current_documents list to update
                        if 'current_checklist_docs' in st.session_state and st.session_state['current_checklist_name'] == selected_checklist_name:
                             # Find the exact document in the session state list to update its 'uploaded_filename'
                            for idx, stored_doc in enumerate(st.session_state['current_checklist_docs']):
                                if stored_doc.get("code") == doc.get("code") and stored_doc.get("display_name") == doc.get("display_name"):
                                    st.session_state['current_checklist_docs'][idx]["uploaded_filename"] = new_filename
                                    break
                            save_checklist(selected_checklist_name, st.session_state['current_checklist_docs'])
                            st.experimental_rerun() # Rerun to refresh the displayed dataframe

    # --- Create New Checklist Section ---
    st.subheader("Create New Checklist")

    # Option to upload CSV
    st.markdown("---")
    st.markdown("**Option 1: Upload Checklist from CSV**")
    csv_file = st.file_uploader("Upload CSV file for new checklist", type=["csv"])

    if csv_file is not None:
        try:
            # Read the CSV into a pandas DataFrame
            df = pd.read_csv(csv_file)

            # Expected columns
            expected_columns = ["Code", "Display Name", "Required Status", "Original Name Regex"]
            if not all(col in df.columns for col in expected_columns):
                st.error(f"CSV must contain the following columns: {', '.join(expected_columns)}")
            else:
                new_checklist_name_csv = st.text_input("Name for this CSV-based Checklist", key="csv_checklist_name")
                if st.button("Create Checklist from CSV"):
                    csv_docs = []
                    for index, row in df.iterrows():
                        csv_docs.append({
                            "code": str(row["Code"]), # Ensure string type
                            "display_name": str(row["Display Name"]),
                            "required_status": str(row["Required Status"]),
                            "original_name_regex": str(row["Original Name Regex"]) if pd.notna(row["Original Name Regex"]) else "",
                            "uploaded_filename": None
                        })
                    if new_checklist_name_csv:
                        save_checklist(new_checklist_name_csv, csv_docs)
                        st.session_state['current_checklist_docs'] = csv_docs # Set for immediate use
                        st.session_state['current_checklist_name'] = new_checklist_name_csv
                        st.experimental_rerun()
                    else:
                        st.error("Please provide a name for the new checklist.")

        except Exception as e:
            st.error(f"Error reading CSV: {e}. Please ensure it's a valid CSV file.")

    st.markdown("---")
    st.markdown("**Option 2: Manually Add New Checklist**")
    with st.form("new_checklist_form"):
        new_checklist_name_manual = st.text_input("New Checklist Name (Manual)")
        num_docs = st.number_input("Number of Documents to Add (Manual)", min_value=1, value=1, step=1)

        new_docs_manual = []
        for i in range(num_docs):
            st.write(f"**Document {i+1}**")
            col1, col2, col3, col4 = st.columns(4)
            with col1:
                doc_code = st.text_input(f"Code {i+1}", key=f"new_doc_code_manual_{i}")
            with col2:
                doc_display_name = st.text_input(f"Display Name {i+1}", key=f"new_doc_name_manual_{i}")
            with col3:
                doc_status = st.selectbox(f"Required Status {i+1}", ["Required", "If Applicable"], key=f"new_doc_status_manual_{i}")
            with col4:
                doc_regex = st.text_input(f"Original Name Regex (Optional) {i+1}", key=f"new_doc_regex_manual_{i}")

            new_docs_manual.append({
                "code": doc_code,
                "display_name": doc_display_name,
                "required_status": doc_status,
                "original_name_regex": doc_regex,
                "uploaded_filename": None
            })

        create_submitted_manual = st.form_submit_button("Create Manual Checklist")
        if create_submitted_manual and new_checklist_name_manual:
            save_checklist(new_checklist_name_manual, new_docs_manual)
            st.session_state['current_checklist_docs'] = new_docs_manual
            st.session_state['current_checklist_name'] = new_checklist_name_manual
            st.experimental_rerun()

    # Store current checklist documents in session_state for updates after upload
    # This block should be after the checklist creation/selection logic
    if selected_checklist_name:
        if 'current_checklist_docs' not in st.session_state or st.session_state['current_checklist_name'] != selected_checklist_name:
            st.session_state['current_checklist_docs'] = all_checklists[selected_checklist_name]["documents"]
            st.session_state['current_checklist_name'] = selected_checklist_name
    elif 'current_checklist_name' in st.session_state and not selected_checklist_name: # If nothing is selected but something was previously
        del st.session_state['current_checklist_docs']
        del st.session_state['current_checklist_name']

    # Download Section - remains the same
    st.subheader("Download Documents")
    downloadable_files = [f for f in os.listdir(PROCESSED_DOCS_DIR) if f.endswith(".pdf")]

    if downloadable_files:
        selected_for_download = st.multiselect("Select PDFs to Download", downloadable_files)
        if selected_for_download:
            # Create a temporary zip file for multiple downloads
            if len(selected_for_download) > 1:
                zip_filename = "selected_documents.zip"
                # Use Path objects for cleaner path handling
                zip_filepath = Path(zip_filename)
                with zip_filepath.open("wb") as f_zip:
                    import zipfile
                    with zipfile.ZipFile(f_zip, "w") as zipf:
                        for filename in selected_for_download:
                            file_to_add = Path(PROCESSED_DOCS_DIR) / filename
                            zipf.write(file_to_add, filename) # Add file to zip with just its name
                with open(zip_filepath, "rb") as f_zip:
                    st.download_button(
                        label="Download Selected PDFs (ZIP)",
                        data=f_zip.read(),
                        file_name=zip_filename,
                        mime="application/zip"
                    )
                zip_filepath.unlink() # Clean up temp zip
            else:
                # Single file download
                file_to_download = selected_for_download[0]
                single_filepath = Path(PROCESSED_DOCS_DIR) / file_to_download
                with single_filepath.open("rb") as f_single:
                    st.download_button(
                        label=f"Download {file_to_download}",
                        data=f_single.read(),
                        file_name=file_to_download,
                        mime="application/pdf"
                    )
    else:
        st.info("No documents available for download yet.")

def main():
    st.sidebar.title("Navigation")
    # Use tabs for navigation
    tab1, tab2, tab3 = st.tabs(["Address Details", "Document Checklist", "Correspondence"])

    # Initialize session_state if not present
    if 'transaction_data' not in st.session_state:
        st.session_state['transaction_data'] = {}
    if 'current_checklist_docs' not in st.session_state:
        st.session_state['current_checklist_docs'] = []
    if 'current_checklist_name' not in st.session_state:
        st.session_state['current_checklist_name'] = ""

    with tab1:
        tab1_address_details()
    with tab2:
        tab2_document_checklist()
    with tab3:
        st.write("Content for Correspondence will go here.")

if __name__ == "__main__":
    main()
```

**Explanation of Changes:**

1. **Import Pandas:** `import pandas as pd` is added at the top of the script.
    
2. **CSV Upload Section:**
    
    - A new `st.file_uploader("Upload CSV file for new checklist", type=["csv"])` is added under the "Create New Checklist" section.
        
    - **CSV Reading:** If a CSV file is uploaded, `pd.read_csv(csv_file)` reads its content into a pandas DataFrame.
        
    - **Column Validation:** It explicitly checks if the uploaded CSV contains the required columns: "Code", "Display Name", "Required Status", and "Original Name Regex". If any are missing, an error message is displayed.
        
    - **Checklist Naming:** A `st.text_input` (`"Name for this CSV-based Checklist"`) is provided for the user to give a name to the checklist generated from the CSV.
        
    - **"Create Checklist from CSV" Button:** When this button is clicked:
        
        - The DataFrame rows are iterated over, and each row is converted into a dictionary matching your `documents` structure (e.g., `{"code": "0101", "display_name": "...", "required_status": "...", "original_name_regex": "...", "uploaded_filename": None}`).
            
        - `str()` is used to ensure data consistency, and `pd.notna()` handles potential missing values for optional fields like `Original Name Regex`.
            
        - The `save_checklist()` function is called to store this new checklist (as a JSON file for now, or to Supabase in a future step).
            
        - `st.session_state` is updated, and `st.experimental_rerun()` is called to refresh the UI, allowing the newly created checklist to appear in the "Select Checklist" dropdown.
            
    - **Error Handling:** A `try-except` block wraps the CSV processing to catch potential errors (e.g., malformed CSVs) and provide user-friendly feedback.
        
3. **Manual Checklist Creation Renamed:** The existing manual checklist creation form is now clearly labeled as "Option 2: Manually Add New Checklist" to avoid confusion.
    
4. **`process_uploaded_pdf` Update:** The logic for updating the `uploaded_filename` in `st.session_state['current_checklist_docs']` is made more robust by iterating through the list to find the specific document slot by its `code` and `display_name` before updating its `uploaded_filename`.
    

**Example CSV File Format:**

To use this feature, your CSV file should have the following exact column headers and content:

Code snippet

```
Code,Display Name,Required Status,Original Name Regex
0101,Residential Purchase Agreement,Required,Purchase Agreement.*
0201,Transfer Disclosure Statement (TDS),Required,Transfer Disclosure Statement.*
0202,Lead-Based Paint Disclosure,If Applicable,Lead-Based Paint.*
0301,Contingency Removal Form,Required,Contingency Removal.*
0401,Preliminary Title Report,Required,Preliminary Title Report.*
```

Now, when you run your Streamlit app, you'll see the option to upload a CSV file to create a new checklist in Tab 2.




Yes, when I say "pip install pandas," you should execute that command in the **terminal within your Lovable Dev environment**.

Lovable Dev is an IDE that runs locally, and it includes an integrated terminal. Using this terminal ensures that:

- `pip` installs the `pandas` library into the Python environment that Lovable Dev is using for your project.
    
- Your Streamlit application, when run from Lovable Dev, will be able to find and import `pandas`.
    

So, to install `pandas`:

1. Open Lovable Dev.
    
2. Navigate to your project's directory (where your `app.py` file is).
    
3. Open the integrated terminal (usually found in the bottom panel or via a menu option like "Terminal" -> "New Terminal").
    
4. In the terminal, type: `pip install pandas`
    
5. Press Enter.