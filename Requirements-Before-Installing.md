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

><img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/001_caution_icon.png" width="2%" /> **Note:** Each object has a limit of 7 external IDs.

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

><img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/001_caution_icon.png" width="2%" /> **Note:** The ability to differentiate these fields and<br>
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
2. Select the **New** button<br>
<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/Install_AddContactRoleValue_1.png" width="80%" /><br>

3. Enter 'Opportunity Contact' and click **Save**<br>
<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/Install_AddContactRoleValue_2.png" width="80%" /><br>

4. Edit the new value 'Opportunity Contact'<br>
<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/Install_AddContactRoleValue_3.png" width="80%" /><br>

5. Make the new value the default and click **Save**<br>
<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/Install_AddContactRoleValue_4.png" width="60%" /><br>