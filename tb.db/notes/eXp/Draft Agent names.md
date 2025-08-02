

**As a** CCA (Contact Compliance Analyst),  
**I want** to be able to validate the agent and brokerage names against what is listed in Skyslope,  
**so that** I can ensure the information in the documents matches Skyslope.

---

### **Acceptance Criteria:**

1. **Retrieve Agent Data from Skyslope:**
    
    - Skyslope lists agents under two categories: "Agent" (the eXp agent that created the file) and "Other Side Agent".
        
		- if ListingGuid exists without SaleGuid = eXp represents Seller/Landlord and is the Listing agent.
			- otherSideAgentContact = Buyer/Tenant's agent
		
		- if ListingGuid exists with SaleGuid = eXp represents Seller/Landlord or Both
			- otherSideAgentContact = Seller/Landlord's agent if above is not Both
			- otherSideAgentContact = eXp agent if Both
		
		- if SaleGuid exists without ListingGuid = eXp represents the Buyer/Tenant or this is a Referral file
			- otherSideAgentContact = Seller/Landlord's agent
        
2. **Validate Agent and Brokerage Names:**
    
    - The AI model should be able to compare the agent and brokerage names in the document against the corresponding fields in Skyslope.
        
    - The AI model should automatically validate whether the names and their respective representation (e.g., Seller's Agent (Listing Agent), Buyer's Agent) match what is in Skyslope.
        
    - If there is a mismatch between the agent/brokerage names in the document and Skyslope, the AI model should fail this test.
        
### **Benefits:**

- Ensures the accuracy of agent and brokerage details in documents by cross-referencing with Skyslope.
    
- Saves time for CCAs by automating the validation process against Skyslope records.
    
- This logic will also aid with documents like the **eXp Affiliated Arrangement** where “Consumer” or, our “Client”, will be defined by **Representation Type** as well.
    

---
Excellent! The automatic tab switching and robust URL handling for the viewer and downloads are key details that enhance the user experience and application's functionality. This completes the core of your document management.

Now, let's move on to the final major section: **Phase 9: Tab 3 - Correspondence.** This tab will bring together your transaction data, document statuses, and templating capabilities to help you generate custom correspondence.

---

### **Phase 9: Tab 3 - Correspondence**

**Prompt 9.1: Implement Correspondence Tab - Template Management & Content Generation**

