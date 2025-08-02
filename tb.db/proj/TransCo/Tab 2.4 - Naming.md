Let's continue refining Tab 2. Incorporating the document status choices, enabling document viewing, and ensuring the download logic works with Supabase are crucial next steps.

**Revised Plan for Tab 2: Document Checklist and PDF Management**

**Objective:** Enhance the checklist creation with document status definitions, enable in-app PDF viewing, and confirm Supabase compatibility for downloads.

**1) & 2) Define Document Status Naming Convention (DX, NG, NX, BX, SX, FX) and Append to PDF Name:**

This directly integrates into the document definition when creating or modifying a checklist item.

- **Integration Point:** When adding a new document (either manually or via CSV), or when editing an existing one, you'll provide an input for its default status type.
    
- **Data Structure Update:** The document object within your checklist will need an additional field, e.g., `"default_status_tag"`.
    
    JSON
    
    ```
    # Example: checklists/Standard Sale Checklist.json
    {
        "checklist_name": "Standard Sale Checklist",
        "documents": [
            {
                "display_name": "Residential Purchase Agreement",
                "required_status": "Required",
                "code": "0101",
                "default_status_tag": "NX", # New field for default status
                "uploaded_filename": null
            },
            {
                "display_name": "Transfer Disclosure Statement (TDS)",
                "required_status": "Required",
                "code": "0201",
                "default_status_tag": "DX", # Example for a Disclosure
                "uploaded_filename": null
            }
        ]
    }
    ```
    
- **Renaming Logic Update:** Your `process_uploaded_pdf` function will be modified to use this `default_status_tag` as part of the filename if no specific status is inferred from the original uploaded filename. The idea is that the uploaded file's name _might_ already contain a status (like `_FX`), in which case that takes precedence. If not, the `default_status_tag` from the checklist definition would be used.
    

**3) View Each Document in Another Tab:**

This requires displaying PDFs within the Streamlit application.

- **Viewing Mechanism:** Streamlit doesn't have a native PDF viewer component, but you can use `st.markdown` with an HTML `<iframe>` tag to embed a PDF directly.
    
- **File Access:** For this to work, the PDF needs to be accessible via a URL.
    
    - **Local Files:** If you're still storing locally, you'd need a way to serve the file (e.g., a simple Flask endpoint running alongside Streamlit, or configure a web server if deploying). This complicates local setup.
        
    - **Supabase Storage (Recommended):** This is where Supabase shines. Once a PDF is uploaded to Supabase Storage, you can generate a **public URL** or a **signed URL** for it. This URL can then be directly embedded in the `<iframe>`.
        

**4) Download Logic with Supabase:**

As discussed previously, the download logic will change to interact with Supabase Storage instead of local files.

- **Supabase `download` method:** The `supabase-py` client library has a `download` method for fetching file content from a bucket.
    
- **Streamlit `st.download_button`:** This widget accepts raw binary data. You'll fetch the PDF's binary content from Supabase and pass it to `st.download_button`.
    

**Detailed Step-by-Step Implementation for Tab 2 (with Supabase Considerations):**

Since you mentioned Supabase, let's start structuring this part with the assumption that you'll transition to it, even if initial development uses local JSON for checklists. The PDF viewing and download aspects become much cleaner with cloud storage.

**Pre-requisites (Supabase Setup - if you decide to use it now):**

1. **Supabase Project:** Create a project on `supabase.com`.
    
2. **API Keys:** Get your Project URL and `anon` Public Key.
    
3. **Storage Bucket:** Create a new Storage bucket (e.g., `transaction-pdfs`). Set its policies. For viewing in an `<iframe>`, you might initially set it to public read for testing, or rely on signed URLs for private files.
    
4. **Database Tables (Optional for now, but good to plan):**
    
    - `checklists` table: `id (PK, UUID), checklist_name (text), documents_json (jsonb)`
        
    - `uploaded_documents` table: `id (PK, UUID), transaction_id (FK to transactions table), checklist_item_code (text), stored_path (text), original_filename (text), renamed_filename (text), uploaded_at (timestamp)`
        

