Here's a comprehensive overview of the workflow in this script:

## **Main Application Workflow**

### **🏠 Tab 1: Address Details**
**Purpose**: Capture and manage transaction information
- **Input**: Property address, city, state, ZIP, transaction type, client name, loan amount, property type, closing date, lender, notes
- **Storage**: Saves to `st.session_state['transaction_data']`
- **Output**: Displays current transaction details in a formatted view

### **📋 Tab 2: Document Checklist & Upload**
**Purpose**: Manage document requirements and upload PDFs

#### **Document Management:**
- **Load existing checklists** from JSON files in `checklists/` directory
- **Create new checklists** via CSV upload or manual entry
- **Display documents** with status (Required/If Applicable) and upload status

#### **File Upload Process:**
1. **Select checklist** from dropdown
2. **Upload PDFs** for each document slot
3. **Automatic renaming** using format: `CODE - Display Name - ADDRESS_STATUS.PDF`
4. **Storage options**: 
   - Supabase Storage (if configured)
   - Local storage (fallback)
5. **Status detection**: Infers status (DX, NG, NX, BX, SX, FX) from filename

#### **Download functionality:**
- **Single file download** or **ZIP archive** for multiple files
- **Works with both** local and Supabase storage

### **📧 Tab 3: Correspondence & Email Templates**
**Purpose**: Generate professional correspondence using templates

#### **Template Management:**
- **Create/edit templates** with Jinja2 syntax
- **Support for**: Rich text (HTML) and Markdown formats
- **Storage**: Supabase database or local JSON files

#### **Email Generation Process:**
1. **Select template** from dropdown
2. **Choose document type**: Missing, Partially Signed, or Fully Executed
3. **Select PDF types** to include (DX, NG, NX, BX, SX, FX)
4. **Auto-generate content** using placeholders:
   - `{{address}}` - Property address
   - `{{current_date}}` - Today's date
   - `{{missing_docs_list}}` - Bulleted list of missing documents
   - `{{partially_signed_docs_list}}` - Partially signed documents
   - `{{fully_executed_docs_list}}` - Fully executed documents
   - `{{included_pdfs_list}}` - Selected PDF types

### **👁️ Tab 4: Document Viewer**
**Purpose**: View uploaded PDFs directly in the application
- **Embedded PDF viewer** for both local files and Supabase URLs
- **Base64 encoding** for local file display
- **Direct link** to open PDFs in new tab

## **Data Flow Architecture**

### **Storage Strategy:**
```
Transaction Data → Session State
Document Files → Supabase Storage (primary) / Local Storage (fallback)
Email Templates → Supabase Database / Local JSON files
Checklists → Local JSON files
```

### **File Processing Pipeline:**
```
Upload PDF → Rename with conventions → Store (Supabase/Local) → Update checklist → Enable viewing
```

### **Email Generation Pipeline:**
```
Select Template → Choose document types → Query storage → Format lists → Render with Jinja2 → Display generated content
```

## **Key Features**

### **🔧 Configuration Management:**
- Environment variables for Supabase credentials
- Automatic directory creation
- Graceful fallbacks when Supabase unavailable

### **📊 Session State Management:**
- Transaction data persistence
- Document viewer state
- Template management
- Checklist document tracking

### **�� Error Handling:**
- Supabase connection failures
- File upload errors
- Template rendering errors
- JSON parsing errors

### **🎯 User Experience:**
- **4-tab interface** for logical workflow separation
- **Dynamic tab switching** when viewing documents
- **Real-time updates** after file uploads
- **Copy-to-clipboard** functionality for generated emails

This creates a complete transaction management system that handles document processing, correspondence generation, and file management in a unified interface.