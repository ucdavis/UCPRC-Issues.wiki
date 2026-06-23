This page explains how to get started on testing the SPF app. It covers:
* [Link to the SPF app](#link-for-the-spf-app)
* Access to the issue tracking system
* Use of Email addresses variants for different roles
* [Items to test](#suggested-initial-testing)

# Note: anything posted here is visible to the general public 

## Link to the SPF app

Currently SPF app is in testing stage. You can access it here:

https://dev.ucprc.ucdavis.edu/spf

This URL is intended for the final production release. So in the future the URL for the testing will be moved and we will keep you posted.

# Access to the issue tracking system
The SPF App issue tracking system makes use of the GitHub built-in feature for tracking software development issues. The link to the issues is here: 
[UCPRC SPF App Open Issues](https://github.com/ucdavis/UCPRC-Issues/issues?q=is%3Aissue%20state%3Aopen%20label%3Aapp%2FSPF). This is part of the [larger repository](https://github.com/ucdavis/UCPRC-Issues/issues) for tracking issues for all apps developed by UCPRC. 

To access the tracking system, please register an account on GitHub, which offers free options. Email us your account handle so that we can grant access for creating issues for your account.

## Creating Issues
The tracking system is meant for all apps developed by UCPRC for Caltrans. After clicking the "New Issue" button, a dialog will pop up and ask you to pick the issue category. Choose "SPF" as shown below:
<img alt="image" src="https://github.com/user-attachments/assets/d1c76117-926a-4eb9-acdd-1b4e05ebbc87" />

This will automatically add the "app/SPF" label to the issue and the issue will start with [SPF] in the title, please do not remove the [SPF] in the titles. Follow the instruction on the new dialog to finish submitting the issue.

You should be able to see the new issue on the issue list right away. By default the list is is only showing the issues are are still "Open". To see the ones that has been closed, click the "Close" button (see below):
<img alt="image" src="https://github.com/user-attachments/assets/3af61070-f2d8-442b-b4dd-e163a5ac277a" />

# Use of Email addresses variants for different roles
To facilitate testing the SPF App functions under different roles, one will need at least three accounts. Each account are tied to an email address. You can set them up as follows:
* A regular account, that has permission to create projects and assign RE, e.g., Joe@dot.ca.gov
* An account for acting as an RE, e.g., Joe+RE@dot.ca.gov
* An account for acting as a contractor, e.g., Joe+Contractor@dot.ca.gov

Note that all three variants of email addresses are valid aliases for Joe@dot.ca.gov per the standard Email protocol. Please sign up using the regular account and we will replicate the other two accounts for you (you are more than welcome to create all three accounts on your own).

To act as an RE for a project, you need to assign your RE account to a given project. This is done by logging in using the regular account, then click the "User Management" link:
<img alt="image" src="https://github.com/user-attachments/assets/6e556ff0-67b0-4bd6-ad19-04cccf87db9c" />

Which takes you to the page for managing user permissions where you can assign RE roles to any given account by clicking the "Manage Permissions" link next the your RE account:
<img alt="image" src="https://github.com/user-attachments/assets/8bcfe47b-0d1c-46fb-a7e6-d007ae380cfa" />

Which takes you to the page where you can pick the projects for the RE account to work on:
<img alt="image" src="https://github.com/user-attachments/assets/8665fa5f-cb4a-4583-9c49-327b1e829b3a" />

Then log in to the SPF app using the RE account, you should only see the projects that you are acting as RE. Click the "Edit" link next the project and find the "Assigned Contractors" section, which allows you to assign your contractor account as the contractor:
<img alt="image" src="https://github.com/user-attachments/assets/b43adf79-ca40-4ba8-9918-77c46bcd22f1" />

# Suggested Initial Testing
The default landing pages for the SPF app is the project list. This list changes depending your role.

## Importing Pilot Project Excel Data

Note that you need to log in under your **regular Caltrans account** (i.e., not RE or Contractor). 

This is a two step process: 
1. Upload the Excel file, and 
2. Using the data to create a project with QC plan, JMF, a lot with QC and Verification data as well as Payment Adjustment.

To do Step 1, click the "Choose File" button to select the file, and then click the "Upload Pilot Projects" button to upload the file (see below):
<img alt="image" src="https://github.com/user-attachments/assets/390517c2-a1d6-421d-a8ae-334f6b7a3672" />

The SPF App will then extract all the data in the uploaded Excel File, and provide a summary of the content in the file (see below):
<img alt="image" src="https://github.com/user-attachments/assets/abeed562-5a7a-4464-a3ed-02bcdafcf992" />

To do Step 2, click the "Create Project" button. This will either create a new project or overwrite the project with the same name as the Excel file name. The SPF App then will be redirected to the project page of the newly imported project.

The QC plan is a fake one. The data in JMF, QC, Verification, and Payment Adjustment are all imported from the Excel file.

**Note 1: When the QFqcis do not match between SPF App and Excel sheet, check whether the upper and lower limits matches**

**Note 2: Importing the same Excel file (even by different users) will overwrite the existing project so there will only be one left.**