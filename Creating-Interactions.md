Interactions can be created in multiple ways:
* Integration/List load
* Manually by a user from the Interaction object
* Through Quick Actions on the Lead, Contact, Opportunity, or Campaign by a user

## Integration/List Load

It is best to test the process before loading multiple Interactions through integration or a list load to ensure there are no CPU timeouts. Customizing the Interaction process by adding more steps, or including Flow, Process Builder, or outside Apex processes can slow down load times. Test a small load, then a larger one to determine if the batch size needs to be reduced. Because the Interactions code runs in batches of 200, a batch size of 200 is recommended for integration and list loads to Interactions.

## Manually By a User

Any user with access to the Interactions tab can create an Interaction record there by navigating to the tab and clicking the “New” button. Only two fields are defaulted: the Interaction Status is defaulted to “New,” and the Interaction Source is set to “Manual Entry.”

![Creating Interaction Manually](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/13_Technical_MBAU.png)

The most important fields to fill out are the ones included in the Duplicate Matching Rules (See [Duplicate Management](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/wiki/Duplicate-Management)). By default, these fields are First Name, Last Name, and Email or Constituent ID.

Checking the Lead Only checkbox causes the process to ignore Contacts and only match on or create Leads. 

Leaving both the Recruitment Interest and Academic Interest blank will result in a blank Opportunity Key and no Opportunity will be created. It is important to also fill out the Term field when setting a Recruitment or Academic Interest to ensure the Opportunity Key contains all the necessary data to match on existing records. The Opportunity Stage defaults to Inquired and can be changed if needed.

## Quick Action Overview

A new Interaction can be quickly created for an existing Lead, Contact, Opportunity, or Campaign Member using an Interaction creation quick action on the Lead, Contact, Opportunity, or Campaign respectively. The quick actions are useful when the user has already found the individual in the system and needs to update data without having to determine which Opportunities to update or worry if there are other duplicate records in the system. When the Interaction is created, the full process will run and any duplicate records found will be merged automatically. Each quick action has a different layout with default values for verifying or updating. Other values can be defaulted without including them on the layout.

## Lead Quick Action

The Lead quick action defaults fields from the Lead that have values. Picklist fields are not fully supported for quick actions and will not default based on their values on the Lead. The Lead Only checkbox is not included on the default layout. The fields defaulted and displayed in the quick action for the initial package are shown in the images on the following pages.

![Lead Quick Action](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/14_Technical_LQA.png)
![Lead Quick Action 2](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/15_Technical_LQA.png)

## Contact Quick Action
The Contact quick action defaults fields from the Contact that have values. Picklist fields are not fully supported for quick actions and will not default based on their values on the Contact. The Lead Only checkbox is not included on the default layout. The Contact fields defaulted and displayed in the quick action for the initial package are shown in the following images:

![Contact Quick Action](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/16_Technical_CQA.png)
![Contact Quick Action 2](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/17_Technical_CQA.png)

## Opportunity Quick Action
The Opportunity quick action defaults fields from the Opportunity and associated Contact that have values. Picklist fields are not fully supported for quick actions and will not default based on their values on the Opportunity or Contact. The Lead Only checkbox is not included on the default layout. Many of the Contact fields are defaulted and not displayed to provide a more streamlined experience. If users need to verify or update Contact fields, the Contact Quick Action should be used instead. The Opportunity and Contact fields included and defaulted in the quick action for the initial package are shown in the following image:

![Opportunity Quick Action](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/18_Technical_OQA.png)