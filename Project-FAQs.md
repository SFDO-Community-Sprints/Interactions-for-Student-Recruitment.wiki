# Table of Contents
- [What is the Interactions for Student Recruitment Project?](#what-is-the-interactions-for-student-recruitment-project)
- [What are interactions?](#what-are-interactions)
- [Are Interactions a part of EDA?](#are-interactions-a-part-of-eda)
- [Is EDA required for the Interactions package?](#is-eda-required-for-the-interactions-package)
- [Does the package work with Lightning?](#does-the-package-work-with-lightning)
- [How customizable is the package?](#how-customizable-is-the-package)
- [Can I use the package in a highly-customized org with multiple apps and custom code?](#can-i-use-the-package-in-a-highly-customized-org-with-multiple-apps-and-custom-code)
- [How can I get more involved with the development of this project?](#how-can-i-get-more-involved-with-the-development-of-this-project)

# What is the Interactions for Student Recruitment Project?
It all started with University of Miami (UM)’s vision to take the lessons they learned and solutions they built with partners to help other universities recruit in Salesforce. UM was awarded a Salesforce.org technology innovation grant in 2016 to package an open source solution that extends the Education Data Architecture (EDA) for student recruitment. The grant project also includes technical, implementation, user and learning guides as well as other helpful resources. Many groups have been involved in this project, including Salesforce.org, higher education partners, and other higher education institutions. We welcome your feedback and participation, join our Chatter Group ([Interactions Community Project](https://powerofus.force.com/_ui/core/chatter/groups/GroupProfilePage?g=0F9800000008jcN)) and get involved!

# What are interactions?
Interactions is a custom object that is the centerpiece of the Interactions for Student Recruitment package and a way for universities to keep track of every point of contact a prospective student has had with them. But that’s not all. These records come with powerful custom code to make admins’ and users’ lives much easier. Just by logging a single Interaction, the code looks for existing Lead and/or Contact records to prevent duplicates, converts an existing Lead (if there is one) or updates the existing Contact, creates a new Contact (if no record exist), and creates/updates related records, such as Opportunities, Campaign Members and Affiliations (a HEDA Account Record Type). Interaction records can be created manually by recruiters when a student reaches out to them directly or they can be used as a staging table for mass uploads and integrations. This flexibility makes Interactions all the more powerful and customizable to the individual university’s requirements.

# Are Interactions a part of EDA?
The Interactions package is not a built-in part of EDA, although it does make use of some the EDA architecture. The Interactions package is an open-source package that works best in Enterprise Edition orgs with EDA already installed. Interactions leverage EDA features such as Affiliations, the EDA Term object, and more to provide a transition from recruitment records to current student records using EDA on Salesforce.

# Is EDA required for the Interactions package?
No, EDA is not a requirement for the Interactions package. However, it is recommended to use Interactions in an Enterprise Edition org that has EDA installed. Configuration pre- and post-installation is far less cumbersome with EDA as a base because the package was created with the intention of using the EDA architecture, and there are features of the package that are very much EDA specific (i.e. Affiliations). If you wish to implement Interactions without EDA, we recommend reading through the [Installation & Configuration Guide](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/wiki/Installation-&-Configuration-Guide), as well as the Technical Implementation Guide carefully so you are aware of exactly what features of the package are EDA-specific and will need to be customized.

# Does the package work with Lightning?
Yes! Many features of the package were built to leverage much of the Lightning UI, including custom Lightning actions, Opportunity pipeline stages, and more. The Interactions app itself is actually a Lightning console app, keeping records in context of each other without having to open multiple browser tabs.

# How customizable is the package?
Very customizable! It is a downloadable unmanaged package and the open-source code is available on GitHub. We wanted to create a product that could be leveraged by any university regardless of their size or difference in requirements. Out-of-the-box, we include features such as two Opportunity data models (Centralized vs. Decentralized recruiting) as well as the ability to easily add field mappings for new or existing fields on Interactions, called Interaction Mappings.

# Can I use the package in a highly-customized org with multiple apps and custom code?
Yes. Since it is implemented as an unmanaged package, or by using the open-source code on GitHub, the package should fit into most orgs regardless of the existing customizations. We recommend reading through the [Installation & Configuration Guide](https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/wiki/Installation-&-Configuration-Guide) as well as having a developer look through the Technical Implementation Guide to determine if it is a good fit for your existing org.

# How can I get more involved with the development of this project?
By being a part of the [Interactions Community Project](https://powerofus.force.com/_ui/core/chatter/groups/GroupProfilePage?g=0F9800000008jcN) Chatter group and visiting our [GitHub repository](https://github.com/SalesforceFoundation/Interactions-for-Student-Recruitment). The open-source code as well as all documentation and implementation resources are located in the GitHub repository. We are excited to provide a community solution for student recruitment that will help all universities excel in their recruitment efforts. We are always open to feedback and suggestions on how to make this package the best that it can be. So give us your thoughts!
