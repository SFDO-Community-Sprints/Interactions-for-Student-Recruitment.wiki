## Table of Contents
* [Unit 3.1 – Get Started with Campaigns for Recruitment](#unit-31--get-started-with-campaigns-for-recruitment)
  * [Campaigns, Interactions and Recruitment](#campaigns-interactions-and-recruitment)
    * [Campaigns and Interactions](#campaigns-and-interactions)
  * [Lead Sources for Recruitment](#lead-sources-for-recruitment)
    * [Create an Interaction with a Lead Source](#create-an-interaction-with-a-lead-source)
  * [Resources](#31-resources)

## Unit 3.1 – Get Started with Campaigns for Recruitment

### 3.1 Learning Objectives

After completing this module, you will be able to:
* Understand how Interactions leverage Campaign functionality
* List common Lead Sources and how they can help support recruitment efforts
* Update Lead Sources with Interactions
* Describe how Campaigns, Lead Sources, and Interactions are connected and can be
reported on

### Campaigns, Interactions and Recruitment

So far, we’ve seen how a system administrator can implement and customize Interactions for Student Recruitment as well as how the recruiters at CU are starting to use Interactions and Opportunities to manage their recruitment data and connect with students. In this chapter we will follow Carmen, a recruiter in the Under- graduate Admissions office at CU, as she learns how to leverage Salesforce’s native Campaign functionality for recruitment. But first, a little more about Campaigns.

Natively, campaigns are used to organize and track specific marketing efforts and hosted events. Whether it’s a web form on Connected University’s website or a campus tour event, Campaigns allow recruiters and marketers to give credit to the marketing efforts that were most successful in recruiting the best students by linking them with Opportunities, leveraging the standard Salesforce Campaign Influence functionality.

![Campaign Record Example](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/lg_unit_3.1a.png)

Campaign Influence can be used via the standard Primary Campaign Source field to give credit to the Campaign that brought the Opportunity in, or customize it to give credit to other Campaigns. To learn more about customizing Campaign Influence on Opportunities, visit the [Track the Opportunities Your Campaigns Bring In](https://help.salesforce.com/articleView?id=campaigns_influence_customizable_intro.htm&type=5) article in Salesforce Help.

Additionally, Campaigns use statuses to track a prospect’s relationship with a Campaign. Carmen, along with other recruiters at CU, want to use these statuses to trigger automatic emails such as event reminders or email blasts to communicate with the Leads or Contacts in the Campaign. They also want to use the statuses for reporting to observe how multiple Campaigns are doing on a single report.

#### Campaigns and Interactions

Interaction records have two lookup fields for Campaign in the Campaign Information section: one for the main Campaign source and the other for an Additional Campaign source. If a student clicks on an ad and signs up for an event, Carmen wants Campaign Members created for both the ad Campaign and the event Campaign the prospect signed up for. By using two sets of fields, Interactions allows for the creation of both Campaign Memberships with distinct Campaign Member Statuses using a single Interaction record.

![Interaction Campaign Information Section](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/lg_unit_3.1b.png)

Interactions can also modify existing Campaign Members based on the prospect and Campaign. This could involve updating the Campaign Member Status or other custom fields that have been added to the Campaign Member record.

A custom identifier can be assigned to a Campaign for integration with a website or other database using the Campaign Reference ID field. If no value is added, the standard 18-digit Salesforce ID will be used instead. The Campaign Reference ID on Interactions allows system admins to identify the Campaign using the custom field instead of populating the Campaign lookup field. The Campaign Key field on Interactions displays the value the process will use to find the Campaign based on the Campaign or Campaign Reference ID.

### Lead Sources for Recruitment

Campaigns provide a lot of source information, but what about tracking other sources that may not require a Campaign, such as when a student walks into an admissions office for more information? That is where the Lead Source field comes in to play. The Lead Source field on the Contact and Opportunity records display the Lead Source from the latest Interaction logged for the Contact and/or Opportunity. The Lead Source of the first Interaction that led to the creation of an Opportunity populates the First Inquiry Source field on the Opportunity to track the original Lead Source of the record.

![Interactions Source Information](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/lg_unit_3.1c.png)

#### Create an Interaction with a Lead Source

Shannon Jones is a high school student who has walked into CU’s Undergraduate Admissions department. She speaks to Carmen about her plans for applying to CU for the upcoming Fall semester and her interest in Marine Biology. Carmen logs an Interaction to mark that Shannon came into the office and creates an Op- portunity for her so she can continue to communicate with her and help her through the application process. Follow the steps below to log the Interaction for Shannon:
1. Click on the Global Action menu (+)
2. Select New Interaction
3. Fill in the details for Shannon Jones. Specifically include...
a. Her first and last name: Shannon Jones
b. An email address
c. A Lead Source of “Office Visit”
d. A Recruitment Program of “Bachelor – Marine Biology”
e. A Term of “Fall 2018”
4. Click the Save button
5. View Shannon’s Contact and Opportunity record
6. Note the Lead Source on both and the First Inquiry Source on the Opportunity

Carmen has created the records and tracked the necessary information for Shannon in just a few steps. Now she can focus on helping Shannon through the recruitment and application process knowing all the data needed for the marketing team and other Undergraduate Admissions recruiters is in Salesforce. Join us in the next unit as Carmen dives deeper into custom Campaign Member Statuses and reporting.

### 3.1 Resources
* [Interactions User Guide](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/wiki/User-Guide)
* [Interactions Installation and Configuration Guide](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/wiki/Installation-&-Configuration-Guide)
* [Interactions Technical Implementation Guide](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/wiki/Technical-Implementation-Guide)
* [Configure Campaign Influence Salesforce documentation](https://help.salesforce.com/articleView?id=campaigns_influence_setup.htm&type=5)
* [Add or create a new Lead Source Salesforce Knowledge article](https://help.salesforce.com/articleView?id=000321510&language=en_US&type=1&mode=1)