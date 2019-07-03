## Interaction Duplicate Error

This error only occurs when loading Interactions in a batch. This section of code prevents the process from failing when multiple Interactions in a batch match to the same Contact. It does this by concatenating First Name + Last Name + Email to create a filter key. If a second Interaction in a batch returns a duplicate filter key, the process will end for that Interaction record. It will be saved at an Interaction Status of Audit Needed, and an Audit reason matching the following:

```
Reason: this Interaction was not processed because it is a possible duplicate of - ' + filteredMap.get(filterKey).Id + ': ' + filteredMap.get(filterKey).First_Name__c + ' ' + filteredMap.get(filterKey).Last_Name__c + ' ' + filteredMap.get(filterKey).Email__c;
```

To resolve this error, an admin should find the Interaction record that matched based on First/Last Name, and Email, and decide whether to:
1. Run it anyway by changing the Interaction Status from Audit Needed to New, either because it is not really a duplicate or it contains the best data and should overwrite the data from the Interaction it matched with
2. Delete the duplicate Interaction and run the correct one if needed by changing the Interaction Status to New
3. Edit fields on one of the Interactions and then run it by changing the Interaction Status to New

## Opportunity Update Error

This error occurs if there is no Opportunity associated to the Interaction, but the Opportunity Key is not blank. This could be because no Opportunity was created, or an Opportunity was created and another error prevented it from being written back to the Interaction. See [Troubleshooting Tips](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/wiki/Troubleshooting-Tips).

```
Reason: Interaction has an Opportunity Key, but could not find 
associated Opportunity in the system. Please verify that the 
Opportunity Key is valid.
```

## Lead Insert Error

This error occurs when an issue prevents the process from continuing during the Lead insert step.

```
Reason: Error during Lead insert - ' + error.getMessage() + ‘.';
```

## Lead Conversion Error

This error occurs when an issue prevents the process from continuing during the Lead Conversion step.

```
Reason: Error during Lead conversion - ' + error.getMessage()
```
