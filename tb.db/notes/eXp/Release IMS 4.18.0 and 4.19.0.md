In 4.18 Post, TXA- 1246 is listed but it has no steps.

Clarity on last step of 4.18 Post. Checking on IMS activity messages.

When are we turning off IMS consumers. Last step is to turn them back on.


# 4.18.0
#### &nbsp&nbsp&nbsp&nbsp&nbsp&nbsp Pre-Release

##### &nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp [AR-5530](https://exprealtyengineering.atlassian.net/browse/AR-5530)  

- No Steps for PS

#### &nbsp&nbsp&nbsp&nbsp&nbsp&nbsp Post-Release

##### &nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp [AR-5529](https://exprealtyengineering.atlassian.net/browse/AR-5529)

###### &nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp [TXA-1244](https://exprealtyengineering.atlassian.net/browse/TXA-1244) Export file and attach to card.

- **IMS**
	- Support Home
	- Data
	- Other Objects tab
	- Agent Company tab
	- No Company ID tab
1. Export **No CompanyID**
	- Attach to this card.
	- Add comment to card. 
1. Delete All

###### &nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp [TXA-1210](https://exprealtyengineering.atlassian.net/browse/TXA-1210) Run script and export, merge and export again.

- **IMS**
	- Developer Home
	- Scripts
	- Search
	1. Run script **FindDuplicateAgentCompanies**.

- **IMS**
	- Support Home
	- Data
	- Other Objects tab
	- Agent Company tab
