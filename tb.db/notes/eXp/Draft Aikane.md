Proposed Enhancement

- ​1. **Additional Layer of Tabs:**
    
    - **Horizontal Tab Layer:** Introduce a new horizontal layer of tabs within the Doc AI interface to display tasks.
        
    - **Task Display:** This layer will show all pending, overdue, and upcoming tasks in sequence, allowing users to see everything at a glance.
        
- ​2. **Clickable Tabs:**
    
    - **Interactive Navigation:** Each task will appear as a clickable tab above the document viewer.
        
    - **Task Details:** Clicking on a tab will open the corresponding document or task details directly within the Doc AI window.
        
- ​3. **Auto-Advance Feature:**
    
    - **Streamlined Workflow:** Once a document is approved or rejected, the system will automatically move to the next task in the sequence.
        
    - **Efficiency:** This reduces the need for manual navigation and helps maintain workflow momentum.
        
- ​4. **Color-Coding:**
    
    - **Visual Cues:** Tabs will be color-coded based on their status (e.g., overdue, needs review, upcoming).
        
    - **Quick Scanning:** This visual differentiation allows users to quickly identify and prioritize tasks based on urgency.
        
- ​5. **Integration Considerations:**
    
    - **Seamless Integration:** The enhancement should integrate smoothly with existing systems, ensuring that updates from Doc AI are accurately reflected in the Task Center.
        
    - **User Experience:** The design should focus on minimizing disruptions and enhancing the overall user experience by reducing the need for multiple browser tabs.
        

This enhancement aims to improve task management efficiency, reduce cognitive load, and streamline document review processes within the Doc AI environment.



---
---
---


Enhanced Task Navigation with Horizontal Tabs in Doc AI

**As a** CCA,
**I want** a horizontal tab-based interface in Doc AI that displays all the tasks for this file
**So that** if I choose to, I can easily navigate between tasks, quickly identify their status, and maintain a smooth and efficient document review workflow without needing to exit out of the Doc AI interface or open multiple browser tabs for each document.

#### **Background**
While the intended workflow is to review tasks individually and in sequence, this is not always practical in real-world scenarios. For instance, CCAs often receive direct requests via HubSpot from agents, brokers, or staff to review specific files for a variety of reasons. Additionally, when working in the broker room, agents come in specifically to prioritize certain files.

Another challenge arises from how tasks are generated—based on the document **Upload Date**. This assumes agents upload documents in a logical sequence, but that’s not always the case. For example, an agent might upload an **Amendment** before the **Contract**, even though the Contract logically needs to be reviewed first. This creates a dependency challenge where CCAs must manually navigate and prioritize tasks. As currently designed, Task Center and Doc AI make this manual prioritization difficult and inefficient.

#### 1. **Horizontal Task Tab Layer**

- Introduce a new **horizontal row of tabs** above the document viewer.
	
- Displays **all tasks** assigned to the user for this file using the blue folder functionality.
    
- Tasks are ordered sequentially grouped by Activity Type
		1) Sales Documentation
		2) Buyer Agreement Documentation
		3) Disclosures
		4) Reports
		5) Closing Documents
		6) Listing Documentation
	and Task Status
			1) Overdue
			2) Upcoming
			3) Completed
			4) Canceled
	for better visibility.


    

#### 2. **Clickable Tabs for Navigation**

- Each task is represented as a **clickable tab**.
    
- Clicking a tab brings the associated document and task details directly into focus within the current document viewer interface window with PDF view and AI results.
    

#### 3. **Auto-Advance Functionality**

- Once a task is **approved or rejected**, the system **automatically loads the next task tab**.
    
- Reduces manual effort and improves workflow continuity.
    

#### 4. **Color-Coding for Task Status**

- Tabs are color-coded based on Task Status colors in Task Center. 
	- Overdue - red
	- Upcoming - blue
	- Completed - green
	- Canceled - yellow
        
- Enables users to prioritize and act based on urgency with just a glance.
    
#### 5. **Potential Challenges**
- Rendering many tasks as tabs may impact UI performance or usability

### **Acceptance Criteria**

- A horizontal tab bar appears within the Doc AI interface for all tasks assigned to a CCA for this file.
    
- Each tab is clickable and loads the associated document with AI response.
    
- When a task is completed (approved/rejected), the next tab auto-loads.
    
- Tabs are clearly color-coded based on Task Status.
    

