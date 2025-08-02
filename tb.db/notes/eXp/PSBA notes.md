nner."
##### Domestic __Grace + Chris + Shannon + Michael__
- Enterprise
- Expand (soon Qooper)
- eXperts / Agent Directory
- Guest Management App (GMS)
- HelloSign
- Join App
- LASER
- SendGrid
- Reporting (EE / Tableau)
- DVA (shared Adrila + Sandy + Justin)
- EAM
- My eXp (shared Justin + Sandy)
- IRSS (shared Justin + Sandy)
- Kafka (shared: All BAs/Leads)
- Okta (shared All BAs/Leads)
- Salesforce (shared A + V + R)
- TEAMS (shared with Justin + Sandy on team transactions)

##### Finance **Sandy + Justin + Morgyn + Melanie**
- Enterprise - Payplan, Transaction Reports, and Capping Reports
- TRX
- EVA (shared with Melanie)
- SPLITS
- TC
- IMS
- Oracle
- PPS WorkQueue
- Skyslope
- DVA (shared S + J + A)
- IRSS/RevShare (shared S + J + R)
- Kafka (shared: S + J + R)
- My eXp (shared S+ J + R)
- Okta (shared S + R)
- TCD (Transaction Closing Documents) (shared: S+ M)
- Pluto/Payment Portal
- Mentor Transactions ( Grace + Shannon)

##### Global **Shay + Christie**
- AU Agent Details (ADS)
- AU Join App
- AU LWTRX
- Global Join App
- Global LWTRX
- Global Agent Details Service (GADS)
- ERS (Sponsor Relationships)
- ESS (Sponsor)
- REP
- SMS (Sponsor Management System)
- SPS
- UK Join App
- UK Agent Details (ADS)
- UK LWTRX
- EAM (shared A + R)
- IRSS (shared A + V + R)
- Kafka (shared: A + V + R)
- My eXp (shared A + V + R)
- Okta (shared A + V + R)
- Salesforce (shared A + V + R)
- TEAMS (shared future app: A + R)

##### KvCore ****

___
___
___
___
___
___

### ABBO
- Agency/Broker Back Office 
- Suite of applications provided by eXp to manage onboarding of new agents, active agent status and facilitation of commission breakdown and revenue share. Application is stood up in-country to protect PII on agents.
### ADS
- Agent Details 
- ABBO application CRM for onboarded agents to eXp _location_
### CCS
- Currency Conversion Service
### Data Dog
- with Sandy?
### DPA
### EAM
- External Agent Management
- OKTA
### ECS
### EFS
### ENT
- Agent database for US/CAN. Home for many agent dashboards and reports. **Source of truth** for agent data.
### EPIC 
-External Platform Interface Client 
- like a security guard for our secret sauce. 
- Will ID and allow or deny access to our internal apps. 
### ERS
- eXp Relationship Service
- Whenever a sponsorship is set between two agents, then that relationship is stored here. **Source of truth** for sponsor relationship, sponsor buffer data, and recruiter relationship.
### ESS
### IAM
- Internal Access Management
### IMS
- Intaact Management System
- Interface between Oracle. Creates AP bills and sends to Oracle so agents can get paid. **Source of truth** for AP bills BUT it should still be TRX
### IRSS
- International Revenue Share Service
- Application that handles calculations related to paying agents and their up-lines revenue share. It is the **Source of truth** for all revenue share payouts. It receives data primarily about agents and transactions in order to perform its core calculations.
- shared service in the international ecosystem used to calculate the revenue share earnings for the international locations
### Join App
- **Source of truth** for onboarding agents before they become active.
### Kafka
- internal link between apps
- enterprise information
### LASER
- License Audit System for Enterprise Records
### LWTRX
- Lightweight Transaction Service
- ABBO application that can be used as a calculator for commission breakdown and communicates with the IRSS to calculate revenue share. 
### Mendix
- Low-code software development platform
- primary development tools used by eXp Realty
- [Mendix & AWS Applications Overview](https://exprealtyengineering.atlassian.net/wiki/spaces/DSOKB/pages/328826958/Mendix+AWS+Applications+Overview)
### MBA
- Multi Bank Accounts
- project
### OIC
- the middleware tool used by our Mendix application as well as other 3rd party software to interact with Oracle Fusion
### OIDC
### OKTA
- Identity Provider for Single Sign On; we call this eXp Passport
### Oracle
### Payload/Deposit link
- 3rd party apps for receiving commissions.
### Pluto
- internal
### PII
- Personally Identifiable Information - any information which could be used to identify a person.
### REP
- Real Estate Platform (REP) is a real estate product of Phoenix Software.
- Software used in our standard deal of apps for new locations (not UK or AU). 
- Equal to the KVCore, Skyslope and Enterprise functions for agents and staff. 
- REP will communicate with EPIC for processing rev share
### SMS
- Sponsor Management Service
- Interface used for exp personnel to set or change an agent's sponsor.
### SRS
- Sustainable Revenue Share
### TRX
- **Source of truth** for 
	1) Actual Performance Reached Date/Time 
	2) Capped Status**

