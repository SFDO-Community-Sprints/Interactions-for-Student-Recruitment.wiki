Each time an Interaction Mapping is created or edited, an Apex process included in Interactions for Student Recruitment queries Salesforce to ensure the value in the Source Field API Name is valid based on the Source Object API Name selected, and the value in the Target Field API Name is valid based on the Target Object API Name selected. 

In the following example, the Target Field API Name is misspelled:

![Interaction Mapping Error](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/03_Technical_E.png)

If the API Name of a field included in an Interaction Mapping is changed, the related Interaction Mapping will not work and will cause the Interaction process to error. Interactions for Student Recruitment does not include functionality preventing API Names from being changed, but standard functionality will warn a user that the change could affect other processes. If the change is necessary, the Interaction Mapping must be updated afterward to prevent any issues.

