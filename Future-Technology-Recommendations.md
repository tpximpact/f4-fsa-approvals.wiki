(This document is a work in progress)

# Digitisation of the application form

# Exposing and linking to FSA data via APIs
It is beyond the scope of this document to propose a replacement for E&P or SIR.  Regardless of whether these these systems are replaced, they currently, and likely will - focus heavily on approved food business operators, and as such, are currently unsuited to handling all of the data that the approvals team provide.

For example, the approvals team will handle FBO records that never result in an entry into E&P, and are never assigned an approval number.
One potential workaround is to store all data that cannot fit into E&P or a similar system in an approval team specific system, and then to transfer that data across at the point it becomes suitable for storage in that system.  The issues that emerge from this are the need to maintain a 'shadow' data structure, that will closely match the real data structure in the system of record.

Another alternative is to modify the existing system of record to allow storing the data as it currently sits with the approvals team.  The issue from this is that the system of record must adapt to become more flexible, perhaps relaxing data constraints.  For example, an FBO with invalid or missing data might be 'correct' from the perspective of the approvals team at that point in time, as the missing data might still be in the process of being collected.

The ideal structure would be a system that tracks the approvals team workflow data, with all FSA wide data being stored as links into other systems.

Having central systems of record, with ability for external systems to read and write this data is key to avoiding data duplication across an organisation.

# Adopting a central 'work/case management' system
The majority of the information that is handled by the approvals team relates to internal work activity.  Examples are: assisting in managing the case-load of an FVL, and ensuring that FBO interactions happen within their allocated time.

The majority of the fields on the approvals spreadsheet are related to dates that events, e.g. an FVL visit, are due to happen.  Similarly, two time consuming reports, the HOD and FVL reports are primarily based around the numbers of application related work items being performed, and determining whether they are being performed on time.

Any case management system that is capable of the following would negate the need to manually build these reports.
* Tracking the time at which events happen
* Allocating a unit of work to an FSA worker
* Setting due dates for a piece of work
* Tracking when the work was completed
* Retrieving and reporting on the above data