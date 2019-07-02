The following sections summarize the steps of the process in the order in which they occur.

## Lead Conversion

The Interaction process always starts by creating or updating a Lead. If the "Lead Only" checkbox is set to true, the process will not attempt to convert the Lead into a new or existing Contact. This may be used to import purchase lists, update information about individuals who have not yet raised their hands, etc. 
The Apex process leverages native Salesforce Duplicate Management to update any existing Leads rather than create new ones. For more information about the basic matching and duplicate rule functionality, review Salesforce’s Managing Duplicate Records in Salesforce resource.
If the Interaction data does not trigger the Lead Duplicate rule based on the Lead Matching rule, the new Lead will be saved with data from the Interaction record, based on the Interaction Mapping records. The process then sets the Lead lookup field on the Interaction record to the created Lead using the Salesforce ID.

## Lead Update

If the Lead Duplicate rule is triggered because of a match based on the Lead Matching rule, the code uses the Salesforce ID for the existing Lead provided by the error to update that Lead rather than create a new one. The Lead will be updated with data from the Interaction record based on the Interaction Mapping records. The process then sets the Lead lookup field on the Interaction record to the existing Lead using the Salesforce ID.

## Storing Values From Existing Leads

If the process found an existing Lead, it checks if there are any Interaction Mapping records in the system with a Source Object of “Lead” and Target Object of “Interaction.” If there are, the values from the Lead for those mapped fields are captured and stored until after Lead Conversion. See Lead to Interaction Mappings.

## Campaign Member Creation for Lead Only

If “Lead Only” is checked and the Campaign or Additional Campaign lookup fields are populated on the Interaction along with the Campaign Member Status or Additional Campaign Status, the code attempts to create Campaign Members for each of the campaigns associated to the new or updated Lead. The Campaign Member records are created with an Upsert Key that must be unique and an error will be returned if the process attempts to create a Campaign Member record with an Upsert Key that already exists. If no error is returned, the record will be saved. The Campaign Member Status selected must match a Campaign Member Status set up on the Campaign selected. If not, the Campaign Member will be created with the default status assigned to that Campaign.

## Campaign Member Update for Lead Only

If the system returns any errors because the Upsert Key for a Campaign Member is not unique, the process uses the Salesforce ID found in the error messages to update the existing records rather than create new ones.

## Lead Conversion
If an Interaction indicates a Contact should be created or edited (Lead Only checkbox = false), the process attempts to convert the Lead into a new Contact. If the Contact Duplicate Rule is not triggered by the creation of this Contact, the record will save (see Contact creation section below). Otherwise, the Lead will be converted into an existing Contact (see Contact Update section below).

The code leverages the standard Lead conversion process, which creates a Contact and Account, as well as an Opportunity if desired. The Account Name is set using the Company field on Lead, which should be mapped from the Last Name provided on the Interaction. The Account Record Type is set to the HEDA Administrative record type. The conversion process uses the Lead Mappings to update standard fields such as Email, Phone, Lead Source, etc., by default. The Lead Mappings must be set for custom fields included in the package (see the Interaction Mappings section in this document). The standard conversion process also includes moving any standard related records to the Contact record, such as Open Activities, Closed Activities, and Campaign Members. If a Lead is converted into a Contact and both the Lead and Contact have a Campaign Member record for the same Campaign, the system will automatically merge the Lead’s Campaign Member record into the existing Campaign Member record. This is standard functionality and not a customization provided by Interactions for Student Recruitment.

One of the Lead fields included in the package is the Primary Institution lookup field. This allows a university to track the Educational Institution associated to the Lead when loading purchase lists and adding individuals as Leads because they have not raised their hands. However, the Interaction process only creates an Affiliation based on the Affiliated Account field on Interaction during the Contact Creation or Contact Update steps. 

Although Primary Institution is a useful field for Leads, and is leveraged to prepopulate the Interaction Action on Lead, the Primary Institution on Lead should not be mapped to the Primary Educational Institution on Contact using either the standard Lead Mappings or an Interaction Mapping record. Review the following hypothetical situation to understand how mapping this field could result in conflicting data:
1. A Lead exists in the system with Washington High listed in the Primary Institution field. 
2. An Interaction is created for the same individual with Lincoln High listed in the Affiliated Account field and the Primary Affiliation checkbox set to True.
3. The Interaction is saved and the process runs.
4. The process identifies the existing Lead, updates, and converts it to a Contact. Either the standard Lead mappings or an Interaction Mapping sets the Primary Educational Institution field on Contact to Washington High.
5. A HEDA trigger creates an Affiliation record connecting the Contact to Washington High with the Primary checkbox set to true based on the change to this Contact field (this is a standard HEDA process).
6. The Interaction process updates the other Contact fields, then creates an Affiliation connecting the Contact to Lincoln High with the Primary checkbox set to true.
7. The creation of an Affiliation record with Primary set to true would normally kick off another standard HEDA trigger that would update the Primary Educational Institution field on Contact and uncheck the existing primary Educational Institution Affiliation. However, because the Primary Educational Institution has already been updated once in this transaction (see step 4), the HEDA trigger does not run.
8. You are left with a Contact that has Washington High listed in the Primary Educational Institution field and two Affiliations marked as primary: one for Washington High, and one for Lincoln High.

A university has several options for addressing this situation:
* Consider it an outlier based on the data, map to the Primary Educational Institution field on Contact anyway, and create a report that would identify records with this issue so they can be manually fixed.
* Write a custom Apex Trigger to create an Affiliation from the Lead field upon conversion and do not map to the Primary Educational Institution field on Contact.
* Do not map to the Primary Educational Institution field on Contact. Use the Primary Institution field on Lead only to prepopulate the Lead Action when manually creating an Interaction. Include the Institution on an any mass uploads to Interactions that need it. This is the design used in this package.

