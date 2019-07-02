Data is recorded on the Interaction record and used to act on any related records. Entry of a new Interaction may result in all the following depending on the data saved on the Interaction record or found on existing records:
- Lead creation or update
- Campaign Member creation or update
- Lead conversion
- Contact creation or update
- Account creation (for created Contacts)
- Lead to Interaction field updates
- Opportunity creation or update
- Affiliation creation or update

When an Interaction is saved at a "New" status, an Apex process runs. It begins by creating or updating a Lead. If the Campaign or Additional Campaign fields are populated and the “Lead Only” checkbox is checked, up to two Campaign Members may be created or updated and associated to the Lead at this time. The process ends here if the "Lead Only" checkbox is checked. This may be used to import or create records for individuals who are part of the recruitment process, but have not yet raised their hands according to the university's business processes.

The Lead Only process does not query for Contacts. If a Contact with the same name and email or other matching information is in the system, the Lead will still be created. Users should search Salesforce for a matching Contact before checking the “Lead Only” checkbox when manually creating an Interaction. If you are loading a list of records as Lead Only and you want to merge those into existing Contacts, you will need to complete discovery before or after the list load to find matching Contacts and resolve those. 

If the "Lead Only" checkbox is not checked, the Apex process uses native Lead conversion to create or update a Contact and Account. The Account created for the Contact is set to the Administrative Account Record Type used by HEDA. Fields may be mapped from an existing Lead to the converted or updated Contact at this time. If academic interest information is provided, an Opportunity is created or updated as well. If the Campaign or Additional Campaign fields are populated, up to two Campaign Members are created and associated to the Contact. One Affiliation may be created or updated and associated to the Contact, and if Primary Affiliation is checked, a HEDA trigger will set the appropriate Primary Affiliation lookup field on Contact. 

Here is an overview of this process:

![Interactions Creation Overview](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/01_Technical_BL.png)

# Table of Contents
* [Leveraged Functionality](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/wiki/Leveraged-Functionality)
* [Process Overview](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/wiki/Process-Overview)