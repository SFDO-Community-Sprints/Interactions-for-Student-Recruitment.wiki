The Interactions process uses Interaction Mappings to push values into target fields, not blanks. For example, if a Contact has a Home Phone and an Interaction matching that Contact is created that does not include Home Phone, the existing Contact’s Home Phone will not be overwritten with a blank, even though that field is mapped. 

Interaction Mapping records include optional “Insert Null” business logic to bypass this feature.
The Interaction process reviews all Interaction Mappings when creating or updating records, but the Active checkbox and Skip Mapping multi-select picklist business logic on Interaction Mappings can bypass this as well.

Skip Mapping functionality is not supported for Lead to Interaction Mappings.

![Skip Mapping](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/02_Technical_IMAF.png)

## Active Checkbox

If the Active checkbox is not checked, the Interaction Mapping will not be used by any Interaction record. This is helpful when creating additional Interaction Mappings that are not yet ready to be tested, or inactivating existing Interaction Mappings that are causing errors.

## Insert Null Checkbox

The Insert Null checkbox indicates a null value should write over a non-null field for that Interaction Mapping.

## Skip Mapping Multi-Select Picklist

This multi-select picklist contains values matching the Interaction Source picklist on Interactions. If an Interaction is created or set to “New” with an Interaction Source matching one of the values in the Skip Mapping field, the Interaction Mapping will be ignored. Because of the dependency on Interaction Source, Lead to Interaction Mappings do not support Skip Mapping. On the following pages, we have two examples of how this functionality can be used.

### Example 1

Purchase lists are loaded into Salesforce as Interaction records. They sometimes include a Middle Name. This is considered important enough information to store on the Interaction record for someone to review, but the data is often messy and should not be mapped to the Contact record. However, when a user manually creates an Interaction record with a Middle Name, it should map to the Contact. To meet these requirements, the Interaction Mapping for Middle Name is created and the Skip Mapping field includes the value “Purchase List” to ensure Middle Name is not mapped for Interactions with a “Purchase List” Interaction Source.

### Example 2
Another common example is in handling checkboxes. By default, null fields do not overwrite fields with values in the Interaction process, but a null checkbox is not the same thing as a null text field; it could represent a legitimate value of “False.” Because of this, any Interaction containing a mapped unchecked checkbox will write over the checked checkbox it is mapped to. If a certain Interaction Source will never contain data related to this checkbox, this source should be listed in the Skip Mapping field on the Interaction Mapping record so the checkbox is not incorrectly set to “False.” 

The Skip Mapping field on Interaction Mappings and the Interaction Source field on Interactions contain four default values. These can be renamed or deleted and additional values can be added to match business processes, but the values must be the same in both fields. These are the values that come out-of-the-box:
* Manual Entry
* Purchase List
* Student Information System
* Webform