**Streamlit `app.py` Modifications for Tab 2:**

Python

```
import streamlit as st
import os
import json
import shutil
from pathlib import Path
import re
import pandas as pd
# If using Supabase:
# from supabase import create_client, Client
# SUPABASE_URL = os.environ.get("SUPABASE_URL")
# SUPABASE_KEY = os.environ.get("SUPABASE_KEY")
# if SUPABASE_URL and SUPABASE_KEY:
#     supabase: Client = create_client(SUPABASE_URL, SUPABASE_KEY)
# else:
#     st.warning("Supabase API keys not found in environment variables. Using local storage for files.")
#     supabase = None # Indicate that Supabase is not configured

# --- Configuration ---
CHECKLISTS_DIR = "checklists"
# UPLOAD_TEMP_DIR = "uploaded_temp_files" # No longer needed if directly uploading to Supabase
PROCESSED_DOCS_DIR = "processed_documents" # Still useful for a local fallback or temporary processing

os.makedirs(CHECKLISTS_DIR, exist_ok=True)
os.makedirs(PROCESSED_DOCS_DIR, exist_ok=True) # Ensure local fallback dir exists


# --- Helper Functions (Updated) ---

def load_checklists():
    """Loads all checklist definitions from the CHECKLISTS_DIR."""
    checklists = {}
    for filename in os.listdir(CHECKLISTS_DIR):
        if filename.endswith(".json"):
            filepath = os.path.join(CHECKLISTS_DIR, filename)
            try:
                with open(filepath, "r") as f:
                    checklist_data = json.load(f)
                    checklists[checklist_data["checklist_name"]] = checklist_data
            except json.JSONDecodeError:
                st.error(f"Error decoding JSON from {filename}. Please check file format.")
                continue
    return checklists

def save_checklist(checklist_name, documents):
    """Saves a new or updated checklist to a JSON file (or Supabase)."""
    filepath = os.path.join(CHECKLISTS_DIR, f"{checklist_name}.json")
    checklist_data = {"checklist_name": checklist_name, "documents": documents}
    
    # If using Supabase for checklists, uncomment this block and replace JSON saving
    # if supabase:
    #     try:
    #         # Check if checklist exists by name, then update or insert
    #         # More complex logic needed here to handle document updates within a checklist
    #         response = supabase.table('checklists').upsert({"checklist_name": checklist_name, "documents_json": documents}, on_conflict="checklist_name").execute()
    #         if response.data:
    #             st.success(f"Checklist '{checklist_name}' saved to Supabase!")
    #         else:
    #             st.error(f"Failed to save checklist '{checklist_name}' to Supabase: {response.error}")
    #     except Exception as e:
    #         st.error(f"Supabase error saving checklist: {e}")
    # else:
    #     # Fallback to local JSON if Supabase is not configured
    with open(filepath, "w") as f:
        json.dump(checklist_data, f, indent=4)
    st.success(f"Checklist '{checklist_name}' saved locally!")


def process_uploaded_pdf(uploaded_file, selected_document_slot, transaction_data):
    """
    Processes an uploaded PDF: saves it (locally or to Supabase), renames it,
    and returns the path/URL for tracking.
    """
    if uploaded_file is None or selected_document_slot is None:
        return None

    original_filename = uploaded_file.name
    file_extension = Path(original_filename).suffix

    # Determine status tag: prioritize from original filename, then default from checklist
    inferred_status_from_name = get_document_status_from_filename(original_filename)
    final_status_tag = inferred_status_from_name if inferred_status_from_name else selected_document_slot.get("default_status_tag", "UNKNOWN")

    # Construct the new filename based on your conventions
    transaction_address = transaction_data.get('address', 'UNKNOWN_ADDRESS').replace(" ", "_")
    
    # Example format: "CODE - Display Name - ADDRESS_STATUS.PDF"
    new_filename_parts = [
        selected_document_slot["code"],
        selected_document_slot["display_name"],
        transaction_address,
        final_status_tag
    ]
    # Filter out empty parts and join
    new_filename = " - ".join(filter(None, new_filename_parts)) + file_extension
    new_filename = re.sub(r'[\\/:*?"<>|]', '', new_filename) # Sanitize filename

    # --- File Storage Logic (Local or Supabase) ---
    stored_path_or_url = None
    file_content = uploaded_file.getvalue() # Get binary content once

    # If Supabase is configured and 'supabase' client is available
    # if supabase:
    #     try:
    #         bucket_name = "transaction-pdfs" # Your Supabase Storage bucket name
    #         # Create a unique path in the bucket to avoid conflicts
    #         # e.g., "TransactionFolder/document-uuid.pdf" or "TransactionFolder/renamed_filename.pdf"
    #         # For simplicity, let's use the new_filename directly
    #         supabase_path = f"{transaction_address}/{new_filename}"
            
    #         response = supabase.storage.from_(bucket_name).upload(supabase_path, file_content)
            
    #         if response.data:
    #             # Get the public URL for viewing
    #             public_url = supabase.storage.from_(bucket_name).get_public_url(supabase_path)
    #             st.success(f"Uploaded '{original_filename}' to Supabase Storage as '{supabase_path}'")
    #             stored_path_or_url = public_url # Store URL for viewing later
    #         else:
    #             st.error(f"Failed to upload to Supabase: {response.error}")
    #     except Exception as e:
    #         st.error(f"Supabase upload error: {e}")
    # else:
        # Fallback to local storage if Supabase is not configured
    target_path = os.path.join(PROCESSED_DOCS_DIR, new_filename)
    try:
        with open(target_path, "wb") as f:
            f.write(file_content)
        st.success(f"Uploaded '{original_filename}' and renamed to '{new_filename}' (local storage)")
        stored_path_or_url = f"file://{os.path.abspath(target_path)}" # Store local path for tracking
    except IOError as e:
        st.error(f"Error saving file locally: {e}")

    return stored_path_or_url


def tab2_document_checklist():
    st.header("Document Checklist & Upload")

    # Initialize session_state if not present
    if 'selected_document_url' not in st.session_state:
        st.session_state['selected_document_url'] = None

    all_checklists = load_checklists()
    checklist_names = list(all_checklists.keys())
    selected_checklist_name = st.selectbox("Select Checklist", [""] + checklist_names)

    # Display / Edit Selected Checklist
    current_documents = []
    if selected_checklist_name:
        current_documents = all_checklists[selected_checklist_name]["documents"]
        st.subheader(f"Documents for '{selected_checklist_name}'")

        # Display current documents and allow marking Required/If Applicable
        doc_data = []
        for i, doc in enumerate(current_documents):
            # Create a button to view the document
            view_button_key = f"view_{selected_checklist_name}_{doc.get('code', '')}_{i}"
            view_button_label = "View" if doc.get("uploaded_file_path_or_url") else "No File"
            
            # Use columns for better layout of view button
            col_name, col_status, col_uploaded, col_view = st.columns([0.4, 0.2, 0.2, 0.2])
            with col_name:
                st.write(f"**{doc.get('code', '')} - {doc['display_name']}**")
            with col_status:
                st.write(f"({doc['required_status']})")
            with col_uploaded:
                st.write(f"{Path(doc.get('uploaded_file_path_or_url', 'N/A')).name}") # Show just the filename
            with col_view:
                if doc.get("uploaded_file_path_or_url"):
                    if st.button(view_button_label, key=view_button_key):
                        st.session_state['selected_document_url'] = doc["uploaded_file_path_or_url"]
                        st.session_state['document_viewer_tab_active'] = True # Activate the viewer tab
                else:
                    st.write(view_button_label) # Just show "No File" text

        st.subheader("Upload Documents to Slots")
        transaction_data = st.session_state.get('transaction_data', {})

        if not transaction_data or not transaction_data.get('address'):
            st.warning("Please enter transaction details in the 'Address Details' tab first to enable uploads.")
        else:
            for i, doc in enumerate(current_documents):
                st.write(f"**{doc.get('code', '')} - {doc['display_name']}** (Default Status: {doc.get('default_status_tag', 'N/A')})")
                uploaded_file_slot = st.file_uploader(f"Upload PDF for '{doc['display_name']}'",
                                                 type=["pdf"], key=f"uploader_{selected_checklist_name}_{i}")
                if uploaded_file_slot:
                    stored_location = process_uploaded_pdf(uploaded_file_slot, doc, transaction_data)
                    if stored_location:
                        # Find the exact document in the session state list to update its 'uploaded_file_path_or_url'
                        if 'current_checklist_docs' in st.session_state and st.session_state['current_checklist_name'] == selected_checklist_name:
                            for idx, stored_doc in enumerate(st.session_state['current_checklist_docs']):
                                if stored_doc.get("code") == doc.get("code") and stored_doc.get("display_name") == doc.get("display_name"):
                                    st.session_state['current_checklist_docs'][idx]["uploaded_file_path_or_url"] = stored_location
                                    break
                            save_checklist(selected_checklist_name, st.session_state['current_checklist_docs'])
                            st.experimental_rerun() # Rerun to refresh the displayed dataframe

    # --- Create New Checklist Section ---
    st.subheader("Create New Checklist")

    st.markdown("---")
    st.markdown("**Option 1: Upload Checklist from CSV**")
    csv_file = st.file_uploader("Upload CSV file for new checklist", type=["csv"], key="csv_uploader")

    if csv_file is not None:
        try:
            df = pd.read_csv(csv_file)
            expected_columns = ["Code", "Display Name", "Required Status", "Default Status Tag", "Original Name Regex"]
            if not all(col in df.columns for col in expected_columns):
                st.error(f"CSV must contain the following columns: {', '.join(expected_columns)}")
            else:
                new_checklist_name_csv = st.text_input("Name for this CSV-based Checklist", key="csv_checklist_name")
                if st.button("Create Checklist from CSV"):
                    csv_docs = []
                    for index, row in df.iterrows():
                        csv_docs.append({
                            "code": str(row["Code"]),
                            "display_name": str(row["Display Name"]),
                            "required_status": str(row["Required Status"]),
                            "default_status_tag": str(row["Default Status Tag"]), # New field
                            "original_name_regex": str(row["Original Name Regex"]) if pd.notna(row["Original Name Regex"]) else "",
                            "uploaded_file_path_or_url": None # Initialize
                        })
                    if new_checklist_name_csv:
                        save_checklist(new_checklist_name_csv, csv_docs)
                        st.session_state['current_checklist_docs'] = csv_docs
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
            col1, col2, col3, col4, col5 = st.columns(5) # Added one more column for default status tag
            with col1:
                doc_code = st.text_input(f"Code {i+1}", key=f"new_doc_code_manual_{i}")
            with col2:
                doc_display_name = st.text_input(f"Display Name {i+1}", key=f"new_doc_name_manual_{i}")
            with col3:
                doc_status_req = st.selectbox(f"Required Status {i+1}", ["Required", "If Applicable"], key=f"new_doc_status_req_manual_{i}")
            with col4: # New column for default status tag
                doc_status_tag = st.selectbox(f"Default Status Tag {i+1}", ["", "DX", "NG", "NX", "BX", "SX", "FX"], key=f"new_doc_status_tag_manual_{i}")
            with col5:
                doc_regex = st.text_input(f"Original Name Regex (Optional) {i+1}", key=f"new_doc_regex_manual_{i}")

            new_docs_manual.append({
                "code": doc_code,
                "display_name": doc_display_name,
                "required_status": doc_status_req,
                "default_status_tag": doc_status_tag, # Save the new field
                "original_name_regex": doc_regex,
                "uploaded_file_path_or_url": None # Initialize
            })

        create_submitted_manual = st.form_submit_button("Create Manual Checklist")
        if create_submitted_manual and new_checklist_name_manual:
            save_checklist(new_checklist_name_manual, new_docs_manual)
            st.session_state['current_checklist_docs'] = new_docs_manual
            st.session_state['current_checklist_name'] = new_checklist_name_manual
            st.experimental_rerun()

    # Store current checklist documents in session_state for updates after upload
    if selected_checklist_name:
        if 'current_checklist_docs' not in st.session_state or st.session_state['current_checklist_name'] != selected_checklist_name:
            st.session_state['current_checklist_docs'] = all_checklists[selected_checklist_name]["documents"]
            st.session_state['current_checklist_name'] = selected_checklist_name
    elif 'current_checklist_name' in st.session_state and not selected_checklist_name:
        del st.session_state['current_checklist_docs']
        del st.session_state['current_checklist_name']

    # Download Section - Adjusted for Supabase potential
    st.subheader("Download Documents")
    
    # If using Supabase, you'd list files from your bucket
    # if supabase:
    #     try:
    #         bucket_name = "transaction-pdfs"
    #         response = supabase.storage.from_(bucket_name).list()
    #         downloadable_files = [item['name'] for item in response if item['name'].endswith(".pdf")]
    #     except Exception as e:
    #         st.error(f"Error listing files from Supabase Storage: {e}")
    #         downloadable_files = [] # Fallback to empty list
    # else:
    downloadable_files = [f for f in os.listdir(PROCESSED_DOCS_DIR) if f.endswith(".pdf")]
    
    if downloadable_files:
        selected_for_download = st.multiselect("Select PDFs to Download", downloadable_files)
        if selected_for_download:
            # Create a temporary zip file for multiple downloads
            if len(selected_for_download) > 1:
                zip_filename = "selected_documents.zip"
                zip_filepath = Path(zip_filename)
                with zip_filepath.open("wb") as f_zip:
                    import zipfile
                    with zipfile.ZipFile(f_zip, "w") as zipf:
                        for filename in selected_for_download:
                            # If using Supabase, fetch content from Supabase
                            # if supabase:
                            #     try:
                            #         file_content = supabase.storage.from_(bucket_name).download(f"{transaction_data.get('address', 'UNKNOWN_ADDRESS').replace(' ', '_')}/{filename}")
                            #         zipf.writestr(filename, file_content)
                            #     except Exception as e:
                            #         st.warning(f"Could not download {filename} from Supabase: {e}")
                            # else:
                            # Local file download
                            file_to_add = Path(PROCESSED_DOCS_DIR) / filename
                            if file_to_add.exists():
                                zipf.write(file_to_add, filename)
                            else:
                                st.warning(f"Local file not found: {filename}")
                if zip_filepath.exists(): # Only offer download if zip was actually created
                    with open(zip_filepath, "rb") as f_zip:
                        st.download_button(
                            label="Download Selected PDFs (ZIP)",
                            data=f_zip.read(),
                            file_name=zip_filename,
                            mime="application/zip"
                        )
                    zip_filepath.unlink() # Clean up temp zip
                else:
                    st.warning("No files were successfully added to the ZIP archive.")
            else:
                # Single file download
                file_to_download = selected_for_download[0]
                # if supabase:
                #     try:
                #         file_content = supabase.storage.from_(bucket_name).download(f"{transaction_data.get('address', 'UNKNOWN_ADDRESS').replace(' ', '_')}/{file_to_download}")
                #         st.download_button(
                #             label=f"Download {file_to_download}",
                #             data=file_content,
                #             file_name=file_to_download,
                #             mime="application/pdf"
                #         )
                #     except Exception as e:
                #         st.error(f"Error downloading {file_to_download} from Supabase: {e}")
                # else:
                single_filepath = Path(PROCESSED_DOCS_DIR) / file_to_download
                if single_filepath.exists():
                    with single_filepath.open("rb") as f_single:
                        st.download_button(
                            label=f"Download {file_to_download}",
                            data=f_single.read(),
                            file_name=file_to_download,
                            mime="application/pdf"
                        )
                else:
                    st.error(f"Local file not found: {file_to_download}")
    else:
        st.info("No documents available for download yet.")

def document_viewer_tab():
    st.header("Document Viewer")
    if st.session_state.get('selected_document_url'):
        doc_url = st.session_state['selected_document_url']
        st.subheader(f"Viewing: {Path(doc_url).name}") # Display just the filename
        
        # Determine if it's a local file or a URL
        if doc_url.startswith("file://"):
            local_path = doc_url[len("file://"):]
            if Path(local_path).exists():
                # To display local files, Streamlit would ideally need them served
                # Directly embedding local file:// URLs often doesn't work in browsers
                # A common workaround for local dev is to read bytes and display via data URI or a temporary server
                # For simplicity, providing a direct link or telling user to open
                # Better solution: use a small Flask server for /pdf_serve endpoint in background
                st.info(f"For local files, you might need to open them directly: `{local_path}`")
                # Alternatively, you can try to encode as base64 for embedding (might hit size limits)
                try:
                    with open(local_path, "rb") as f:
                        base64_pdf = base64.b64encode(f.read()).decode('utf-8')
                        pdf_display = f'<iframe src="data:application/pdf;base64,{base64_pdf}" width="700" height="1000" type="application/pdf"></iframe>'
                        st.markdown(pdf_display, unsafe_allow_html=True)
                except Exception as e:
                    st.error(f"Could not embed local PDF: {e}")
            else:
                st.error("Local file not found.")
        else: # Assume it's a web URL (e.g., Supabase public URL)
            pdf_display = f'<iframe src="{doc_url}" width="700" height="1000" type="application/pdf"></iframe>'
            st.markdown(pdf_display, unsafe_allow_html=True)
            st.link_button("Open PDF in New Tab", doc_url)
    else:
        st.info("Select a document from the 'Document Checklist & Upload' tab to view it here.")

def main():
    st.sidebar.title("Navigation")
    
    # Initialize session_state if not present
    if 'transaction_data' not in st.session_state:
        st.session_state['transaction_data'] = {}
    if 'current_checklist_docs' not in st.session_state:
        st.session_state['current_checklist_docs'] = []
    if 'current_checklist_name' not in st.session_state:
        st.session_state['current_checklist_name'] = ""
    # For document viewer
    if 'selected_document_url' not in st.session_state:
        st.session_state['selected_document_url'] = None
    if 'document_viewer_tab_active' not in st.session_state:
        st.session_state['document_viewer_tab_active'] = False

    # Dynamic tab selection for viewer
    tab_list = ["Address Details", "Document Checklist", "Correspondence", "Document Viewer"]
    initial_tab_index = 0
    if st.session_state.get('document_viewer_tab_active'):
        initial_tab_index = tab_list.index("Document Viewer")
        st.session_state['document_viewer_tab_active'] = False # Reset after activation

    tab1, tab2, tab3, tab4 = st.tabs(tab_list, initial_tab_index=initial_tab_index)

    with tab1:
        tab1_address_details()
    with tab2:
        tab2_document_checklist()
    with tab3:
        st.write("Content for Correspondence will go here.")
    with tab4:
        document_viewer_tab()

if __name__ == "__main__":
    main()

```