- **Lovable Dev Task:**
    
    - Open `src/components/Tab3Correspondence.tsx`.
        
    - Implement the **Template Management** section:
        
        - Add a `shadcn/ui` `RadioGroup` (or similar) for "Choose Action": "Create New Template" / "Edit Existing Template".
            
        - If "Edit Existing Template" is selected, provide a `shadcn/ui` `Select` component to choose from template names fetched from Supabase's `email_templates` table.
            
        - Create a form (using `shadcn/ui` `Form`, `Input`, `Textarea` components) for template details:
            
            - `Template Name` (text input, pre-filled if editing).
                
            - `Subject Template` (textarea, pre-filled if editing).
                
            - `Body Template` (textarea, pre-filled if editing).
                
            - `Output Format` (radio group: "Rich Text (HTML)" / "Markdown").
                
        - Include a `shadcn/ui` `Button` for "Save Template".
            
        - Implement **Supabase database functions** (e.g., in `src/lib/supabaseQueries.ts` or directly within the component if simple):
            
            - `fetchEmailTemplates()`: Retrieves all templates from the `email_templates` table.
                
            - `saveEmailTemplate(templateData)`: Inserts or updates a template in Supabase (using `upsert` on `template_name`).
                
        - Populate the "Select Template to Edit" dropdown and form fields dynamically based on fetched templates.
            
    - Implement the **Content Generation** section:
        
        - Add a `shadcn/ui` `Select` component "Select Template to Generate" which is populated from your fetched Supabase templates.
            
        - Add a `shadcn/ui` `RadioGroup` (or similar) "Generate for:": "Missing Documents", "Partially Signed Documents", "Fully Executed Documents".
            
        - **NEW: Add a `shadcn/ui` `MultiSelect` component** (or a custom checkbox group if `MultiSelect` isn't directly suited for this) labeled "Include PDFs marked:". This should offer options: "DX", "NG", "NX", "BX", "SX", "FX".
            
        - Add a `shadcn/ui` `Button` labeled "Generate Email Content".
            
        - Implement the logic to dynamically gather document lists based on the "Generate for:" selection. These lists should come from inspecting the filenames of PDFs stored in **Supabase Storage** for the current transaction's folder (e.g., `transaction-pdfs/4141_Via_Marisol_309/`).
            
            - Create a helper function `getDocumentsByStatus(transactionAddressFolder: string, statusType: 'missing' | 'partially_signed' | 'fully_executed')` that lists files from Supabase Storage and filters based on filename patterns (e.g., `_NX`, `_SX`, `_FX`).
                
            - **NEW:** Create a helper function `getPdfsBySelectedStatusTags(transactionAddressFolder: string, selectedTags: string[])` that also lists files from Supabase Storage and filters based on the `DX, NG, NX, BX, SX, FX` tags selected in the multi-select.
                
        - Implement a **client-side templating function** (since Jinja2 is Python). This can be a simple string replacement function or use a lightweight JavaScript templating library if Lovable suggests one. This function will take the template string and a context object (e.g., `{ address: "...", current_date: "...", missing_docs_list: "..." }`) and produce the final subject and body.
            
            - The context object should include: `{{address}}`, `{{address_full}}`, `{{current_date}}`, `{{missing_docs_list}}`, `{{partially_signed_docs_list}}`, `{{fully_executed_docs_list}}`, and **`{{included_pdfs_list}}`** (populated by the new `getPdfsBySelectedStatusTags` helper).
                
            - Ensure `format_doc_list_for_email` (or equivalent) formats lists as HTML `<ul><li>` for "Rich Text" or Markdown `*` for "Markdown".
                
        - Display the `Generated Subject` and `Generated Body` in `shadcn/ui` `Textarea` components. For the body, if "Rich Text" is selected, render it using `dangerouslySetInnerHTML` for basic HTML rendering; otherwise, display as plain text or use a Markdown renderer if available.
            
        - Add clear `div`s or `span`s that instruct the user to **manually copy** the content from the textareas (e.g., "Select and Copy (Ctrl+C/Cmd+C)").
            
        - Implement appropriate loading states and error/success notifications using `toast` from `shadcn/ui`.
            
    - Commit these changes to your Git branch (e.g., `feature/tab3-correspondence`) and push to GitHub.
        
- **Cursor AI Task (Implicit):**
    
    - Review the Supabase queries (`fetchEmailTemplates`, `saveEmailTemplate`) for correctness.
        
    - Ensure the client-side templating logic is robust and handles all placeholders.
        
    - Verify the `getDocumentsByStatus` and `getPdfsBySelectedStatusTags` functions correctly interact with Supabase Storage and accurately filter files based on naming conventions.
        
    - Check for proper state management and efficient re-rendering in the React component.
        

---

Rationale for Prompt 9.1:

This prompt is the culmination of the correspondence features. It brings together template management, dynamic content generation based on transaction and document data, and the crucial ability to specify which PDF types should be mentioned. By using shadcn/ui for the UI and focusing on client-side templating, we maintain consistency with your React frontend. The Edge Functions (or direct Supabase Storage client calls) will handle the document filtering, similar to how we've done it for the download feature.




1) Open `src/components/Tab3Correspondence.tsx`.
        
2) Implement the **Template Management** section:
		a) Add a `shadcn/ui` `RadioGroup` (or similar) for "Choose Action": "Create New Template" / "Edit Existing Template".
		b) If "Edit Existing Template" is selected, provide a `shadcn/ui` `Select` component to choose from template names fetched from Supabase's `email_templates` table.
		c) Create a form (using `shadcn/ui` `Form`, `Input`, `Textarea` components) for template details:
			1) `Template Name` (text input, pre-filled if editing).
			2) `Subject Template` (textarea, pre-filled if editing).
			 3) `Body Template` (textarea, pre-filled if editing).
			4) `Output Format` (radio group: "Rich Text (HTML)" / "Markdown").
		d) Include a shadcn/ui Button for "Save Template".
		e) Implement **Supabase database functions** (e.g., in `src/lib/supabaseQueries.ts` or directly within the component if simple):
				1) `fetchEmailTemplates()`: Retrieves all templates from the `email_templates` table.
				2) `saveEmailTemplate(templateData)`: Inserts or updates a template in Supabase (using `upsert` on `template_name`).
	f) Populate the "Select Template to Edit" dropdown and form fields dynamically based on fetched templates.
            
