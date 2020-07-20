Most of the process for an FBO application and approval is manual, and relies on manual data entry, spreadsheets and emails.  The E&P system is one system that is stored outside of a spreadsheet, backed by an SQL database.

# FBO Application (Paper/Email)
The initial stream of information for an approval by an FBO is via an application, which is a paper form, submitted either via post or email.  Either way, any following digitisation of this information (into related systems or spreadsheets) is done manually by the approvals team.

# Approvals Log (Excel Spreadsheet)
This is the central data store for the approvals team.  It serves as both the central data store for applications and approvals, and also as the 'state management' or 'workflow' component for the approvals team, such as tracking what the next activity for an FBO entry is, and whose responsibility it is to do that unit of work.

# E&P - Establishment and People (SQL Server)
This is a small part of the central data system, the 'Single Information Repository' database.  It holds information about an FBO who is currently operating, what activities are performed and at which sites, what the status they are operating under is, and locations of their sites and contact/legal addresses such as billing addresses.

# Reports
Information about this approvals data is collected from the above sources (from the approvals log and from various on-site SSRS reports) and published as open data according to regulations.