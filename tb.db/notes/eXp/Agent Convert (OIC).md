#### Agent Convert (OIC)
##### Oracle - Manage Suppliers
###### Edit old Supplier in Oracle
- add 1 to Tax-ID.
##### Activity Message Details
###### Activity Restart
- creates new supplier.
##### Oracle - Manage Suppliers
###### Edit old Supplier
- Parent Supplier = Newly created Supplier
- remove 1 added to Tax-ID
##### IMS
###### Change **Intaact State** (twice)
- Support Home > Data > Agents > Agent ID > Intaact state | Intacct record create state > *Created*
##### ENT
###### Change **Oracle State**
- Agents > Edit Agent > Financial > Oracle > Oracle State > *Created*
##### Activity Message Details
- Create Invoices
- Manually Handled > "Invoices Created. -tb."

##### Activity Message Details
###### Request Body
```json
{
"objectType":"BOTH",
"importAction":"CREATE",
"partyName":"Robert Ning - SA-0257116",
"partyAlternateName":"Robert Ning",
"partyAccountName":"Monthly Billing-CA-0257116",
"partyType":"Agent-Residential",
"accountType":"I",
"supplierNumber":"SA-0257116",
"customerNumber":"CA-0257116",
"taxpayerID":"586-52-3497",
"taxpayerCountry":"US",
"taxOrganizationType":"Unknown",
"agentUUID":"c2c78fd6-84da-11ef-8c1ba300505e578a",
"inactiveDate":"empty",
"federalReportable":"Y",
"federalIncomeTaxType":"MISC7",
"stateReportable":"Y",
"parentSupplierNumber":"empty",
"paymentMethod":"WF Domestic ACH",
"paymentTerm":"Immediate",
"taxReportingName":"Robert Ning",
"payEachDocumentAlone":"N",
"sites":[
{
"businessUnit":"eXp USA BU",
"partySite":"California",
 "importAction":"CREATE",
 "company":"eXp Realty of California, Inc",
 "remitanceEmail":"robert.ning@exprealty.com"}],
 "address":[{"importAction":"CREATE",
 "addressName":"California",
 "country":"US",
 "addressLine1":"41216 Breckin Ct",
 "city":"Murrieta","state":"CA",
 "postalCode":"92562",
 "cellPhone":"(951) 836-3183"}],
 "contact":[{"importAction":"CREATE",
 "currentContact":
 {
 "firstName":"Robert","lastName":"Ning",
 "email":"robert.ning@exprealty.com",
 "email2":"quan.reagent@gmail.com",
 "mobile":"(951) 836-3183"},
 "newContact":{"firstName":"Robert",
 "lastName":"Ning",
 "email":"robert.ning@exprealty.com",
 "email2":"quan.reagent@gmail.com",
 "mobile":"(951) 836-3183"}}],
 "bankAccount":[{"countryCode":"US",
 "routingNumber":"122037760",
"accountNumber":"001064109798",
"IsPrimary":"Yes",
"AccountType":"Checkings"}]}
```


###### Response Body
``` json
{
  "SummaryStatus" : "Warning",
  "SupplierObject" : {
    "Supplier" : {
      "status" : "Failed",
      "message" : "Another supplier Robert Ning - SA-0233213 with taxpayer ID 586-52-3497 already exists. (POZ-2130479)"
    },
    "SupplierSites" : {
      "status" : "",
      "message" : ""
    },
    "SupplierAddress" : {
      "status" : "",
      "message" : ""
    },
    "SupplierContact" : {
      "status" : "",
      "message" : ""
    },
    "SupplierPaymentBanks" : {
      "status" : "",
      "message" : ""
    }
  },
  "CustomerObject" : {
    "CustomerAddress" : {
      "status" : "Success",
      "message" : ""
    },
    "CustomerContact" : {
      "status" : "Success",
      "message" : ""
    },
    "CustomerAccounts" : {
      "status" : "Success",
      "message" : ""
    },
    "Party" : {
      "status" : "Success",
      "message" : ""
    }
  }
}
```



```json

```

