# Chapter 1 – Interaction Basics
## Unit 1.1: Get Started with Recruiting in Salesforce –  Higher Ed Recruitment Essentials
**Learning Objectives**
* Describe the recruitment lifecycle for one university, from inquiry to application to enrollment
* Describe the challenges and opportunities universities face in recruitment

Salesforce has been shaping the recruitment processes of higher education institutions for years. In this guide, we will follow the story of Connected University (CU), an institution looking for ways to improve the effectiveness and efficiency of their recruitment and admission teams.

### Meet Connected University (CU)
CU receives around 16,000 applications a year and has an annual enrollment of 10,000 students. The university offers over 60 bachelor’s degrees and 40 master’s degrees organized within schools and colleges that support both undergraduate and graduate students. Courses are offered during the spring and fall terms, with some options available in the summer. The graduate programs recruit year-round whereas the undergraduate recruitment team primarily focuses on recruiting for the traditional fall or spring semesters.
<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/lg_unit_1.1a.png" width="80%"/> 

CU, as a whole, collects around 100,000 inquiries from potential students every year from a vast variety of sources including event registrations, web form submissions, in-person office visits, and college assessment companies. The recruiters at CU must respond quickly to potential student’s requests for more information with personal, helpful and exciting information through methods that are convenient to these potential students. Keeping these requests in context of a potential student’s record helps recruiters to build meaningful rapport and ensure they are focusing on impressive prospects who are likely to enroll if admitted to the University.

Capturing accurate data is critical, but so is the ability to use it efficiently. This is where automation comes in to play, so CU’s recruiters can spend time on the most important aspects of building relationships with prospective students, like making sure they are matching the right student with the right program. Today’s potential students are looking for a university that is both modern and responsive as well as being able to help them reach their educational and personal goals.
 
CU’s recruitment and admission process includes several stages. The first step for any admissions team at CU is to reach out to prospects and confirm that they are truly interested in the University and the career or program they represent. Next, the individual recruiters endeavor to build-up their prospects’ excitement and interest by inviting them to events, providing them with personalized information, connecting them with faculty or alumni, and ultimately encouraging them to apply. These same recruiters then assist in the application process, helping applicants to gather and submit the necessary documents. Submitted applications then go through a review process and applicants who are admitted are asked to pay a deposit to confirm they will attend the University. After the deposits are received, the advising staff takes over and assists in the enrollment process for new students.
<img src="https://github.com/SFDO-Community/Interactions-for-Student-Recruitment/blob/master/Docs/IMG/lg_unit_1.1b.png" width="80%"/> 

This general process of prospect to applicant to student is the same throughout the University, but CU has very different application practices if potential students are applying for undergraduate versus graduate admission. Undergraduate student hopefuls submit one application for admission to CU and work with a single admissions team that supports all schools and colleges, while graduate student hopefuls apply to the degree program they wish to pursue within a school or college at CU and work with that specific school’s admissions team. This means that a potential graduate student could submit two applications to CU, one for an MBA program at the School of Business and another for an MA program at their School of Music. In comparison, a potential undergraduate student submits a single application to CU, regardless of their varied interests.

### CU’s Recruitment Challenges and Opportunities to Grow 

As you have seen, CU is looking for students who are great candidates for their programs, and are not only ready to learn and grow, but also excited to pursue their passions. Admissions teams need to build meaningful relationships with potential students to understand their goals, and encourage them to apply based on their unique needs and interests.

Until now, these teams at Connected University have tracked much of their work in silos using various tools (including post-it notes still!) and databases. But when potential students communicate with the university, they expect the representatives they reach to have a much deeper understanding of their history and status. In addition, although the University has an overarching recruitment and admissions process, there are some key distinctions for undergraduate versus graduate admission. Flexibility and the ability to give different teams the support and access to data they need is critical.

With this modernization in mind, the University is looking for ways to better provide the following:
* Access to a 360-degree view of potential students to support individually tailored recruiting
* Customized recruitment processes for the undergraduate and graduate departments
* Ability to share information across departments
* More relevant data for reporting
* Measurement of recruitment efforts throughout the University

Ultimately, CU is looking for a solution that is easy and comprehensive for recruiters as well as being simple for system administrators to implement and maintain.

# Where to Start? 
Due to the number of requests for information and applications that CU receives, the different recruiting processes across undergraduate and graduate programs, and their desire to remain current and efficient, CU’s stakeholders are on the hunt for an elegant and cohesive solution. To find a solution both easy to implement and use that is also industry-proven and meets all their requirements sounds like a monumental task, doesn’t it?

The good news is there are two tools available to help CU and all universities looking to revamp how they manage potential and current student data: Salesforce’s Education Data Architecture (EDA) and Interactions for Student Recruitment.
EDA forms a foundation to help colleges and universities leverage Salesforce for their unique needs through Higher-Ed based language, data modeling, and functionality including custom objects, fields, and Apex processes. It is a flexible framework that supports the use of Salesforce as a system of engagement within the current student lifecycle. Interactions for Student Recruitment focuses on delivering a data model and functionality to support recruitment by expanding on EDA’s framework and adding its own custom objects, fields, and Apex processes.

