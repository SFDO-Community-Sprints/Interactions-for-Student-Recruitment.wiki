Interactions can be used to update a single record through the Interactions Tab or through the delivered custom Actions. Interactions can also be used to load multiple records at once using a data import or integration tool. The following subsections reviews some of the best practices administrators should keep in mind when creating Interactions in mass either by manual data loading processes or integrations.

# Interaction Sources
Interaction Source is a field on Interactions that tracks the method used to create the record. The purpose of this field is different from Lead Source or Campaigns because it tracks more technical information about the source of the data and can be used to customize how Interaction fields are mapped using the Skip Mapping feature of Interaction Mapping records.

**Out-of-the-box, the fields (on both objects) contain the following values:**
* Manual Entry
* Purchase List
* Student Information System
* Webform

<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/Install_BestPractices_01.png" width="60%" alt="Interaction Sources 1"/><br>

***
<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/001_caution_icon.png" width="2%" alt="Caution Icon"/> **Note:** You can [LINK HERE] add your own values to match your business processes, but remember to add them to both Interaction Source on Interactions and Skip Mapping on Interaction Mappings.
***

## Using Interaction Source with Lead Source and Campaigns
Interaction Source can be used to report on the types of Interactions being created in the system for analysis or troubleshooting. For example, let’s say you have a student information system (SIS) you want to integrate with Salesforce that gathers data from a variety of different sources. 

The various sources are tracked in that system. So, within the SIS, some records were created because of a web form, others from applications, and still others from event registrations. When you load this data into Salesforce, you map these different source values to the Lead Source values and/or add Contacts and Leads to the appropriate source Campaigns.

But what about recording that all of these records ultimately came from the integration with the SIS?

This is where the Interaction Source field comes in with a value for ‘Student Information System.’ Now, you can report on all Interactions created from data in your SIS without losing the various sources of that data.

## Using Interaction Source with Interaction Mappings
The Interaction Source field and values can also be used to control some additional functionality provided through Interaction Mapping records. Each Interaction Mapping record has a “Skip Mapping” multi-select picklist with the same values as Interaction Source.

Any values you select in this picklist will allow the Interaction Processor (the custom code) to treat that Interaction Mapping record as if it is inactive, when an Interaction is created with the same value in Interaction Source. This is most useful when dealing with unreliable data sources.

For example, many universities receive purchase lists containing not only names but other data about potential students. These purchase lists can contain great information, but sometimes the data is messy. Maybe you’ve discovered the Salutation field is often wrong on a purchase list you routinely load, and you don’t want it to overwrite the Contact’s Salutation field in Salesforce every time the list is loaded.

However, you still want the data to write to the Interaction record so it can be added later, if desired, or included in Interaction reports. To achieve this, simply find the Salutation field’s Interaction Mapping record and update the Skip Mapping field to include ‘Purchase List,’. The Salutation field can now be included on the Interaction record, but the Contact‘s field will not be updated from Interactions with an Interaction Source of ‘Purchase List.’

<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/Install_BestPractices_02.png" width="80%" alt="Interaction Sources 2"/><br>

See the [LINK HERE] Interaction Mappings sections of this guide and visit the other documentation for more information about Skip Mapping and other Interaction Mapping functionality.

## Adding Interaction Source Values
**Add or remove Interaction Source values as needed by using the following steps:**
1. Go to **Setup > Object Manager > Interaction > Fields & Relationships**
2. Find the “Interaction Source” field and click on the linked name to view the current values
3. Select the **New** button in the Values section to add your values and **Save**
4. Click the **Del** link next to any value(s) you want to remove
5. Select the **Reorder** button to update the order of the values
6. Go to **Setup > Object Manager > Interaction Mapping > Fields & Relationships**
7. Find the “Skip Mapping” field and click on the linked name to view the current values
8. Click the **New** button in the Values section to add your values and **Save**
9. Click the **Del** link next to any values you want to remove
10. Select the **Reorder** button to update the order of the values (it is recommended that the order for both fields be the same for consistency)

***
**Best Practice Nugget:** Remember, if you are adding a value or values to the “Interaction Source” field on Interactions, you should always also add it to the “Skip Mapping” field on Interaction Mappings and vice versa.
***

# Loading with an Integration Tool
Creating Interaction records with an integration tool is very similar to creating them manually using the Salesforce API. First, you will need to identify the tool you want to use. 

**Here are a few options:**
* Salesforce Data Import Wizard
* Salesforce Data Loader
* Developer Console
* Other AppExchange apps for integration

Next, setup the tool you selected to create Interaction records and map the fields from the source to Interaction fields. For tools like the Salesforce Data Import Wizard or Salesforce Data Loader, this most likely means mapping the columns from your CSV file to Interaction fields.

