It is possible to add functionality to the Interactions process by connecting an additional object. While it involves click configuration, it also requires a developer who understands the Apex code. 

**Please keep the following in mind when considering adding processes to the Apex code:**
* Additional processes add API Calls and could slow down processing times when importing or manually creating Interactions. Always follow Salesforce Best Practices to reduce the impact and avoid hitting limits. See the [Trigger and Bulk Request Best Practices](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_triggers_bestpract.htm) and [Execution Governors and Limits](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_gov_limits.htm) Developer Guide articles for additional information.
* Salesforce requires unit tests that cover a minimum of 75% of the code before it can be deployed in Production, but a higher percentage is preferred. Consider the best practices outlined in the [How to Write Good Unit Tests](https://developer.salesforce.com/index.php?title=How_to_Write_Good_Unit_Tests&oldid=28319) Apex Developer Guide article.

**Here are the required steps:**
1. Log into a sandbox environment (Apex cannot be edited directly in Production)
2. Create the new object or identify an existing object
3. Add fields to the object, if applicable
4. Add matching fields to the Interaction object
5. Update the Apex code with the additional processes
6. Update the Apex test code with additional tests
7. Update the Target Object API Name picklist on Interaction Mappings to include the API Name for the new object
8. Create Interaction Mapping records for the fields added. See the [Interaction Mappings](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/wiki/Interaction-Mappings) section of the Technical Implementation Guide for more information

For more information about developing in Apex, review the following Salesforce resources:

**Trailhead Modules:**
* [Apex Basics & Database](https://trailhead.salesforce.com/modules/apex_database)
* [Apex Triggers](https://trailhead.salesforce.com/modules/apex_triggers)
* [Apex Testing](https://trailhead.salesforce.com/en/modules/apex_testing)
* [Asynchronous Apex](https://trailhead.salesforce.com/modules/asynchronous_apex)

**Developer Guides:**
* [Apex Quick Start](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_qs_HelloWorld.htm)
* [Apex Developer Guide](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_dev_guide.htm)
* [Trigger and Bulk Request Best Practices](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_triggers_bestpract.htm)
* [Execution Governors and Limits](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_gov_limits.htm)
* [How to Write Good Unit Tests](https://developer.salesforce.com/index.php?title=How_to_Write_Good_Unit_Tests&oldid=28319)