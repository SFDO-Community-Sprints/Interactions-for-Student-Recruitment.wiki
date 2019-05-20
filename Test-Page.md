# Table of Contents Example:
- [Heading 1](#heading-1)
  * [Heading 2](#heading-2)
    + [Heading 3](#heading-3)
- [Example Table:](#example-table)
- [Example Image:](#example-image)
- [Example Text Formatting:](#example-text-formatting)

# Heading 1
Text under Heading 1
## Heading 2
Text under Heading 2

Even more text.
### Heading 3
Text under Heading 3


# Example Table:

| Error Name | Message | Notes
| -------- | -------- | -------- |
| Opportunity Update Error  | Reason: Interaction has an Opportunity Key, but could not find associated Opportunity in the system. Please verify that the Opportunity Key is valid. | An Opportunity was created via the Interaction Processor but, for some reason, it was not connected back to the Interaction that created it. This could be because it’s missing the required field(s) for correctly creating an Opportunity. To troubleshoot, check that the Interaction has all the required fields populated for creating an Opportunity, update any fields and re-process*.|
| INTERACTION DUPLICATE ERROR | Reason: this Interaction was not processed because it is a possible duplicate of - ' + filteredMap.get(filterKey).Id + ': ' + filteredMap.get(filterKey).First_Name__c + '' + filteredMap.get(filterKey).Last_Name__c + '' + filteredMap.get(filterKey).Email__c; | Interaction loads sometimes have duplicate rows in them. To help solve this, the Interaction Processor has code at the beginning that concatenates First Name + Last Name + Email to create a key that will allow the potential “duplicate” Interaction to be created, but they will go straight to Audit Required and the code will not run for those Interactions. To troubleshoot, compare the 'Audit Required' Interaction record to the Interaction it matched with and decide whether to delete one of the Interactions or update any fields and re-process*. | Reason: Error during Lead insert - ' + error.getMessage() + '.'; | 
| CATCH-ALL LEAD INSERT ERROR |  Reason: Error during Lead insert - ' + error.getMessage() + '.'; | For some reason, there was an error when the Lead was being created. This could be because there are missing required fields for creating a Lead. To troubleshoot, check that all the required fields are populated on the Interaction, update any fields, and re-process*. |
| CATCH-ALL LEAD CONVERSION ERROR | Reason: Error during Lead conversion - ' + error.getMessage(); | For some reason, there was an error when the Lead was being converted. This could be because there are missing required fields for creating a Contact. To troubleshoot, check that all the required fields are populated on the Interaction, change any fields and re-process*. |

# Example Image:
![Interactions Diagram](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Interactions%20Diagram%20Test.png)

# Example Text Formatting:
* Unordered List Item
* Unordered List Item
* Unordered List Item

1. Ordered List Item
1. Ordered List Item
1. Ordered List Item

Use \*** to create a visible line
***
Add two or more spaces to the end of a line  
to create a single line break

Hit enter twice to create a double line break

Use\<br> to enforce multiple line breaks<br><br><br><br>
*Italicized Text*  
**Bolded Text**

Use a backslash to show what is typed instead of treating a character like Markdown: \*This is not in italics*