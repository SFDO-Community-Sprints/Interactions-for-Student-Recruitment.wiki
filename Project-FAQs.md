# Table of Contents
- [General FAQs](#general-faqs)
  * [Does Interactions work with Lightning?](#does-interactions-work-with-lightning)
  * [I know Interactions works with EDA, but is EDA required?](#i-know-interactions-works-with-eda--but-is-eda-required)
  * [Does Interactions work with Person Accounts?](#does-interactions-work-with-person-accounts)
  * [Our Salesforce org is highly-customized with objects, packages, apps, and code. Can we use Interactions?](#our-salesforce-org-is-highly-customized-with-objects--packages--apps--and-code-can-we-use-interactions)
- [Installation and Setup FAQs](#installation-and-setup-faqs)
  * [How do I install Interactions?](#how-do-i-install-interactions)
  * [Can I Install Interactions in a Developer or Sandbox org?](#can-i-install-interactions-in-a-developer-or-sandbox-org)
  * [Can I install Interactions into an org that has the Nonprofit Success Pack (NPSP)?](#can-i-install-interactions-into-an-org-that-has-the-nonprofit-success-pack-npsp)
  * [How customizable is the Interactions Package?](#how-customizable-is-the-interactions-package)
  * [Do I have to use the Interactions app?](#do-i-have-to-use-the-interactions-app)
  * [If I don’t want to use certain fields or objects, can I remove them?](#if-i-don-t-want-to-use-certain-fields-or-objects--can-i-remove-them)
  * [Interactions doesn’t have some of the fields or objects our organization needs. Can we add them?](#interactions-doesn-t-have-some-of-the-fields-or-objects-our-organization-needs-can-we-add-them)
  * [Can I customize the Opportunity Stages?](#can-i-customize-the-opportunity-stages)
  * [How do I ensure users only see the data they should?](#how-do-i-ensure-users-only-see-the-data-they-should)
- [Integration FAQs](#integration-faqs)
  * [Can data be imported in bulk to Interactions as part of an integration process?](#can-data-be-imported-in-bulk-to-interactions-as-part-of-an-integration-process)
  * [Our organization has an existing system of record. Can we use it with Interactions?](#our-organization-has-an-existing-system-of-record-can-we-use-it-with-interactions)
- [Architecture and Data FAQs](#architecture-and-data-faqs)
  * [Why does Interactions use EDA instead of all custom objects and processes?](#why-does-interactions-use-eda-instead-of-all-custom-objects-and-processes)
  * [What are Interaction Mappings used for?](#what-are-interaction-mappings-used-for)
  * [What is the difference between Recruitment Interest and Academic Interest?](#what-is-the-difference-between-recruitment-interest-and-academic-interest)
  * [What are the Campaign and Additional Campaign fields on Interaction used for?](#what-are-the-campaign-and-additional-campaign-fields-on-interaction-used-for)
  * [How does Interactions prevent duplicates?](#how-does-interactions-prevent-duplicates)
  * [What is re-processing?](#what-is-re-processing)

# General FAQs
## Does Interactions work with Lightning?
Yes. It is expected you will use Lightning, but it is not required. The provided App is a Lightning Console app, but everything can be done in Classic as well.

## I know Interactions works with EDA, but is EDA required?
For the standard Interactions package – yes, EDA must be installed first. Interactions leverages the EDA One-to-one Contact to Account model and Affiliations, Terms, and EDA Account record types. Interactions can be used without EDA, but the open-source code must be downloaded and edited by a developer to remove references to EDA fields and objects first.

## Does Interactions work with Person Accounts?
Interactions does not support Person Accounts, but you can install it in an org with Person Accounts enabled.

## Our Salesforce org is highly-customized with objects, packages, apps, and code. Can we use Interactions?
Yes. Since it is implemented as an unmanaged package or by using the open-source code on GitHub, it can be customized to work in most orgs. We recommend reading through the [Installation & Configuration Guide](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/wiki/Installation-&-Configuration-Guide) as well as having a developer look through the Technical Implementation Guide to determine if it fits in your existing org.

# Installation and Setup FAQs
## How do I install Interactions?
Go to the [Interactions for Student Recruitment](https://github.com/SalesforceFoundation/Interactions-for-Student-Recruitment#installation) GitHub page and click on the “Install in a Sandbox” or “Install in a Production or Developer Org” links in the ReadMe file. Then, follow the instructions in our [Installation & Configuration Guide](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/wiki/Installation-&-Configuration-Guide).

## Can I Install Interactions in a Developer or Sandbox org?
Yes – if EDA is installed first, the standard Interactions package can be installed in a Production, Developer, or Sandbox org. If you are not using EDA, you can still install Interactions in any of these orgs, but you will need to modify the package in GitHub to remove any reference to EDA objects first.

## Can I install Interactions into an org that has the Nonprofit Success Pack (NPSP)?
Because Interactions for Student Recruitment uses the Education Data Architecture (EDA) as a base, it is not recommended to install Interactions and NPSP in the same org. See the [EDA FAQ](https://powerofus.force.com/articles/Resource/Higher-Education-Data-Architecture-FAQ) page for this recommendation.

## How customizable is the Interactions Package?
The package is unmanaged, and the open-source code is available on GitHub, so it is very customizable and open to community collaboration! View the [Interactions for Student Recruitment](https://github.com/SalesforceFoundation/Interactions-for-Student-Recruitment) GitHub repository and [Power of Us Chatter Group](https://powerofus.force.com/_ui/core/chatter/groups/GroupProfilePage?g=0F9800000008jcN) for the Interactions Package.

## Do I have to use the Interactions app?
No. You can add the tabs you need to one of your existing apps or create a new custom app. Remember, because this is an unmanaged package, you can also edit the Interactions app that comes out-of-the-box to match your recruitment processes.

## If I don’t want to use certain fields or objects, can I remove them?
Yes. This package is unmanaged, and any fields or objects that do not directly reference EDA can be deleted or edited. Please read all the provided Interactions documentation before removing or editing fields to be certain you understand how those changes will affect the processes.

## Interactions doesn’t have some of the fields or objects our organization needs. Can we add them?
Yes. To add fields, just create the fields on the desired object as well as the Interactions object, then create the applicable Interaction Mapping records to connect them. Adding objects will require additional Apex coding. See the Technical Implementation Guide for more information.

## Can I customize the Opportunity Stages?
Yes. The Opportunity Pipeline at both the Inquiry and Applicant level is fully customizable to match your recruitment business processes. Additionally, moving through these stages can be manual, automated (usually via integration) or a combination of the two!

## How do I ensure users only see the data they should?
Interactions is built inside of Salesforce, which has a very robust security model. Interactions will respect all Salesforce security and sharing settings. For more information on Salesforce security, see the Salesforce documentation covering this subject, beginning with this [Field-Level Security](https://developer.salesforce.com/docs/atlas.en-us.securityImplGuide.meta/securityImplGuide/admin_fls.htm) article.

# Integration FAQs
## Can data be imported in bulk to Interactions as part of an integration process?
Yes. Interactions will run in bulk. You can load data using Data Loader, Dataloader.io, Data Import Wizard, an existing solution available in the marketplace, or through a custom solution that connects with the Salesforce SOAP or REST APIs. We recommend testing in a sandbox first and cleaning the data prior to a load as much as possible. Please note that loading times will depend on any customizations that are made to the Interactions package as well as any preexisting Apex code, workflow, or other processes in your org.

## Our organization has an existing system of record. Can we use it with Interactions?
Yes. Interactions includes a unique external ID field called Constituent ID on the Lead, Contact, and Interaction objects you can use to store an ID from your SIS. This field is used in the basic duplicate management rules for matching records. You can bulk load data into Salesforce from your SIS like any other list load with the Interaction Source of “Student Information System” to track where this data came from for reporting and auditing.

# Architecture and Data FAQs
## Why does Interactions use EDA instead of all custom objects and processes?
Salesforce.org developed the Education Data Architecture (EDA) to provide a foundation for higher education using information gathered from their customers and industry leaders. This architecture includes objects and fields that are important to institutions as well as processes to manage the structure of the data, such as the “One to One” Account model. Rather than reinventing the wheel, Interactions leverages existing functionality offered by Salesforce wherever possible, including features such as Duplicate Management. This will also allow you to take advantage of updates from Salesforce as these features are expanded.

## What are Interaction Mappings used for?
The Interactions process was built to be click-configurable where possible to make it more manageable without sacrificing performance. Interaction Mappings allow you to add, edit, or delete mapped fields involved in the Interaction process without editing the Apex code. Read more about Interaction Mappings in the Technical Implementation Guide and the [Installation & Configuration Guide](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/wiki/Installation-&-Configuration-Guide).

## What is the difference between Recruitment Interest and Academic Interest?
Institutions often use general degrees for recruiting and marketing, but offer more specific degrees upon application, or as a declared major after enrollment. For example, a new inquiry may say they are interested in Accounting, but the academic degrees offered in this area include BBA, BSBA, and a special accelerated track. The custom object, Plans, in the Interactions package includes a Type field for differentiating between these marketing values and the actual degrees being offered (called Recruitment Interest and Academic Interest, respectively).

## What are the Campaign and Additional Campaign fields on Interaction used for?
Campaigns are a standard Salesforce object that can be used to track events, communication, or marketing efforts that influence a Lead, Contact, or Opportunity. The Campaign field on Interaction can be used to track the way data was received, such as at a specific event or tour. The Additional Campaign field on Interaction can be used to track data related to a specific marketing effort, such as an email blast that invited the individual to an event, or a flyer that encouraged them to sign up for a tour. The way these fields are used and campaigns are organized is entirely up to you. Both will result in the creation of a Campaign Member for that individual.

## How does Interactions prevent duplicates?
Interactions leverages standard Salesforce Duplicate Management functionality to reduce the possibility of duplicates. However, this method of duplicate prevention will depend on how you have designed your matching rules and how clean your data is. We recommend you test in a sandbox first, and always employ other methods of data cleansing before and after loading data into the system.

## What is re-processing?
By setting an Interaction’s status back to “New” from “Imported” or “Audit Required” and clicking Save, the Interaction Processor (code) runs for that Interaction as if it is a brand new record. Re-processing is primarily used in the moment to solve a manually-inputted error or when resolving “Audit Required” Interactions. Read the re-processing section of the Interactions User Guide for more information on re-processing Interactions.
