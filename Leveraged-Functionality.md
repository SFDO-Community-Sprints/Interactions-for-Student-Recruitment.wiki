The Interactions process leverages existing functionality when possible for improved efficiency, maintenance, and scalability. The code relies on standard Salesforce functionality as well as functionality provided through HEDA. 
The Interactions code relies on standard Salesforce functionality for the following steps:
1. Avoiding the creation of a duplicate Lead using Duplicate Management (see Lead Creation and Lead Update) 
2. Avoiding the creation of a duplicate Contact using Duplicate Management (see Lead Conversion, Contact Creation, and Contact Update) 
3. Converting a Lead into a Contact, Account, and Opportunity (See Lead Conversion)
4. Moving Campaign Members and Activities to the Contact during Lead conversion (See Lead Conversion)
5. Merging duplicate Lead and Contact Campaign Member records during Lead conversion (See Lead Conversion)
6. Avoiding the creation of a duplicate Opportunity using a unique external ID field (see Opportunity Creation and Opportunity Update)

The Interactions code relies on HEDA functionality for the following steps:
1. Using the Administrative Account Record Type to set the Account during Lead conversion (see Lead Conversion). The HEDA trigger is not used for this, but the code sets the Account to this HEDA record type.
2. Updating the appropriate Primary Affiliation field on Contact depending on the type of Affiliation created. (See Affiliation Creation)
