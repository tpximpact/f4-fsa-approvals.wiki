The process for an FBO application and approval is manual, and relies on data entry into electronic systems, spreadsheets and emails.

# FBO Application (Paper/Email)
The initial stream of information for an approval by an FBO is via an application, which is a paper form, submitted either via post or email.  Either way, any following digitisation of this information (into related systems or spreadsheets) is done manually by the approvals team.

# Approvals Log (Excel Spreadsheet)
This is the central data store for the approvals team.  It serves as both the central data store for applications and approvals, and also as the 'state management' or 'workflow' component for the approvals team, such as tracking what the next activity for an FBO is, and whose responsibility it is to do that unit of work.

# E&P - Establishment and People (SQL Server)
This is a small part of the larger central data system, the 'Single Information Repository' database.  It holds information about an FBO who is currently operating, what activities are performed and at which sites, what the status they are operating under is, and locations of their sites and contact/legal addresses such as billing addresses.

# Reports
Information about this approvals data is collected from the above sources (from the approvals log and from various on-site SSRS reports) and published as open data according to regulations, or sent to managers to provide an overview of this process.

In addition to the above, an approval involves interactions with many teams or specialists via email.  For example, financial background checks take place when an FBO applies for approval, which are co-ordinated through emails sent between the finance team and the approvals team.

# Summary
The core issues with the data stores and processes above are that:
1. The stores cannot be easily connected, e.g. automating data entry between a spreadsheet and E&P is not easy
2. The data moves between unstructured and structured formats frequently, requiring a human manual re-shaping it at various points. Examples are:
From the information in an email into an approvals log entry, and from an approvals log entry, into an E&P form.
3. State management of an approvals log entry is being performed by a human
4. It is hard to build a picture of the entire lifecycle of one entry in the approvals log