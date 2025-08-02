Certainly, let's consolidate and review the Supabase setup steps.

Here is a comprehensive guide to setting up Supabase for your Streamlit application:

### **Step 1: Create a Supabase Project**

1. **Go to Supabase Website:** Open your web browser and navigate to `https://supabase.com/`.
    
2. **Sign Up/Log In:** Sign up for a new account or log in if you already have one.
    
3. **New Project:** From your dashboard, click on "New project".
    
4. **Project Details:**
    
    - **Organization:** Select or create your organization.
        
    - **Name:** Give your project a clear, meaningful name (e.g., "RealEstateDocsApp").
        
    - **Database Password:** Create and **securely save** a strong password for your PostgreSQL database.
        
    - **Region:** Choose a region geographically close to you or your primary users.
        
    - **Pricing Plan:** Select the "Free" plan to start.
        
5. **Create New Project:** Click "Create new project" and allow Supabase to provision your database.
    

### **Step 2: Get Your Supabase API Keys**

These keys are essential for your Streamlit app to communicate with your Supabase backend.

1. **Navigate to Project Settings:** In your Supabase project dashboard, click on "Project Settings" (the gear icon in the left sidebar).
    
2. **API Section:** Go to the "API" section.
    
3. **Note Down Keys:** Copy the following values:
    
    - **`Project URL`**: This is your Supabase API endpoint, e.g., `https://your-project-id.supabase.co`.
        
    - **`anon (Public)` Key**: This is your public API key, starting with `eyJ...`.
        
    - **Important:** You **only** need the `Project URL` and the `anon (Public)` key for your Streamlit application. You will **not** use the `service_role` key or a direct database connection string in your client-side application for security reasons.
        

### **Step 3: Set Up Your Database Table (`email_templates`)**

This table will store your email template definitions.

1. **Go to Table Editor:** In your Supabase project dashboard, click on "Table Editor" (the spreadsheet icon in the left sidebar).
    
2. **New Table:** Click on "+ New table".
    
3. **Table Details:**
    
    - **Name:** Enter `email_templates`.
        
    - **Enable Row Level Security (RLS):** For initial development simplicity, you can leave this **off**. For production, you **must** enable RLS and define policies to secure your data.
        
    - **Schema for Data API:** Choose **"Use public schema for Data API"**. This is the default and simplest approach for your current needs.
        
4. **Define Columns:** Add the following columns:
    
    - `id`: Type: `uuid`, Primary Key: **On**, Default Value: `gen_random_uuid()`.
        
    - `template_name`: Type: `text`, Is Nullable: **Off**, Is Unique: **On**.
        
    - `subject_template`: Type: `text`, Is Nullable: **Off**.
        
    - `body_template`: Type: `text`, Is Nullable: **Off**.
        
    - `format_type`: Type: `text`, Is Nullable: **Off** (will store 'rich_text' or 'markdown').
        
    - `created_at`: Type: `timestamp with time zone`, Default Value: `now()`.
        
5. **Save:** Click "Save" to create the table.
    

### **Step 4: Set Up Supabase Storage for PDFs (`transaction-pdfs`)**

This bucket will store your uploaded PDF documents.

1. **Go to Storage:** In your Supabase project dashboard, click on "Storage" (the bucket icon in the left sidebar).
    
2. **New Bucket:** Click on "New bucket".
    
3. **Bucket Details:**
    
    - **Name:** Enter `transaction-pdfs`.
        
    - **Public bucket:** For development viewing in the `<iframe>`, you can toggle this **ON**. **For sensitive data in production, keep it OFF and use signed URLs or RLS policies for controlled access.**
        
4. **Create Bucket:** Click "Create bucket".
    

### **Step 5: Configure Environment Variables in Your Local Project**

This step securely integrates your Supabase keys into your Streamlit application.

1. **Install `python-dotenv`:** In your Lovable Dev terminal, run:
    
    Bash
    
    ```
    pip install python-dotenv
    ```
    
2. **Create `.env` file:** In the **root directory of your project** (where `app.py` is), create a new file named `.env`.
    
3. **Add Your Keys:** Open `.env` and add the keys you noted in Step 2:
    
    ```
    SUPABASE_URL="https://your-project-id.supabase.co"
    SUPABASE_KEY="eyJ...YOUR_ANON_PUBLIC_KEY...abc"
    ```
    
    _(Ensure no spaces around the `=` sign and replace placeholders with your actual keys.)_
    
4. **Update `app.py`:** Ensure the following code is at the **very top** of your `app.py` to load these variables and initialize the Supabase client:
    
    Python
    
    ```
    # app.py
    import streamlit as st
    import os
    # ... other imports ...
    
    from dotenv import load_dotenv
    load_dotenv() # This line loads the variables from .env
    
    # --- Supabase Configuration ---
    SUPABASE_URL = os.environ.get("SUPABASE_URL")
    SUPABASE_KEY = os.environ.get("SUPABASE_KEY")
    
    supabase = None # Initialize as None
    if SUPABASE_URL and SUPABASE_KEY:
        try:
            from supabase import create_client, Client
            supabase: Client = create_client(SUPABASE_URL, SUPABASE_KEY)
            st.sidebar.success("Connected to Supabase!")
        except ImportError:
            st.sidebar.error("Supabase client not installed. Please `pip install supabase`.")
        except Exception as e:
            st.sidebar.error(f"Supabase connection error: {e}")
    else:
        st.sidebar.warning("Supabase URL or Key not found in environment variables. Supabase functionality will be disabled.")
    ```
    

With these steps completed, your Streamlit application will be ready to interact with your Supabase database for templates and Storage for PDFs.