Confirm you have mapped all fields required to match to existing Leads and Contacts and to create Contacts. By default, this means First Name, Last Name and Email. If you have customized required fields or duplicate management, those customizations should be considered.

And don’t forget about Interaction Source! Include a column or setting to default Interaction Source to a value representing the data load to make it easier to report on the records once they are created.

# Best Practices - Creating Interactions Manually
A new Interaction can be quickly created for an existing Lead, Contact, or Opportunity using a custom Interaction creation Action on the Lead, Contact, or Opportunity, respectively. Additionally, a custom Interaction creation Action is included in the package for the Campaign object and as a Global Action.

# Overview of Custom Actions
**The Interaction Package includes five Actions:**
* Lead Interaction Action
* Contact Interaction Action
* Opportunity Interaction Action
* Campaign Interaction Action
* Global Interaction Action

The object-specific actions are extremely useful when the end user (e.g. a recruiter) is speaking with a prospective student and has already found the individual in the system and needs to update their data. In that moment, the recruiter does not need to worry about determining which Opportunity to update or whether there are duplicate Leads or Contact records in the system. 

When the Interaction is created, the full process will run and any duplicate records found will be converted or merged automatically and any Opportunity, Affiliation, or Campaign Members will be updated or created.

Each action has a different layout with fields tailored to the use case of the object it lives on, as well as defaulted values for verifying or updating. Other values can be defaulted without including them on the layout. All of these custom action layouts can be customized to better match your business processes.

**There are several benefits to using actions and incorporating them into your business processes:**
* Displaying only fields that should be edited simplifies the record creation process for the user
* Fields that can be prefilled and should not be edited can be defaulted and hidden from the layout to further streamline the experience
* Displayed fields can also be prefilled, resulting in less clicks and giving users the opportunity to leave the defaulted values or update them as applicable
* You can require fields that should be filled out for that action’s use case that are not necessarily required every time an Interaction is created

***
**Best Practice Nugget:** To take full advantage of actions, remove the **New** button from the Interaction related lists on Lead, Contact, and Opportunity. This will prevent users from creating Interactions from records unless they use one of the actions. They would still be able to create an Interaction from the Interactions Tab.
***

# Lead Interaction Action
The Lead action defaults fields from the Lead that have values, except for picklist fields, which are not supported. The Lead action can be launched from the Lead using the “New Interaction” button in the top right of the record. See the [LINK HERE] Updating Lead Layouts section if you do not see this button.

<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/Install_BestPractices_03.png" width="90%" alt="Lead Interaction Action 1"/><br>

**The Lead fields defaulted and displayed in the action for the out-of-the-box package are shown in this example:**

Note that picklist fields cannot be predefined based on the existing record’s value, as that is not currently supported in Salesforce. Unless “Insert Null” is selected on the corresponding Interaction Mapping record, leaving these fields blank (--None--) will not push in blank values to the target fields if they are already populated.

Picklist fields can only be defaulted to a specific value. Be sure to take care when predefining picklist fields.

