Duplicate Management does not support Opportunities, so the Interactions process uses the Opportunity Key field on Interactions and Opportunities to match records. The Opportunity represents the prospect or applicant’s interest in enrolling in a plan and term. Some information received should update the Opportunity, while other information may signify a new recruitment interest and require a new Opportunity to be created. This key can be customized to meet your university’s recruitment process. See the [Installation and Configuration Guide](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/wiki/Installation-&-Configuration-Guide) for more information. Read on for an explanation of the key provided in the package.

The Opportunity key is made up of five main parts:

|                      |                                                                                                                                              |                                                                                                                                                                                                       |
|----------------------|----------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Contact ID           | The 18-digit Salesforce ID for the Contact matched or created from theInteraction                                                            | It is not in the Opportunity Key formula field on Interactions, becauseit is added by the Interactions code after the Contact is updated or created,but before the Opportunity is updated or created. |
| Career               | A text value from a picklist set on Plan records. Possible values are Graduate and Undergraduate.                                            | The Career from the Recruitment Interest associated to the Academic Interest will be used, unless Academic Interest is blank, then the Career from Recruitment Interest will be used.                 |
| Term ID              | The 18-digit Salesforce ID for the Term listed on the Interaction                                                                            |                                                                                                                                                                                                       |
| Academic Interest    | The official degree an applicant applies to and is enrolled in                                                                               | It is only used in the key for a decentralized recruitment model where a plan change represents a new Opportunity. By default, when the Career = Graduate.                                            |
| Recruitment Interest | The marketable degree a prospect first shows interest in, which may be a combination of Academic Interests or a plan that is not yet offered | It is only used in the key when Academic Interest is blank for a decentralized recruitment model, where a plan change represents a new Opportunity. By default, when the Career = Graduate.           |

These pieces of data are used in the Opportunity Key formula field on Interactions, the Apex code in the Interactions process, and the Opportunity workflow rules.

## Interaction Opportunity Key Formula

Here is what the Opportunity Key formula field looks like on Interaction, including comments. Keep in mind the Interaction code uses the 18-digit Salesforce ID of the Contact matched or created and adds the value returned to the beginning of the below formula to create the full Opportunity Key:

```
/*The below formula allows for a centralized and decentralized recruitment model. If there is no Plan, this formula is blank and no Opportunity will be created or updated.*/ 
 IF(Academic_Interest__c + Recruitment_Interest__c = "","", 
/*If the Academic Interest Career = Undergraduate, or Academic Interest is blank and the Recruitment Interest Career = Undergraduate, this formula uses the centralized model (one Opportunity per Term)*/ 

 IF(OR(ISPICKVAL(Academic_Interest__r.Career__c, "Undergraduate"), AND(ISBLANK(Academic_Interest__c), ISPICKVAL(Recruitment_Interest__r.Career__c, "Undergraduate"))), ".Undergraduate."+Term__r.Id,

/*Otherwise, this formula uses the decentralized model (one Opportunity per Academic Interest or Recruitment Interest and Term)*/ 

 ".Graduate." + 

/*If there is no Academic Interest, the decentralized model adds the Recruitment Interest Id. Otherwise, the model uses the Recruitment Interest ID from the Academic Interest, or if there is none, the Academic Interest ID is used as a last resort. Most Academic Interests should have a Recruitment Interest ID to ensure a smooth process from inquiry to application.*/ 
IF(ISBLANK(Academic_Interest__r.Id), Recruitment_Interest__r.Id, IF(ISBLANK(Academic_Interest__r.Recruitment_Interest__c), Academic_Interest__r.Id, Academic_Interest__r.Recruitment_Interest__r.Id))+"."+Term__r.Id))
 
```

## Interaction Opportunity Key Formula (cont.)

The formula on the previous page returns one of the following options:
* `.Undergraduate.{Interaction.Term__c}`
* `.Graduate.{Interaction.Academic_Interest__r.Recruitment_Interest__c}.`
* `{Interaction.Term__c}`
* `.Graduate.{Interaction.Academic_Interest__r. Interaction.Term__c}`
* `.Graduate.{Interaction.Recruitment_Interest__r. Interaction.Term__c}`
* `[NULL]`

Please note the following:
* If both Academic Interest and Recruitment Interest are blank or have no Career listed, the formula will return NULL, and will skip the Opportunity steps in the process.
* If the Term is blank, the Opportunity Key will not contain all the necessary information, and this could cause duplicate issues.
* Because inquiries normally provide only a Recruitment Interest and applications an Academic Interest, the Recruitment Interest associated to the Academic Interest is used in the decentralized model when possible so applications received can be easily matched to previous inquiries. Associate Academic Interests to Recruitment Interests where possible to take advantage of this design and prevent duplicate Opportunities from being created.

## Apex Code Opportunity Key Creation

The Interactions process attempts to create an Opportunity with a CloseDate of Today, a StageName matching the Opportunity_Stage__c field on Interaction, the AccountId of the Administrative Account found or created in an earlier step in the process, and the Opportunity_Key__c equaling the Contact ID of the Contact found or created in an earlier step plus the Opportunity_Key__c field on Interaction, shown below.

![Apex Code Opportunity Key Creation Example](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/08_Technical_ACOKC.png)

Because the Opportunity Key field on Opportunity is a unique text field, Salesforce will send back an error if the key matches an existing Opportunity. This error will include the ID of the existing Opportunity, which the code will use to update the record instead of creating a new one.

### Opportunity Key Workflow

Opportunities can be created or updated outside of Interactions, so it is necessary to ensure the Opportunity Key is set and correct for all Opportunity records. This is done through a workflow rule and field update.

![Opportunity: Update Opportunity Key Workflow](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/09_Technical_OKW.png)

The workflow rule evaluates to true when an Opportunity is created or edited and the Opportunity_Key__c does not match the expected value based on the Contact ID followed by the Opportunity Key formula. 
When the workflow rule evaluates to true, the field update runs, which sets the Opportunity_Key__c field to the Contact ID + the Opportunity Key formula.

![Opportunity Key Field Update](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/10_Technical_OKW.png)

### Centralized Opportunity Key Example

![Centralized Opportunity Key Example](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/11_Technical_COKE.png)

The Opportunity Key is Contact ID.Undergraduate.Term ID

### Decentralized Opportunity Key Example

![Decentralized Opportunity Key Example](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/12_Technical_DOKE.png)

There is no Academic Interest on this record, so the Opportunity Key is Contact ID.Graduate.Recruitment Interest ID.Term ID