## Table of Contents
* [Unit 2.1: Get Started with Opportunities for Recruitment](#unit-21-get-started-with-opportunities-for-recruitment)
  * [Learning Objectives](#learning-objectives)
  * [Connect with Prospects and Applicants](#connect-with-prospects-and-applicants)
  * [Designing Opportunities for Recruitment](#designing-opportunities-for-recruitment)
  * [Opportunity Lifecycle](#opportunity-lifecycle)
  * [Opportunity Record Types](#opportunity-record-types)
    * [Inquiry Opportunity](#inquiry-opportunity)
    * [Applicant Opportunity](#applicant-opportunity)
  * [Customize Stage on Opportunities and Interactions](#customize-stage-on-opportunities-and-interactions)
  * [Resources](#resources)

## Unit 2.1: Get Started with Opportunities for Recruitment

### Learning Objectives
After completing this unit, you’ll be able to:
* Describe the use of Opportunities for recruitment
* Name and describe the different recruitment models
* Customize the recruitment steps on Opportunities and Interactions
* Describe the different Opportunity Record Types and their uses

### Connect with Prospects and Applicants

Stella, Connected University’s system admin you met in the previous chapter, knows that an essential part of recruiting is connecting with prospects, understanding where they are coming from and what they are interested in, and giving them the information they need when they need it. That requires not only a solid communication plan, but plenty of good data.

CU has started down the path of collecting and storing more data, and structuring that data so it can be used to communicate effectively, understand their prospects, and make their processes more efficient. They are using Interactions for Student Recruitment to track the way data is coming in and automate where that data ends up in Salesforce and the recruiters are loving it.

However, Interactions do more than stage data so it can be sent to other areas of Salesforce. It also provides a starting point for universities like CU who know what Salesforce is capable of and want to expand their recruitment practices, but don’t know where to start. Stella wants to find out more about how Opportunities are used in Interactions for Student Recruitment so she can continue to help the recruiters at CU make meaningful relationships with their prospects and applicants.

**The recruiters are looking for the ability to:**
* Generate more prospects and differentiate those who have a higher level of interest from those who have yet to raise their hand
* Track a prospect’s interest in a plan and term
* Move prospects through a standard process with well-defined goals
* Create multiple standard recruitment processes for different types of students or departments
* Help manage their communications while still providing personable service
* Collect more and better data to help their marketing teams understand which strategies are
working to bring in the best students

To do this, Stella is looking at these main functions offered through the Sales Cloud:

|                 |                                                                                                                                                                        |
|-----------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Leads           | Individuals who may be interested but have not raised their hands                                                                                                      |
| Contacts        | Individuals who have raised their hands, or have another type of relationship with the university, like a parent or high school counselor                              |
| Opportunities   | The prospect’s interest in a plan and term, from point of inquiry to student                                                                                           |
| Sales Processes | A set of stages an Opportunity is moved through to achieve a goal for that recruitment process                                                                         |
| Email Templates | Emails that are shareable across departments and contain merge fields to help manage one-to-one communication                                                          |
| Lead Source     | A set of values to track how data enters the system at the point of Lead, Contact, and Opportunity creation                                                            |
| Campaigns       | A marketing or recruitment strategy such as an email blast, campus visit, or college fair, that tracks the Leads and Contacts reached and the Opportunities influenced |

**Use these Trailhead resources to learn more about the Sales Cloud:**
* [Sales Cloud Platform: Quick Look](https://trailhead.salesforce.com/en/content/learn/modules/sales-cloud-platform-quick-look)
* [Accounts & Contacts](https://trailhead.salesforce.com/en/content/learn/modules/accounts_contacts_lightning_experience)
* [Leads & Opportunities](https://trailhead.salesforce.com/en/content/learn/modules/leads_opportunities_lightning_experience)

### Designing Opportunities for Recruitment

Connected University will be using Opportunities to track a prospect’s unique interest in the University, but what does that mean? That depends on the admissions department! Let’s talk about some common recruit- ment processes applied by CU.

When it comes to undergraduate prospects, their interest is in the undergraduate-level majors starting in a defined term. An undergraduate student who wants to start school next September may have their educational career mapped out, but they don’t need to. They may inquire about various majors such as business, psychology, and English, but they ultimately submit a general application to the Undergraduate Admissions department for a certain term. This is called centralized recruiting because an applicant need not apply for each major of interest.

Admission to graduate programs at CU function a little differently. Prospects that are interested in a specific graduate-level program starting in a defined term must submit an application for the specific degree they wish to pursue. A graduate prospect who wants to start school next September may be interested in an MBA as well as an English MA degree. The recruitment and admissions processes for these programs are managed by different teams and departments in different schools, so the prospect’s interest must be tracked separately. When it comes time to apply, the prospect will apply for each program of interest, because graduate admissions follows a decentralized recruitment model.

So, what makes an Opportunity unique in each model?

| Career        | Model Used          | Opportunity Key Concatenation  |
|---------------|---------------------|--------------------------------|
| Undergraduate | Centralized Model   | Prospect + Level + Term        |
| Graduate      | Decentralized Model | Prospect + Level + Plan + Term |

If an undergraduate’s major of interest changes for the same Term, their undergraduate Opportunity will be updated to reflect that change; but if a graduate’s program of interest changes for the same Term, a new graduate-level Opportunity will be created.

Stella now understands what makes an Opportunity unique, but what steps does it follow? Let’s look at how she has defined the general Opportunity lifecycle from inquiry to applicant to enrollment.

#### Opportunity Lifecycle

![Opportunity Lifecycle](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/lg_unit_2.1a.png)

If we translate the diagram directly to Salesforce, the Inquiry Opportunity section becomes three Stages in an Inquiry Sales Process, with the end goal of “Start Application,” and the Applicant Opportunity section be- comes five Stages in an Applicant Sales Process, with the end goal of “Enroll.”

Undergraduate and graduate admissions processes probably include different steps, so they may want their own Sales Processes and Stages. That can be done as well, but for now we’re going to focus this standard model.

### Opportunity Record Types

When you look at the Opportunity Lifecycle diagram above, you may wonder why it is separated into two paths: inquiry and applicant. There are several benefits to this:
1. Defining clear, easy-to-manage goals
2. Reporting on and automating customized processes
3. Defining different required fields
4. Using different page layouts for the fields available
5. Listing different picklist values in fields used for both inquiries and applicants
6. Security to prevent Stage changes or field editing for certain types of Opportunities

Interactions for Student Recruitment includes Opportunity Page Layouts tailored to Inquiry-level Opportunities and Applicant-level Opportunities. Stella followed the steps in Interactions for Student Recruitment’s installation guide and has created two Opportunity Sales Processes and Record Types to take advantage of the Page Layouts included in the package and meet the needs of the recruiters.

#### Inquiry Opportunity

The Inquiry Opportunity’s compact layout displays the Recruitment Plan, and the Stages range from Inquired to Applied.

![Inquiry Opportunity](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/lg_unit_2.1b.png)

#### Applicant Opportunity

![Applicant Opportunity](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/lg_unit_2.1c.png)

The Applicant Opportunity’s compact layout displays the Academic Plan, and the Stages range from Applied to Enrolled.

These stages, sales processes, and page layouts have helped CU jump into using Opportunities, but they can all be further customized to fit specific needs.

### Customize Stage on Opportunities and Interactions

Stella receives a request from the recruiters to add a new Applicant-level Stage to Opportunities. Follow along with her as she adds the new Stage:
1. Go to Setup > Object Manager > Opportunity > Fields & Relationships and click on the Stage field.
2. Scroll down to Opportunity Stages Picklist Values and select “New”
3. Add your new Stage Name and Type. Probability is a static percentage that can be used in
reporting. Forecast Category is also used for reporting. Select which Sales Processes the Stage should be added to, and save.

![StageName and Type](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/lg_unit_2.1d.png)

4. Reorder the Stages if needed by selecting “Reorder” and moving the values around.

Next, she much update the Stage values on the Interactions object, so the value she added can be used: 1. Go to Setup > Object Manager > Interaction > Field & Relationships and click on the
Opportunity Stage field.
2. Scroll down to Picklist Values and select “New”
3. Add your new Stage and save.
4. Reorder the Stage values by selecting “Reorder.” Highlight one or more values and move them
using the Up and Down buttons on the right, then save.

![Reordering StageNames](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/lg_unit_2.1e.png)

Now that Stella understands why Opportunities can be used for recruitment, what an Opportunity represents, how to design them, and how to customize them, she wants to take a closer look at Interactions’ native Opportunity matching to learn how she can customize the matching process. Join her in the next unit to learn more about Opportunity matching and the different recruitment models.

### Resources
* [Interactions User Guide](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/wiki/User-Guide)
* [Lightning Experience for Sales Trailhead Module](https://trailhead.salesforce.com/en/content/learn/modules/sales_admin_salesforce_sales_process_and_you)