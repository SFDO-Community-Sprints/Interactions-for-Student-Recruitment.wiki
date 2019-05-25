- [Using a Different App](#using-a-different-app)
  * [Add the Custom Global Action](#add-the-custom-global-action)

The delivered Interactions App is a Lightning Console App. See the screenshot below for a quick look at navigating this type of app. To learn more about Lightning Consoles, visit the Salesforce Help documentation for [Salesforce Consoles](https://help.salesforce.com/articleView?id=console_lex_intro.htm&language=en_US&type=0).

<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/Install_NavigatingtheInteractionsApp_01.png" width="100%" alt="Navigating the Interactions App 1"/>

The Interactions App has the following items (tabs) to select from:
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

<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/Install_NavigatingtheInteractionsApp_02.png" width="25%" alt="Navigating the Interactions App 2"/>

You will also notice that several object List Views have been added. To view the complete set of List Views delivered by Interactions for Student Recruitment, see the [Data Dictionary](https://github.com/SalesforceFoundation/Interactions-for-Student-Recruitment/blob/master/Data%20Dictionary%20-%20Interactions%20for%20Student%20Recruitment.xlsx).

***
<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/001_caution_icon.png" width="2%" alt="Caution Icon"/> **Note:** The custom Global Action **New Interaction** is included in the Interactions App. If you do not see this Action, follow the steps in the next section to add it.
***

# Using a Different App
Although Interactions for Student Recruitment comes with its own app, you are not required to use it. You can create your own recruitment app or simply add features of Interactions for Student Recruitment to an existing app. 

**If you choose to create your own or add to an existing app, we recommend at least including the following tabs:**
* Interactions
* Opportunities
* Accounts
* Campaigns
* Affiliations
* Plans
* Terms
* Interaction Mappings

You will also want to include the **New Interaction** custom Global Action to the Global Publisher Layout. Follow the steps on the following pages to add the Global Action.

## Add the Custom Global Action:
1. Go to **Setup > User Interface > Global Actions > Publisher Layouts**
2. Select the **Edit** link next to Global Layout (or whichever publisher layout you wish to update)

<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/Install_NavigatingtheInteractionsApp_03.png" width="70%" alt="Navigating the Interactions App 3"/>

3. In the Quick Actions section of the Global Layout editor palette, drag the “New Interaction” action to a place in the Quick Actions in the Salesforce Classic Publisher section

<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/Install_NavigatingtheInteractionsApp_04.png" width="70%" alt="Navigating the Interactions App 4"/>

4. In the Salesforce1 & Lightning Actions section of the Global Layout editor palette, drag the “New Interaction” action to a place in the Salesforce1 & Lightning Experience Actions section:

<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/Install_NavigatingtheInteractionsApp_05.png" width="70%" alt="Navigating the Interactions App 5"/>

5. Click the **Save** button to save your changes
6. Click **Publisher Layout Assignment** to update the assignment of Publisher Layouts by user Profile