With the help of these products and the Salesforce platform, the stakeholders at CU know they can achieve their goals. Join us in the next unit as we follow CU’s new Salesforce system administrator, Stella, on her journey to learn how to transform Connected University’s recruitment processes using Salesforce, EDA, and Interactions for Student Recruitment.

# Unit 1.2: Get Started with Interactions
**Learning Objectives**

* Describe the benefits of managing recruitment data using Interactions
* List and describe the standard Salesforce and EDA objects and how they are used for recruitment
* Describe how the Interactions data model relates to the Salesforce and EDA data models
* Understand how the Interactions process leverages EDA

# How Interactions Can Help CU 
In the last unit, you met CU, a higher education institution that is ready to transform their recruitment using Salesforce, EDA, and Interactions for Student Recruitment. Now, meet Stella, the newest member of the Connected University family and their new Salesforce system administrator! Stella knows they need an innovative, strong, and flexible CRM tool to accomplish their needs and that Salesforce’s platform and EDA will deliver when it comes to current students. But will Interactions for Student Recruitment meet all their needs when it comes to recruitment?

Let’s take a look at the specific requirements Stella gathered from the teams that are most interested in adopting Salesforce for recruitment and how Interactions can fulfill each requirement.

**The ability to set up multiple recruitment processes**<br>
Stella is looking forward, and she knows the future is a campus-wide CRM. Granting the appropriate access to the same set of data to every department involved in recruitment increases efficiency, empowers employees, and provides a better experience for prospects, applicants, and students. Stella has also discovered that undergraduate and graduate recruitment processes vary greatly in terms of when they are recruiting and especially how they handle applications, as you saw in the previous unit. A flexible platform with the ability to meet both group’s needs is essential.

Through customizable matching keys for Opportunities, the central recruitment record where academic interest (and much more) is tracked, Interactions for Student Recruitment allow for different matching rules across undergraduate and graduate Opportunities while also leveraging all of the awesome baked-in functionality of Opportunities.

**A streamlined suspect to prospect to applicant process**<br>
Through documenting admissions team’s business processes at CU, Stella has realized that the teams treat names acquired through a purchase list very differently from individuals who have directly reached out to the University to request information. This is in part due to purchase list names, called ‘suspects’ by the admissions teams, have minimal data associated to them whereas data for individuals who “raise their hands”, called ‘prospects’, is much more informative about the potential student. Therefore, the teams usually send emails in mass to suspects and require more personalized communication to be sent to prospects. She also determines that there needs to be a process to convert suspect records to more robust records for prospects, including the ability to relate other records such as applications.

With Stella’s stellar Salesforce background, she decides that suspects most resemble Salesforce’s Leads object and individuals who have reached out to CU, prospects, are a good fit for Salesforce’s Contacts object. Further, she thinks Opportunities could be used as application records to take advantage of Opportunity’s native functionality. By automating Salesforce Lead Conversion and leveraging Opportunity Sales Processes, Interactions for Student Recruitment will allow Stella’s end-users (namely, recruiters) to use their time to their greatest advantage and give focus to the different populations they communicate with.

If your university’s business processes do not support the use of Leads, don’t fret! The use of Leads is not a requirement to use Interactions for Student Recruitment.

**Configurable duplicate prevention**<br>
Another pain point for the departments is data management. Multiple data sources and inconsistent business processes have created duplicate and data cleanliness issues for many of the recruitment teams. Interactions for Student Recruitment uses Salesforce’s native Duplicate Management features as well as custom record keys to enforce CU’s matching rules when loading and creating records manually.

**A simplified data loading process**<br>
Stella knows that when it comes to integrating other databases with Salesforce, bringing in web form responses, or loading information from events and purchase lists, simple but powerful is key. Interactions for Student Recruitment uses a custom object called Interactions (see what we did there?) as a staging table to directly write to Contact, Opportunity, Campaign Member, and Affiliation records. The package also includes easily-configurable field-to-field mapping from Interactions to these other objects via another custom object, Interaction Mappings. This means that Stella can connect whichever Salesforce-compatible integration or data loading tool she wishes to a single object, without having to edit or add complicated code or processes.

**User-friendly record creation and modification**<br>
While collecting these requirements, it is clear to Stella that admissions staff members want to focus on connecting with prospects and helping applicants, not entering data. But data is important! Interactions for Student Recruitment streamlines the data entry process by using customizable global and object-specific Actions. Object-specific Actions give the ability to create New Interactions from Leads, Contacts, Opportunities, and Campaigns, saving Stella’s end-users clicks, keeping records in context, and ensuring entered data ends up in the right place. Some of the fields even come pre-filled, so the recruiters don’t have to waste time re-typing information that is pre-existing on the various records.