___
___
___
___
___
___

###### AACP
-
###### Broker Buffer
-
###### Backfix 
- 
###### Customers 
- Agents (Receivable Invoice) / Closing Entity
###### Endpoint 
- Data Services? 
###### EPP
- 
###### Payable Invoices 
- Monetary value eXp pays out
###### RCA
- Root Cause Analysis
###### Receivable Invoices 
- Monetary value paid to eXp
###### Site 
- State
###### Suppliers 
- Agents (payable invoice side) / External Vendor
- This is a non-eXp company, usually a vendor (company, not home seller) providing a specific product or service. (Same as Third Party)

___
___
___
___
___
___

```plaintext
Firebase?


```

```plaintext
Mendix to Mendix > kafka or api 
	kafka module producers and consumers

IMS - kafka message from TRX 
> Activity Message / Request Body API 
> 	OIC 
> 		Oracle - OIC - Oracle Integration C?

TRX > IMS - rev share 
> 	Oracle
> 		WFB
		< invoice

SS
TRX - Sandy
	Global lighweight
	UK
	Australia
PPS/WQ - Sandy

IMS
Oracle
IRSS - rev share
my eXp - 
	Splits - Sandy/Morgyn


Task Center
	Accounts Solutions - STA / AR
	Oracle report 
	
	Melanie AI functionality - flag 
	PPS/WQ


```

```plaintext
Brandon Williams

he will be supporting growth and development inside of task center focusing first on learning account solutions, and then future integrations of transaction pieces into task center. 

He'll be supporting Justin with IMS/Revshare and assisting team with transactional related issues

Morgyn Nabors / Sandy Walker are over pre-settlement transaction

Justin Bubenko / Melanie Whaley handle post settlement issues

Chris Vasquez oversees task center as a whole, and will work with you on bringing you up to speed on account solutions side of task center

Id like for you to learn Revshare/Ims to support Justin, I think you'll be pretty comfortable witht he pre-settlement side with sandy/morgyn


Melanie handles the AI skyslope integration as well into task center
```

```plaintext
Production Support
	Enies Reyes
	Kelly Barr
	Michael Ardila
	Shannon Burke
	Analis Vasquez
	Dustin Goodgold
	Noreen Kiesla
	John Jakubowski
	Jared Stevenson
	Loran Creech - PSA - IMS/IRSS

Data Services
	Tony Beach
	
my eXp / Cosmo
	James Thomas
	Bill McHenry

Rev Share
	Steven Johnstone - rev share
	Kent - 
	Allison Taylor
	Victoria Baker -

TXA
	Natalie Thierolf
	Jeannette Campbell
	Byron Baird

```

```plaintext

```