Vote on [this Idea](https://success.salesforce.com/ideaView?id=08730000000Df0HAAS) to expand the predefined field functionality in custom actions to include picklists!

<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/Install_BestPractices_04.png" width="80%" alt="Lead Interaction Action 2"/><br>

# Contact Interaction Action
The Contact action defaults fields from the Contact that have values, except for picklist fields, which are not supported. 

The Contact action can be launched from the Contact using the **New Interaction** button on the top right of the record. See [LINK HERE] Updating Contact Layouts if you do not see this button.

<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/Install_BestPractices_05.png" width="90%" alt="Contact Interaction Action 1"/><br>

The Contact fields defaulted and displayed in the action for the initial package are the same as the Lead fields (seen on the previous page) with the addition of two fields: “Additional Campaign” and “Additional Campaign Member Status.”

<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/Install_BestPractices_06.png" width="60%" alt="Contact Interaction Action 2"/><br>

***
**Best Practice Mega-Nugget:** Note that, out-of-the-box, the Contact and Lead action layouts house quite a few fields that collect very different information, including bio/demo data, educational interest information and fields for creating an Affiliation and Campaign Members.

This is because end users may use Interactions from the Lead or Contact with the minimum data needed (e.g. Name and email) or they may need to fill out multiple points of data and create related records (e.g. an Opportunity via the educational interest information).

On the other hand, the Opportunity custom action (which you will see in the next section) includes only the fields which are most important for updating or creating new Opportunity, Affiliation, and Campaign Members quickly.

The Campaign custom action includes the minimum bio/demo fields needed to create a Campaign Member as well as the fields needed for updating or creating a new Opportunity or Affiliation.

The Global custom action includes the same fields as the Lead and Contact custom action layouts.
***

# Opportunity Interaction Action
The Opportunity action defaults fields from the Opportunity and associated Contact that have values, except for picklist fields, which are not supported. Many of the Contact fields are defaulted and not displayed to provide a more streamlined experience, as mentioned in the Best Practice Mega-Nugget above. If users need to verify or update Contact fields, the Contact-specific action should be used instead. 

The Opportunity action can be launched from the Opportunity using the **New Interaction** button on the top right of the record. See the [LINK HERE] Update Object Page Layouts section if you are using an Opportunity page layout that was not included in the package and do not see the button.

<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/Install_BestPractices_07.png" width="90%" alt="Opportunity Interaction Action 1"/><br>

The Opportunity fields defaulted and displayed in the action for the initial package are shown in this example:

<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/Install_BestPractices_08.png" width="50%" alt="Opportunity Interaction Action 2"/><br>

# Campaign Interaction Action
The Campaign action can be launched from the Campaign using the **New Interaction** button on the top right of the record. See the [LINK HERE] Updating Campaign Layouts section if you do not see this button.

<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/Install_BestPractices_09.png" width="90%" alt="Campaign Interaction Action 1"/><br>

The Campaign action only defaults the Campaign from which the button was clicked from and is shown in this example:

<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/Install_BestPractices_10.png" width="50%" alt="Campaign Interaction Action 2"/><br>

# Global Interaction Action
The Global Interaction Action can be used to create an Interaction from any screen. This is helpful when logging an Interaction for a new individual. 

**Users should complete the following steps to use this action:**
* Search for an existing Contact using the global search bar
* If no existing Contact can be found, click the Global Action menu and select **New Interaction**. See [LINK HERE] Navigating the Interactions App if you do not see this button.

<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/Install_BestPractices_11.png" width="90%" alt="Global Interaction Action 1"/><br>

The action will appear in the bottom right corner of the user’s screen where they can fill it out or view it as a pop-up, like the pop-ups on Lead, Contact, Opportunity and Campaign that you have seen on previous pages:

<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/Install_BestPractices_12.png" width="50%" alt="Global Interaction Action 2"/><br>

# Customizing Action Layouts
You can add or remove fields from the layout and update default values on actions to better meet your business processes. 

**These are the steps you would follow to customize the Contact Interaction Action’s layout and predefined field options:**
1. Go to **Setup > Object Manager > Contact > Buttons, Links, and Actions**
2. Find the **New Interaction** action and click on the linked name to open it

<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/Install_BestPractices_13.png" width="80%" alt="Customizing Action Layouts 1"/><br>

3. To add a default value for a field, click **New** in the Predefined Field Values section, or edit an existing field’s predefined settings by clicking the **Edit** link next to the field you want to update

<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/Install_BestPractices_14.png" width="70%" alt="Customizing Action Layouts 2"/><br>

4. Picklist fields can only be defaulted to a specific value from that picklist. Actions do not currently support using a formula to set the value

<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/Install_BestPractices_15.png" width="60%" alt="Customizing Action Layouts 3"/><br>

***
<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/001_caution_icon.png" width="2%" alt="Caution Icon"/> **Note:** Vote on [this Idea](https://success.salesforce.com/ideaView?id=08730000000Df0HAAS) to expand the predefined functionality in custom actions to include picklists!
***

5. Text fields can be defaulted using a formula, such as the one below where Interaction Birthdate is defaulted to whatever value is in the Birthdate field on the Contact

<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/Install_BestPractices_16.png" width="60%" alt="Customizing Action Layouts 4"/><br>

6. Update the custom action’s layout using the **Edit Layout** button on the main action page

<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/Install_BestPractices_17.png" width="80%" alt="Customizing Action Layouts 5"/><br>

* Drag fields from the palette to the desired position, remove fields by dragging them back to the palette

<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/Install_BestPractices_18.png" width="50%" alt="Customizing Action Layouts 6"/><br>

* Additionally, mark fields as “Read-Only” or “Required” by hovering over the field and clicking the wrench icon to select these options

<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/Install_BestPractices_19.png" width="50%" alt="Customizing Action Layouts 7"/><br>

7. Remember to always **Save** your changes!

***
<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/001_caution_icon.png" width="2%" alt="Caution Icon"/> **Note:** Use these same steps to edit the other object-specific actions by going to **Setup > Object Manager > [Object] > Buttons, Links, and Actions**, then editing the “New Interaction” action.

Use these same steps to edit the Global action by going to **Setup > User Interface > Global Actions > Global Actions**, then editing the “New Interaction” action.
***
