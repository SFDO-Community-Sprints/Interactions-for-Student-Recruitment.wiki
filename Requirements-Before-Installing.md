- [Intro](#intro)
- [Salesforce Edition](#salesforce-edition)
- [Install the Education Data Architecture (EDA)](#install-the-education-data-architecture--eda-)
- [Installer Permissions for Interactions](#installer-permissions-for-interactions)
- [Field Limits](#field-limits)
- [Multiple Lookups to the Same Objects](#multiple-lookups-to-the-same-objects)
- [Add Contact Role Value](#add-contact-role-value)
- [Creating Opportunity Record Types, Stages, and Sales Processes (recommended)](#creating-opportunity-record-types--stages--and-sales-processes--recommended-)
  * [Add Opportunity Stage Values](#add-opportunity-stage-values)
  * [Add Opportunity Inquiry Sales Process](#add-opportunity-inquiry-sales-process)
  * [Add Applicant Sales Process](#add-applicant-sales-process)
  * [Add Opportunity Inquiry Record Type](#add-opportunity-inquiry-record-type)
  * [Add Opportunity Applicant Record Type](#add-opportunity-applicant-record-type)
  * [Create an Opportunity Workflow Rule](#create-an-opportunity-workflow-rule)

# Intro
Before installing Interactions for Student Recruitment, there are a few steps you need to follow to ensure your org is ready to have the package installed. Once you are ready, you can install the package from one of the links in the [GitHub Repository](https://github.com/SalesforceFoundation/Interactions-for-Student-Recruitment#installation).

# Salesforce Edition
Interactions for Student Recruitment requires an Enterprise or Unlimited edition of Salesforce.

# Install the Education Data Architecture (EDA)
Interactions for Student Recruitment uses the Education Data Architecture (EDA) and references it in the Interactions Processor code. Therefore, to simply install the package from the link above, you must have EDA installed in your org first. See the [Install and Configure EDA](https://powerofus.force.com/articles/Resource/Install-and-Configure-the-Higher-Education-Data-Architecture-HEDA) Knowledge Article for step-by-step instructions on installing EDA.

Although EDA is required to install the package, the components of the package are also available as open-source code through GitHub. The repository for Interactions for Student Recruitment is [here](https://github.com/SalesforceFoundation/Interactions-for-Student-Recruitment). You will need a developer who is familiar with Apex code and implementing open-source solutions to go this route. See the [LINK HERE] Technical Implementation Guide for more information about the code.

# Installer Permissions for Interactions
The user who installs Interactions for Student Recruitment must have certain permissions, which are typically already part of the System Administrator profile. If a non-administrator needs these permissions, enable them using either profiles or permission sets.

**Permissions needed:**
* ‘Create’ permission for the Account object
* ‘Create’ permission for the Contact object
* ‘Create’ permission for the Campaign object
* ‘Marketing User’ selected on the User Detail page
* ‘Download AppExchange Packages’ permission

If you’re new to managing user permissions, we recommend reviewing the [Data Security](https://trailhead.salesforce.com/modules/data_security) module in Trailhead before continuing.

# Field Limits
Interactions for Student Recruitment introduces several unique external ID fields. Compare your org with the table below to ensure that installing the package will not exceed per-object limits and prevent installation. Note that only the fields that must be configured as unique external IDs for Interactions to work come out of the box as such. We recommend the other fields in this table be unique external ID’s as well but this is not a requirement for Interactions to function as expected.

><img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/001_caution_icon.png" width="2%" alt="Caution Icon"/> **Note:** Each object has a limit of 7 external IDs.

| Object | Field Name | Delivered as an External ID? | Delivered as a Unique Field? |
|--------|-----------|----------------------|---------------------|
| Interaction | Interaction Upsert Key | X | X |
| Opportunity | Opportunity Key | X | X |
| Opportunity | Application Number | X | X |
| Contact | Constituent ID |  |  |
| Lead | Constituent ID |  |  |
| Campaign | Campaign Key | X | X |
| Campaign Member | Campaign Member Key | X | X |

# Multiple Lookups to the Same Objects
The package includes lookup fields that may create multiple relationships between objects. See the notes column in the table on the next page for more information about each field’s purpose so you understand the difference between them and are able to identify them.

The Object column describes where the lookup field was built. The Related Object is what the lookup field is connected to. The Related List Label references the related list that appears on the Related Object. Most of the table references Academic Interests vs Recruitment Interests, which are both a type of record from the new Plan object.

See the [LINK HERE] User Guide for more information about this object.

><img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/001_caution_icon.png" width="2%" alt="Caution Icon"/> **Note:** The ability to differentiate these fields and<br>
> relationships will be especially important for reporting<br>
> as well as UI configuration, such as editing page layouts.

| Object | Field Name | Related Object | Related List Label | Notes |
|--------|------------|----------------|--------------------|-------|
|Interaction|Academic Interest|Plan|Interactions with Academic Interest|Used in the Opportunity Key for graduate plans. Includes lookup filter Plan: Type = Academic.|
|Interaction|Recruitment Interest|Plan|Interactions with Recruitment Interest|Used in the Opportunity Key for graduate plans. Includes lookup filter Plan: Type = Recruitment.|
|Plan|Recruitment Interest|Plan|Academic Interests|Connects Academic Interests to a parent Recruitment Interest. Includes lookup filter Plan: Type = Recruitment. The field appears on the Academic Interest plan layout, the related list is on the Recruitment Interest layout.|
|Opportunity|Academic Interest|Plan|Opportunities with Academic Interest|Used in the Opportunity Key for graduate plans. Includes lookup filter Plan: Type = Academic.|
|Opportunity|Recruitment Interest|Plan|Opportunities with Recruitment Interest|Used in the Opportunity Key for graduate plans. Includes lookup filter Plan: Type = Recruitment.|
|Lead|Recruitment Interest|Plan|Leads with Recruitment Interest|Includes lookup filter Plan: Type = Recruitment.|
|Opportunity|Affiliated Account|Account|Opportunities (Affiliated Account)|Affiliated Account is used to connect the Opportunity to an Educational Institution or Business Organization using Interaction Mappings. The standard Account lookup is set to the Administrative Account of the Contact.|
|Opportunity|Contact|Contact|Recruitment Opportunities|There is a standard Related List on Contact called “Opportunities” that is based on the Contact Roles junction object. This Contact lookup  field provides a more direct connection between Contacts and Opportunities.|

# Add Contact Role Value
For Campaign Influence and other types of Campaign and Opportunity reporting to work properly, you will need to add a value of “Opportunity Contact” to Contact Roles on Opportunities. 

**Follow the steps below to add the new value:**
1. Go to **Setup > Feature Settings > Sales > Contact Roles** on Opportunities
1. Select the **New** button<br>
<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/Install_AddContactRoleValue_2.png" width="80%" alt="Add Contact Role 1"/><br>

1. Enter 'Opportunity Contact' and click **Save**<br>
<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/Install_AddContactRoleValue_2.png" width="80%" alt="Add Contact Role 2"/><br>

1. Edit the new value 'Opportunity Contact'<br>
<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/Install_AddContactRoleValue_3.png" width="80%" alt="Add Contact Role 3"/><br>

1. Make the new value the default and click **Save**<br>
<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/Install_AddContactRoleValue_4.png" width="60%" alt="Add Contact Role 4"/><br>

# Creating Opportunity Record Types, Stages, and Sales Processes (recommended)
Interactions for Student Recruitment includes two Opportunity page layouts to help you track separate recruitment and application processes and switch between the two. These page layouts and business processes are meant to be assigned to two record types, which are in turn related to two sales processes.

The record types and sales processes are not included in the package nor are they required, but they are recommended to help you make the most of recruiting in Salesforce. The [LINK HERE] User Guide and other documentation assumes you will complete these steps.

Follow the steps in the following sub-sections to configure these customizations based on our best practices. Otherwise, skip to the [LINK HERE] Installation Steps section.

## Add Opportunity Stage Values
The below Stage values are suggested as a starting point, but you can set these to be any value to meet your own recruitment and application processes. The important thing is to have Stage values for inquiries and applicants so you can create the Sales Processes in the next step.

**Add Stage values:**
1. Go to **Setup > Object Manager > Opportunity > Fields & Relationships**<br><br>
2. Find the “Stage” field and click on the name (do not click Edit)<br><br>
3. Click the **New** button in the Opportunity Stages Picklist Values section<br><br>
4. Add at least one ‘Open’ value for Inquiry Opportunities and click **Save** (use the following as an example):  
* “Stage Name” = Inquired  
* “Probability” = 10 (or whatever value you believe is appropriate)  
* “Type” = Open  
* “Forecast Category” = Pipeline<br><br>
5. Add at least one ‘Closed’ value for Inquiry Opportunities and click **Save**:  
* “Stage Name” = No Longer Interested  
* “Probability” = 0  
* “Type” = Closed/Lost  
* “Forecast Category” = Omitted<br><br>
6. Add at least one ‘Open’ value for Applicant Opportunities and click **Save**:  
* “Stage Name” = Applied  
* “Probability” = 60 (or whatever value you believe is appropriate)  
* “Type” = Open  
* “Forecast Category” = Pipeline<br><br>
7. Add at least one ‘Closed’ value for Applicant Opportunities and click **Save**:  
* “Stage Name” = Enrolled  
* “Probability” = 100  
* “Type” = Closed/Won  
* “Forecast Category” = Closed<br><br>
8. Other examples of Stages that could be useful are shown in the table below:<br>

|Sales Process|Stage Name|Probability|Type|Forecast Category|
|-------------|----------|-----------|----|-----------------|
|Inquiry|Confirmed Interest|20|Open|Pipeline|
|Applicant|Evaluated|70|Open|Pipeline|
|Applicant|Admitted|90|Open|Pipeline|
|Applicant|Deposit Received|95|Open|Pipeline|
|Applicant|Withdrawn|0|Closed/Lost|Omitted|
|Applicant|Denied|0|Closed/Lost|Omitted|

9. If you want to delete any Stage values that were included in your org by default, you can do so on the Stage field's page by clicking **Delete** next to each Stage you want to remove and choosing what value to replace the Stage with.<br>
><img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/001_caution_icon.png" width="2%" alt="Caution Icon"/> **Note:** Be careful when deleting stages you are using<br>
> in your system. This process will replace any values found<br>
> on your Opportunities with the value you choose.
10. To adjust the order the Stages will appear, go back to the Stage field’s page and click **Reorder** next to the **New** button. The best way to sort is from the earliest possible Stage at the top to the last possible Stage at the bottom. Here is what the order should be if you added all our suggested Stages:<br>

<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/Install_CreatingOpportunityRecordTypes_1.png" width="80%" alt="Add Stage Values"/><br>

## Add Opportunity Inquiry Sales Process
1. Go to **Setup > Feature Settings > Sales > Sales Processes**<br><br>
2. Click **New** and set the following values:<br>
* “Existing Sales Process” = --Master--<br>
* “Sales Process Name” = Inquiry<br><br>
3. Move your Inquiry stages from the left column to the right and click **Save**. If you used the suggested values, it should look like this:<br>

<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/Install_CreatingOpportunityRecordTypes_2.png" width="70%" alt="Create Inquiry Sales Process"/><br>

><img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/001_caution_icon.png" width="2%" alt="Caution Icon"/> **Note:** The first value of the Applicant Sales Process (“Applied”) is<br>
> shown here as part of the Inquiry Sales Process. This is so staff<br>
> members can manually move Opportunity records from inquiry to<br>
> applicant. If only an integration tool or the Interaction Processor<br>
> should be able to make this transition, exclude “Applied” from this list.<br>
> This allows you to protect your stages if you are using a separate<br>
> database or process to collect applications.

## Add Applicant Sales Process
1. Go to **Setup > Feature Settings > Sales > Sales Processes**<br><br>
2. Click **New** and set the following values:<br>
* “Existing Sales Process” = --Master--<br>
* “Sales Process Name” = Applicant<br><br>
3. Move your Applicant stages from the left column to the right and click **Save**. If you used the suggested values, it should look like this:<br>

<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/Install_CreatingOpportunityRecordTypes_3.png" width="70%" alt="Add Applicant Sales Process"/><br>

><img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/001_caution_icon.png" width="2%" alt="Caution Icon"/> **Note:** Including only Applicant stages allows you to protect the stages<br>
> and prevent someone from accidentally moving an Opportunity back<br>
> to an Inquiry stage. You can also protect the stages by making Stage<br>
> ‘Read Only’ on the Applicant Opportunity Page Layout, if the<br>
> application process is managed by another database or updated only<br>
> by the Interaction process.

## Add Opportunity Inquiry Record Type
1. Go to **Setup > Object Manager > Opportunity > Record Types > New**<br><br>
2. Set the following values:<br>
* “Existing Record Type” = --Master--<br>
* “Record Type Label” = Inquiry Opportunity<br>
* “Record Type Name” = Inquiry_Opportunity (this value should fill-in automatically)<br>
* “Sales Process” = Inquiry<br>
* “Active” = checked<br>
* Select ‘Enable for Profile’ checkboxes for each Profile that will have access to create Inquiry Opportunities<br>
* Select ‘Make Default’ checkboxes for all enabled Profiles<br><br>
3. Click the **Next** button and then click **Save** on the next page (you will assign the “Inquiry Opportunity” page layout to the record type after installing the package)<br><br>
4. Once you save, you will be taken to the Inquiry Record Type page, where you can edit picklists to include values specific to that record type, if applicable.<br><br>

## Add Opportunity Applicant Record Type
1. Go to **Setup > Object Manager > Opportunity > Record Types > New**<br><br>
2. Set the following values:<br>
* “Existing Record Type” = --Master--<br>
* “Record Type Label” = Applicant Opportunity<br>
* “Record Type Name” = Applicant_Opportunity (this value should fill-in automatically)<br>
* “Sales Process” = Applicant<br>
* “Active” = checked<br>
* Select ‘Enable for Profile’ checkboxes for each Profile that will have access to create Applicant Opportunities<br>
* Leave all ‘Make Default’ checkboxes unchecked<br><br>
3. Click the **Next** button and then click **Save** on the next page (you will assign the “Applicant Opportunity” page layout to the record type after installing the package)<br><br>
4. Once you save, you will be taken to the Applicant Record Type page, where you can edit picklists to include values specific to that record type, if applicable.<br><br>

## Create an Opportunity Workflow Rule
This recommended workflow rule ensures an Opportunity is set to the correct record type based on the Stage. In this way, when a new Opportunity is created with an ‘Applicant’ value or the Stage moves from an ‘Inquiry’ value to an ‘Applicant’ value, the record type is updated (since any Profiles with access to create Opportunities should have their default record type set to Inquiry Opportunity).

**Follow these steps:**
1. Go to **Setup > Process Automation > Workflow Rules**<br><br>
2. Click **New Rule** and select ‘Opportunity’ from the “Select Object” picklist<br><br>
3. Click **Next**, then set the following values:<br>
* “Rule Name” = Opportunity: Set Applicant Record Type<br>
* “Evaluate the rule when a record is” = created, and every time it’s edited<br>
* “Run this rule if the following” = criteria are met<br>
  * Opportunity: Stage **not equal to** Inquired, Confirmed Interest, No Longer Interested
  * Opportunity: Opportunity Record Type **not equal to** Applicant Opportunity

><img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/001_caution_icon.png" width="2%" alt="Caution Icon"/> **Note:** In the above criteria, the “Opportunity: Stage” values listed<br>
> include all stages in the Inquiry Sales Process, except ‘Applied’ which<br>
> is technically an applicant stage. In this example, we are using our<br>
> suggested Inquiry stages, but you should use all values you have<br>
> added to the Inquiry Sales Process.

4. Click **Save & Next**, then select ‘New Field Update’ from the “Add Workflow Action” picklist, and set the following values:<br>
* “Name” = Record Type: Set to Applicant<br>
* “Unique Name” = Record_Type_Set_to_Applicant (this value should fill-in automatically)<br>
* “Object” = Opportunity<br>
* “Field to Update” = Opportunity Record Type<br>
* “Re-evaluate Workflow Rules after Field Change” = unchecked<br>
* “Opportunity Record Type” = Applicant Opportunity (or whatever the name of your Applicant record type is)<br><br>
5. Click **Done**, then click on the Workflow Rule (Opportunity: Set Applicant Record Type) linked in the Rules Using this Field Update section and click **Activate** to turn on the rule
