Interaction Mappings allow the Interaction process to update the correct fields with data from the Interaction record (or Lead when mapping to Interactions) without requiring the mappings to be hardcoded. The package contains custom fields on each of the supported objects. A [sample data file](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/Sample%20Data%20-%20Interactions%20for%20Student%20Recruitment.xlsx) containing suggested Interaction Mappings is also provided for importing. 

Adding additional fields is a simple process:
1. Create field on target object(s) and grant any desired Read and Edit access for your users using Profiles or Permission Sets
2. Create field on Interaction record (or Lead) and grant Read and Edit access to your users using Profiles or Permission Sets if they should be able to view and update it
3. Create Interaction Mappings using the target object and field API Names and source object and field API Names and set the Active checkbox to true
4. If applicable, update the standard Lead Field Mappings on the Lead object to map any new Lead fields to the appropriate Contact or Account field. Standard Lead to Opportunity mappings are not supported by Interactions. Opportunities are only updated based on fields set on the Interaction either when the Interaction is first created or from existing Leads mapped to Interaction during the process.

An Interaction Mapping record must be created for each target field the Interaction (or Lead) field is being mapped to. Different types of fields can be mapped to each other within certain boundaries. Keep the following in mind, and learn more about field types by reading Salesforce’s [Custom Field Types](https://help.salesforce.com/articleView?id=custom_field_types.htm&type=0) Knowledge article.
* The source field cannot have values exceeding the character limit of the target field. 
  * Extend the character limit or change the field type of the target field.
  * Ex: Mapping a Text field to a Text Area field is not a problem, but mapping a Text Area field to a Text field may be. There is no automatic truncation, instead the code will error.
* The target field will not accept values that do not meet the Salesforce formatting requirements for its field type.
  * Number, Percent, and Currency fields cannot contain letters
  * Date fields must be formatted as: YYYY-MM-DD
  * Date/Time fields must be formatted as: YYYY-MM-DD hh:mm:ss
  * Email fields must be valid addresses
  * Phone fields cannot contain letters
  * Postal Code fields cannot contain letters 
  * URL fields must be valid web addresses
* Formula fields can write to other types of fields, if the Salesforce formatting requirements are followed. 
  * Ex: Career is a formula text field returning the Academic Career found on either the Academic Interest or Recruitment Interest, depending on which is filled out. This field can be mapped to a Career picklist field on Opportunity, because picklist fields accept text values.
* The following field types cannot be written to, but they can be used as the Interaction source field to write to other types of fields:
  * Auto Number
  * Formula
  * Roll-up Summary
* Checkbox field considerations
  * Checkboxes will only accept values from checkbox or checkbox formula fields. Attempting to map any other type of field to a checkbox, even if it contains 0, 1, TRUE, or FALSE, will cause the code to error.
  * Be careful when mapping checkboxes, because there is no blank option, only TRUE or FALSE. If an unchecked checkbox is mapped to a checked checkbox, the field will be edited and set to FALSE, even if the intent was to ignore the field. Use the “Skip Mapping” setting to prevent this for certain Interaction Sources, or avoid using checkbox fields.
* Lookup fields are set using a valid 15-digit or 18-digit Salesforce ID. This can be done by mapping from a lookup field, formula text field, or text field on the Interaction.
* If a picklist or multi-select picklist field is set to restrict the values and the source field contains values not defined on the picklist, the code will error at that point, meaning any remaining field mappings will not be processed. If you notice inconsistencies in the way fields are being written from Interactions, this may be the reason. Either ensure the source field contains only valid values, or uncheck this restriction on the picklist.
* Lead and Interaction are the only objects that can be set as the source object, and Interaction can only be the target object if Lead is the source object.


