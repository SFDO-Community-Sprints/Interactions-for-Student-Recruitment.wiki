# Table of Contents
- [Apex Classes](#apex-classes)
  * [INT_InteractionMappingService](#int-interactionmappingservice)
  * [INT_InteractionMappingService_TEST](#int-interactionmappingservice-test)
  * [INT_InteractionProcessor](#int-interactionprocessor)
  * [INT_InteractionProcessor_TEST](#int-interactionprocessor-test)
  * [INT_OpportunityContactRoleHandler](#int-opportunitycontactrolehandler)
  * [INT_OpportunityContactRoleHandler_TEST](#int-opportunitycontactrolehandler-test)
  * [INT_TestDataFactory](#int-testdatafactory)
- [Apex Triggers](#apex-triggers)
  * [INT_Interaction.trigger](#int-interactiontrigger)
  * [INT_InteractionMapping.trigger](#int-interactionmappingtrigger)
- [Custom Objects](#custom-objects)

# Apex Classes
## INT_InteractionMappingService
Copies data from Interactions to specified Objects based on Interaction
Mappings
## INT_InteractionMappingService_TEST
Test class for the INT_InteractionMapping Service
## INT_InteractionProcessor
Main class for handling Interaction logic, processes Interaction data into related Objects:
* Insert/Convert Leads
* Upsert Opportunities
* Update Contacts
* Upsert Affiliations
* Upsert Campaign Members
## INT_InteractionProcessor_TEST
Test class for the INT_InteractionProcessor
## INT_OpportunityContactRoleHandler
Creates a Contact Role when an Opportunity is created with a value in the custom Contact lookup field. This allows standard Opportunity report types and Campaign Influence reports to work properly when an
Opportunity is associated to an individual (Contact) rather than an organization (Account).
## INT_OpportunityContactRoleHandler_TEST
Test class for the INT_OpportunityContactRoleHandler
## INT_TestDataFactory
Creates test data for Apex Unit Tests
# Apex Triggers
## INT_Interaction.trigger
Calls the INT_InteractionProcessor class on “after insert” and “after
update” actions for Interaction records with a status of “New”
## INT_InteractionMapping.trigger
Ensures Interaction Mapping records created are valid, e.g. ensuring
First_Name__c is a valid field on the target Object to copy Interaction data to
# Custom Objects
* Interaction__c
* Interaction_Mapping__c
* Plan__c