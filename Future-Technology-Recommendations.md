(This document is a work in progress)

# Digitisation of the application form

# Exposing and linking to FSA data via APIs
It is beyond the scope of this document to propose a replacement for E&P or SIR.  The data that relates to an approved application is already stored in E&P, so the database is clearly fit for that purpose.  Previous extensions have been made to SIR and E&P, such as for timesheeting, via Civica, so developing extensions to this system _could_ follow a similar format.  However, the technical approach of previous extensions has apparently been to build data structures and use NHibernate to map them into an SIR format.  General limitations of this technical approach have already been covered [here](https://github.com/notbinary/fsa-timesheeting/wiki/technology-overview#timesheet-system).  

At a high level, the current approach to provide existing technical solutions is generally one of 'forms and data', e.g. creating a new form to map to a data structure, and then doing something with that data structure.  The risk of continuing with this approach is creating further data entry tasks that do not actually reduce the amount of manual work that must be done.  Data access APIs allow for a flexible approach that means the user interaction can be targeted to their actual use case, or in some cases, automated so that no manual user interaction is needed at all.

Regardless of whether these these systems are replaced, they also currently focus heavily on **approved** food business operators, and as such, are currently unsuited to handling all of the data that the approvals team provide.

If the central data for the FSA exists in an accessible data format, such as an API, this reduces the complexity of improving the approvals team's workflows.  Most of the additional manual work for the approvals team is around tracking **who** is needed to gather or update data for that central store, and **when** they are expected to do it by.  This data is covered in the next section.

# Adopting or building a central 'work/case management' system
The majority of the information that is handled by the approvals team relates to internal work activity.  Examples are: assisting in managing the case-load of an FVL, and ensuring that FBO interactions happen within their allocated time.

The majority of the fields on the approvals spreadsheet are related to dates that events, e.g. an FVL visit, are due to happen.  Similarly, two time consuming reports, the HOD and FVL reports are primarily based around the numbers of application related work items being performed, and determining whether they are being performed on time.

Any case management system that is capable of the following would negate the need to manually track this data and build these reports.
* Tracking the time at which events happen
* Allocating a unit of work to an FSA worker
* Setting due dates for a piece of work
* Tracking when the work was completed
* Retrieving upcoming work for an individual
* Reporting on the differences between assigned work dates and completed work dates

Whether this is a bespoke application or an off the shelf system is an organisational decision.  A bespoke application allows starting from the perspective of "What do we want the system to do", and comes with increased development complexity and up-front cost, with the benefits of fitting the FSA requirements more closely.  An off the shelf system requires starting from the perspective of "Will this system do what we need it to, and can we modify it, or adapt to it where it does not".

However, the internal work processes of the approvals team, and the form of reporting are not atypical of any case management use, so it is likely that a suitable off-the-shelf tool would fit well.  This comes with the caveat of the core FSA data being able to be stored separately, and linked to that system efficiently.  Trying to adapt an off-the-shelf system to store complex Food Operator specific information could be more costly than the equivalent bespoke application.

# Improving the flow of data from the core data to open formats
An additional significant source of work is copying data from the central system of record (E&P, via SSRS reports) into open publication systems.  There is already a semi-digital solution here, with systems such as APMS handling part of the conversion.  It is questionable whether this should require any manual input from the approvals team at all, and could instead be built from the system of record directly.  If the data available in this system is exposed via an API, this reduces the complexity of this task.  

Systems like APMS are simply providing a new form for the approvals team to fill in, relying on human judgement to convert between different data structures, such as the different hierarchy between FSA activities and the EU mandated hierarchy to be displayed in the open data formats.  They are also required due to the need to merge FSA approved establishments with **Local Authority** approved establishments, which are given to the team in an unstructured format over email.