**Key Additions and Changes:**

1. **Document Status Tag (`default_status_tag`) (1 & 2):**
    
    - **Data Structure:** A new key `"default_status_tag"` is added to each document dictionary in your checklist JSON.
        
    - **Manual Checklist Form:** In "Option 2: Manually Add New Checklist", a new `st.selectbox` is added for `Default Status Tag` with choices like "DX", "NG", "NX", "BX", "SX", "FX", and an empty string.
        
    - **CSV Upload:** The `expected_columns` list for CSV parsing now includes `"Default Status Tag"`. Ensure your CSV has this column.
        
    - **`process_uploaded_pdf` Update:**
        
        - It now prioritizes the status tag: `inferred_status_from_name` (derived from the uploaded file's original name, if present) takes precedence.
            
        - If no status can be inferred from the original filename, it falls back to the `selected_document_slot.get("default_status_tag")` from the checklist definition.
            
        - This `final_status_tag` is then included in the `new_filename_parts` to append it to the processed PDF's name.
            
2. **Document Viewer Tab (3):**
    
    - **New Tab:** A fourth tab, "Document Viewer", is added in the `main()` function's `st.tabs` definition.
        
    - **`document_viewer_tab()` function:**
        
        - This function is responsible for displaying the selected PDF.
            
        - It retrieves the `selected_document_url` from `st.session_state`.
            
        - It uses `st.markdown` with an `<iframe>` to embed the PDF.
            
        - **Local File Viewing (Workaround):** Directly embedding `file://` URLs in iframes usually doesn't work in browsers due to security restrictions. The provided code includes a `base64` encoding workaround for small local PDFs, but for larger files or a robust solution for local viewing, you'd typically need to set up a simple local web server to serve these files (e.g., using Flask or Python's `http.server` in a separate thread/process) and point the `<iframe>` to `http://localhost:port/path/to/file.pdf`. The current code suggests this and provides the `base64` method as a direct Streamlit way, but be aware of its limitations.
            
        - **Web URL Viewing (Supabase/Cloud):** If `doc_url` is a standard HTTP/HTTPS URL (which it would be if stored in Supabase Storage and made public or signed), the `<iframe>` works directly.
            
    - **"View" Button in Checklist Tab:**
        
        - For each document in the displayed checklist, a "View" button is added using `st.columns` for layout.
            
        - When this button is clicked, it sets `st.session_state['selected_document_url']` to the `uploaded_file_path_or_url` of that document and sets `st.session_state['document_viewer_tab_active'] = True`.
            
        - The `main` function uses `initial_tab_index` to automatically switch to the "Document Viewer" tab when a document is selected for viewing.
            
3. **Download Logic with Supabase (4):**
    
    - The download section in `tab2_document_checklist` has comments illustrating where `supabase` client calls would replace local file system operations.
        
    - **Listing Files:** Instead of `os.listdir(PROCESSED_DOCS_DIR)`, you'd use `supabase.storage.from_(bucket_name).list()` to get files from your Supabase bucket.
        
    - **Downloading File Content:** When `st.download_button` is triggered, you'd use `supabase.storage.from_(bucket_name).download(file_path_in_bucket)` to get the file's binary content, which `st.download_button` accepts directly.
        
    - **Zipping Multiple Files:** For multiple downloads, you'd iterate through selected files, download each one from Supabase into memory, and then add it to the `zipfile.ZipFile` in memory before offering the zip for download.
        

**To enable Supabase for file storage and potentially checklist storage (uncommenting the relevant sections):**

1. **Environment Variables:** Create a `.env` file in your project root (same directory as `app.py`) and add your Supabase credentials:
    
    ```
    SUPABASE_URL="https://your-project-id.supabase.co"
    SUPABASE_KEY="your-anon-public-key"
    ```
    
2. **Load Environment Variables:** Add `import os` and `from dotenv import load_dotenv; load_dotenv()` at the very top of your `app.py` to load these variables.
    
3. **Uncomment Supabase Code:** Uncomment the Supabase client initialization at the top and the relevant `if supabase:` blocks in `save_checklist`, `process_uploaded_pdf`, and the download section.
    

This comprehensive update for Tab 2 gives you much more control over document classification and provides a built-in viewing experience, highly leveraging the benefits of cloud storage with Supabase.