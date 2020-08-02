The process for an FBO application and approval relies heavily on manual activities, data entry into electronic systems, spreadsheets and emails.

# FBO Application (Paper/Email)
The initial stream of information for an approval by an FBO is via an application, which is a paper form, submitted either via post or email.  Either way, any following digitisation of this information (into related systems or spreadsheets) is done manually by the approvals team.

# Approvals Log (Excel Spreadsheet)
This is the central data store for the approvals team.  It serves as both the central data store for applications and approvals, and also as the 'state management' or 'workflow' component for the approvals team, such as tracking what the next activity for an FBO is, and whose responsibility it is to do that unit of work.

# E&P - Establishment and People (SQL Server)
This is a small part of the larger central data system, the 'Single Information Repository' database.  It holds information about an FBO who is currently operating, what activities are performed and at which sites, what the status they are operating under is, and locations of their sites and contact/legal addresses such as billing addresses.

![E&P Overview](https://user-images.githubusercontent.com/4345596/89121507-6cf01b00-d4b7-11ea-8efa-3e61d2077b61.jpg)
_Fig 1: An overview of the rough structure of E&P as has been determined to date_

# Reports
Information about this approvals data is collected from the above sources (from the approvals log and from various on-site SSRS reports) and published as open data according to regulations, or sent to managers to provide an overview of this process.

In addition to the above, an approval involves interactions with many teams or specialists via email.  For example, financial background checks take place when an FBO applies for approval, which are co-ordinated through emails sent between the finance team and the approvals team.

# Summary
The core issues with the data stores and processes above are that:
* The stores cannot be easily connected, e.g. automating data entry between a spreadsheet and E&P is not easy
* The data moves between unstructured and structured formats, or incompatible formats frequently, requiring human data entry. 
* State management of an approvals log entry is being performed by a human
* It is hard to build a picture of the entire lifecycle of one entry in the approvals log from an auditing perspective

The following documents will examine what data needs to be stored and read from the perspective of the approvals team with a view to reducing the duplication of data, and manual effort to maintain a view of an FBOs approval journey.  Limitations of the current technical architecture will be discussed, and the various technical options that are available to improve this system.