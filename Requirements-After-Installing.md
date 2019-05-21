# Intro
Once you have installed Interactions for Student Recruitment, you will need to complete some manual updates and customizations for Interactions to work as expected. You can also take this as an opportunity to customize these aspects of the package to better fit your business processes.

# Load Interaction Mappings
Interaction Mapping records determine how the code copies data from the Interaction records to other records in Salesforce, on a field-by-field basis. For more technical information about Interaction Mapping records, see the Interaction Mappings section of the [LINK HERE] Technical Implementation Guide.

Interaction Mappings also supports mapping fields from Leads to Interactions when an existing Lead is found for an Interaction. This prevents information from being lost on converted Leads during the Interaction process, and allows those fields to be mapped directly to other supported objects, like Contacts, Opportunities, Affiliations, or Campaign Members. 

An Interaction Mapping record must be created for every source-to-target field mapping desired. An Excel file containing suggested Interaction Mapping records (as well as other sample data) has been created for the package based on the included fields.

**Follow these steps to import these records using the Data Import Wizard:**
1. Download the Interactions [Sample Data Excel file](https://github.com/SalesforceFoundation/Interactions-for-Student-Recruitment/blob/master/Sample Data - Interactions for Student Recruitment.xlsx)
2. Open the file and create a separate CSV file with the Sample Interaction Mappings sheet of the Excel file
3. Enable Middle Name or remove the Middle Name row from the file. To turn on Middle Name, see [Enable Customizable Person Names using the Middle Name and Suffix fields](https://help.salesforce.com/articleView?id=000199209&type=1)
4. Go to **Setup > Data > Data Import Wizard**
5. Click the green **Launch Wizard** button
6. Choose ‘Custom objects’ for the “What kind of data are you importing?” section and select the ‘Interaction Mappings’ object
7. In the “What do you want to do?” section, select **Add new records** and leave all dropdowns and checkboxes blank
<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/Install_RequirementsAfterInstalling_01.png" width="90%" alt="What do you want to do section"/><br>
8. In the “Where is your data located?” section, select the CSV file from your computer, or drag and drop the file into the window and select **Next**
9. Map each column of the CSV file to its matching Interaction Mappings field (some may auto-map)
10. Select **Next** and review your import information
11. When you are finished reviewing, select **Start Import**
12. A pop-up will appear, click **OK** to see your Bulk Data Load Jobs

# Create New Fields and Mappings
Interaction fields can be mapped to fields on Leads, Contacts, Accounts, Affiliations, and Campaign Members. As mentioned previously, Lead fields can also be mapped directly to Interactions.

**To add a new field to Interactions, follow these steps:**
1. Go to **Setup > Object Manager > Interactions > Fields and Relationships**
2. Create your new field, taking note of the API Name
3. Go to **Setup > Object Manager > [the object the field should map to] > Fields and Relationships**
4. Create your new field or identify the existing field you want to map to, and take note of the API Name
5. Go to the **Interaction Mappings** tab and create a new record
6. Select the source object you are mapping from in the “**Source Object API Name**” picklist (in this case, ‘Interaction__c’)
7. Set the “**Source Field API Name**” field to the API name of the source object field you created or identified
8. Select the target object you are mapping to in the “**Target Object API Name**” picklist
9. Set the “**Target Field API Name**” field to the API name of the target object field you created or identified
10. Set the “**Active**” checkbox to checked
11. Include **additional functionality** like “Insert Nulls” or “Skip Mapping” as applicable
><img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/001_caution_icon.png" width="2%" alt="Caution Icon"/> **Note:** For more on Interaction<br>
> Mapping advanced functionality, see the<br>
> [LINK HERE] Configure Interaction Mapping Features<br>
> section of this  guide and/or see the<br>
> [LINK HERE] Technical Implementation Guide

# Configure Interaction Mapping Features
Interaction Mapping records contain two fields to enable additional functionality. See the Advanced Functionality of Interaction Mapping Records section of the [LINK HERE] Technical Implementation Guide for more information.

|Interaction Mapping Field|Description|
|-------------------------|-----------|
|Insert Null|A checkbox indicating that if the source field listed on the mapping record is blank, it should overwrite the target field listed with a blank value. Primarily used for Checkbox fields.|
|Skip Mapping|A multi-select picklist listing possible Interaction Source values. If an Interaction record has an Interaction Source matching any of the selected values on the mapping record, the target field listed on the mapping record will not be written over by the value on the source field. For an example, see [LINK HERE]Using Interaction Source with Interaction Mappings.|