2. Export **All Duplicates**.
	- Attach to [TXA-1298](https://exprealtyengineering.atlassian.net/browse/TXA-1298)
	- Add comment to card.
1. Merge **Duplicates - No differences in TaxID/PSA (TXA-1210)** tab.
	- Export **Duplicates - No differences in TaxID/PSA (TXA-1210)** tab.
		- Attach [TXA-1246](https://exprealtyengineering.atlassian.net/browse/TXA-1246)
		- Add comment to card.

###### &nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp [TXA-1245](https://exprealtyengineering.atlassian.net/browse/TXA-1245) Cleanup duplicates.

1. Clean **Duplicates - Difference in TaxID/PSA (TXA-1245/1236)** tab
	- Export Excel
	- Attach to this card
	- Add comment to card.

###### &nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp [TXA-1264](https://exprealtyengineering.atlassian.net/browse/TXA-1264) Create activity messages and export duplicates and reset.

1. Queue **Company Info To Be Updated- Post Merge (TXA-1264)** activity messages.
2. Export **All Duplicates**
	- Attach [TXA-1298](https://exprealtyengineering.atlassian.net/browse/TXA-1298)
3. Once all activity messages from #1 are processed.
	- Reset **All Duplicates**

###### &nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp [TXA-1246](https://exprealtyengineering.atlassian.net/browse/TXA-1246) ???

1. 

###### &nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp [TXA-1016](https://exprealtyengineering.atlassian.net/browse/TXA-1016) Create ACH Payload receipt activity message.

1. **IMS**
	- Support Home
	- Activity Messages
	- Configuration
3. Under **Activity Overview** tab
	- Click on **New**.
4. Add “**Receipt Create - Payload ACH”** as *Activity Name*. 
	- Click on **Save.**
5. Add ”**Receipt Apply - Payload ACH”** as *Activity Name* .
	- Click on **Save.**
6. Under **Configure Activity** tab
	- Select the Activity name **Receipt Create - Payload ACH** 
	- Select the Activity name **Receipt Apply - Payload ACH**
	- Click on **Save.**

###### &nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp [TXA-1015](https://exprealtyengineering.atlassian.net/browse/TXA-1015) Create new consumer of new activity message.

1. **IMS**
	- Developer Home
	- Kafka Home
	- Kafka
3. Under **Config** tab
	- **Topics** tab
	- **New**
	- **Pluto_PaymentUpdate_V2**
4. Click on **Save**.
5. Under **Consumer** tab
	- **New Consumer**
6. Select *Topic* - **Pluto_PaymentUpdate_V2**.
7. Select *Task queue name* - **KafkaHandling.TQ_PayloadCo_PaymentUpdated_V2**.
8. Select *Consume microflow* - **Development.Task_QKA_PayloadCom_V2**.
9. Click on **Save**.

###### &nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp DevOps to stop ENT Prod 4.18.0  

###### &nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp  Check Developer Home > Kafka Home > Kafka 

- That there is no agent company Kafka messages in Queue or pending activity messages related to it & Agent Updates

- Also,  Agent Converts needs to be completed (since that will also refer to the new table for parent supplier). Once the queue is cleared, go to next step.


###### &nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp []()


# 4.19.0
#### &nbsp&nbsp&nbsp&nbsp&nbsp&nbsp Pre-Release

##### &nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp [AR-5663](https://exprealtyengineering.atlassian.net/browse/AR-5663)  

- Stop All Consumers

#### &nbsp&nbsp&nbsp&nbsp&nbsp&nbsp Post-Release

##### &nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp [AR-5662](https://exprealtyengineering.atlassian.net/browse/AR-5662)  

###### &nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp [MBA-847](https://exprealtyengineering.atlassian.net/browse/MBA-847) Run script and wait until finished.

- Wait for DevOps to set the constant.
- **IMS**
	- Developer Home
	- Scripts
	- Search
1. Run script **Migrate_Cleanup_AgentCompany**

###### &nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp [OF-1941](https://exprealtyengineering.atlassian.net/browse/OF-1941) DevOps is going to provide us the *Ultimate-Parent-Supplier* file

###### &nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp [OF-2007](https://exprealtyengineering.atlassian.net/browse/OF-2007) DevOps is going to provide us a *PSA-Having-No-Child* file

- Add info in *PSA-Having_no-child* file to the *Ultimate-Parent-Supplier* file and save that file with name  *MBA-821_combined-* 

###### &nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp [MBA-821](https://exprealtyengineering.atlassian.net/browse/MBA-821) Import Combined file from above.

- **IMS**
	- Support Home
	- Parent Supplier Data Migration
- **Step 1**
	- Import template supplied in this card. 
		- **ExcelTemplate_Parent Supplier Template_2024-09-09_2223**
	- NEXT
- **Step 2**
	- Import Combined Parent Supplier file from previous cards.
		- **MBA-821_combined-**
	- NEXT
- **Step 3**
	- Execute the script **MigrateOracleParentSupplierInfo**
		- Once complete **Data Migration Log** tab will appear
		- Export **Data Migration Log**
		- Attach to this card.
		- Add comment to card. **Data Migration Log from 4.19.0 Prod Release**

###### &nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp [MBA-1010](https://exprealtyengineering.atlassian.net/browse/MBA-1010) Validate Agent Field Setup

- **IMS**
	- Developer Home
	- API Trigger Attributes (bottom)
	- Show Message Trigger Field Setup
	- Double-click **Agent Field Setup**
	- Verify **RTPflag** should be added.

###### &nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp [MBA-795](https://exprealtyengineering.atlassian.net/browse/MBA-795) Validate Kafka Topic, Consumer and Create Company Activity Message.

- **IMS**
	- Developer Home
	- Kafka Home
	- Kafka
	- **Config** tab
	- **Topics** tab
		- **Enterprise_AgentCompanyCreated_V2**
	- **Consumers** tab
		- Verify Consumer **Enterprise_AgentCompanyCreated_V2** is initialized.
			- *Consumer Microflow*
				- **KafkaHandling.Task_QKA_AgentCompanyCreated_V2**
			- *Task Queue Name* 
				- **KafkaHandling.TQ_AgentCompanyCreated_V2_OIC**

- **IMS**
	- Developer Home
	- Activity Messages
	- **Messages** tab
		- **Activity** pulldown
			- **Agent Company Created V2 (OIC)**
	- **Configuration** tab
		- **Configure Activity** tab
			- **Agent Company V2**
				- *Agent Company Created V2* linked to *Agent Company Created V2 (OIC)* 

###### &nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp [MBA-797](https://exprealtyengineering.atlassian.net/browse/MBA-797) Validate Add Agent Company Activity Message and Consumer

- **IMS**
	- Developer Home
	- Activity Messages
	- **Messages** tab
		- **Activity** pulldown
			- **Add Agent Company to Agent (OIC)**
	- **Configuration** tab
		- **Configure Activity** tab
			- **Agent Company V2**
				- *Add Agent Company Approved* linked to *Add Agent Company to Agent (OIC)* 

- **IMS**
	- Developer Home
	- Kafka Home
	- Kafka
	- **Config** tab
	- **Topics** tab
		- **Enterprise_AgentCompanyCreated_V2**
	- **Consumers** tab
		- Verify Consumer **Enterprise_AddAgentCompanyApproved_V1** is initialized.
			- *Consumer Microflow*
				- **KafkaHandling.Task_QKA_AddAgentCompanyApproved_V1_OIC**
			- *Task queue name*
				- **KafkaHandling.TQ_AddRemoveAgentCompanyApproved_V1_OIC**

- Rosetta to restart IMS

###### &nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp [MBA-798](https://exprealtyengineering.atlassian.net/browse/MBA-798) Validate Remove Agent Company

- **IMS**
	- Developer Home
	- Kafka Home
	- Kafka
	- **Config** tab
	- **Topics** tab
		- **Enterprise_RemoveAgentCompanyApproved_V1**
	- **Consumers** tab
		- Verify Consumer **Enterprise_RemoveAgentCompanyApproved_V1** is initialized.
			- *Consumer Microflow* 
				- **KafkaHandling.Task_QKA_RemoveAgentCompanyApproved_V1_OIC**
			- *Task Queue Name* 
				- **KafkaHandling.TQ_AddRemoveAgentCompanyApproved_V1_OIC**

- **IMS**
	- Developer Home
	- Activity Messages
	- **Messages** tab
		- **Activity** pulldown
			- **Remove Agent Company from Agent (OIC)**
	- **Configuration** tab
		- **Configure Activity** tab
			- **Agent Company V2**
				- *Remove Agent Company Approved* linked to *Remove Agent Company from Agent (OIC)*

###### &nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp [MBA-799](https://exprealtyengineering.atlassian.net/browse/MBA-799) Validate Agent Company Update

- **IMS**
	- Developer Home
	- Kafka Home
	- Kafka
	- **Config** tab
	- **Topics** tab
		- **Enterprise_AgentCompanyUpdated_V2**
	- **Consumers** tab
		- Verify Consumer **Enterprise_AgentCompanyUpdated_V2** is initialized.
			- *Consumer Microflow* 
				- **KafkaHandling.Task_QKA_AgentCompanyUpdated_V2**
			- *Task Queue Name* 
				- **KafkaHandling.TQ_AgentCompanyUpdated_V2_OIC**

- **IMS**
	- Developer Home
	- Activity Messages
	- **Messages** tab
		- **Activity** pulldown
			- **Agent Company Updated V2 (OIC)**
	- **Configuration** tab
		- **Configure Activity** tab
			- **Agent Company V2**
				- *Agent Company Updated V2* linked to *Agent Company Updated V2 (OIC)*

###### &nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp [MBA-902](https://exprealtyengineering.atlassian.net/browse/MBA-902) Validate *Bank Details Update* no longer *Agent Bank Details Update*

- **IMS**
	- Developer Home
	- Activity Messages
	- **Messages** tab
		- **Activity** pulldown
			- **Bank Details Update**

###### &nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp [MBA-947](https://exprealtyengineering.atlassian.net/browse/MBA-947) Validate

- **IMS**
	- Developer Home
	- Activity Messages
	- **Messages** tab
		- **Activity** pulldown
			- **SB Profile for Opted in Agents (OIC) - Data Migration**

- **IMS**
	- Developer Home
	- Activity Messages
	- **Messages** tab
		- **Activity** pulldown
			- **Agent Company Updated V2 (OIC)**
	- **Configuration** tab
		- **Configure Activity** tab
			- **Opted In Agent - Data Migration**
				- *Opted In Agent - Data Migration* linked to *SB Profile for Opted in Agents (OIC) - Data Migration*

###### &nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp [MBA-1101](https://exprealtyengineering.atlassian.net/browse/MBA-1101) Start all consumers in IMS 