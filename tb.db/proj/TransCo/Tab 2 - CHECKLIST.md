Let's move on to Tab 2, focusing on replacing Google Sheets and building robust checklist and PDF management.

**Revised Plan for Tab 2: Document Checklist and PDF Management**

**Objective:** Implement a system for creating and managing document checklists, uploading PDFs, and automatically renaming them based on the checklist.

**1) Alternative to Google Sheets for Checklist Management:**

Yes, there are excellent alternatives to Google Sheets for managing your document checklists directly within your Streamlit application, offering more control and potentially better performance for this specific use case.

- **Option A: JSON/YAML Files (Simple Persistence)**
    
    - **How it works:** Store your checklist data in structured JSON or YAML files. Each file could represent a different checklist version.
        
    - **Pros:** Easy to implement, human-readable, good for relatively static or infrequently updated checklists.
        
    - **Cons:** Not ideal for concurrent multi-user access (though Streamlit is primarily single-user per session), manual file management if you need to share checklists across different instances.
        
    - **Recommendation for now:** This is the quickest way to get started and demonstrates the functionality without external dependencies.
        
- **Option B: SQLite Database (Robust Local Persistence)**
    
    - **How it works:** Use Python's built-in `sqlite3` module to create and manage a local database file. You'd define tables for checklists and documents, storing all relevant metadata.
        
    - **Pros:** More structured, handles relationships between checklists and documents well, robust for persistence across sessions, excellent for single-user applications or small-scale local deployments.
        
    - **Cons:** Requires basic SQL knowledge, slightly more setup than JSON files.
        
    - **Recommendation for a more robust solution:** This is a strong choice for a more professional local application as your data grows.
        

For this plan, we'll start with **JSON files** for simplicity, and then you can easily transition to SQLite if you find the need for more complex data management.

**2) Mark Documents as "Required" and "If Applicable":**

This will be integrated directly into the checklist structure. When you define a document in a checklist, you'll associate a status with it.

**3) & 4) PDF Upload and Renaming to Document Slot Name:**

This is a core requirement and will involve a Streamlit file uploader and Python's file system operations.

**Step-by-Step Implementation for Tab 2:**

**Core Data Structure (Example using JSON):**

Let's define a structure for your checklists. We'll store these in a directory (e.g., `checklists/`).

JSON

```
# Example: checklists/Standard Sale Checklist.json
{
    "checklist_name": "Standard Sale Checklist",
    "documents": [
        {
            "original_name_regex": "Purchase Agreement.*", # Regex to help identify uploaded files (optional but useful)
            "display_name": "Residential Purchase Agreement",
            "required_status": "Required", # "Required" or "If Applicable"
            "code": "0101", # Your existing code, e.g., from Google Sheets
            "uploaded_filename": null # To store the actual uploaded filename if available
        },
        {
            "original_name_regex": "Transfer Disclosure Statement.*",
            "display_name": "Transfer Disclosure Statement (TDS)",
            "required_status": "Required",
            "code": "0201",
            "uploaded_filename": null
        },
        {
            "original_name_regex": "Lead-Based Paint.*",
            "display_name": "Lead-Based Paint Disclosure",
            "required_status": "If Applicable",
            "code": "0202",
            "uploaded_filename": null
        }
    ]
}
```

**Streamlit `app.py` Modifications for Tab 2:**

Python

