Use the data provided in the spreadsheet and make a list based on the most occurences of a document based on column F, keep the number of occurences and only keep the documents that have more than 4 occurences. 

After you generate the list I would like you to generate a csv with the following columns for only the documents in your list

1) Summary - each row will be populated by the documentTitle 
   prepended by "User Feedback - " 
   followed by the "number of occurences" and 
   appended by " - the value in column E" 
   followed by " - Document retraining"
2) Description - will be "As a CCA, based on the number of user feedback notes, this document needs to be retrained using the highlighted document in the state log spreadsheet." for all rows that include a Summary.
3) Issue Type - "Story" for all.
4) Components - "Doc AI" for all.
5) Capex Project - "Custom Development" for all.
6) Status - "To Do" for all.
7) Target End - 30/June/25


Redo the CSV as follows
1) Summary - each row will be populated by the documentTitle 
   prepended by "User Feedback - " 
   and the "number of occurences" and 
   the " - the value in column E - " 
2) Description - will be "As a CCA, based on the number of user feedback notes, this document needs to be retrained using the highlighted document in the state log spreadsheet." for all rows that include a Summary.
3) Issue Type - "Story" for all.
4) Components - "Doc AI" for all.
5) Capex Project - "Custom Development" for all.
6) Status - "To Do" for all.
7) Target End - "30/June/25" for all.






---
##### Prompt 1: 
Don’t make any changes yet. First, think critically and discover why fixing this issue is hard for you to do. Outline in detail the most likely reasons you have failed in past attempts to fix this issue. Again, do not make changes. Only do this thought exercise and fully explain the situation and why you’re incapable of doing this task.

##### Prompt 2: 
Now, pretend you are the most capable developer in the world. Look at your answer above, and explain in great detail to a junior developer exactly how you would troubleshoot and solve the issue. Be very detailed and do not forget key pieces of this application like {database, login features, CMS, etc}. Do not make any changes at all. Just write your answer as defined.

##### Prompt 3: 
Now, write a to-do md file outlining the entire process to resolve this issue, using all of the details you’ve provided above. Do not make any other changes.

##### Prompt 4: 
Follow the to-do list that you just created and resolve the issue. Do not change anything else in the application that is not related to this issue. Stick closely to the list and pause to ask questions if you get confused along the way.


