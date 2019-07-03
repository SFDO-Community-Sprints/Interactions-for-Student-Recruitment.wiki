The Interaction Mapping custom object contains records that support Interactions. The code uses these records to determine where to map data from the Interaction to any objects supported in the code. The code supports mapping fields from Interactions to the following objects:
* Leads
* Contacts
* Opportunities
* Campaign Members
* Affiliations

The code also supports mapping fields from Leads to Interactions when an existing Lead is found for an Interaction with “Lead Only” set to false. This prevents information from being lost on converted Leads during the Interaction process, and allows those fields to be mapped directly to other supported objects, like Contacts, Opportunities, Affiliations, or Campaign Members.

Interaction Mapping records make it possible to create additional fields for any of the above objects without updating the Apex code driving the Interaction process. All that is required is an Interaction Mapping record, a field to map from, and a field on the target object to map to. The package includes a [sample data file](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/Sample%20Data%20-%20Interactions%20for%20Student%20Recruitment.xlsx) with a tab for suggested Interaction Mapping records, but an administrator can choose to add additional records, update records to map to different fields, or remove records according to business processes and requirements.

The following fields are included on the Interaction Mapping record:

| Field                  | Field Type            | Notes                                                                                                                                                                       |
|------------------------|-----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Target Object API Name | Picklist              | The API Name of the object the record maps to                                                                                                                               |
| Target Field API Name  | Text                  | The API Name of the field the record maps to                                                                                                                                |
| Source Object API Name | Text                  | The API Name of the Object being mapped from. This will be Interactions__c for most records, but Lead can also be the Source Object if the Target Object is Interactions__c |
| Source Field API Name  | Text                  | The API Name of the field being mapped from, this will normally be an field on Interaction                                                                                  |
| Active                 | Checkbox              | The record will be ignored if this field is not checked                                                                                                                     |
| Insert Null            | Checkbox              | Allows the insertion of a null value in the target field                                                                                                                    |
| Skip Mapping           | Multi-select Picklist | Determines which Interactions will ignore the mapping record based on the Interaction Source field                                                                          |

# Table of Contents
* [Managing Interactions Mappings](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/wiki/Managing-Interaction-Mappings)
* [Interaction Mappings Advanced Functionality](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/wiki/Interaction-Mappings-Advanced-Functionality)
* [Interaction Mappings Errors](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/wiki/Interaction-Mappings-Errors)
* [Connect an Additional Object](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/wiki/Connect-an-Additional-Object)