3) Implement the **Content Generation** section:
		a) Add a `shadcn/ui` `Select` component "Select Template to Generate" which is populated from your fetched Supabase templates.
		b) Add a `shadcn/ui` `RadioGroup` (or similar) "Generate for:": "Missing Documents", "Partially Signed Documents", "Fully Executed Documents".
		c) **NEW: Add a `shadcn/ui` `MultiSelect` component** (or a custom checkbox group if `MultiSelect` isn't directly suited for this) labeled "Include PDFs marked:". This should offer options: "DX", "NG", "NX", "BX", "SX", "FX".
		d) Add a `shadcn/ui` `Button` labeled "Generate Email Content".
		e) Implement the logic to dynamically gather document lists based on the "Generate for:" selection. These lists should come from inspecting the filenames of PDFs stored in **Supabase Storage** for the current transaction's folder (e.g., `transaction-pdfs/4141_Via_Marisol_309/`).
			1) Create a helper function `getDocumentsByStatus(transactionAddressFolder: string, statusType: 'missing' | 'partially_signed' | 'fully_executed')` that lists files from Supabase Storage and filters based on filename patterns (e.g., `_NX`, `_SX`, `_FX`).
			2) **NEW:** Create a helper function `getPdfsBySelectedStatusTags(transactionAddressFolder: string, selectedTags: string[])` that also lists files from Supabase Storage and filters based on the `DX, NG, NX, BX, SX, FX` tags selected in the multi-select.
		f) Implement a **client-side templating function** (since Jinja2 is Python). This can be a simple string replacement function or use a lightweight JavaScript templating library if Lovable suggests one. This function will take the template string and a context object (e.g., `{ address: "...", current_date: "...", missing_docs_list: "..." }`) and produce the final subject and body.
				1) The context object should include: `{{address}}`, `{{address_full}}`, `{{current_date}}`, `{{missing_docs_list}}`, `{{partially_signed_docs_list}}`, `{{fully_executed_docs_list}}`, and **`{{included_pdfs_list}}`** (populated by the new `getPdfsBySelectedStatusTags` helper).
				2) Ensure `format_doc_list_for_email` (or equivalent) formats lists as HTML `<ul><li>` for "Rich Text" or Markdown `*` for "Markdown".
		g) Display the `Generated Subject` and `Generated Body` in `shadcn/ui` `Textarea` components. For the body, if "Rich Text" is selected, render it using `dangerouslySetInnerHTML` for basic HTML rendering; otherwise, display as plain text or use a Markdown renderer if available.
		h) Add clear `div`s or `span`s that instruct the user to **manually copy** the content from the textareas (e.g., "Select and Copy (Ctrl+C/Cmd+C)").
		i) Implement appropriate loading states and error/success notifications using `toast` from `shadcn/ui`.
            
4) Commit these changes to your Git branch (e.g., `feature/tab3-correspondence`) and push to GitHub.


Excellent! With the correspondence tab now implemented, including template management, dynamic content generation, and PDF type selection, you've completed the core functionality for all three main application tabs (Address Details, Document Checklist & Upload, Correspondence, and Document Viewer). That's a huge achievement!

Now, the focus shifts from adding new features to ensuring everything works together seamlessly, is robust, and provides a good user experience.

---

### **Phase 10: Final Review, Integration & Refinement**

**Prompt 10.1: Conduct End-to-End Integration Testing and Refinement**

