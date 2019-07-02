## Navigating the Interactions App
Once the Interactions Package is installed, there will be a new application available to you called “Interactions” you can select from the App Launcher (seen below). 

<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/02_userguide_cc.png" width="100%" /> 

The Interactions App is a Lightning Console Application. Below is a quick look at how to navigate this type of Lightning App:

<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/03_userguide_cc.jpg" width="100%" /> 

To learn more about Lightning Consoles, visit the Salesforce Help documentation for [Salesforce Consoles](https://help.salesforce.com/articleView?id=console_lex_intro.htm&language=en_US&type=0). The rest of this guide assumes that you have looked through the documentation and are aware of how to navigate a Lightning Console App.
Out-of-the-box, the Interactions App has the following items (tabs) to select from:
* Home
* Interactions
* Leads
* Contacts
* Opportunities
* Accounts
* Campaigns
* Affiliations
* Plans
* Terms
* Interaction Mappings
* Reports
* Dashboards
<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/04_userguide_cc.png" width="30%" /> 

***
<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/001_caution_icon.png" width="2%" alt="Caution Icon"/> **Note:** Users may not see all these tabs, depending on your level of access and profile customizations.
***
## Standard Objects Used
Before we get into the main features of the package, it is important to note the new fields on Salesforce Standard objects such as Contacts and Opportunities. We provide a quick definition of each Standard object before presenting the new fields. Refer to the table in the [Overview of the Interactions Package](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/wiki/Overview-of-Interactions-for-Student-Recruitment) for more information on each object.

### Contacts
Typically, Contacts are used in recruitment to represent a potential student who has reached out to your university in some way. Contacts are used solely to house bio/demographical information with minimal to no academic data on the Contact record. The only field added to Contacts is Constituent ID, which can be used as a unique external ID for integration or manual data loading purposes. It can also be used for Duplicate Matching rules. Reach out to your administrator to find out if and how this field is being used in your org.

### Opportunities
Opportunities are used as the primary recruitment records and the package leverages Salesforce’s standard Opportunity functionality such as stages. The added fields (listed on the next page) allow a recruiter to view a Contact’s first and current academic interest(s) for a particular term, quickly identify them as an inquiry or an applicant, and much more from a single Opportunity record.