```
import streamlit as st
import os
import json
import shutil
from pathlib import Path
import re # For regular expressions in renaming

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
        # We need to refine how the address and other flags are incorporated based on your original script.
        # For simplicity, let's assume we use the address from session_state for now.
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
        st.subheader("Upload Documents")
        # Ensure transaction_data is available from Tab 1
        transaction_address = st.session_state.get('transaction_data', {}).get('address', None)

        for i, doc in enumerate(current_documents):
            st.write(f"**{doc.get('code', '')} - {doc['display_name']}** ({doc['required_status']})")
            uploaded_file = st.file_uploader(f"Upload for '{doc['display_name']}'", 
                                             type=["pdf"], key=f"uploader_{i}")
            if uploaded_file:
                # Process and rename the uploaded PDF
                new_filename = process_uploaded_pdf(uploaded_file, doc, transaction_address)
                if new_filename:
                    # Update the checklist in session_state and save it
                    st.session_state['current_checklist_docs'][i]["uploaded_filename"] = new_filename
                    save_checklist(selected_checklist_name, st.session_state['current_checklist_docs'])
                    # Reload the checklist data to reflect changes
                    st.experimental_rerun() # Rerun to refresh the displayed dataframe

    # Create New Checklist Form
    st.subheader("Create New Checklist")
    with st.form("new_checklist_form"):
        new_checklist_name = st.text_input("New Checklist Name")
        num_docs = st.number_input("Number of Documents to Add", min_value=1, value=1, step=1)

        new_docs = []
        for i in range(num_docs):
            st.write(f"**Document {i+1}**")
            col1, col2, col3, col4 = st.columns(4)
            with col1:
                doc_code = st.text_input(f"Code {i+1}", key=f"new_doc_code_{i}")
            with col2:
                doc_display_name = st.text_input(f"Display Name {i+1}", key=f"new_doc_name_{i}")
            with col3:
                doc_status = st.selectbox(f"Required Status {i+1}", ["Required", "If Applicable"], key=f"new_doc_status_{i}")
            with col4:
                doc_regex = st.text_input(f"Original Name Regex (Optional) {i+1}", key=f"new_doc_regex_{i}")
            
            new_docs.append({
                "code": doc_code,
                "display_name": doc_display_name,
                "required_status": doc_status,
                "original_name_regex": doc_regex,
                "uploaded_filename": None # Initialize as no file uploaded
            })
        
        create_submitted = st.form_submit_button("Create Checklist")
        if create_submitted and new_checklist_name:
            save_checklist(new_checklist_name, new_docs)
            st.session_state['current_checklist_docs'] = new_docs # Set for immediate use
            st.experimental_rerun() # Rerun to update selectbox and display

    # Store current checklist documents in session_state for updates after upload
    if selected_checklist_name:
        if 'current_checklist_docs' not in st.session_state or st.session_state['current_checklist_name'] != selected_checklist_name:
            st.session_state['current_checklist_docs'] = all_checklists[selected_checklist_name]["documents"]
            st.session_state['current_checklist_name'] = selected_checklist_name
    
    # Download Section
    st.subheader("Download Documents")
    downloadable_files = [f for f in os.listdir(PROCESSED_DOCS_DIR) if f.endswith(".pdf")]
    
    if downloadable_files:
        selected_for_download = st.multiselect("Select PDFs to Download", downloadable_files)
        if selected_for_download:
            # Create a temporary zip file for multiple downloads
            if len(selected_for_download) > 1:
                zip_filename = "selected_documents.zip"
                with Path(zip_filename).open("wb") as f_zip:
                    import zipfile
                    with zipfile.ZipFile(f_zip, "w") as zipf:
                        for filename in selected_for_download:
                            zipf.write(os.path.join(PROCESSED_DOCS_DIR, filename), filename)
                with open(zip_filename, "rb") as f_zip:
                    st.download_button(
                        label="Download Selected PDFs (ZIP)",
                        data=f_zip.read(),
                        file_name=zip_filename,
                        mime="application/zip"
                    )
                os.remove(zip_filename) # Clean up temp zip
            else:
                # Single file download
                file_to_download = selected_for_download[0]
                with open(os.path.join(PROCESSED_DOCS_DIR, file_to_download), "rb") as f_single:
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

**Explanation and Key Changes:**

1. **Checklist Storage (JSON Files):**
    
    - `CHECKLISTS_DIR` constant defines where your JSON checklist files will be stored.
        
    - `load_checklists()` and `save_checklist()` functions handle reading from and writing to these JSON files. Each checklist version will be its own `.json` file.
        
    - The `checklist_name` is used as the key in the `checklists` dictionary and for the filename.
        
2. **Document Structure within Checklist:**
    
    - Each document in a checklist now has:
        
        - `display_name`: The user-friendly name (e.g., "Residential Purchase Agreement").
            
        - `required_status`: "Required" or "If Applicable."
            
        - `code`: Your numerical code (e.g., "0101").
            
        - `original_name_regex`: An optional field that could be used in the future to help automatically match uploaded files to checklist slots based on common patterns in their original names.
            
        - `uploaded_filename`: This will store the _actual renamed filename_ once a PDF is uploaded for that slot, allowing you to track which documents have been provided.
            
3. **Creating and Naming Multiple Checklists (a):**
    
    - A "Create New Checklist" form allows users to define a new checklist name and specify the number of documents.
        
    - Dynamic input fields are generated for each document's code, display name, and required status.
        
    - The `save_checklist` function writes this new checklist to a JSON file.
        
4. **Marking Documents as "Required" and "If Applicable" (b):**
    
    - When creating a new checklist, a `st.selectbox` allows you to choose "Required" or "If Applicable" for each document.
        
    - When displaying an existing checklist, the status is shown in a `st.dataframe`. For editing, you'd integrate the same selectbox logic into the display, but for now, it's displayed for clarity.
        
5. **Uploading PDFs and Renaming (c & d):**
    
    - `UPLOAD_TEMP_DIR` is a temporary holding area for uploads, and `PROCESSED_DOCS_DIR` is where the final, renamed PDFs will reside (this replaces your `source` directory for processed files).
        
    - `st.file_uploader` is used for each document slot in the selected checklist.
        
    - `process_uploaded_pdf()`:
        
        - Takes the `uploaded_file` object, the `selected_document_slot` dictionary, and the `transaction_address` from Tab 1 (retrieved from `st.session_state`).
            
        - It constructs the `new_filename` using the `code`, `display_name`, `address`, and inferred `status_code` (e.g., `_NX`, `_FX`) from the original filename. This simulates your original script's renaming logic.
            
        - Saves the uploaded file to `PROCESSED_DOCS_DIR` with the new name.
            
        - Crucially, it updates the `uploaded_filename` in the `st.session_state['current_checklist_docs']` and then calls `save_checklist` to persist this change to the JSON file, so you know which slot has an uploaded file.
            
        - `st.experimental_rerun()` is used to immediately refresh the UI after an upload to show the updated `uploaded_filename` in the dataframe.
            
6. **Downloading Selected PDFs:**
    
    - A `st.multiselect` displays all currently processed PDFs in `PROCESSED_DOCS_DIR`.
        
    - If multiple files are selected, they are zipped together using Python's `zipfile` module.
        
    - `st.download_button` then provides the download link for either the individual PDF or the ZIP file.
        

**Next Steps for Implementation:**

1. **Create Directories:** Manually create the `checklists`, `uploaded_temp_files`, and `processed_documents` directories in your project root, or let the script create them on first run.
    
2. **Run and Test:**
    
    - `streamlit run app.py`
        
    - Go to Tab 2.
        
    - Create a new checklist.
        
    - Select the new checklist.
        
    - Try uploading PDFs for different document slots and observe the renaming and tracking.
        
    - Test the download functionality.
        
3. **Refine Renaming Logic:** The `get_document_status_from_filename` and `process_uploaded_pdf` functions implement a simplified version of your original `renamer` logic. You'll want to carefully review your original `renamer` function's exact rules (e.g., how `_SKY`, `_DX_NX`, etc., are handled) and translate them into a robust Python function that can derive the final desired filename from an uploaded PDF's initial name and the checklist slot's metadata.
    
4. **Error Handling:** Add `try-except` blocks for file operations (e.g., `os.remove`, `shutil.move`) to gracefully handle permissions errors or other issues.
    
5. **User Experience:** Consider adding clearer feedback messages, progress indicators for uploads, etc.
    

This updated plan provides a solid foundation for Tab 2, moving away from Google Sheets and giving you direct control over checklist management and document processing.