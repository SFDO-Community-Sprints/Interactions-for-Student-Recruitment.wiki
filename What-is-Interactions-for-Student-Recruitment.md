- [Why Use Interactions?](#why-use-interactions)
- [Overview of the Interactions Package](#overview-of-the-interactions-package)

Interactions for Student Recruitment is a kit for implementing a recruitment solution for universities by using Salesforce. The kit includes an unmanaged package (the Interactions Package), resource documents (such as this guide), and much more. This guide shows you the best practices of how to use the Interactions Package along with the Education Data Architecture (EDA) to match the right student with your university.

If you are not familiar with EDA, we recommend completing the [Manage Your Higher Ed Data with HEDA](https://trailhead.salesforce.com/en/trails/highered_heda) trail in Trailhead before proceeding.

# Why Use Interactions?
Emily is a recruiter for Graduate Business programs at Connected University (CU) where Salesforce is used to help recruit prospective students and manage their data. Emily manages recruiting for the Executive MBA program, which receives numerous requests for more information via phone, web submission, office visits, and more on a daily basis.

Since her administrators installed the Interactions Package, Emily has been better able to manage her prospective students’ data.

She can now:
* Quickly create and update records across multiple objects in Salesforce with much fewer clicks
* Identify prospects with the most interest in her program
* Track each prospect’s stage in the application process
* View current and historical academic interest information for a prospect from a single record

All these features give her the ability to streamline her marketing efforts toward potential students who are a good fit for her program and are most likely to apply and enroll, if admitted. So, what makes the Interactions Package so powerful for Emily and the other recruiters at Connected University?

You guessed it, Interactions!

Interactions is a custom object that is the centerpiece of the Interactions Package. Whether it’s coming to campus for a tour, requesting information online, or calling the office of admissions, Interaction records provide a log of every point of contact a prospective student has had with your university.

But that’s not all! These records come equipped with powerful code designed to make the recruiters’ (and administrators’) jobs easier and more efficient. 

# Overview of the Interactions Package
Out-of-the-box, the Interactions Package leverages the Education Data Architecture (EDA) as well as standard Salesforce functionality and a few custom objects. The Interactions custom object serves as a staging table that automates the matching and creation of records for student recruitment.

Whether Interaction records are created through an integration or manually, the results are the same: existing Leads and Contacts will be matched to prevent duplicates, Opportunity and other related records are created or updated, and all the Interactions become a historical log on the prospective student’s record of their contact with the university.

Before we delve deeper into exactly how the Interactions Package functions, let’s define some of the standard Salesforce and EDA objects in terms of recruitment as well as the custom objects included in the package.

| Object | Type of Object | Recruitment Definition |
|--------|-----------|----------------------|
| Leads | Salesforce Standard | A Lead represents a name from a purchased list. In other words, these are names of students that have not directly reached out to the university but whose names were gathered for marketing purposes. Each Lead represents a potential, marketable student. If your institution only uses Contacts and forgoes the use of Leads, don’t fret! It’s not a requirement to use Leads.|
| Opportunity | Opportunity Key | X | 
| Opportunity | Application Number | X |
| Contact | Constituent ID |  | 
| Lead | Constituent ID |  |  
| Campaign | Campaign Key | X | 
| Campaign Member | Campaign Member Key | X |