- **Lovable Dev Task:**
    
    - Perform a comprehensive review and integration test of the entire application.
        
    - **Data Flow Validation:** Verify that data passed between tabs (e.g., transaction data from Tab 1 to Tab 2/3/4) and persisted to/fetched from Supabase (checklists, templates, uploaded PDFs) works correctly end-to-end.
        
    - **PDF Workflow Test:**
        
        - Upload a PDF in Tab 2. Confirm it's renamed correctly and appears in Supabase Storage.
            
        - Verify the "View" button in Tab 2 correctly displays the PDF in Tab 4.
            
        - Test single and multi-file PDF downloads from Tab 2, ensuring files are retrieved from Supabase Storage and zipped correctly.
            
    - **Correspondence Test:**
        
        - Create new email templates and edit existing ones in Tab 3, confirming Supabase persistence.
            
        - Generate correspondence for "Missing", "Partially Signed", and "Fully Executed" documents. Verify the dynamic lists are accurate.
            
        - Test the "Include PDFs marked:" multi-select, ensuring the `{{included_pdfs_list}}` placeholder populates correctly based on files in Supabase Storage.
            
        - Confirm the rich text/Markdown formatting output is as expected.
            
    - **Error Handling Review:** Go through the code and ensure all critical Supabase interactions, file operations (within Edge Functions), and data parsing have appropriate `try-catch` blocks and user-friendly error messages (e.g., using `toast` notifications).
        
    - **UI/UX Polish:** Review the layout and responsiveness across tabs. Make minor aesthetic adjustments using `shadcn/ui` or Tailwind CSS for better alignment, spacing, and visual appeal. Ensure all buttons, inputs, and selectors provide clear feedback.
        
    - **Code Organization & Cleanup:**
        
        - Remove any temporary debugging code (e.g., console logs, test queries).
            
        - Ensure consistent naming conventions and clear function/component responsibilities.
            
        - Suggest moving Supabase interaction logic into dedicated service files/hooks (e.g., `src/services/supabaseService.ts` or `src/hooks/useSupabaseData.ts`) if not already done, to keep components clean.
            
    - **Performance Check (High-Level):** Identify any potential bottlenecks, especially for large file uploads/downloads or complex data queries. Suggest areas for optimization if any.
        
    - **Security Reminder:** Add a comment in the code and a note in `README.md` to remind the user about enabling and properly configuring **Supabase Row Level Security (RLS)** in their Supabase project settings before any production deployment.
        
    - Commit all final changes to your main branch (or a dedicated `refinement` branch) and push to GitHub.
        
- **Cursor AI Task (Implicit):**
    
    - Perform static code analysis to identify potential bugs, unhandled errors, or inefficiencies.
        
    - Suggest refactoring opportunities for cleaner code or better performance.
        
    - Verify all `shadcn/ui` components are used correctly and consistently.
        

---

Rationale for Prompt 10.1:

This prompt acts as the "finishing touches" phase. It ensures that the individual pieces of functionality developed in previous steps integrate correctly into a cohesive and robust application. It also covers important aspects like error handling, user experience, and readiness for future deployment. This is the stage where the application transitions from functional to polished.




1) Perform a comprehensive review and integration test of the entire application.
        
 2) **Data Flow Validation:** Verify that data passed between tabs (e.g., transaction data from Tab 1 to Tab 2/3/4) and persisted to/fetched from Supabase (checklists, templates, uploaded PDFs) works correctly end-to-end.
        
3) **PDF Workflow Test:**
		a) Upload a PDF in Tab 2. Confirm it's renamed correctly and appears in Supabase Storage.
		b) Verify the "View" button in Tab 2 correctly displays the PDF in Tab 4.
		c) Test single and multi-file PDF downloads from Tab 2, ensuring files are retrieved from Supabase Storage and zipped correctly.
            
4) **Correspondence Test:**
		a) Create new email templates and edit existing ones in Tab 3, confirming Supabase persistence.
		b) Generate correspondence for "Missing", "Partially Signed", and "Fully Executed" documents. Verify the dynamic lists are accurate.
		c) Test the "Include PDFs marked:" multi-select, ensuring the `{{included_pdfs_list}}` placeholder populates correctly based on files in Supabase Storage.
		d) Confirm the rich text/Markdown formatting output is as expected.
            
5) **Error Handling Review:** Go through the code and ensure all critical Supabase interactions, file operations (within Edge Functions), and data parsing have appropriate `try-catch` blocks and user-friendly error messages (e.g., using `toast` notifications).
        
6) **UI/UX Polish:** Review the layout and responsiveness across tabs. Make minor aesthetic adjustments using `shadcn/ui` or Tailwind CSS for better alignment, spacing, and visual appeal. Ensure all buttons, inputs, and selectors provide clear feedback.
        
7) **Code Organization & Cleanup:**
		a) Remove any temporary debugging code (e.g., console logs, test queries).
		b) Ensure consistent naming conventions and clear function/component responsibilities.
		c) Suggest moving Supabase interaction logic into dedicated service files/hooks (e.g., `src/services/supabaseService.ts` or `src/hooks/useSupabaseData.ts`) if not already done, to keep components clean.
            
8) **Performance Check (High-Level):** Identify any potential bottlenecks, especially for large file uploads/downloads or complex data queries. Suggest areas for optimization if any.
        
9) **Security Reminder:** Add a comment in the code and a note in `README.md` to remind the user about enabling and properly configuring **Supabase Row Level Security (RLS)** in their Supabase project settings before any production deployment.
        
10) Commit all final changes to your main branch and push to GitHub.

